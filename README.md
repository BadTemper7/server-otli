# One True Logistics Inc. Backend

Express, MongoDB, Socket.IO backend for the OTLI container yard management flow.

## Setup

```bash
cp .env.example .env
npm install
npm run seed
npm run dev
```

Default seeded admin from `.env.example`:

- Email: `admin@otli.com`
- Password: `Admin123!`

Change these values before production.

## Core flows included

- Client registration with document upload
- Admin client verification or rejection
- Client resubmission
- Pre-advice submission, QR generation, confirmation or rejection
- Gate-in validation and EIR/pass generation
- Inventory and yard assignment
- Storage aging monitoring
- Rate setup and billing computation
- Gate-out request, payment verification, release
- Blacklist and hold checks
- Reports and audit trail
- Socket.IO realtime events

Cloudinary is optional during local development. If Cloudinary env variables are missing, uploaded files are stored as metadata placeholders so the app remains usable.
