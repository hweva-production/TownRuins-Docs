# DOCKER STAGING RUNBOOK (Ubuntu 22.04)

Purpose: operator-facing step-by-step instructions to prepare an Ubuntu 22.04 EC2 instance and perform a staging deploy of the Creapy stack using Docker Compose v2.

=== Pre-reqs / Security notes ===
- Do not store secrets in git. Use your secret manager (HashiCorp Vault, AWS Secrets Manager, or similar) or securely copy the .env.production onto the host (see step below).
- The operator must have SSH access and privileges to run sudo on the EC2 instance.

1) Prepare the EC2 instance & attach an EBS volume (manual cloud console steps)
- Launch Ubuntu 22.04 LTS (jammy) instance with an appropriate security group (allow SSH, HTTP/HTTPS, and any app ports only from allowed sources).
- Attach an EBS volume (e.g. 50GiB) to the instance (device example: /dev/sdf).

2) On the instance: basic disk formatting and mounting (run as root / via sudo)
- Identify device:  lsblk -f  # (annotated) verify device name like /dev/nvme1n1 or /dev/xvdf
- Create filesystem (ONLY if the device is new and empty):  sudo mkfs.ext4 -F /dev/xvdf  # (annotated: destructive)
- Create mount point and mount:  sudo mkdir -p /srv/uploads
  sudo mount /dev/xvdf /srv/uploads
- Make mount persistent: find UUID and add to /etc/fstab
  sudo blkid /dev/xvdf
  sudo vi /etc/fstab
  # add line: UUID=<UUID-from-blkid>  /srv/uploads  ext4  defaults,nofail  0  2
  sudo mount -a

Manual step: if the disk already contains data, restore or snapshot as appropriate. Do not mkfs an attached volume with existing data.

3) Install Docker CE (official repo) and Docker Compose v2 plugin
- Update apt and install prerequisites:
  sudo apt-get update  # (annotated)
  sudo apt-get install -y ca-certificates curl gnupg lsb-release apt-transport-https
- Add Docker GPG key and repo (official recommended):
  sudo mkdir -p /etc/apt/keyrings
  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
  echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list >/dev/null
  sudo apt-get update
- Install docker engine & compose plugin:
  sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
- Enable and start docker:
  sudo systemctl enable --now docker
- Verify docker is running:
  sudo systemctl status docker --no-pager
  sudo docker version
  sudo docker info

Notes: if docker-compose-plugin is not available in your mirror, install the plugin from packages or use the Docker Compose v2 standalone binary. Example fallback (manual):
  # Fallback — do NOT commit secrets: curl -SL "https://github.com/docker/compose/releases/download/v2.X.X/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
  # chmod +x /usr/local/bin/docker-compose

4) Create deploy user and directories
- Create deploy user 'creapy' with UID 1000 (idempotent):
  sudo getent passwd creapy || sudo useradd -m -u 1000 -s /bin/bash creapy
  sudo usermod -aG docker creapy
- Create persistent uploads directory and set ownership:
  sudo mkdir -p /srv/uploads
  sudo chown -R 1000:1000 /srv/uploads     # UID 1000 must be creapy
  sudo chmod 0755 /srv/uploads
- Create config dir:
  sudo mkdir -p /etc/creapy
  sudo chmod 0700 /etc/creapy

Manual/Secret step: place .env.production on the host securely (recommended via secure copy from your admin workstation or fetch from secrets manager). Example secure copy:
  scp .env.production admin@<host>:/tmp/.env.production
  sudo mkdir -p /etc/creapy
  sudo mv /tmp/.env.production /etc/creapy/.env
  sudo chown root:root /etc/creapy/.env
  sudo chmod 0600 /etc/creapy/.env

Important: The .env file contains secrets (DB credentials, API keys). Prefer retrieving it at runtime from a secret manager and writing it to /etc/creapy/.env with 600 perms.

5) Place application code and docker-compose file
- As operator, copy repository or an extracted release to the deployer's home, e.g. on your machine:
  scp -r ./repo admin@<host>:/home/creapy/app
  # or use git clone on the host as creapy user (if keys available):
  sudo -iu creapy git clone --depth 1 <repo-url> /home/creapy/app
- Ensure the docker-compose file path and any referenced files live in /home/creapy/app.

6) Validate compose files (run as non-root 'creapy')
- Run the provided validation script (annotated):
  sudo -iu creapy /home/creapy/app/scripts/compose-validate.sh   # (annotated: this checks compose files and env values)

7) Build and start services as deploy user (non-root)
- Build images (as creapy):
  cd /home/creapy/app
  sudo -iu creapy docker compose -f docker-compose.yml build --pull --parallel
- Start in detached mode:
  sudo -iu creapy docker compose -f docker-compose.yml up -d
- Check status:
  sudo -iu creapy docker compose -f docker-compose.yml ps

8) Run staging deploy tests and collect logs
- Execute the integration smoke-tests script (as creapy):
  sudo -iu creapy /home/creapy/app/scripts/staging-deploy-and-test.sh   # (annotated: this script should run health checks)
- Collect logs from compose services:
  sudo -iu creapy docker compose -f docker-compose.yml logs --no-color --since "10m" > /home/creapy/deploy-logs-$(date +%Y%m%dT%H%M%S).log
  # To stream logs: sudo -iu creapy docker compose -f docker-compose.yml logs -f
- Check service unit logs (if using systemd unit):
  sudo journalctl -u creapy-stack.service --no-pager --since "-1 hour"

9) Rotate logs (manual/simple rotation)
- Create an archive of the current logs and compress:
  sudo mkdir -p /var/log/creapy
  sudo chown creapy:creapy /var/log/creapy
  sudo -iu creapy bash -lc 'docker compose -f /home/creapy/app/docker-compose.yml logs --no-color > /var/log/creapy/compose-$(date +"%Y%m%dT%H%M%S").log'
  sudo gzip /var/log/creapy/compose-*.log
- Example logrotate snippet (drop into /etc/logrotate.d/creapy-compose):
  /var/log/creapy/*.log.gz {
      weekly
      missingok
      rotate 12
      compress
      delaycompress
      notifempty
      create 0640 creapy creapy
  }

10) Rollback steps (if deployment fails)
- Quick rollback to previously working state using docker images/tags:
  # Stop current stack
  sudo -iu creapy docker compose -f /home/creapy/app/docker-compose.yml down
  # If you have previous image tags, update docker-compose.yml to reference those tags OR pull the previous image tag and recreate
  sudo -iu creapy docker pull myregistry.example.com/creapy/web:previous-tag
  sudo -iu creapy docker tag myregistry.example.com/creapy/web:previous-tag creapy_web:latest
  sudo -iu creapy docker compose -f /home/creapy/app/docker-compose.yml up -d
- If using named volumes, be cautious — data may persist across containers. If DB migration caused schema changes, restore DB from backup before bringing services up.

11) Checklist (operator must verify each item)
- [ ] EC2 instance launched (Ubuntu 22.04)
- [ ] EBS volume attached and mounted at /srv/uploads
- [ ] Docker & docker-compose-plugin installed and docker running
- [ ] User creapy exists (UID 1000) and is in docker group
- [ ] /srv/uploads owned by UID 1000 and accessible
- [ ] /etc/creapy/.env exists with perms 600
- [ ] Repository or docker-compose.yml placed in /home/creapy/app
- [ ] scripts/compose-validate.sh ran with no fatal errors
- [ ] docker compose build completed successfully
- [ ] docker compose up -d completed and healthchecks pass
- [ ] staging tests passed and logs collected

12) Troubleshooting (common errors & remediation)
- DB connection errors:
  * Symptom: application logs show DB connection refused/timeout or cannot authenticate.
  * Checks & fixes:
    - Verify /etc/creapy/.env contains correct DB_HOST, DB_PORT, DB_USER, DB_PASS and that the values are reachable from the instance: sudo -iu creapy nc -vz $DB_HOST $DB_PORT
    - Ensure security groups and VPC routing permit connectivity between app and DB.
    - If credentials rotated, update .env and restart service: sudo -iu creapy docker compose -f /home/creapy/app/docker-compose.yml up -d --no-deps <service>

- Permission errors writing to /srv/uploads:
  * Symptom: app fails to write files or upload errors in logs.
  * Fixes:
    - Check ownership and perms: sudo ls -ld /srv/uploads; sudo stat -c "%u:%g" /srv/uploads
    - Ensure UID 1000 owns directory: sudo chown -R 1000:1000 /srv/uploads
    - If container maps a different UID, map correctly in compose or adjust host ownership to match container UID.

- Healthcheck failing (app not ready):
  * Symptom: container restarts or healthcheck reports unhealthy.
  * Checks:
    - Inspect service logs: sudo -iu creapy docker compose -f /home/creapy/app/docker-compose.yml logs <service>
    - Run the container command manually to reproduce and debug.
    - Check required upstream services (DB, cache, external API) accessibility.

- NGINX/port conflicts on 80/443:
  * Symptom: compose cannot bind to port 80/443; service exits.
  * Fixes:
    - Identify what is bound: sudo ss -ltnp | grep ':80\|:443'
    - Stop conflicting service (e.g., snap-installed nginx) if intentional: sudo systemctl stop snap.nginx.service; sudo systemctl disable snap.nginx.service
    - Ensure compose exposes ports only when intended and consider using a reverse-proxy or host port mappings deliberately.

13) Post-deploy housekeeping
- Add a short deploy note to your internal runbook with the git commit hash and image tags used.
- Tag the release in your deployment tracking system and attach logs from /var/log/creapy when relevant.

Appendix: quick command summary (run these in order as root or with sudo, edit variables as needed)

# Update & install prereqs
sudo apt-get update && sudo apt-get install -y ca-certificates curl gnupg lsb-release apt-transport-https

# Docker repo & install
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list >/dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo systemctl enable --now docker

# Create user and directories
sudo getent passwd creapy || sudo useradd -m -u 1000 -s /bin/bash creapy
sudo usermod -aG docker creapy
sudo mkdir -p /srv/uploads && sudo chown -R 1000:1000 /srv/uploads && sudo chmod 0755 /srv/uploads
sudo mkdir -p /etc/creapy && sudo chmod 0700 /etc/creapy

# Place .env (manual/secret):
# scp .env.production admin@<host>:/tmp/.env.production
# sudo mv /tmp/.env.production /etc/creapy/.env && sudo chown root:root /etc/creapy/.env && sudo chmod 0600 /etc/creapy/.env

# Validate, build, start (as creapy)
sudo -iu creapy /home/creapy/app/scripts/compose-validate.sh
cd /home/creapy/app && sudo -iu creapy docker compose -f docker-compose.yml build --pull --parallel
cd /home/creapy/app && sudo -iu creapy docker compose -f docker-compose.yml up -d

# Run tests and collect logs
sudo -iu creapy /home/creapy/app/scripts/staging-deploy-and-test.sh
sudo -iu creapy docker compose -f /home/creapy/app/docker-compose.yml logs --no-color --since "10m" > /home/creapy/deploy-logs-$(date +%Y%m%dT%H%M%S).log

---
Troubleshooting and rollback notes above. If you are unsure at any step, stop and contact the platform owner. Do NOT place secrets in git or world-readable locations.
