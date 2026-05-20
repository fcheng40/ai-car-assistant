# AI Car Assistant 🚗🤖

A beginner-friendly AI-powered car ownership assistant focused on simplifying maintenance tracking and basic diagnostics for ordinary drivers.

## Overview

AI Car Assistant helps non-technical drivers and first-time car owners take control of their vehicle maintenance. Scan your VIN, get automatic vehicle profiles, track maintenance schedules, interpret dashboard warning lights, and ask AI-powered diagnostic questions — all from a web-first interface.

## Target Users

- 🧑‍🤝‍🧑 Non-technical drivers
- 🚘 First-time car owners
- 😰 Users intimidated by car maintenance
- 💡 Users who want simplified explanations of vehicle issues

## Features

| Feature | Description |
|---------|-------------|
| 🔍 **VIN Scanning** | Camera-based VIN scanning using your phone |
| 📋 **Vehicle Profile** | Auto-generated from VIN via NHTSA API |
| 📅 **Maintenance Dashboard** | Track schedules, upcoming services |
| 🔔 **Smart Reminders** | Mileage + maintenance notifications |
| ⚠️ **Warning Light Interpreter** | Upload photos of dash warning lights |
| 💬 **AI Diagnostic Assistant** | Ask questions about your car in plain English |
| ☁️ **Cloud Sync** | Firebase-backed user profiles & vehicle data |

## Tech Stack

- **Frontend:** Next.js (React) — hosted on Vercel
- **Backend:** Firebase (Firestore, Authentication, Cloud Functions)
- **APIs:** NHTSA VIN Decoder API, OpenAI API
- **Deployment:** Vercel (frontend) + Firebase (backend)

## Project Structure

```
ai-car-assistant/
├── src/
│   ├── components/
│   │   ├── vin/          # VIN scanning & validation
│   │   ├── dashboard/    # Maintenance dashboard UI
│   │   ├── diagnostics/  # AI diagnostics & warning lights
│   │   └── common/       # Shared UI components
│   ├── lib/
│   │   ├── firebase/     # Firebase client config & hooks
│   │   └── api/          # NHTSA & OpenAI API clients
│   ├── styles/           # Global styles
│   └── pages/            # Next.js pages & routing
├── functions/            # Firebase Cloud Functions
├── public/               # Static assets
├── docs/                 # Documentation
│   ├── architecture/     # Architecture decisions & diagrams
│   ├── api/              # API references
│   └── setup/            # Setup guides
└── tests/                # Test suites
```

## Getting Started

*Coming soon — setup instructions will be added during MVP v0.1.*

## Roadmap

- **MVP v0.1** — Foundation (Auth, Firebase, VIN scanning)
- **MVP v0.2** — Vehicle Intelligence (VIN decoding, vehicle profiles)
- **MVP v0.3** — AI Diagnostics (warning lights, AI assistant)
- **MVP v1.0** — Public Beta

## License

MIT
