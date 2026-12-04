# LaundryZiva Backend - App Server, Device Server & IoT Pipeline

![Python](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white)
![Gunicorn](https://img.shields.io/badge/WSGI-Gunicorn%20%2B%20Nginx-009639?logo=nginx&logoColor=white)
![Mosquitto](https://img.shields.io/badge/MQTT-Mosquitto%20Broker-3C5280?logo=eclipse-mosquitto&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite%20WAL%20Mode-003B57?logo=sqlite&logoColor=white)
![Razorpay](https://img.shields.io/badge/Payments-Razorpay%20Webhooks-0C2451?logo=razorpay&logoColor=white)
![Hosting](https://img.shields.io/badge/Hosting-Ubuntu%20%7C%20DigitalOcean-0080FF?logo=digitalocean&logoColor=white)

The **LaundryZiva Backend** powers the smart laundromat platform for **Allziva Private Limited**. It separates business logic (**App Server**) from physical hardware communication (**Device Server**) across independent Flask services, coordinating **Mosquitto MQTT** messaging, **ESP32** washing machine controllers, **Razorpay UPI** payment verification, **Dynamic RBAC**, **OTA firmware delivery**, and **SQLite disaster recovery**.

## Backend Architecture & Service Separation

```mermaid
flowchart TD
    A["Mobile App<br/>(REST APIs & MQTT WebSockets)"] -->|"HTTPS (JWT)"| B

    subgraph B["App Server (Business Logic)"]
        direction TB
        B1["Flask + Gunicorn + Nginx"]
        B2["JWT Auth & Dynamic RBAC"]
        B3["Users, Fleet, Transactions, OTA Metadata, Audits"]
        B4["Backup & Disaster Recovery Engine"]
    end

    B <-->|"WAL Mode"| C[("SQLite Database")]
    B <-->|"Authorized Commands & Sync"| D

    subgraph D["Device Server (Hardware Integration)"]
        direction TB
        D1["Flask Hardware Service"]
        D2["Heartbeat, Telemetry & Relay Control"]
        D3["Razorpay UPI QR & Webhook Verifier"]
    end

    E["Mosquitto MQTT Broker<br/>(Auth + Topic ACLs)"]
    D <-->|"MQTT (titan/*)"| E
    E <-->|"MQTT (Wi-Fi / GSM)"| F["ESP32 Controllers<br/>(Relays 1 & 2, Current Sensor, OTA)"]
    G["Razorpay Gateway"] -->|"Signed Payment Webhook"| D3
    B -->|"Operational Alerts"| H["Telegram Bot API"]
```

### Service Responsibilities

| Service | Purpose |
|---|---|
| **App Server** | Central business brain: JWT authentication, dynamic RBAC enforcement, user & machine registration, transaction records, notifications, firmware management, service/audit logs, dashboard stats, and SQLite backup/restore |
| **Device Server** | Hardware communication layer: ESP32 registration/discovery, heartbeat & telemetry ingestion, MQTT command publishing, relay & OTA orchestration, Razorpay QR generation, and webhook signature verification |
| **Mosquitto Broker** | Central MQTT message router with client authentication and topic-level Access Control Lists (ACLs) |

---

## MQTT Topic Structure & Device Lifecycle

### Documented MQTT Topics (`titan/*`)

| Topic | Direction | Purpose |
|---|---|---|
| `titan/heartbeat/{machine_id}` | ESP32 → Device Server | Periodic telemetry (state, RSSI, uptime, firmware version, relay status, active transaction ID) |
| `titan/req_qr/{machine_id}` | ESP32 → Device Server | Requests a Razorpay UPI QR code for a customer wash |
| `titan/resp_qr/{machine_id}` | Device Server → ESP32 | Delivers generated QR / payment reference |
| `titan/machine/{machine_id}` | Device Server → ESP32 | Machine start commands and OTA firmware update triggers |
| `titan/control/{machine_id}` | Device Server → ESP32 | Direct Relay 1 (Power) / Relay 2 (Start) and administrative controls |

### Machine State Machine

```text
BOOT ──▶ NET_CONNECT ──▶ IDLE ──▶ WAITING_LOAD ──▶ WASHING ──▶ FINISHED ──▶ IDLE
```

- **Current-Sensing Verification**: The ESP32 uses a current sensor to confirm physical machine operation before transitioning into `WASHING`, ensuring timers reflect actual hardware activity rather than frontend estimates.
- **Autonomous Execution**: Once started, an active wash cycle continues locally on the ESP32 even if external connectivity drops.

---

## Payment & Webhook Verification

1. ESP32 publishes a QR request to `titan/req_qr/{machine_id}`.
2. **Device Server** generates a **Razorpay UPI QR** and responds on `titan/resp_qr/{machine_id}`.
3. After the customer completes UPI payment, Razorpay sends a webhook to the **Device Server**.
4. **Device Server** verifies the **Razorpay webhook signature**, records the verified transaction, issues the machine-start command over MQTT, and syncs the record (`Payee Name`, `Transaction ID`, `Amount`, `Date`, `Time`, `Status`) to the **App Server**.

---

## Dynamic Role-Based Access Control (RBAC)

Authorization is strictly enforced on the **App Server** before any protected read, write, or hardware command is forwarded.

- **Schema Entities**: `roles`, `permission_units`, `role_permissions`, `notification_types`, `role_notification_types`
- **Access Levels**: `View`, `Read`, `Write`
- **Predefined Roles**: `Super Admin`, `Technician`, `Customer Care`, `End User`
- **Custom Roles**: Super Admins can create and configure custom roles (e.g., *Regional Supervisor*, *Maintenance Manager*, *Operations Manager*) via Role Management.

---

## OTA Firmware, Security & Disaster Recovery

### OTA Firmware Pipeline
- Admins upload `.bin` firmware to the **App Server**; deployment commands route via the **Device Server** and `titan/machine/{machine_id}` to the ESP32.
- The ESP32 downloads the binary, validates checksums, flashes the update with **partition rollback protection**, and reports the new version via telemetry.

### Security Controls
- **JWT Authentication** & **Backend-Enforced Dynamic RBAC**
- **Organization Multi-Tenancy** isolating hardware and transaction data
- **Mosquitto MQTT Authentication & Topic ACLs**
- **Razorpay Webhook Signature Verification**
- **Administrative Audit & Service Logs**

### Database & Validated Backup System
- **Storage**: **SQLite** with **WAL (Write-Ahead Logging)** mode storing users, roles, permissions, machines, organizations, transactions, notifications, firmware, service logs, and audit logs.
- **Disaster Recovery**: 12-step validated backup pipeline covering platform-admin authorization, standard-user restriction, manual backup generation, manifest validation, SQLite integrity checks, backup listing, path traversal protection, dry-run restore, actual restore, retention policy enforcement, operation logging, and failure alerts (with **Telegram Bot API** operational alerting).

---

## Infrastructure & Tech Stack

| Component | Technology |
|---|---|
| **OS & Hosting** | Ubuntu on DigitalOcean VPS (App Server & Device Server deployable on separate instances) |
| **Application Stack** | Python, Flask, Gunicorn, Nginx (Reverse Proxy) |
| **Database** | SQLite (WAL Mode) |
| **Messaging** | Mosquitto MQTT |
| **Payments & Alerts** | Razorpay UPI, Telegram Bot API |
| **Hardware Firmware** | ESP32 (C++), Dual Relays, Current Sensor |
