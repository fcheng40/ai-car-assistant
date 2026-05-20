# AI Car Assistant — Architecture Overview

## System Architecture

```
┌─────────────────────────────────────────────────┐
│                    Browser                        │
│  (Mobile Web — PWA-ready Next.js Frontend)       │
└──────────────────────┬──────────────────────────┘
                       │ HTTPS
                       ▼
┌──────────────────────────────────────────────────┐
│              Vercel (Frontend Hosting)             │
│  ┌──────────────────────────────────────────────┐ │
│  │           Next.js Application                 │ │
│  │  ┌──────────┐ ┌───────────┐ ┌────────────┐  │ │
│  │  │ VIN       │ │ Dashboard │ │ Diagnostics│  │ │
│  │  │ Components│ │ Components│ │ Components │  │ │
│  │  └─────┬─────┘ └─────┬─────┘ └──────┬─────┘  │ │
│  │        │              │               │        │ │
│  │  ┌─────┴──────────────┴───────────────┴─────┐ │ │
│  │  │         Firebase Client SDK               │ │ │
│  │  └──────────────────┬───────────────────────┘ │ │
│  └─────────────────────┼─────────────────────────┘ │
└────────────────────────┼───────────────────────────┘
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
┌─────────────────┐ ┌───────────┐ ┌──────────────┐
│   Firebase Auth  │ │ Firestore │ │  Firebase     │
│   (Email/Google) │ │  (NoSQL)  │ │  Cloud Fn's   │
└─────────────────┘ └───────────┘ └──────┬───────┘
                                         │
                                         ▼
                                ┌──────────────────┐
                                │   Third-Party     │
                                │     APIs          │
                                │ ┌──────────────┐  │
                                │ │  NHTSA VIN    │  │
                                │ │  Decoder API  │  │
                                │ ├──────────────┤  │
                                │ │  OpenAI API   │  │
                                │ └──────────────┘  │
                                └──────────────────┘
```

## Data Flow

### VIN Scanning Flow
1. User opens camera → captures VIN barcode/image
2. OCR processes the image → extracts VIN string
3. VIN validation (checksum + format) on client
4. NHTSA API decodes VIN → returns vehicle specs
5. Vehicle profile saved to Firestore under user's document

### Maintenance Reminder Flow
1. Cloud Function runs on schedule (daily)
2. Checks all vehicle profiles for upcoming maintenance
3. Compares current mileage against schedule thresholds
4. Sends push notification via Firebase Cloud Messaging

### Diagnostic Flow
1. User describes issue in plain text (or uploads dash light photo)
2. Request sent to Firebase Cloud Function
3. Cloud Function calls OpenAI API with vehicle context
4. AI response formatted and returned with safety disclaimer
5. Diagnostic history saved to Firestore

## Firestore Schema

### Collections
- `users/{userId}` — User profile, auth metadata
- `users/{userId}/vehicles/{vehicleId}` — Vehicle profiles
- `users/{userId}/vehicles/{vehicleId}/maintenance/{entryId}` — Maintenance records
- `users/{userId}/vehicles/{vehicleId}/diagnostics/{logId}` — Diagnostic history

### Key Document Shapes
*See docs/api/firestore-schema.md for full details.*

## Security Rules Principle
- All Firestore rules scoped to `request.auth.uid == resource.data.userId`
- Cloud Functions use admin SDK for server-side operations
- Client-side writes limited to user-owned documents

## Deployment Architecture
- **Frontend:** Vercel — automatic deploys from `main` branch
- **Backend:** Firebase project (shared with frontend via same project)
- **Cloud Functions:** Deployed via `firebase deploy --only functions`
- **Environment Variables:** Managed via Vercel project settings + Firebase config
