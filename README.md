<div align="center">

# NMS Emergency Operations Center

### From first ring to hospital door.

**A real-time emergency dispatch platform that connects call takers, dispatchers, ambulance crews and partner agencies around one live picture of every incident.**

![Status](https://img.shields.io/badge/Status-In%20planning-F59E0B)
![Fastify](https://img.shields.io/badge/Fastify-API-000000?logo=fastify&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-Type%20safe-3178C6?logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?logo=prisma&logoColor=white)
![PostGIS](https://img.shields.io/badge/Supabase-PostGIS-3ECF8E?logo=supabase&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-Real%20time-010101?logo=socketdotio&logoColor=white)
![React](https://img.shields.io/badge/React-Web%20portals-61DAFB?logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-Responder%20app-000020?logo=expo&logoColor=white)

`Call` → `Log` → `Triage` → `Dispatch` → `Track` → `Hand over` → `Measure`

</div>

---

> **Project status:** this README describes the system being rebuilt. Treat commands, configuration and endpoints as the target design until the matching [roadmap](#roadmap) phase ships.

## Table of contents

- [Overview](#overview)
- [Life of an emergency](#life-of-an-emergency)
- [Architecture](#architecture)
- [Who does what](#who-does-what)
- [Technology stack](#technology-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [API reference](#api-reference)
- [Real-time events](#real-time-events)
- [Data model](#data-model)
- [Status lifecycles](#status-lifecycles)
- [Turnaround time](#turnaround-time)
- [Integrations](#integrations)
- [Security and audit](#security-and-audit)
- [Roadmap](#roadmap)
- [Open design questions](#open-design-questions)

---

## Overview

NMS-EOC is made of four products that share one source of truth.

| Product | Built with | Used by | Purpose |
|---|---|---|---|
| **Core API** | Fastify, Socket.IO, Prisma | All clients | Business rules, real-time events, audit trail |
| **Internal Portal** | Vite, React | Watchers, Dispatchers, Admins | Log, triage, dispatch and monitor |
| **Partner Portal** | Vite, React | Partner agencies | Accept and manage forwarded cases |
| **Responder App** | Expo, React Native | Drivers, EMTs, Nurses | Receive tasks, report status, share location |

---

## Life of an emergency

```mermaid
sequenceDiagram
    autonumber
    participant C as Caller
    participant W as Watcher
    participant A as Core API
    participant D as Dispatcher
    participant R as Crew
    participant H as Facility

    C->>W: Calls the EOC through 3CX
    A-->>W: Caller ID pop-up, one-click case
    W->>A: Log complaint, patient and location
    W->>A: Submit incident
    A-->>D: incident:new
    D->>A: Take up case
    alt Internal response
        D->>A: Assign vehicle and crew
        A-->>R: Push notification
        R->>A: Accept task
        R->>A: At scene, patient picked
        R->>H: Transport patient
        R->>A: At hospital, completed
    else Partner handoff
        D->>A: Forward to partner agency
        A-->>D: Partner acceptance and progress
    end
    A-->>W: incident:update
```

---

## Architecture

```mermaid
graph TD
    subgraph Clients
        NMS["Internal Portal"]
        Partner["Partner Portal"]
        Mobile["Responder App"]
    end

    subgraph Core["Core API (Fastify)"]
        REST["REST API"]
        WS["Socket.IO"]
        Logic["Business logic and audit"]
    end

    subgraph Data
        DB[("Postgres + PostGIS")]
        Redis[("Redis")]
    end

    subgraph External
        GPS["Kimiitrack GPS"]
        SMS["Bulk SMS"]
        Push["Expo Push"]
        PBX["3CX PBX"]
    end

    NMS <--> REST
    NMS <--> WS
    Partner <--> REST
    Partner <--> WS
    Mobile <--> REST
    Mobile <--> WS
    REST --> Logic
    WS <--> Logic
    Logic <--> DB
    Logic <--> Redis
    Logic -->|poll every 60 s| GPS
    Logic --> SMS
    Logic --> Push
    PBX -->|lookup and call events| REST
```

---

## Who does what

| Role | Responsibility |
|---|---|
| **Super Admin** | Onboards agencies, reviews system-wide audit logs and performance analytics |
| **Admin** | Manages personnel, fleet and facilities |
| **Watcher** | First point of contact. Logs the complaint, patient and location |
| **Dispatcher** | Triages, assigns the nearest ambulance and crew, hands off to partners |
| **Driver** | Checks in to a vehicle, streams location, updates task status |
| **EMT / Nurse** | Field crew. Records patient treatment and outcome |
| **Partner** | Receives forwarded cases and runs their own fleet response |

---

## Technology stack

| Layer | Choice |
|---|---|
| Backend | Node.js, Fastify, TypeScript |
| Database | Supabase (PostgreSQL) with PostGIS, accessed through Prisma |
| Cache and scaling | Redis |
| Real-time | Socket.IO |
| Auth | Supabase Auth, JWT, OTP, Google sign-in for field crews |
| Validation | Zod |
| Web | Vite, React, Tailwind CSS, TanStack Query |
| Mobile | Expo, React Native, NativeWind |
| Observability | Pino logs, Sentry errors and performance |
| API docs | Swagger UI or Scalar |

---

## Project structure

```text
src/
├── config/            # Environment variables and static configuration
├── plugins/           # Prisma, Redis, Socket.IO, JWT
├── modules/
│   ├── auth/          # Login, OTP, RBAC
│   ├── incidents/     # Incident lifecycle, watcher workflows
│   ├── dispatch/      # Assignment and distance calculation
│   ├── handoff/       # Partner forwarding
│   ├── tracking/      # GPS ingestion and location cache
│   └── notifications/ # Push, SMS, in-app
├── shared/
│   ├── schemas/       # Zod schemas
│   ├── types/         # TypeScript types
│   └── utils/         # Formatting, distance, logging
├── app.ts             # Fastify initialisation
└── server.ts          # Entry point
```

---

## Getting started

### Prerequisites

- Node.js (current LTS) and npm
- A Supabase project with the PostGIS extension enabled
- A Redis instance
- Credentials for Kimiitrack, the bulk SMS service and 3CX (only needed for those integrations)

### Run the API

```bash
git clone <repo-url> nms-eoc
cd nms-eoc

cp .env.example .env      # fill in your values
npm install
npx prisma migrate dev
npm run dev
```

---

## Configuration

Proposed variable names:

```env
PORT=3000
DATABASE_URL=postgresql://user:password@host:5432/nms_eoc
REDIS_URL=redis://127.0.0.1:6379

SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
JWT_SECRET=
GOOGLE_CLIENT_ID=

KIMIITRACK_BASE_URL=
KIMIITRACK_API_KEY=
SMS_SERVICE_URL=
SMS_API_KEY=
THREECX_WEBHOOK_SECRET=
EXPO_ACCESS_TOKEN=
SENTRY_DSN=
```

> **Never commit `.env` files or credentials.** The service role key bypasses row-level security and belongs only on the server.

---

## API reference

| Area | Method | Path | Description |
|---|---|---|---|
| Auth | `POST` | `/auth/login` | Sign in |
| Auth | `POST` | `/auth/otp/*` | OTP flows |
| Auth | `POST` | `/auth/google` | Exchange a field crew Google ID token for a JWT |
| Auth | `GET` | `/auth/me` | Current user |
| Incidents | `GET` | `/incidents` | List incidents |
| Incidents | `POST` | `/incidents` | Create an incident |
| Incidents | `GET` | `/incidents/:id` | Incident details |
| Incidents | `PATCH` | `/incidents/:id/submit` | Send to the dispatch queue |
| Dispatch | `GET` | `/dispatch/queue` | Pending cases |
| Dispatch | `POST` | `/dispatch/assign/:id` | Take up a case |
| Dispatch | `POST` | `/dispatch/handoff/:id` | Forward to a partner |
| Dispatch | `POST` | `/dispatch/task/create` | Assign vehicle and crew |
| Responders | `GET` | `/tasks/active` | Active tasks |
| Responders | `PATCH` | `/tasks/:id/status` | Advance the task |
| Responders | `POST` | `/tasks/:id/patient-data` | Log vitals and outcome |
| Partners | `GET` | `/partner/incidents` | Forwarded cases |
| Partners | `POST` | `/partner/incidents/:id/accept` | Accept a case |
| VoIP | `GET` | `/voip/3cx/lookup` | Identify a caller |
| VoIP | `POST` | `/voip/3cx/journal` | Log call details |
| VoIP | `POST` | `/voip/3cx/event` | Real-time call triggers |

---

## Real-time events

**Rooms:** `agency:{agencyId}`, `role:{role}`, `incident:{incidentId}`

| Direction | Event | Purpose |
|---|---|---|
| Client → Server | `location:sync` | Mobile GPS update |
| Client → Server | `task:update` | Immediate status change |
| Server → Client | `incident:new` | New case for dispatchers |
| Server → Client | `incident:update` | Status change for watchers and admins |
| Server → Client | `incident:forwarded` | New handoff for a partner |
| Server → Client | `fleet:pos` | Throttled bulk positions for maps |
| Server → Client | `notify:push` | Alert for specific users |

---

## Data model

```mermaid
erDiagram
    AGENCY ||--o{ USER : employs
    AGENCY ||--o{ VEHICLE : owns
    AGENCY ||--o{ INCIDENT : handles
    USER ||--o{ INCIDENT : "logs or dispatches"
    FACILITY |o--o{ INCIDENT : receives
    INCIDENT ||--o{ TASK : generates
    VEHICLE ||--o{ TASK : serves
    USER ||--o{ TASK : crews
    INCIDENT ||--o{ FORWARDING_LOG : records
    USER ||--o{ AUDIT_LOG : performs
```

| Table | Key fields |
|---|---|
| **Agencies** | `name`, `type` (`INTERNAL`, `PARTNER`), `location`, `contact_info` |
| **Users** | `email`, `name`, `phone`, `role`, `agency_id`, push token |
| **Incidents** | `case_number` (e.g. `CASE-000001`), `status`, `chief_complaint`, `coordinates`, patient details, `mass_casualty`, `target_facility_id` |
| **Tasks** | `incident_id`, `vehicle_id`, crew IDs, `status`, lifecycle timestamps, start and end coordinates |
| **Vehicles** | `registration_number`, `imei`, `status`, last known position |
| **Facilities** | `name`, `type`, `keph_level`, `coordinates` |
| **ForwardingLogs** | `from_agency_id`, `to_agency_id`, `reason`, `timestamp` |
| **AuditLogs** | `user_id`, `action`, `subject_type`, `subject_id`, old and new values, IP, user agent |

---

## Status lifecycles

The statuses come from the schema. The transitions shown are the proposed rules.

**Incident**

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> SUBMITTED
    SUBMITTED --> DISPATCH_HANDLING
    DISPATCH_HANDLING --> DISPATCH_ON_HOLD
    DISPATCH_ON_HOLD --> DISPATCH_HANDLING
    DISPATCH_HANDLING --> DISPATCHED
    DISPATCHED --> RESOLVED
    RESOLVED --> [*]
```

**Task**

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> ACCEPTED
    ACCEPTED --> AT_SCENE
    AT_SCENE --> PATIENT_PICKED
    PATIENT_PICKED --> AT_HOSPITAL
    AT_HOSPITAL --> COMPLETED
    PENDING --> CANCELLED
    ACCEPTED --> CANCELLED
    AT_SCENE --> CANCELLED
```

---

## Turnaround time

Every minute is traceable to a timestamp. Proposed metrics:

| Metric | From | To |
|---|---|---|
| Call to dispatch | `alert_at` | `received_at` |
| Crew acknowledgement | `received_at` | `accepted_at` |
| Response time | `alert_at` | `scene_arrival_at` |
| On-scene time | `scene_arrival_at` | `patient_pick_at` |
| Transport time | `patient_pick_at` | `facility_arrival_at` |
| Total case time | `alert_at` | `completed_at` |

---

## Integrations

| Service | Use | Behaviour |
|---|---|---|
| **Kimiitrack** | Fleet GPS | A worker polls `getLiveData` every 60 seconds, caches in Redis, broadcasts over Socket.IO |
| **3CX** | Telephony | Caller lookup, call journaling, one-click case pop-up |
| **Bulk SMS** | Alerts and OTPs | Internal service |
| **Expo Push** | Crew alerts | Task notifications to the Responder App |
| **Google Maps or Mapbox** | Maps | Routing and visualisation (provider to be chosen) |

---

## Security and audit

This system handles patient data, so these are release requirements.

- **Role-based access control** on every REST route and Socket.IO room join. Partners see only cases forwarded to their agency.
- **Automatic audit trail** of creates, updates and deletes through a Prisma Client extension, with user, IP and user agent from the request context.
- **Append-only audit records.** Block updates and deletes at database level. Write critical actions in the same transaction as the change, and other entries asynchronously.
- **Authenticated 3CX endpoints**, so caller lookup cannot be used to harvest patient details.
- **Rate limiting** on login, OTP and public-facing endpoints.
- **Data protection.** Review handling and retention against Kenya's Data Protection Act, 2019. Keep patient details out of logs, Sentry events and push notification text.

---

## Roadmap

- [ ] **Phase 1 · Foundation:** Fastify, RBAC, API docs, Prisma with PostGIS, JWT/OTP, agencies
- [ ] **Phase 2 · Dispatch:** incident workflow, 3CX, nearest-vehicle search, facility filtering, task assignment
- [ ] **Phase 3 · Partners:** secure forwarding, Partner Portal, two-way status sync
- [ ] **Phase 4 · Mobile:** Responder App, vehicle check-in, shifts, patient forms
- [ ] **Phase 5 · Fleet:** Kimiitrack ingestion, Redis location cache, live map
- [ ] **Phase 6 · Insight:** TAT engine, PDF and Excel exports, dashboards
- [ ] **Phase 7 · Hardening:** security audit, load testing, Linux production deployment

---

## Open design questions

| Question | Why it matters |
|---|---|
| Is push delivery Expo Push only? | The plan also mentions FCM and an `fcm_token` field |
| Does Supabase Auth own passwords? | If so, `Users.password_hash` is redundant |
| How is a rejected task represented? | `rejected_at` exists but `TaskStatus` has no `REJECTED` |
| How are forwarded or cancelled incidents shown? | `IncidentStatus` has neither state |
| Where are vitals, outcomes and shifts stored? | No tables are defined for them yet |
| Should `patient_nhif` become an SHA identifier? | NHIF has been replaced by the Social Health Authority |

---

<div align="center">

**NMS-EOC** · Built for the moments that cannot wait.

</div>