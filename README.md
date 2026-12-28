# Wi-Fi Captive Portal & Self-Hosted `k3s` Edge Platform

> **Architecture Case Study** · *Production source code, payment keys, and host credentials remain in a private repository. Architecture walkthrough and live demo available during technical interviews.*

A self-hosted Wi-Fi captive portal, billing, and edge network management platform running on a Debian Linux server with lightweight Kubernetes (`k3s`), Elixir/Phoenix backend services, a Next.js captive portal UI, and `opennds` packet-level session enforcement.

---

## Problem & Constraints

- **Unreliable WAN & Single-Radio Hardware:** Edge hosts frequently rely on a single Wi-Fi radio that supports concurrent AP + client (`managed`) modes only on one shared channel, requiring deterministic channel locking and fallback routing when Ethernet WAN drops.
- **Fast Client Onboarding:** Mobile OS captive-portal probes (iOS, Android, Windows) must detect the portal immediately without DNS hijacking fragility.
- **Low-Latency MAC/Session Enforcement:** Repeated shell calls to `ndsctl` under concurrent sign-ins create CPU spikes and latency bottlenecks.

---

## System Architecture

```mermaid
flowchart TB
    Client["Wi-Fi Client Device (Phone / Laptop)"]
    AP["Hostapd / Concurrent AP (Debian Linux)"]
    DHCP["dnsmasq (DHCP + RFC 8910 Option 114)"]
    NDS["opennds Captive Portal Daemon"]
    Shim["ndsctl-shim (5s Cache + DHCP/ARP-First MAC Resolve)"]

    subgraph K3S["k3s Cluster (Debian Edge Host)"]
        Portal["Next.js Captive Portal UI"]
        API["Elixir / Phoenix Payment & Session API"]
        DB[("PostgreSQL")]
    end

    Admin["Operator Access (Tailscale Mesh VPN)"]
    CI["GitHub Actions CI/CD"]

    Client -->|"1. Connect & DHCP"| AP
    AP --> DHCP
    DHCP -->|"2. Portal URI (RFC 8910)"| Client
    Client -->|"3. Intercepted HTTP/Portal"| NDS
    NDS -->|"FAS Redirect"| Portal
    Portal -->|"Payment & Auth"| API
    API --> DB
    API -->|"Authorize MAC / Session"| Shim
    Shim -->|"Loopback Fast-Path"| NDS
    Admin -.->|"Zero-Trust SSH / Ops"| K3S
    CI -.->|"Build & Deploy Manifests"| K3S
```

---

## Captive Portal Authorization Flow

```mermaid
sequenceDiagram
    participant U as Wi-Fi Client
    participant D as dnsmasq (RFC 8910)
    participant O as opennds
    participant W as Next.js Portal
    participant A as Elixir/Phoenix API
    participant S as ndsctl-shim

    U->>D: DHCP Request
    D-->>U: IP Lease + Option 114 Captive Portal URI
    U->>W: Opens Captive Portal Splash
    U->>A: Submits Plan / Payment Confirmation
    A->>A: Validates Transaction & Session TTL
    A->>S: Authorize Client (IP -> MAC Lookup)
    S->>S: 5s Cache + DHCP/ARP-First Resolution
    S->>O: Grant Session Access
    O-->>U: Full Internet Access Enabled
```

---

## Key Engineering Decisions & Trade-Offs

| Area | Decision | Why It Matters |
| :--- | :--- | :--- |
| **Captive Detection** | **RFC 8910 DHCP Option 114** via `dnsmasq` | Triggers native OS captive-portal sheets cleanly on modern iOS/Android/Windows without brittle HTTPS interception. |
| **Control-Plane Latency** | **`ndsctl-shim` with 5s TTL cache + DHCP/ARP-first MAC lookup + loopback fast-path** | Eliminates redundant `ndsctl` subprocess forks during login bursts and cuts client authorization latency. |
| **Backend Concurrency** | **Elixir / Phoenix (BEAM VM)** | Lightweight supervised processes handle concurrent payment callbacks, session expirations, and webhook retries cleanly. |
| **Single-Radio Resilience** | **Boot-persistent `wifi-concurrent` systemd unit** | Locks AP and upstream STA interfaces onto the same channel with route metric priority (`metric 100`) when Ethernet WAN is unavailable. |
| **Edge Orchestration & Ops** | **`k3s` + GitHub Actions CI/CD + Tailscale** | Containerized rollbacks, zero publicly exposed admin ports, and versioned host-config snapshots for repeatable host rebuilds. |

---

## Core Stack
- **Backend:** Elixir, Phoenix, PostgreSQL
- **Frontend:** Next.js, TypeScript
- **Edge & Networking:** Debian Linux, `opennds`, `dnsmasq` (RFC 8910), Python (`ndsctl-shim`), `systemd`, Tailscale
- **Orchestration & CI/CD:** Docker, Kubernetes (`k3s`), GitHub Actions

---

## Contact
- **Engineer:** Joseph Nyagwencha (`JonSolutions`)
- **Portfolio:** [onguso.co.ke](https://onguso.co.ke)
- **Email:** joseph@onguso.co.ke
