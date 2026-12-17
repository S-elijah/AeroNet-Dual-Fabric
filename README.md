# AeroNet Dual-Fabric 
**An AFDX-Inspired, Dual-Redundant Switched Ethernet Lab in Cisco Packet Tracer**

![Topology Overview](screenshots/01-topology.png)

## Project Overview
**AeroNet Dual-Fabric** is a student-level network engineering lab inspired by **Avionics Full-Duplex Switched Ethernet (AFDX / ARINC 664 Part 7)**—the deterministic, dual-redundant networking standard used in modern commercial aircraft.

This project translates core avionics networking concepts into standard Cisco enterprise features:
* **Virtual Links (VLs):** Isolated via dedicated **802.1Q VLANs** (`VLAN 10`, `20`, `30`, and `99`).
* **Dual Redundancy (Network A & Network B):** Implemented with two parallel **Cisco 2960-24TT** switch fabrics, **Rapid PVST+** root bridge priority, and an **LACP EtherChannel (`Po1`)** cross-link.
* **Deterministic Delivery:** Modeled using **Router-on-a-Stick** inter-VLAN routing and static addressing.
* **Perimeter & Edge Security:** Protected by a **Cisco ASA 5506-X** firewall, **SSH v2** management, encrypted passwords, and sticky MAC **Port Security**.

> **Simulation Note:** Real AFDX relies on hardware-enforced Bandwidth Allocation Gaps (BAG), ARINC 653 scheduling, and dual-NIC active-active frame deduplication. Because Cisco Packet Tracer cannot simulate these avionics-specific hardware functions, VLANs, Rapid PVST+, and LACP EtherChannel serve as standard enterprise analogies.

---

## Topology & Cabling

![Topology Top View](screenshots/02-topology-top-view.png)

| Connection | Device / Port | Destination / Port | Cable Type | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Core Uplink** | `R1-Avionics-GW` `Gig0/0` | `SW-A` `Gig0/1` | Straight-Through | Primary Router-on-a-Stick Trunk |
| **Inter-Switch** | `SW-A` `Fa0/23–24` | `SW-B` `Fa0/23–24` | Cross-Over | LACP EtherChannel (`Po1`) |
| **Firewall Link** | `R1-Avionics-GW` `Gig0/1` | `ASA 5506-X` `Gig1/1` | Straight-Through | Inside Trusted Zone (`10.10.254.0/30`) |
| **End Systems (A)** | `SW-A` `Fa0/1–Fa0/3` | `FMS-PC`, `ENG-SRV`, `HUD-PC` | Straight-Through | Primary Avionics Endpoints |
| **End Systems (B)** | `SW-B` `Fa0/1–Fa0/3` | `FMS-BK`, `ENG-BK`, `HUD-BK` | Straight-Through | Redundant Backup Endpoints |

---

## IP Addressing & VLAN Plan

| VLAN ID | Name (VL Analogy) | Subnet / Mask | Default Gateway | Device IPs | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | `VL_FLIGHT_CTRL` | `10.10.10.0 /24` | `10.10.10.1` | `FMS-PC`: `.10`<br>`FMS-BK`: `.11` | Flight control & navigation |
| **20** | `VL_ENG_SENS` | `10.10.20.0 /24` | `10.10.20.1` | `ENG-SRV`: `.10`<br>`ENG-BK`: `.11` | Engine telemetry & HTTP server |
| **30** | `VL_COCKPIT_HUD` | `10.10.30.0 /24` | `10.10.30.1` | `HUD-PC`: `.10`<br>`HUD-BK`: `.11` | Cockpit HUD displays |
| **99** | `VL_MGMT_NATIVE` | `10.10.99.0 /24` | `10.10.99.1` | `SW-A`: `.10`<br>`SW-B`: `.11` | Switch SSH management & Native VLAN |

---

## Verification & Screenshots

### 1. Virtual Links (VLANs) & 802.1Q Trunks
Confirmed VLANs `10`, `20`, `30`, and `99` are active with matching port assignments and allowed trunks.

| `show vlan brief` | `show interfaces trunk` |
| :---: | :---: |
| ![VLAN Brief](screenshots/03-show-vlan-brief.png) | ![Interfaces Trunk](screenshots/04-show-interfaces-trunk.png) |

### 2. Redundancy: LACP EtherChannel & Rapid PVST+
Confirmed `Po1(SU)` bundled across `Fa0/23–24` and `SW-A` elected as the Primary Root Bridge.

| `show etherchannel summary` | `show spanning-tree vlan 10` |
| :---: | :---: |
| ![EtherChannel Summary](screenshots/05-show-etherchannel-summary.png) | ![Spanning Tree VLAN 10](screenshots/06-show-spanning-tree-vlan10.png) |

### 3. Inter-VLAN Routing (Router-on-a-Stick)
Confirmed all subinterfaces (`Gig0/0.10`, `.20`, `.30`, `.99`) are `up/up` and appearing as directly connected routes.

| `show ip interface brief` | `show ip route` |
| :---: | :---: |
| ![IP Interface Brief](screenshots/07-show-ip-interface-brief.png) | ![IP Route](screenshots/08-show-ip-route.png) |

### 4. Connectivity & Engine Telemetry Web Server
Verified end-to-end ping reachability across VLANs and switches, plus a live HTTP engine telemetry status page hosted on `ENG-SRV` (`10.10.20.10`).

| Ping Test | Pinging `ENG-SRV` |
| :---: | :---: |
| ![Ping Test](screenshots/09-ping-test.png) | ![Pinging the Server](screenshots/10-pinging-the-server.png) |

![Engine Telemetry Web Page](screenshots/11-engine-telemetry-web.png)

### 5. Security Hardening
Verified sticky MAC Port Security on switch access ports.

![Port Security](screenshots/12-port-security.png)

---

## 🚀 How to Run This Lab
1. Install **Cisco Packet Tracer** (version 8.x or newer).
2. Clone this repository or download `AeroNet Dual-Fabric.pkt`:
   ```bash
git clone https://github.com/S-elijah/AeroNet-Dual-Fabric.git