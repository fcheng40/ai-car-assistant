# Deployment Guide

## Prerequisites

- Node.js 18+
- Firebase account
- Vercel account
- GitHub account

## Firebase Setup

1. Create a Firebase project at https://console.firebase.google.com
2. Enable Authentication (Email/Password + Google)
3. Enable Firestore in production mode
4. Set up Firebase Cloud Functions (Blaze plan required)

## Vercel Setup

1. Connect GitHub repository to Vercel
2. Add environment variables:
   - `NEXT_PUBLIC_FIREBASE_API_KEY`
   - `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN`
   - `NEXT_PUBLIC_FIREBASE_PROJECT_ID`
   - `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET`
   - `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID`
   - `NEXT_PUBLIC_FIREBASE_APP_ID`
3. Set build command: `npm run build`
4. Set output directory: `.next`

## Environment Variables

### Frontend (Vercel)
```
NEXT_PUBLIC_FIREBASE_API_KEY=...
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=...
NEXT_PUBLIC_FIREBASE_PROJECT_ID=...
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=...
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=...
NEXT_PUBLIC_FIREBASE_APP_ID=...
```

### Firebase Cloud Functions
```
OPENAI_API_KEY=...
```

## API Keys

### NHTSA VIN Decoder API
- **Endpoint:** https://vpic.nhtsa.dot.gov/api/vehicles/DecodeVin/{vin}?format=json
- **Auth:** None required (public API)
- **Rate Limit:** 4 requests per second (be respectful)

### OpenAI API
- **Endpoint:** https://api.openai.com/v1/chat/completions
- **Auth:** Bearer token (stored in Cloud Functions env)
- **Model:** gpt-4o-mini (cost-efficient for MVP)
