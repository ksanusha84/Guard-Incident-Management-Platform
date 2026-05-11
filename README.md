# Guard & Incident Management Platform

> A real-time security guard tour management platform with GPS tracking, scheduled checkpoint scanning, custom geofencing, and SOS alerts — built using KML files rendered through Leaflet maps to avoid Google Maps API costs at scale.

---

## Context

Security operations companies managing thousands of guard tours across hundreds of client sites have a deceptively hard problem: keeping every guard on a defined route, scanning checkpoints on schedule, and instantly responding to SOS alerts — all on real-time maps with custom geofencing.

The naive approach is Google Maps API. The real-world problem is that Google Maps API costs scale linearly with usage, and a security operation with thousands of GPS pings per minute, hundreds of geofenced sites, and continuous map rendering across mobile guard apps and supervisor dashboards becomes expensive — fast.

---

## My Role

**Director & Chief Technology Officer** — Vriksha Techno Solutions Pvt. Ltd.

- Owned the architectural decision to use Leaflet + KML files instead of Google Maps API
- Calculated the cost projection that justified the architectural choice (and explained it to the client's CFO)
- Designed the geofencing engine that handled hundreds of irregularly-shaped client sites
- Specified the SOS alert system with sub-second response time requirements
- Led the engineering team through the GPS tracking accuracy and battery optimization tradeoffs

---

## Architecture (high level)

```mermaid
flowchart TD
    A[Guard Mobile App] -->|GPS Pings| B[NestJS API]
    B --> C[GPS Tracking Service]
    C --> D[Geofence Engine]
    D --> E[KML File Store]
    D --> F[Site Boundary Cache - Redis]

    C --> G[Checkpoint Scanner Service]
    G --> H[QR/NFC Validation]

    A -->|SOS Trigger| I[SOS Alert Service]
    I --> J[Real-time Notification - Push + SMS]
    I --> K[Supervisor Dashboard]

    K --> L[Live Map - Leaflet + KML]
    M[Supervisor Mobile App] --> L

    N[Tour Schedule Service] --> O[Patrol Route Generator]
    O --> P[Compliance Tracker]

    Q[Admin Dashboard] --> B
    R[Reporting & Analytics] --> Q

    style E fill:#1f3864,color:#fff
    style D fill:#1f3864,color:#fff
    style I fill:#1f3864,color:#fff
```

---

## Tech Stack

- **Backend:** NestJS, TypeScript, Node.js
- **Database:** MySQL (guards, tours, incidents), Redis (real-time GPS state, geofence cache)
- **Maps:** Leaflet (open-source rendering library) + KML files for custom geofencing
- **Mobile:** Native Android (guard tablets), with optimized GPS battery profile
- **Real-time:** WebSocket connections for live supervisor dashboards
- **Storage:** AWS S3 (incident photos, KML site files, compliance reports)
- **Infrastructure:** AWS EC2 + RDS for the application tier

---

## Key Technical Decisions

**Leaflet + KML over Google Maps API.**
The client had hundreds of sites with irregular boundaries — warehouses, refineries, mall complexes, residential gated communities. Using Google Maps Geofencing API would have meant charges per geofence per request. With thousands of guards pinging every 30 seconds across hundreds of geofences, the monthly cost projection was significant.

We chose Leaflet (open-source, free) for map rendering and KML files (XML format that defines geographic shapes) stored in our own infrastructure for site boundaries. The geofence engine became a service we owned. This eliminated per-request API costs and gave us full control over geofence shapes — including non-rectangular ones that Google's APIs don't support cleanly.

**Custom geofencing engine, not third-party.**
We built a point-in-polygon algorithm that runs server-side, taking GPS coordinates and KML boundaries and returning "inside/outside" decisions in sub-millisecond time. Cached in Redis for hot sites. This was more work upfront but eliminated dependency on a third-party geofencing service that would have charged per geofence.

**SOS alerts with multi-channel delivery.**
When a guard triggers SOS, latency matters. We built the alert pipeline to fire push notifications to supervisors, SMS to designated emergency contacts, and update the live dashboard in parallel — not sequentially. Average alert delivery dropped to under 2 seconds end-to-end. In an emergency, that matters.

**Battery-conscious GPS tracking on mobile.**
Continuous GPS pings drain phone batteries fast. Guards working 12-hour shifts can't carry chargers. We tuned the GPS tracking to use coarse location when stationary, fine-grained location during movement, and we batched pings when network connectivity was poor. Real-world battery life on mid-range Android phones improved from ~6 hours to ~10 hours per shift.

**Scheduled checkpoint scanning with offline support.**
Guards scan QR codes or NFC tags at checkpoints. Many checkpoint locations have poor connectivity (basement parking, remote refineries). We made the mobile app cache scan events locally and sync when connectivity returned, with conflict resolution that prevented duplicate or missed scans.

---

## Scale & Outcomes

- Real-time GPS tracking across thousands of guards
- Hundreds of geofenced client sites with custom irregular boundaries
- Checkpoint scanning compliance tracked across multiple shifts per day
- SOS alerts delivered in under 2 seconds end-to-end
- Significant operational cost savings vs. Google Maps API approach (specific figures confidential)

(Specific guard counts, site counts, and operational metrics are confidential to the client.)

---

## What I'd Do Differently

- **Build the supervisor mobile app earlier.** We delivered the supervisor web dashboard in v1, then realized supervisors needed mobile access in the field. The mobile app came in v2, but we'd have shipped both in parallel if we did this again.
- **Integrate predictive analytics earlier.** With 6 months of GPS and incident data, patterns emerged that could have predicted high-risk patrol times and locations. We added analytics in year two, but earlier would have been more valuable.
- **Document the KML format constraints upfront for the client.** Some client sites had complex multi-polygon shapes (e.g., a warehouse with internal exclusion zones for restricted areas). We supported these eventually, but the initial KML format we chose didn't handle them cleanly.

---

## Note

This is a sanitized case study of production work delivered to a private client in security operations. Source code is not included due to confidentiality. Architectural decisions, technology choices, and lessons described here are original and reflect my direct engineering leadership on the project.
