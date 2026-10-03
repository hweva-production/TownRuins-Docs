# Town Ruins Complete Handover Reference

This document is a repository-based handover summary extracted from the current `TownRuins-Docs` documentation set. It is intentionally conservative: it records what the documentation explicitly states, flags uncertainty, and does not invent missing operational or technical detail.

## Scope and source basis

This handover references the documentation currently present in `TownRuins-Docs`, including the canonical technical docs, operations runbooks, deployment guides, business rules, legal index, admin/moderator guides, roadmap, and related archive material. Some repository files refer to external companion folders such as `real-app-backend-main`, `real-app-frontend-main`, and `terms&all`; those references are included here as source pointers where documented, but this handover does not assume details not present in the documentation.

Source: `README.md`, `reference/REPOSITORY_GUIDE.md`, `operations/DOCUMENTATION_INDEX.md`, `architecture/ARCHITECTURE.md`

---

# 1. System Overview

## What Town Ruins is

The documented platform is a multi-app accommodation and marketplace platform focused on listings, landlord/tenant engagement, temporary stays, moderation, and token-based monetization. The repository describes a platform with an Express + Prisma backend and a React frontend, structured around listing management, wallet/token logic, bookings, verification, and moderation.

The platform is described in the docs as a marketplace for accommodation listings, with landlord and tenant flows, a provider/stays model, and admin oversight. The system is not presented as a generic SaaS product; it is a housing/accommodation marketplace with token-based premium actions and a real-payment exception for temporary stay bookings.

Source: `architecture/ARCHITECTURE.md`, `business/TOKEN_ECONOMY.md`, `business/TEMPORARY_STAY.md`, `reference/REPOSITORY_GUIDE.md`

## Main purpose

The current repository documents the platform as supporting:

- landlord listing creation and management
- tenant browsing and engagement with listed properties
- temporary-stay booking flows
- token-based premium actions and wallet functionality
- moderation and admin oversight
- legal document and trust & safety workflows

Source: `architecture/ARCHITECTURE.md`, `guides/LANDLORD_GUIDE.md`, `guides/END_USER_GUIDE.md`, `admin/ADMIN_GUIDE.md`

## Main users

The documentation identifies these primary user groups:

- Tenants / guests / end users
- Landlords / property owners / hosts
- Providers / stay providers
- Administrators / moderators
- Product owner / engineering lead / DevOps / QA / support roles

Source: `guides/END_USER_GUIDE.md`, `guides/LANDLORD_GUIDE.md`, `admin/ADMIN_GUIDE.md`, `moderation/MODERATOR_GUIDE.md`, `operations/DOCUMENTATION_INDEX.md`

## Main user journeys

The documented user journeys include:

1. Sign up and verify account
2. Browse listings or temporary stays
3. Contact a landlord or provider through engagement flow
4. Create/edit listing, publish, and manage lifecycle
5. Charge or pay via TR token rules or temporary-stay payment flow
6. Receive notifications and wallet activity updates
7. Review moderation/reporting and admin actions

Source: `guides/END_USER_GUIDE.md`, `guides/LANDLORD_GUIDE.md`, `client-handover/business-process-guide.md`, `operations/OPERATIONS_RUNBOOK.md`

## Core platform capabilities

Documented capabilities include:

- listing creation and management
- search and browsing
- booking / stay flows
- wallet and TR token economy
- moderation and report handling
- verification and suspension workflows
- notification system
- legal views and trust & safety documents
- admin dashboard actions
- uploads via signed URLs / object storage

Source: `architecture/ARCHITECTURE.md`, `api/API.md`, `database/DATABASE.md`, `business/TOKEN_ECONOMY.md`

## Current product scope

The current roadmap and docs show v1.0 foundation and v1.1 premium refinement as complete, with live payments and messaging marked as planned for v1.2. The roadmap also includes future v2.0 themes like mobile app, AI matching, and multi-currency support.

Current documented product scope is therefore:

- Implemented foundation and premium refinements: listing marketplace, wallet, provider flows, moderation, verification, docs, notifications, legal views
- Planned next-step items: live Paynow, Africa’s Talking SMS, in-app messaging, search improvements, provider payout automation
- Future / not yet shipped: mobile app, AI features, multi-currency, background checks, lease generation

Source: `strategy/feature-roadmap.md`, `operations/next-steps.md`

## Current known limitations

The docs explicitly identify limitations such as:

- token purchase is demo mode; no real payment is processed
- several frontend/backend contract mismatches remain (e.g. PATCH vs PUT)
- frontend automated test coverage is thin
- route and API naming inconsistencies remain
- many operational details require infrastructure owner confirmation
- there are known gaps in production readiness for DNS, SSL, backups, and monitoring

Source: `strategy/feature-roadmap.md`, `operations/DOCUMENTATION_INDEX.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md`, `guides/END_USER_GUIDE.md`

## Important business rules

The canonical business rules are documented under the token economy and temporary-stay docs.

Key rules recorded:

- Money is used to purchase TR Tokens; TR Tokens are the platform currency.
- Every premium platform feature consumes TR Tokens.
- Temporary stay bookings are the only exception to the token-only rule; these use real payment processing.
- A landlord approves a tenant contact request and the tenant is charged 5 TR.
- A landlord pays 1 TR per day to restore an expired listing.
- Welcome bonus of 100 TR is granted after email verification.
- Token purchase packages are $5 = 50 TR, $10 = 100 TR, $25 = 300 TR in demo mode.
- Low-balance warning appears below 20 TR.

Source: `business/TOKEN_ECONOMY.md`, `business/TEMPORARY_STAY.md`, `guides/END_USER_GUIDE.md`, `guides/LANDLORD_GUIDE.md`, `client-handover/business-process-guide.md`

## Important terminology

The docs use the following terminology repeatedly:

- TR Token / wallet / monetization
- landlord / tenant / provider / admin / moderator
- listing draft / listing lifecycle / restore expired listing
- engagement / booking / temporary stay / payment / moderation report / verification
- production, staging, local development

Source: `business/TOKEN_ECONOMY.md`, `contributing` references and user guides; `architecture/ARCHITECTURE.md`

## Major system components

The docs consistently describe these major components:

- Frontend SPA: React + Redux/RTK + MUI + router
- Backend API: Express + Prisma + PostgreSQL
- Wallet and monetization service
- Notification service and worker
- Upload controller and object storage integration
- Admin and moderation controllers/routes
- LegalDoc processing and frontend legal views
- Search, pricing, and booking logic

Source: `architecture/ARCHITECTURE.md`, `api/API.md`, `database/DATABASE.md`, `reference/REPOSITORY_GUIDE.md`

---

# 2. Architecture & Technology

## Frontend technology

The architecture documents and repository guide state that the frontend is built as a React SPA using TypeScript, Redux Toolkit, MUI, and React Router. It also references a dashboard-based user experience with protected routes and legal views.

Source: `architecture/ARCHITECTURE.md`, `reference/REPOSITORY_GUIDE.md`

## Backend technology

The backend is described as an Express application using Prisma and PostgreSQL. It exposes REST endpoints, performs authentication, manage listings, bookings, payments, moderation, and interacts with storage and notifications.

Source: `architecture/ARCHITECTURE.md`, `api/API.md`, `database/DATABASE.md`

## Database

The current schema is documented as PostgreSQL-backed and Prisma-managed. Core models include User, Listing, ListingDraft, Accommodation, Room, Booking, Payment, WalletTransaction, NotificationJob, Notification, LegalDocument, Report, Dispute, Engagement, and UserPushSubscription.

Source: `database/DATABASE.md`, `architecture/ARCHITECTURE.md`

## Authentication

Authentication is described as JWT-based with configurable secret and expiry settings. The docs also reference email and phone verification, password reset, and admin auth flows. Production docs call out that verification skip flags must be disabled in production.

Source: `deployment/ENVIRONMENT_VARIABLES.md`, `operations/next-steps.md`, `api/API.md`

## File/object storage

Docs identify S3-compatible storage for uploads with presigned URLs and public base URL configuration. Required environment variables include `S3_BUCKET`, `S3_REGION`, and `S3_PUBLIC_BASE_URL`. The repository also contains an upload-related bug fix for browser uploads returning HTTP 403 due to checksum behavior.

Source: `deployment/ENVIRONMENT_VARIABLES.md`, `CHANGELOG.md`, `api/API.md`

## APIs

The HTTP API is organized around authentication, listings, listing drafts, bookings/stays, payments and wallet, admin/moderation, uploads and legal docs. The API docs list endpoints such as:

- `POST /api/v1/auth/register`
- `POST /api/v1/auth/login`
- `GET /api/v1/listings`
- `POST /api/v1/listings`
- `GET /api/v1/bookings`
- `POST /api/v1/bookings`
- `GET /api/v1/payments`
- `POST /api/v1/payments`
- `GET /api/v1/admin/users`
- `POST /api/v1/admin/suspend-user`
- `GET /api/v1/uploads/r2-sign`
- `GET /api/v1/legal-docs`

Source: `api/API.md`

## Reverse proxy

The docs raise a documented infrastructure question around Cloudflare DNS and proxy mode, and the operations index explicitly says a decision is required on Cloudflare proxy mode and SSL configuration.

Source: `operations/DOCUMENTATION_INDEX.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md`

## Docker architecture

The staging runbook provides a Docker Compose-based deployment approach for Ubuntu 22.04 EC2. It includes creating a deploy user, mounting a persistent volume at `/srv/uploads`, installing Docker, starting compose services, and collecting logs.

Source: `DOCKER_STAGING_RUNBOOK.md`

## External services

Documented external and platform integrations include:

- AWS S3 / presigned uploads
- Firebase (frontend auth/configuration)
- Paynow payment provider
- Africa’s Talking SMS provider (planned)
- Gmail / transactional email
- Cloudflare DNS / proxy / SSL
- Render or Elastic Beanstalk backend hosting depending on docs
- Amplify frontend hosting

Source: `deployment/ENVIRONMENT_VARIABLES.md`, `operations/next-steps.md`, `operations/DOCUMENTATION_INDEX.md`, `legal/README.md`

## Third-party integrations

The docs describe the following integration patterns:

- Payment: Paynow or Stripe configuration depending on env and checklist state
- Email: Gmail or configured transactional email service
- Notifications: in-app, email, SMS, push channels
- Legal documentation: external DOCX artifacts under `terms&all`
- Firebase frontend auth support

Source: `deployment/ENVIRONMENT_VARIABLES.md`, `legal/README.md`, `operations/next-steps.md`, `strategy/feature-roadmap.md`

## Important versions where documented

The most concrete versioning information in the docs includes:

- Last verified dates such as 2026-07-15 and 2026-07-20 in multiple docs
- Node.js 20 referenced in the pre-deployment checklist
- Docker Compose v2 in the staging runbook
- Prisma migration history and schema evolution noted in `database/DATABASE.md`
- Branch context: `awsfullmig` appears in several docs

Source: `architecture/ARCHITECTURE.md`, `database/DATABASE.md`, `deployment/DEPLOYMENT.md`, `operations/OPERATIONS_RUNBOOK.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md`

## Repository structure

The documented repo layout is:

- `real-app-backend-main` — Express API, Prisma, controllers, tests
- `real-app-frontend-main` — React app, UI, routing
- `docs` — canonical documentation hierarchy
- `terms&all` — canonical legal source documents
- `workflows` — operational and workflow docs

Source: `reference/REPOSITORY_GUIDE.md`

## Major application modules

Documented modules include:

- auth and user management
- listing and listing-draft management
- booking and stay flows
- wallet and monetization
- notifications
- legal document processing
- moderation and admin oversight

Source: `architecture/ARCHITECTURE.md`, `api/API.md`

## Important technical dependencies

The docs explicitly mention:

- Node.js/Express
- Prisma
- PostgreSQL
- React
- Redux Toolkit
- MUI
- React Router
- S3 object storage
- Firebase
- Gmail / email provider
- Paynow / Stripe / mock payment abstraction
- Cloudflare, Amplify, Render, Docker Compose

Source: `reference/REPOSITORY_GUIDE.md`, `deployment/ENVIRONMENT_VARIABLES.md`, `operations/next-steps.md`, `architecture/ARCHITECTURE.md`

## Service-to-service relationships

The docs describe the platform as a connected set of services:

- Frontend talks to backend API
- Backend talks to PostgreSQL and storage
- Backend triggers notifications and email/SMS jobs
- Admin and moderators act on reports/disputes
- Payment provider callbacks and webhooks connect to backend
- Frontend legal pages are backed by legal-doc content

Source: `architecture/ARCHITECTURE.md`, `api/API.md`, `operations/OPERATIONS_RUNBOOK.md`

### Architecture note on conflicts

The docs are not fully consistent on infrastructure hosting. Some files reference Render + Amplify, while earlier operations docs and checklists refer to Elastic Beanstalk, Cloudflare, and AWS infrastructure. The operations index explicitly marks infrastructure decisions as required and says these must be confirmed.

Current status: Unknown / requires confirmation.

Source: `operations/DOCUMENTATION_INDEX.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md`, `deployment/DEPLOYMENT.md`, `deployment/ENVIRONMENT_VARIABLES.md`

---

# 3. Environments

The documentation names local development, staging, and production, but the exact environment inventory is not fully unified across all files.

## Local / development

The docs state that local development uses a developer workstation and local config values; the staging runbook includes a strong operator pattern for Ubuntu EC2 + Docker Compose. The repository also references local preview origins for S3 CORS and browser upload work.

The technical docs do not produce a single local environment checklist beyond the referenced repo structure and code.

Source: `DOCKER_STAGING_RUNBOOK.md`, `CHANGELOG.md`, `deployment/ENVIRONMENT_VARIABLES.md`

## Staging

The staging environment is addressed in `DOCKER_STAGING_RUNBOOK.md`, which provides step-by-step Docker-based deployment instructions for an Ubuntu 22.04 EC2 instance. It includes:

- EC2 setup and EBS volume mounting
- Docker CE + Docker Compose v2 installation
- creation of a deploy user and config directory
- secure placement of `.env.production` in `/etc/creapy/.env`
- compose validation and staging deploy smoke tests
- log collection and rotation

Purpose: staging deployment and integration verification.

Hosting: Ubuntu EC2 + Docker Compose

Deployment method: Docker Compose, with validation and smoke tests

Storage: `/srv/uploads` mounted to an attached EBS volume

Authentication configuration: not fully itemized; environment values are said to be managed externally and securely

Source: `DOCKER_STAGING_RUNBOOK.md`

## Production

The production environment is discussed in multiple docs, but with some mismatch in infrastructure details:

- `deployment/ENVIRONMENT_VARIABLES.md` and `deployment/DEPLOYMENT.md` refer to frontend on Amplify and backend on Render
- `operations/PRE_DEPLOYMENT_CHECKLIST.md` refers to Elastic Beanstalk backend, Cloudflare DNS, ACM certificate, and AWS setup
- `operations/DOCUMENTATION_INDEX.md` says earlier infrastructure assumptions were corrected: backend is AWS Elastic Beanstalk, not Amplify SSR, and DNS is Cloudflare-managed

This is a real conflict in the docs. The safe documented conclusion is:

- Production is expected to consist of a frontend hosted through Amplify and a backend service with public URL and environment variables, with Cloudflare DNS in front of hostnames.
- Exact current production hosting details are not fully unified and require confirmation.

Source: `deployment/DEPLOYMENT.md`, `deployment/ENVIRONMENT_VARIABLES.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md`, `operations/DOCUMENTATION_INDEX.md`

## Other environments if documented

No separate QA, UAT, or demo environment is fully defined in the current repository. The roadmap and operations docs discuss staging and production mostly; no dedicated second-stage environment is fully documented.

Source: `operations/DOCUMENTATION_INDEX.md`, `operations/next-steps.md`

---

# 4. Deployment & Infrastructure

## Server infrastructure

The docs indicate these infrastructure elements in some form:

- EC2 for staging deployment
- S3 for uploads
- Cloudflare DNS / SSL / proxy configuration
- Amplify frontend deployment
- Render or EB backend service
- PostgreSQL database service
- EBS volume for uploads on staging

Source: `DOCKER_STAGING_RUNBOOK.md`, `deployment/ENVIRONMENT_VARIABLES.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md`

## Docker services

The staging runbook describes a Docker Compose-based deployment stack and signals that services are run through compose commands (`docker compose up -d`, `docker compose ps`, `docker compose logs`). The specific service list is not fully enumerated in the available docs.

Source: `DOCKER_STAGING_RUNBOOK.md`

## Docker Compose

The current docs do not provide a full `docker-compose.yml` in this repo. The runbook instructs operators to place a compose file in the app directory and validate it before deployment.

Source: `DOCKER_STAGING_RUNBOOK.md`

## Nginx configuration

No explicit Nginx config is included in the accessible docs. The deployment docs refer to hostnames and domain routing, but not to a documented NGINX config file.

Source: `deployment/DEPLOYMENT.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md`

## Networking and domains

The docs name domain patterns such as:

- `townruins.com`
- `app.townruins.com`
- `api.townruins.com`

The checklist explicitly records that DNS and SSL values require confirmation.

Source: `operations/PRE_DEPLOYMENT_CHECKLIST.md`

## SSL / TLS / DNS / Cloudflare

The checklist states Cloudflare is part of the infrastructure and that decisions are needed around:

- Cloudflare proxy mode
- SSL/TLS mode
- ACM certificate for API host
- DNS CNAME configuration

Source: `operations/PRE_DEPLOYMENT_CHECKLIST.md`, `operations/DOCUMENTATION_INDEX.md`

## Database setup and backups

Database setup is documented as Prisma + PostgreSQL with migration hooks and environment configuration. The operations checklist marks backup schedule and restoration procedure as requiring infrastructure owner confirmation. There is no production backup restore playbook fully documented in the accessible set.

Source: `database/DATABASE.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md`, `operations/ROLLBACK.md`

## MinIO / object storage

The docs mention S3 bucket, presigned URL uploads, and object storage. MinIO is not directly identified as the active storage backend; S3 is the documented service.

Source: `deployment/ENVIRONMENT_VARIABLES.md`, `CHANGELOG.md`

## Logging

The runbooks describe logging and verifying startup, migration, and runtime logs. Docker log collection is included in the staging runbook, and operations docs say to check logs for 5xx spikes and deployment errors.

Source: `DOCKER_STAGING_RUNBOOK.md`, `operations/OPERATIONS_RUNBOOK.md`, `operations/TROUBLESHOOTING.md`

## Health checks

The docs repeatedly identify these health checks:

- `curl -I https://<frontend-url>`
- `curl -sS https://<backend-url>/api/health`
- validate login, bookings, upload, admin/moderation flows
- deployment smoke tests

Source: `operations/OPERATIONS_RUNBOOK.md`, `deployment/DEPLOYMENT.md`, `operations/SMOKE_TEST_PLAN.md`

## Monitoring

Monitoring is documented as operational and recommended but not fully operationalized. The next-steps doc says to set up uptime monitoring and to monitor 5xx spikes in the first week. There is also a note that monitoring dashboards and alert thresholds need confirmation.

Source: `operations/next-steps.md`, `operations/DOCUMENTATION_INDEX.md`

## Cron jobs / workers / scheduled processes

The architecture and operations docs mention background jobs and workers, including:

- notification worker
- reminder scanner
- reconciliation job
- listing lifecycle application

The docs point to these as existing or future operational components. The roadmap also calls out scheduled payout automation and saved search push alerts as planned features.

Source: `architecture/ARCHITECTURE.md`, `operations/OPERATIONS_RUNBOOK.md`, `operations/next-steps.md`, `strategy/feature-roadmap.md`

## Deployment commands and procedures

Documented deployment procedures include:

- backend deployment from approved commit/branch
- frontend deployment from Amplify
- validation via health checks and smoke tests
- rollout order: backend first, then frontend
- rollback procedure

The staging runbook also documents Docker Compose commands and host setup steps.

Source: `deployment/DEPLOYMENT.md`, `DOCKER_STAGING_RUNBOOK.md`, `operations/LAUNCH_DAY_RUNBOOK.md`

## Restart and rollback procedures

The docs describe rollback as:

1. stop further deployment work
2. revert to the last known-good release
3. redeploy backend then frontend
4. rerun smoke checks
5. document the cause and recovery

Source: `deployment/DEPLOYMENT.md`, `operations/ROLLBACK.md`, `operations/LAUNCH_DAY_RUNBOOK.md`

## Migration and recovery procedures

Migration workflow is documented as Prisma migration management. Recovery procedures are described only in broad terms; a detailed disaster recovery or database restore test is marked as missing/decision-needed by the ops docs.

Source: `database/DATABASE.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md`, `operations/ROLLBACK.md`

## Historical vs current infrastructure

The ops documentation index explicitly says the infrastructure description was corrected from an earlier assumption: backend is AWS Elastic Beanstalk (not Amplify SSR), and DNS is Cloudflare-managed.

Current status: Current and historical infrastructure are both documented, but the exact live arrangement requires confirmation.

Source: `operations/DOCUMENTATION_INDEX.md`

---

# 5. Application Functionality

## Users

Documented user functionality includes:

- registration
- login
- email/phone verification
- password reset and account recovery flows
- profile/account management
- wallet and token activity
- notifications
- account suspension or moderation controls

Source: `api/API.md`, `guides/END_USER_GUIDE.md`, `admin/ADMIN_GUIDE.md`

## Landlords

Landlord functionality documented in guides includes:

- sign up / onboarding
- listing creation and management
- verification prompts
- publish listings
- respond to tenant engagement requests
- wallet and token transactions
- payment history
- listing renewal / expired listing restoration

Source: `guides/LANDLORD_GUIDE.md`, `client-handover/business-process-guide.md`

## Providers / Stay Providers

The docs describe provider/stay management as a separate flow. It includes: room management, availability, booking operations, and provider dashboard functions.

Source: `strategy/feature-roadmap.md`, `architecture/ARCHITECTURE.md`, `api/API.md`

## Tenants / Customers

Tenant/customer functionality includes:

- registration
- listing search and browsing
- engagement requests
- booking-related flows
- stay flows
- wallet and token purchases
- notification receipt

Source: `guides/END_USER_GUIDE.md`, `business/TEMPORARY_STAY.md`, `api/API.md`

## Admin

Admin functionality documented as implemented includes:

- dashboard overview
- verification queue
- moderation queue
- account review
- listing controls
- provider verification
- user suspension and listing removal
- report and dispute review

Source: `admin/ADMIN_GUIDE.md`, `moderation/MODERATOR_GUIDE.md`, `api/API.md`

## Implemented vs planned vs incomplete

Implemented/documented:

- core listing marketplace
- landlord listing CRUD
- booking flow and temporary stay support
- admin dashboard and moderation tooling
- notification system
- legal docs & trust & safety pages
- wallet and TR token economy in demo mode

Planned / next-step:

- live Paynow integration
- live SMS with Africa’s Talking
- in-app messaging
- advanced search filters
- saved search push alerts
- provider settlement automation
- listing featured placements and visibility boosts

Known incomplete / broken / not fully unified:

- frontend/backend contract mismatch (PATCH vs PUT)
- provider settlement route missing
- frontend automated coverage thin
- token purchases remain demo mode
- some infrastructure decisions remain open

Source: `strategy/feature-roadmap.md`, `operations/next-steps.md`, `api/API.md`, `operations/DOCUMENTATION_INDEX.md`

---

# 6. Business Rules

This section records only rules explicitly documented in the repository.

## TR / token rules

- Money is only used to purchase TR Tokens.
- TR Tokens are the platform currency.
- Premium features consume TR Tokens.
- Temporary stay bookings are the exception and use real payment processing.
- Welcome bonus after verification is 100 TR.
- Low balance warning triggers under 20 TR.

Source: `business/TOKEN_ECONOMY.md`, `guides/END_USER_GUIDE.md`, `guides/LANDLORD_GUIDE.md`

## Engagement costs

- Tenant contact request approval triggers a 5 TR charge.
- This is documented as a landlord-approved engagement requirement and is a business rule in the client and business documents.

Source: `client-handover/business-process-guide.md`, `guides/END_USER_GUIDE.md`

## Payment rules

- Token purchases occur in demo mode currently. Real payment processing is not active for token purchases.
- Temporary stays are based on real payments, not token-only logic.
- Payment history includes listing fees and other platform costs if applicable.

Source: `guides/LANDLORD_GUIDE.md`, `business/TEMPORARY_STAY.md`, `business/TOKEN_ECONOMY.md`

## Booking rules

- Temporary stay bookings are treated as a distinct flow from long-term rental listing flows.
- Booking flow logic includes request, confirmation, and payment steps.

Source: `business/TEMPORARY_STAY.md`, `strategy/feature-roadmap.md`

## Temporary stay rules

- Temporary stay bookings are the one real-payment exception to the token-only rule.
- Booking and stay flows are implemented in backend controllers and UI views.

Source: `business/TEMPORARY_STAY.md`, `architecture/ARCHITECTURE.md`

## Renewal / expiry / refund rules

- Expired listings can be restored.
- Landlord pays 1 TR per day to restore an expired listing.
- Refund and cancellation policy exists as a canonical legal source; the legal index points to the DOCX artifact and the frontend legal views.

Source: `guides/LANDLORD_GUIDE.md`, `legal/README.md`, `business/TOKEN_ECONOMY.md`

## Verification / suspension / trust & safety rules

- Admin review and moderation queue exist.
- Users can be warned, suspended, or reported.
- Verification is part of the platform flow and legal/trust & safety docs.

Source: `admin/ADMIN_GUIDE.md`, `moderation/MODERATOR_GUIDE.md`, `legal/README.md`

## Historical rule changes

The docs do not provide a detailed old-to-new rule timeline for the token economy or listing policies. They do, however, explicitly say some infrastructure assumptions were corrected historically. For business rules, no supported “Previous rule → Current rule” timeline is documented in the available handover set.

Current status: no supported historical rule table found.

Source: `operations/DOCUMENTATION_INDEX.md`, `business/TOKEN_ECONOMY.md`

---

# 7. Database & Data Model

## Database technology

The documented database is PostgreSQL with Prisma schema management.

Source: `database/DATABASE.md`, `reference/REPOSITORY_GUIDE.md`

## Main entities

The current schema documentation identifies these as core models:

- User
- Listing
- ListingDraft
- Accommodation
- Room
- Booking
- Payment
- WalletTransaction
- NotificationJob
- Notification
- LegalDocument
- Report
- Dispute
- Engagement
- UserPushSubscription

Source: `database/DATABASE.md`

## Relationships and integrity

The database docs describe Prisma-based relationships and a schema that covers wallet logic, legal documents, notifications, and moderation. The docs also note that the schema continues to evolve through migrations.

Source: `database/DATABASE.md`, `architecture/ARCHITECTURE.md`

## Migrations and seed data

The docs mention Prisma migration history and seed flows, including `seed:db`, `seed:amenities`, `seed:legal`, and `seed:super-admin` as part of production readiness/checklists. They also note database migration status must be checked before go-live.

Source: `operations/PRE_DEPLOYMENT_CHECKLIST.md`, `database/DATABASE.md`

## Backup and restore

Backups are noted as required but not fully specified. The checklists identify backup schedule and restore procedure as decisions required from the infrastructure owner.

Source: `operations/PRE_DEPLOYMENT_CHECKLIST.md`, `operations/ROLLBACK.md`

## Data retention

No complete data retention policy was found in the documentation set.

Source: `legal/README.md`, `database/DATABASE.md`, no explicit retention doc found

## Conceptual data model summary

- User owns or is associated with listings, bookings, wallet activity, notifications, legal documents, and moderation records.
- Listing belongs to landlord and may have rooms/accommodation data and lifecycle state.
- Booking relates to listing / accommodation / user actions and may include payment flows.
- Payment and WalletTransaction track monetization and TR transactions.
- LegalDocument and Report / Dispute connect to platform trust & safety and legal obligations.
- Notification and UserPushSubscription support user communication.

Source: `database/DATABASE.md`, `architecture/ARCHITECTURE.md`, `business/TOKEN_ECONOMY.md`

---

# 8. API & Integrations

## API structure

The current API docs describe an HTTP REST API organized by domains:

- auth
- listings and listing drafts
- bookings and stays
- payments and wallet
- admin and moderation
- uploads and legal documents

Source: `api/API.md`

## Base URL

Docs reference backend URLs in environment variables, with examples including:

- `https://api.townruins.com`
- `https://api.townruins.com/api/v1`
- frontend values such as `https://townruins.com`

Source: `deployment/ENVIRONMENT_VARIABLES.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md`

## Key behaviors / contracts

Notable documented behaviors include:

- auth endpoints
- listing lifecycle management
- payment and wallet endpoints
- admin verification and suspension actions
- legal-doc API and upload signing endpoints
- backend route set includes additional modules not fully enumerated in the docs

Source: `api/API.md`

## External integrations

### Firebase

Purpose: frontend auth / app integration

How it connects: environment variables and frontend config; docs note Firebase authorized domains and OAuth providers are configured in Firebase Console.

Depends on: frontend configuration and provider setup

Known issues/limitations: docs indicate not all configuration is fully environment-driven and the current frontend implementation is not fully covered in the docs.

Source: `deployment/ENVIRONMENT_VARIABLES.md`

### Payment providers

Purpose: real payment processing for temporary stays and booking flows

How it connects: `PAYMENT_PROVIDER`, callback URLs, return URLs, webhook registration

What depends on it: listing/payment transaction flows, provider settlements, callback handling

Known issues/limitations: live Paynow migration, provider callback registration, production webhook testing, and token purchases remain demo mode

Source: `operations/next-steps.md`, `deployment/ENVIRONMENT_VARIABLES.md`, `guides/END_USER_GUIDE.md`

### Email / notifications

Purpose: verification, password reset, booking confirmation, reminders

How it connects: Gmail / email config and backend notification service

What depends on it: verification, notifications, reminder flows

Known issues/limitations: production config must be verified; transactional email delivery is a post-launch item

Source: `operations/next-steps.md`, `deployment/ENVIRONMENT_VARIABLES.md`, `operations/OPERATIONS_RUNBOOK.md`

### Storage / uploads

Purpose: image upload and document storage

How it connects: presigned S3 URLs and public base URL

What depends on it: listing photos, profile media, legal documents

Known issues/limitations: S3 CORS and checksum-related browser upload failures were fixed in changelog; bucket configuration must be valid in production

Source: `CHANGELOG.md`, `deployment/ENVIRONMENT_VARIABLES.md`

### Legal docs

Purpose: legal views, terms, privacy, refund and trust & safety

How it connects: DOCX artifacts in `terms&all` plus frontend legal views

What depends on it: UI legal pages and repository legal docs

Known issues/limitations: doc is index and source map, not a full legal mirror; legal copy is derived from backend legal doc API and fallback text

Source: `legal/README.md`

---

# 9. Security

## Authentication and authorization

The docs describe JWT-based authentication and production checks for secret strength. They also describe role-based access and protected routes in the frontend.

Source: `deployment/ENVIRONMENT_VARIABLES.md`, `reference/REPOSITORY_GUIDE.md`

## Roles and admin access

Admin and moderator access are documented under role-based admin workflows and review procedures. The admin docs also clearly state that admin actions require evidence and should not be made on incomplete reports.

Source: `admin/ADMIN_GUIDE.md`, `moderation/MODERATOR_GUIDE.md`

## Account suspension and trust & safety

Documented fear / safety controls include review, suspension, warnings, and report handling. The legal docs also include trust & safety language.

Source: `admin/ADMIN_GUIDE.md`, `moderation/MODERATOR_GUIDE.md`, `legal/README.md`

## Password handling and secret management

Docs flag environment variables such as `JWT_SECRET`, `GMAIL_APP_PASSWORD`, and payment secrets as sensitive. They instruct operators not to store secrets in git and to store them in secret managers or secure host locations. The production checklist also notes verify secret strength and production-safe values.

Source: `DOCKER_STAGING_RUNBOOK.md`, `deployment/ENVIRONMENT_VARIABLES.md`, `operations/next-steps.md`

## CORS, HTTPS and domain security

- CORS values are documented as environment configuration items.
- Cloudflare SSL / TLS mode and DNS needs confirmation.
- `FRONTEND_URL` and `APP_BASE_URL` values are required for correct callbacks and trusted origins.

Source: `deployment/ENVIRONMENT_VARIABLES.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md`

## Database, storage, and admin security

- database connection strings are sensitive and must be valid
- S3 permissions and bucket policy must be configured correctly
- admin and moderation operations require evidence-based review
- pre-deploy security checks mention WAF, firewall, and credentials access details still needing confirmation

Source: `operations/PRE_DEPLOYMENT_CHECKLIST.md`, `operations/DOCUMENTATION_INDEX.md`

## Logging and security procedures

The docs call for logs to be inspected for errors and for incident evidence to be recorded. They also note that secrets must not be exposed in logs or repository files.

Source: `operations/OPERATIONS_RUNBOOK.md`, `deployment/ENVIRONMENT_VARIABLES.md`

---

# 10. Legal, Compliance & Trust & Safety

The legal docs index explicitly identifies these canonical materials:

- Host & Landlord Agreement
- Privacy Policy
- Refund and Cancellation policy
- Tenant & Guest Agreement
- verification notes and constraints

The frontend legal views mirror these materials in the app and are documented as derived from the legal-doc API and fallback text.

Source: `legal/README.md`

The docs also mention:

- Community Guidelines
- Trust & Safety page
- Terms of use / Privacy Policy / Refund Policy / Landlord Terms
- verification requirements
- moderation and dispute handling

Source: `legal/README.md`, `admin/ADMIN_GUIDE.md`, `moderation/MODERATOR_GUIDE.md`

Implementation status: The legal views exist in the frontend and the docs identify them as implemented. The canonical DOCX artifacts remain the source of truth; the docs explicitly note the portal is an index and not a full contract mirror.

Source: `legal/README.md`

---

# 11. Testing & QA

## Testing strategy

The docs provide a smoke-test and validation flow for launch-day verification, pre-deploy readiness, and post-deploy checks. The repo also calls out that backend tests exist and frontend automated tests are thin.

Source: `operations/SMOKE_TEST_PLAN.md`, `testing/index.md`, `strategy/feature-roadmap.md`

## Unit and integration tests

The changelog shows backend unit tests and controller tests, including upload and admin flows. There is no full frontend test suite detailed in the docs.

Source: `CHANGELOG.md`, `strategy/feature-roadmap.md`

## Manual testing / QA procedure

The ops docs provide:

- pre-deploy checklist
- post-deploy validation checklist
- smoke tests for critical flows
- health checks and login/listing/booking/upload/admin validation

Source: `operations/PRE_DEPLOYMENT_CHECKLIST.md`, `operations/POST_DEPLOYMENT_CHECKLIST.md`, `operations/SMOKE_TEST_PLAN.md`, `operations/LAUNCH_DAY_RUNBOOK.md`

## Deployment verification and go/no-go

The launch-day runbook defines and requires a go / no-go decision based on health, login, listing, booking, upload, admin flows, and absence of blockers.

Source: `operations/LAUNCH_DAY_RUNBOOK.md`

## Known issues and test gaps

The docs explicitly say: frontend automated test coverage is thin, and only backend tests exist. Several operational decisions remain unverified in production readiness.

Source: `strategy/feature-roadmap.md`, `operations/DOCUMENTATION_INDEX.md`

---

# 12. Known Issues & Technical Debt

The repo contains a consolidated technical debt list in `strategy/feature-roadmap.md`. Key items:

- Frontend uses `PATCH /providers/me`; backend exposes `PUT /providers/me`
- Frontend uses `PATCH /rooms/:id`; backend exposes `PUT /rooms/:id`
- no provider settlement summary route exists
- `GET /users/:id` returns a listing owner by listing ID rather than a user by user ID
- `PUT /update/:id` and `DELETE /delete/:id` use non-RESTful paths
- controller complexity and missing service abstraction
- large `deleteUserAccount` logic in auth controller should be extracted
- frontend automation is thin
- `phoneOtpResendAttempts` is in-memory and resets on restart
- `applyListingLifecycle()` is called on every `GET /listings`

The docs also note broader operational issues:

- production infrastructure details need confirmation
- no fully documented RTO/RPO or restore procedure
- no single authoritative production owner/access file
- no definitive production monitoring thresholds

Source: `strategy/feature-roadmap.md`, `operations/DOCUMENTATION_INDEX.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md`

## Issue status table

| Problem | Current status | Impact | Source |
| --- | --- | --- | --- |
| Provider PATCH/PUT mismatch | Known issue, unresolved by docs | API contract confusion | `strategy/feature-roadmap.md` |
| Room update endpoint mismatch | Known issue, unresolved | API contract confusion | `strategy/feature-roadmap.md` |
| Missing provider settlement route | Known issue | provider payout flow incomplete | `strategy/feature-roadmap.md` |
| Route naming confusion | Known issue | misleading API semantics | `strategy/feature-roadmap.md` |
| Thin frontend tests | Known gap | regression risk | `strategy/feature-roadmap.md` |
| In-memory OTP tracking | Known limitation | server restart resets state | `strategy/feature-roadmap.md` |
| Listing lifecycle logic on every listing GET | Known efficiency issue | avoid cron mismatch | `strategy/feature-roadmap.md` |
| Live payment and SMS migration not complete | Planned / not yet live | launch readiness risk | `operations/next-steps.md` |
| Backup/restore procedure not confirmed | Decision needed | DR risk | `operations/PRE_DEPLOYMENT_CHECKLIST.md` |

---

# 13. Development Commitments

## Existing development commitments

The roadmap states these milestones as complete or in-flight:

- v1.0 foundation: core listing marketplace, landlord listing CRUD, tenant saved searches, basic auth, mock payment provider, S3 uploads, provider system, booking flow, admin dashboard
- v1.1 premium refinement: TR Tokens, engagement system, listing drafts, notifications, pricing engine, disputes/reporting, legal docs, trust & safety, docs hub, onboarding, verification flow, provider dashboard, dark mode, push support, search cache and analytics

Source: `strategy/feature-roadmap.md`

## Additional / subsequent work

The operations “next steps” document identifies additional work beyond the initial set:

- switch live payment provider to Paynow
- disable verification skips in production
- verify JWT and database migration state
- seed pilot listings
- set up uptime monitoring
- configure live SMS
- fix frontend/backend contract gaps
- add in-app messaging and advanced search
- improve mobile PWA
- implement featured listings / visibility boost
- support provider payout automation and review system improvements

Source: `operations/next-steps.md`

---

# 14. Current Work & Outstanding Work

| Task | Description | Responsible person | Priority | Expected timeline | Status | Source |
| --- | --- | --- | --- | --- | --- | --- |
| Switch payment provider to live | Set `PAYMENT_PROVIDER=paynow` and validate real payments | Not specified | Critical | immediate / Week 1-2 | Planned | `operations/next-steps.md` |
| Disable verification skipping | Remove skip flags in production | Not specified | Critical | immediate / Week 1-2 | Planned | `operations/next-steps.md` |
| Verify JWT security | Production-grade secret required | Not specified | Critical | immediate / Week 1-2 | Planned | `operations/next-steps.md` |
| Confirm Prisma migrations | Ensure last migration is applied | Not specified | Critical | immediate / Week 1-2 | Planned | `operations/next-steps.md` |
| Africa’s Talking SMS live | Set provider to live and validate OTP delivery | Not specified | High | Month 1 | Planned | `operations/next-steps.md` |
| Admin moderation training | train users on disputes, reports, verification | Not specified | High | Month 1 | Planned | `operations/next-steps.md` |
| Fix API contract gaps | resolve PATCH/PUT mismatches and route naming | Engineering lead / backend + frontend | High | Short-term | In progress / planned | `strategy/feature-roadmap.md`, `operations/next-steps.md` |
| In-app messaging | new model + UI | Backend + Frontend | Medium | v1.2 | Planned | `strategy/feature-roadmap.md` |
| Advanced search filters | filters and distance radius | Backend / frontend | Medium | v1.2 | Planned | `strategy/feature-roadmap.md` |
| Provider payout automation | scheduled payout after stay completion | Backend | Medium | v1.2 | Planned | `strategy/feature-roadmap.md` |

Source: `strategy/feature-roadmap.md`, `operations/next-steps.md`

---

# 15. Operational Handover

The operations runbook is the primary operational document. It provides a daily operating flow and incident response procedure.

## Daily checks

The operations runbook expects operators to:

- note current frontend/back-end versions
- confirm no release or migration is active
- verify `curl -I https://<frontend-url>` and `curl -sS https://<backend-url>/api/health`
- validate login and verification flow
- confirm listing creation, booking, upload, moderation functions
- review pending verification and moderation queues
- review notification and background job health

Source: `operations/OPERATIONS_RUNBOOK.md`

## Weekly / recurring checks

The runbook and next-steps docs recommend:

- monitoring errors and 5xx spikes
- checking queue health
- verifying uploads and notification flows
- reviewing admin actions and moderation issues
- confirming no deployment or rollback actions pending

Source: `operations/OPERATIONS_RUNBOOK.md`, `operations/next-steps.md`

## Monitoring and incident handling

The docs provide a symptom-based troubleshooting guide and escalation criteria. Escalation is required when multiple flows fail at once, the issue affects payments/security/data integrity, or the issue remains unresolved in the current shift.

Source: `operations/TROUBLESHOOTING.md`, `operations/OPERATIONS_RUNBOOK.md`

## Backups / DB checks / service checks / logs

- database backups are required but exact schedule and restore procedure are not fully confirmed
- service health and logs are part of the standard operational loop
- docker compose and systemd log collection are documented for staging

Source: `DOCKER_STAGING_RUNBOOK.md`, `operations/OPERATIONS_RUNBOOK.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md`

## Payment reconciliation and reminders

The docs mention reminder scanner, reconciliation job, and provider payout automation as operational or future components. Payment reconciliation is part of operational risk and requires confirmation.

Source: `architecture/ARCHITECTURE.md`, `operations/next-steps.md`

## Operational escalation and recovery

- escalate to engineering lead or release owner when issues cannot be resolved in the shift
- rollback immediately if backend/ frontend health fail or critical flows fail

Source: `operations/OPERATIONS_RUNBOOK.md`, `operations/LAUNCH_DAY_RUNBOOK.md`

---

# 16. Development Handover

## How to obtain and run the project

The repository guide describes the repository structure and where the main app folders live. It does not provide a complete local setup guide in the repository root docs. The staging runbook gives a concrete host-level setup for Docker deployment, but not a full local developer onboarding doc.

Source: `reference/REPOSITORY_GUIDE.md`, `DOCKER_STAGING_RUNBOOK.md`

## Local setup

The documented local setup information is partial. The main explicit setup detail is that the project is a multi-app repo with backend and frontend code under `real-app-backend-main` and `real-app-frontend-main`, and the docs expect developers to review those directories and relevant route/controller/schema files.

Source: `reference/REPOSITORY_GUIDE.md`, `architecture/ARCHITECTURE.md`

## Build, test, run, migrations

The docs imply the following flows:

- backend: run Express server, Prisma generate/migrate, tests
- frontend: React SPA and deployment via Amplify
- database: Prisma migration lifecycle and seed commands
- deploy: backend first, then frontend

Source: `deployment/DEPLOYMENT.md`, `database/DATABASE.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md`

## Important files and modules

The docs point to important implementation files and directories:

- `real-app-backend-main/app.js`
- `real-app-backend-main/controllers/*`
- `real-app-backend-main/routes/*`
- `real-app-backend-main/prisma/schema.prisma`
- `real-app-backend-main/utils/walletService.js`
- `real-app-backend-main/utils/monetization.js`
- `real-app-backend-main/utils/notificationWorker.js`
- `real-app-frontend-main/src/views/*`
- `real-app-frontend-main/src/routes/*`

Source: `architecture/ARCHITECTURE.md`, `reference/REPOSITORY_GUIDE.md`

## Known traps and problems

- old/inconsistent infrastructure assumptions in docs
- API contract mismatch between frontend and backend
- demo-mode payment and SMS features
- incomplete production readiness items
- missing restore/backup procedure
- no single authoritative internal operations ownership doc

Source: `strategy/feature-roadmap.md`, `operations/DOCUMENTATION_INDEX.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md`

---

# 17. Trainee / Team Handover

The documentation set contains role-based guidance for admin, moderator, landlord, and end-user work, but there is no standalone formal trainee curriculum or team onboarding plan in the accessible docs.

Documented roles include:

- engineering lead
- devops / infrastructure owner
- QA
- admin
- moderator
- product owner
- landlord / provider / tenant

Source: `operations/DOCUMENTATION_INDEX.md`, `admin/ADMIN_GUIDE.md`, `moderation/MODERATOR_GUIDE.md`, `guides/LANDLORD_GUIDE.md`, `guides/END_USER_GUIDE.md`

What is available for training-like handover:

- admin guide
- moderator guide
- landlord guide
- end-user guide
- operations runbook and launch-day runbook

What is missing:

- a formal training curriculum
- explicit competency matrix
- assignment and review process documentation
- deliverable-based remuneration policy
- weekly budget or approval rules

Source: `admin/ADMIN_GUIDE.md`, `moderation/MODERATOR_GUIDE.md`, `guides/LANDLORD_GUIDE.md`, `guides/END_USER_GUIDE.md`

---

# 18. Decisions & Historical Context

The most concrete historical context in the docs is the infrastructure correction note:

- Earlier documentation assumed a different hosting arrangement.
- The current operations index says the infrastructure was corrected to say the backend is AWS Elastic Beanstalk and DNS is Cloudflare-managed.

This matters because it explains why some older docs or assumptions may no longer match the current system.

Source: `operations/DOCUMENTATION_INDEX.md`

Other historical context in the docs includes the staged roadmap:

- v1.0 foundation completed
- v1.1 premium refinement completed
- v1.2 live payments and messaging planned
- v2.0 future features described

Source: `strategy/feature-roadmap.md`

---

# 19. Documentation Map

| Area | Document | What it contains | When to use it |
| --- | --- | --- | --- |
| Product | `strategy/vision.md` | strategic product definition, principles, users, architecture | product and stakeholder context |
| Product | `strategy/feature-roadmap.md` | roadmap, milestones, technical debt | planning and backlog context |
| Technical | `architecture/ARCHITECTURE.md` | backend/frontend architecture and core components | system understanding |
| Technical | `api/API.md` | REST API groups and endpoints | API behaviour / implementation |
| Technical | `database/DATABASE.md` | Prisma/PostgreSQL schema and models | data model and db questions |
| Infrastructure | `deployment/DEPLOYMENT.md` | deployment sequence and rollout | release operations |
| Infrastructure | `deployment/ENVIRONMENT_VARIABLES.md` | environment variable configuration | environment setup |
| Infrastructure | `DOCKER_STAGING_RUNBOOK.md` | staging deployment on Ubuntu/EC2 + Docker Compose | staging setup and rollback |
| Operations | `operations/OPERATIONS_RUNBOOK.md` | daily ops, monitoring, incident response | daily ops |
| Operations | `operations/TROUBLESHOOTING.md` | symptom-based diagnostics | active incidents |
| Operations | `operations/ROLLBACK.md` | rollback path | outage recovery |
| Operations | `operations/SMOKE_TEST_PLAN.md` | smoke testing | pre/post deployment validation |
| Legal | `legal/README.md` | legal source map and frontend legal views | legal and compliance questions |
| Business | `business/TOKEN_ECONOMY.md` | TR token and monetization rules | payment and token decisions |
| Business | `business/TEMPORARY_STAY.md` | temporary stay exception and rules | booking/payment rules |
| Development | `reference/REPOSITORY_GUIDE.md` | repo structure and workflow norms | onboarding |
| Development | `CHANGELOG.md` | release fixes and verified changes | recent changes and bug history |
| Governance | `operations/DOCUMENTATION_INDEX.md` | master operational document registry | doc navigation |
| Admin | `admin/ADMIN_GUIDE.md` | admin workflows | admin operations |
| Moderation | `moderation/MODERATOR_GUIDE.md` | moderation workflows | moderation triage |
| Training | `guides/END_USER_GUIDE.md` | end-user behavior | user workflow context |
| Training | `guides/LANDLORD_GUIDE.md` | landlord workflows | landlord operations |
| Handover | `client-handover/business-process-guide.md` | core business flow | business process overview |

Source: root docs index and the listed files above.

---

# 20. Source Traceability and Conflict Handling

This handover intentionally preserves source traceability. Each major section is tied to the docs named in its Source statement. Where the repository contains conflicts or unresolved areas, the document explicitly says so.

Example conflict handled in this document:

Document A says:
- backend and frontend are deployed via Amplify and Render in the current deployment guide.

Document B says:
- earlier and checklist docs refer to Elastic Beanstalk and Cloudflare-managed AWS infrastructure.

Current status:
- Unknown / requires confirmation

This pattern is used because the documentation itself does not present a single authoritative, reconciled production topology.

Source: `deployment/DEPLOYMENT.md`, `deployment/ENVIRONMENT_VARIABLES.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md`, `operations/DOCUMENTATION_INDEX.md`

---

# 21. HANDOVER GAPS

The following information is not fully available in the documentation and would reasonably be needed by a new developer or operations person:

- a single authoritative current production topology and ownership map
- exact current production URLs, hostnames, and DNS configuration status
- confirmation of whether the live backend is Render or Elastic Beanstalk
- full production backup schedule and restore plan with RTO/RPO
- complete credentials ownership and access matrix (AWS, Cloudflare, Firebase, Paynow, SMS, email)
- a complete production troubleshooting and support playbook beyond the generic runbooks
- a formal database recovery procedure and test evidence
- complete deployment diagram / architecture diagram in repo
- formal training curriculum and team role matrix
- explicit status of all open roadmap items by owner and date
- final list of all planned but not implemented legal/compliance controls with owner assignments

Source: `operations/DOCUMENTATION_INDEX.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md`, `operations/next-steps.md`, `legal/README.md`

---

# 22. Final Handover Classification

| Area | Documentation Available | Handover Ready | Gaps | Source |
| --- | --- | --- | --- | --- |
| System overview | Yes | Mostly | Some product scope details are high-level, not fully operationalized | `architecture/ARCHITECTURE.md`, `strategy/feature-roadmap.md` |
| Architecture | Yes | Mostly | missing diagram and topology confirmation | `architecture/ARCHITECTURE.md`, `reference/REPOSITORY_GUIDE.md` |
| Environments | Yes | Partially | production topology and staging/prod boundary not fully reconciled | `DOCKER_STAGING_RUNBOOK.md`, `deployment/ENVIRONMENT_VARIABLES.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md` |
| Deployment & infrastructure | Yes | Partially | backup/restore, Cloudflare/SSL, provider ownership not fully confirmed | `deployment/DEPLOYMENT.md`, `operations/DOCUMENTATION_INDEX.md` |
| Application functionality | Yes | Mostly | some planned flows remain unimplemented | `api/API.md`, `guides/*`, `strategy/feature-roadmap.md` |
| Business rules | Yes | Mostly | no full historical rule chronology | `business/TOKEN_ECONOMY.md`, `business/TEMPORARY_STAY.md` |
| Database & data model | Yes | Mostly | retention and restore procedure not fully specified | `database/DATABASE.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md` |
| API & integrations | Yes | Mostly | some live provider details and ownership remain open | `api/API.md`, `deployment/ENVIRONMENT_VARIABLES.md`, `operations/next-steps.md` |
| Security | Yes | Partially | not all access and secret ownership details are available | `deployment/ENVIRONMENT_VARIABLES.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md` |
| Legal / compliance | Yes | Mostly | canonical legal docs exist outside the repo and must be sourced externally | `legal/README.md` |
| Testing & QA | Yes | Mostly | no complete frontend test suite is documented | `testing/index.md`, `operations/SMOKE_TEST_PLAN.md`, `strategy/feature-roadmap.md` |
| Known issues & technical debt | Yes | Yes | debt list is present but not all items have owners | `strategy/feature-roadmap.md` |
| Operations | Yes | Mostly | monitoring/ownership details need confirmation | `operations/OPERATIONS_RUNBOOK.md`, `operations/TROUBLESHOOTING.md` |
| Development handover | Partially | Partially | no complete local dev onboarding file available | `reference/REPOSITORY_GUIDE.md`, `DOCKER_STAGING_RUNBOOK.md` |
| Trainee/team handover | Partially | No | formal training curriculum and team matrix not found | `admin/ADMIN_GUIDE.md`, `moderation/MODERATOR_GUIDE.md` |

---

# 23. Current System Summary

The current documentation shows a functioning accommodation marketplace platform with listing management, landlord and tenant flows, provider/stay operations, moderation, verification, wallet/token logic, uploads, and notifications. The system is documented as a multi-app React + Express + Prisma + PostgreSQL platform, with production readiness items, token demo-mode economics, and a roadmap that clearly separates completed v1.0 and v1.1 work from planned v1.2 and future v2.0 work.

Source: `architecture/ARCHITECTURE.md`, `strategy/feature-roadmap.md`, `business/TOKEN_ECONOMY.md`, `api/API.md`

# 24. Current Development Status

The current development status is mixed but explicit:

- foundational and premium refinement work is documented as complete
- live payments, SMS, messaging, and advanced search remain planned for v1.2
- technical debt and route contract mismatches remain known issues
- frontend test coverage is thin
- some operational configuration decisions remain pending confirmation

Source: `strategy/feature-roadmap.md`, `operations/next-steps.md`, `operations/DOCUMENTATION_INDEX.md`

# 25. Current Operational Status

Operationally, the docs provide a usable runbook, health checks, deployment and rollback guidance, and incident response instructions. However, production hosting and ownership details are not fully reconciled, and some mission-critical items remain pending confirmation (Cloudflare SSL, backup schedule, access ownership, monitoring thresholds, restore procedure).

Source: `operations/OPERATIONS_RUNBOOK.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md`, `operations/DOCUMENTATION_INDEX.md`

# 26. Outstanding Work

Outstanding work documented in the repo includes:

- live paynow switch
- production verification skip removal
- stronger JWT secret and security validation
- live SMS and provider onboarding
- in-app messaging
- advanced search filters
- provider payout automation
- API contract fixes
- production confirmation on DNS, SSL, and backups

Source: `operations/next-steps.md`, `strategy/feature-roadmap.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md`

# 27. Known Risks / Issues

Known risks and issues explicitly documented include:

- frontend/backend contract mismatches
- missing provider settlement route
- in-memory OTP map resets on restart
- token purchases remain in demo mode
- live payment and SMS are not yet activated
- backup/restore and production access details lack confirmation
- production monitoring and alert thresholds are not fully defined

Source: `strategy/feature-roadmap.md`, `operations/DOCUMENTATION_INDEX.md`, `operations/next-steps.md`, `operations/PRE_DEPLOYMENT_CHECKLIST.md`

# 28. Documentation Gaps

The repo documents many important areas but has gaps in:

- single authoritative production architecture
- full detailed recovery and backup procedures
- training curriculum and role ownership
- formal team escalation matrix
- full local onboarding instructions
- complete environment inventory and ownership

Source: `operations/DOCUMENTATION_INDEX.md`, `reference/REPOSITORY_GUIDE.md`, `legal/README.md`

# 29. Complete Documentation Index

This documentation set includes these core items:

- `README.md` — docs hub
- `index.md` — portal home
- `architecture/ARCHITECTURE.md` — system architecture
- `api/API.md` — API docs
- `database/DATABASE.md` — database model
- `deployment/DEPLOYMENT.md` — deployment guide
- `deployment/ENVIRONMENT_VARIABLES.md` — env var guide
- `operations/OPERATIONS_RUNBOOK.md` — operational procedures
- `operations/TROUBLESHOOTING.md` — diagnostics
- `operations/ROLLBACK.md` — rollback
- `operations/SMOKE_TEST_PLAN.md` — smoke tests
- `operations/LAUNCH_DAY_RUNBOOK.md` — go-live checklist
- `operations/next-steps.md` — post-launch action plan
- `business/TOKEN_ECONOMY.md` — token rules
- `business/TEMPORARY_STAY.md` — temporary stay rules
- `admin/ADMIN_GUIDE.md` — admin operations
- `moderation/MODERATOR_GUIDE.md` — moderation
- `guides/END_USER_GUIDE.md` — end-user flows
- `guides/LANDLORD_GUIDE.md` — landlord flows
- `legal/README.md` — legal source map
- `strategy/feature-roadmap.md` — roadmap and technical debt
- `strategy/vision.md` — product vision
- `CHANGELOG.md` — verified changes and fixes
- `DOCKER_STAGING_RUNBOOK.md` — staging infrastructure deployment
- `client-handover/business-process-guide.md` — business process overview

Source: repository file listing and the documents above.

# 30. Recommended Reading Order for a New Developer

1. `README.md`
2. `reference/REPOSITORY_GUIDE.md`
3. `architecture/ARCHITECTURE.md`
4. `api/API.md`
5. `database/DATABASE.md`
6. `business/TOKEN_ECONOMY.md`
7. `business/TEMPORARY_STAY.md`
8. `deployment/DEPLOYMENT.md`
9. `deployment/ENVIRONMENT_VARIABLES.md`
10. `strategy/feature-roadmap.md`
11. `admin/ADMIN_GUIDE.md`
12. `operations/OPERATIONS_RUNBOOK.md`
13. `operations/TROUBLESHOOTING.md`
14. `CHANGELOG.md`

Source: `reference/REPOSITORY_GUIDE.md`, `architecture/ARCHITECTURE.md`, `operations/DOCUMENTATION_INDEX.md`

# 31. Recommended Reading Order for Operations

1. `operations/DOCUMENTATION_INDEX.md`
2. `operations/OPERATIONS_RUNBOOK.md`
3. `deployment/DEPLOYMENT.md`
4. `deployment/ENVIRONMENT_VARIABLES.md`
5. `operations/PRE_DEPLOYMENT_CHECKLIST.md`
6. `operations/POST_DEPLOYMENT_CHECKLIST.md`
7. `operations/SMOKE_TEST_PLAN.md`
8. `operations/TROUBLESHOOTING.md`
9. `operations/LAUNCH_DAY_RUNBOOK.md`
10. `operations/ROLLBACK.md`
11. `DOCKER_STAGING_RUNBOOK.md`

Source: `operations/DOCUMENTATION_INDEX.md`, `operations/OPERATIONS_RUNBOOK.md`

# 32. Recommended Reading Order for the Trainee

1. `README.md`
2. `reference/REPOSITORY_GUIDE.md`
3. `architecture/ARCHITECTURE.md`
4. `guides/END_USER_GUIDE.md`
5. `guides/LANDLORD_GUIDE.md`
6. `admin/ADMIN_GUIDE.md`
7. `moderation/MODERATOR_GUIDE.md`
8. `business/TOKEN_ECONOMY.md`
9. `operations/OPERATIONS_RUNBOOK.md`
10. `legal/README.md`

Source: `operations/DOCUMENTATION_INDEX.md`, `guides/*`, `admin/ADMIN_GUIDE.md`, `moderation/MODERATOR_GUIDE.md`

---

This document is intentionally a documentation-derived handover reference. It does not replace the source docs and does not claim more than the repository supports.

End of handover reference.
