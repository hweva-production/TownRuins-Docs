# Admin Account Seed Form

Admin accounts are not created via public signup. Use the controlled seed/provisioning process for operator/admin users.

| Field | Required | Type | Example | Notes |
|---|---:|---|---|---|
| username | Yes | string | demo_admin | Internal admin username
| email | Yes | string (email) | admin@demo.com | Used to sign in; seed script uses this
| password | Yes | string | demo1234 | Stored hashed by backend

Notes:
- Admins are created by operator scripts (see real-app-backend-main/seed/seed.js). Do NOT create admin accounts using the public /signup endpoint.
- For provisioning include any organisation-specific metadata outside these fields in an operator-only process.
