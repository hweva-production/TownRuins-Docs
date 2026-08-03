# User Signup Seed Form

Use this form to collect manual seed data for public user signup (tenant / landlord).

| Field | Required | Type | Example | Notes |
|---|---:|---|---|---|
| username | Yes | string | demo_user | Unique; trimmed on server
| email | Yes | string (email) | user@example.com | Lowercased and trimmed by server
| password | Yes | string | P@ssw0rd! | Will be hashed by backend; provide test password
| role | No (defaults to tenant) | enum (tenant, landlord) | landlord | Optional; backend allows tenant or landlord only
| consentAcceptedAt | No | ISO timestamp | 2026-07-31T12:00:00Z | Optional timestamp when user accepted terms
| phoneNumber | No | string (E.164) | +263771234567 | Recommended for landlords (phone OTP verification)
| nationalId | No | string | 1234567890 | Optional national ID (stored as nationalId)

Notes:
- Backend endpoint: POST /api/v1/users/signup. Body: { username, email, password, role?, consentAcceptedAt?, phoneNumber?, nationalId? }
- Verification: Email verification link is sent by default. Landlords may require phone OTP verification (6-digit OTP) before full access.
- Environment flags that affect verification behavior: SKIP_EMAIL_VERIFICATION, SKIP_PHONE_VERIFICATION.
- For bulk seeding prefer using the seed script (real-app-backend-main/seed/seed.js) which expects similar shapes.
