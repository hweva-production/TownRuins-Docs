# Provider Registration Seed Form

Manual collection form for provider signup (/provider-signup → POST /api/v1/providers/register).

| Field | Required | Type | Example | Notes |
|---|---:|---|---|---|
| userName (username) | Yes | string | provider1 | This becomes the user.username on create
| email | Yes | string (email) | provider@example.com | Lowercased/trims server-side
| password | Yes | string | demo1234 | Provide test credential
| businessName | Yes | string | Borrowdale Boutique Hotel | Display/business name
| businessType | Yes | enum | hotel, lodge, bnb, guesthouse, motel, backpackers, inn | See frontend options; backend accepts businessType
| location.province | Yes | string | Harare | Sent as location: { province, city }
| location.city | Yes | string | Borrowdale | See above
| address | Yes | string | 12 Borrowdale Rd | Street address
| contactPhone | Yes | string (E.164) | +263771234567 | Phone for contact/verification
| registrationNumber | No | string | BRN-123456 | Business registration number (optional)
| description | No | string | Small boutique hotel in Borrowdale. | Optional long text

Additional recommended profile fields (used by seed script / provider profile later):
- checkInTime (e.g. 14:00), checkOutTime (e.g. 11:00)
- imageUrls (array of image URLs)
- amenities (object booleans: wifi, parking, breakfast, etc.)
- cancellationPolicy (flexible | moderate | strict)

Notes:
- API payload expected by frontend: {
    username, email, password, businessName, businessType,
    location: { province, city }, address, contactPhone,
    registrationNumber?, description?
  }
- Seed script (real-app-backend-main/seed/seed.js) attaches richer providerProfile data after creation; include those fields if you plan to fully seed provider accounts and accommodations.
