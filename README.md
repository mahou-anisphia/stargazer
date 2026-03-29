_From the series "Stellar Guide"_

# Stargazer 🔭✨

> _A place to look up — and see everything at once._

Stargazer is the central index of the **Stellar Guide** ecosystem. It doesn't run, it doesn't ship, it doesn't push to Kafka. It just tells you where everything is, what everything does, and how everything fits together.

Think of it as the map you read before you navigate.

> _Stargazer (noun): One who studies the stars. Also: someone who gets distracted looking up when they should be doing something else._

---

## 🌌 The Stellar Guide Ecosystem

Stellar Guide is a personal homelab project ecosystem with an astronomical naming convention and a simple philosophy: **build things that work, name them after the sky, and let each piece do exactly one job**.

Each service is independent. Each failure mode is local. Each name is earned.

---

## 🛰 Services

### [Polaris](https://github.com/mahou-anisphia/polaris) 🌟 — Ground Station

> _The fixed point in the sky — steady, quiet, always watching._

**What it does:** Reads the physical world. Polaris is a hardware-anchored environmental sensor station running on a Raspberry Pi — measuring PM1.0, PM2.5, PM10 particulate matter via I2C, and temperature & humidity via DHT11 GPIO. It doesn't serve a dashboard. It publishes what it reads.

**How it works:** Cron wakes it. It reads both sensors. It publishes two messages to two independent Kafka topics (`polaris-[hostname]-pm`, `polaris-[hostname]-dht`), one per sensor, then exits cleanly. No long-running scheduler. No drift. Just data on the wire and silence until next time.

**Failure model:** Sensors fail independently — a dead DHT11 returns HTTP 500 on its own endpoint only; the Flask process stays up, and the PM sensor keeps serving. If a Kafka publish fails mid-cycle, the next cron tick starts fresh.

**Highlights:**
- 📡 Hostname-namespaced Kafka topics — multiple Polaris nodes can share a broker without collision
- 📍 Station coordinates from `.env`, with IP-geolocation fallback if unset
- 🔇 Per-sensor failure isolation — no cascading shutdowns
- 🤝 Designed alongside Hubble; neither depends on the other

**Stack:** Python · Flask · Raspberry Pi · I2C · GPIO · Apache Kafka

**Dependencies:** Kafka broker (optional) · Hubble (optional, for sky context)

---

### [Hubble](https://github.com/mahou-anisphia/hubble) 🔭 — Sky Observer

> _The eye that watches the sky — so you don't have to._

**What it does:** Fetches, caches, and publishes atmospheric data from the internet. Hubble wraps OpenWeather and IQAir into a single clean API — so nothing else in the ecosystem ever touches an external weather API directly. It's the designated sky-watcher.

**How it works:** Every request lands with `?lat=&lon=` coordinates. Hubble checks Redis for a recent result at those coordinates (bucketed, TTL-controlled). Cache hit? Return immediately. Miss? Fetch from the upstream API, cache, return. Optionally, it publishes downstream to Kafka (`hubble-openweather`, `hubble-aqi`) so consumers can react to fresh data without polling.

**Failure model:** Each module degrades on its own. No Redis? Runs cache-free — every request hits the upstream API. No Kafka? REST-only, silently. Missing API key? That module goes dark; the service keeps running on whatever it does have.

**Highlights:**
- ⚡ Coordinate-bucketed Redis caching — the same location doesn't get double-fetched
- 📡 Kafka publish endpoints — `POST /publish` per module, on demand
- 🧹 Manual cache invalidation via `DELETE /cache` per module
- 📖 Auto-generated Swagger docs at `/swagger`
- 🔇 Silent degradation — misconfiguration dims a module, not the service

**Stack:** TypeScript · Bun · Elysia · Redis · Apache Kafka

**Dependencies:** Redis (optional) · Kafka broker (optional) · OpenWeather API key · IQAir API key

---

### [Quasar](https://github.com/mahou-anisphia/quasar) 💫 — Server Monitor

> _If the heartbeat stops, the dashboard notices._

**What it does:** Monitors private home servers with no static IP, no open ports, and zero infrastructure budget. Quasar solves the serverless-monitoring problem by inverting the model: instead of a dashboard polling a server, the server pushes telemetry to the dashboard.

**How it works:** Two components. **Quasar Orbit** is a Go agent running on the monitored server — every 3 minutes, it collects CPU, RAM, disk, swap, and uptime, then POSTs them to the dashboard endpoint. **Quasar Lens** is a Next.js dashboard deployed on Vercel — it receives telemetry, stores it in PostgreSQL, and if no pulse has arrived in over 5 minutes, it marks the server dead.

**Failure model:** If the server goes down, Orbit stops pushing. Lens detects the silence. The absence of data *is* the signal.

**Highlights:**
- 🚀 Single-command installer — downloads binary, configures systemd, starts monitoring in under 2 minutes
- 🏗 Auto-detects architecture (x86_64 / i386) and pulls the right binary from GitHub Releases
- 📊 Tiered metrics — uptime and heartbeat sequence as first-class signals; CPU/RAM/disk as core monitoring
- 💰 Zero ongoing cost — Vercel free tier + free PostgreSQL
- 🔁 Push-based by design — works behind any NAT, any firewall, no port forwarding required

**Stack:** Go · gopsutil · Next.js · Prisma · PostgreSQL · Vercel

**Dependencies:** Any accessible HTTP endpoint (Vercel or self-hosted) · PostgreSQL

---

### [Aphelion](https://github.com/mahou-anisphia/aphelion) 🌑 — Project Graveyard Board

> _The furthest point in orbit — where abandoned projects drift, waiting to return._

**What it does:** A Kanban-style board for tracking abandoned, paused, and sidelined projects. Because every developer has a graveyard, and a graveyard deserves a map.

**A note on this one:** Aphelion exists primarily as a learning project — the vehicle for getting hands-on with Angular and TypeScript in a real application context. It works. It does what a Kanban board does. It earned its astronomical name by drifting furthest from active development. No shame in that.

**Highlights:**
- 🗂 Kanban columns for abandoned / paused / revive-candidate / archived states
- 🎓 First real Angular + TypeScript application
- ☕ Built with acceptance of unfinished work

**Stack:** Angular · TypeScript · SCSS · Node.js (backend)

**Dependencies:** None worth worrying about

---

## 🗺 How Everything Fits

```mermaid
flowchart TB
    subgraph earth ["🌍 Physical World"]
        sensors["DHT11 · PM2.5 sensor"]
    end

    subgraph internet ["🌐 Internet"]
        apis["OpenWeather · IQAir"]
    end

    subgraph polaris ["Polaris 🌟 — Ground Station"]
        direction TB
        pi["Raspberry Pi\nFlask · Python"]
        cron["cron (one-shot)"]
        cron --> pi
    end

    subgraph hubble ["Hubble 🔭 — Sky Observer"]
        direction TB
        bun["Bun · Elysia"]
        redis["Redis cache"]
        bun <--> redis
    end

    subgraph kafka ["☁️ Apache Kafka"]
        t1["polaris-[host]-pm\npolaris-[host]-dht"]
        t2["hubble-openweather\nhubble-aqi"]
    end

    subgraph quasar ["Quasar 💫 — Server Monitor"]
        direction LR
        orbit["Orbit agent\n(Go)"]
        lens["Lens dashboard\n(Next.js · Vercel)"]
        orbit -- "POST /api/telemetry\nevery 3 min" --> lens
    end

    sensors --> pi
    apis --> bun
    pi -- "publish" --> t1
    bun -- "publish" --> t2
    t1 & t2 --> consumers["consumers · dashboards"]

    style earth fill:transparent,stroke:#888,stroke-dasharray:4
    style internet fill:transparent,stroke:#888,stroke-dasharray:4
    style polaris fill:transparent,stroke:#f0c040,stroke-width:2px
    style hubble fill:transparent,stroke:#60a0f0,stroke-width:2px
    style kafka fill:transparent,stroke:#a060f0,stroke-width:2px
    style quasar fill:transparent,stroke:#60d080,stroke-width:2px
```

Polaris reads the earth. Hubble reads the sky. Both publish to Kafka independently — different cadences, different failure modes, neither waiting on the other. Quasar watches the machines that run it all. Aphelion holds the ideas that didn't make it yet.

**Shared infrastructure:** Apache Kafka serves as the common message bus for Polaris and Hubble. Redis lives inside Hubble only. Each service owns its own failure domain.

---

## 📡 Naming Convention

All Stellar Guide projects are named after astronomical objects or concepts, chosen for the metaphor they carry — not for aesthetics alone.

| Name | Astronomical meaning | Why it fits |
|------|---------------------|-------------|
| **Polaris** | The North Star — stationary while everything else rotates | A fixed sensor station; everything downstream orients around it |
| **Hubble** | Space telescope — pointed at the universe, quietly observing | Watches the sky (external APIs) so nothing else has to |
| **Quasar** | Extremely luminous, active galactic nucleus — visible across vast distances | A server's heartbeat, detectable from anywhere, even across NAT |
| **Aphelion** | The point in an orbit furthest from the sun | A project at its lowest energy — drifting, but still in orbit |
| **Stargazer** | One who studies the stars | The one that looks at all the others |

---

## 🌠 Status

| Service | Status | Actively maintained |
|---------|--------|---------------------|
| Polaris | Stable | ✅ |
| Hubble | Stable | ✅ |
| Quasar | Stable | ✅ |
| Aphelion | Complete (learning project) | 🔵 Archived |
| Stargazer | This document | 📖 Living index |

---

> _Stargazer may one day become a web-based portfolio. For now, it does exactly what it needs to._
>
> _A README is a fine place to start._
