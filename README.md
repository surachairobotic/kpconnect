# Windows 11 Seamless Failover & Load Balancer

## 📌 Project Overview
A custom Windows 11 background service designed to provide seamless network failover between LAN and Wi-Fi connections. This project utilizes an external VPS to maintain a static Public IP, preventing active TCP sessions from dropping when the primary ISP connection fails.

## 📋 System Requirements Specification (MVP Phase)

### 1. Core Objective
* **Primary Goal:** Seamless Failover to prevent active session drops during local internet outages.

### 2. System Architecture
* **Tunneling Protocol:** WireGuard
* **Anchor Server:** Oracle Cloud VPS (maintains the stable Public IP).
* **Mechanism:** The system establishes two simultaneous tunnels (LAN and Wi-Fi Hotspot) to the VPS. The VPS routes traffic to the internet.

### 3. User Interface & Experience
* **Mode:** Windows 11 Background Service.
* **Control Plane:** Command Line Interface (CLI) for configuration and service management. Optimized for minimal system resource overhead.

### 4. Network Diagnostics & Monitoring
* **Health Checks:** Continuous background ping/routing metric checks.
* **Trigger:** System automatically switches active routing to the Wi-Fi tunnel upon detecting LAN packet loss or connectivity failure.
* **Logging:** All diagnostic data, state changes, and errors are written to a **Local Log File** (`.log` format) for CLI inspection and retrospective debugging.

### 5. Traffic Behavior
* **MVP Phase:** **Active-Backup** (LAN acts as the 100% primary connection; Wi-Fi remains on active standby).
* **Future Scope (Phase 2):** Active-Active Load Balancing for Bandwidth Aggregation.# kpconnect
