# AeroNet Dual-Fabric
![AeroNet Dual-Fabric topology](screenshots/01-topology.png)

**A Packet Tracer lab inspired by AFDX / ARINC 664 Part 7 concepts.** It uses standard simulated Ethernet features to explore segmentation and redundant paths; it is not an AFDX implementation, avionics system or flight-ready design.

> **Status:** Student simulation. The topology, configuration and test results described here are Packet Tracer lab claims, not real-world aircraft-network validation. This README update did not re-run the simulation; reproduce tests in the project before relying on them.

## Project goals

- Model separated avionics-like traffic groups with VLANs.
- Explore two switched fabrics, EtherChannel and Rapid PVST+ behaviour.
- Practise router-on-a-stick routing, management hardening and port security.
- Keep the distinction clear between enterprise analogies in Packet Tracer and actual avionics functions.

## Architecture and how it works

The documented topology uses two Cisco 2960-24TT switches (`SW-A`, `SW-B`) as parallel fabrics, a Cisco 2811 router (`R1-Avionics-GW`) for inter-VLAN routing, and a Cisco ASA 5506-X as a simulated edge firewall. The switches are linked by LACP EtherChannel `Po1`; `SW-A` is configured as the Rapid PVST+ root. End-system labels include flight-control, engine-sensor and cockpit-HUD primary/backup pairs. The README also documents SSH v2 management, encrypted passwords and sticky-MAC port security.

| VLAN | Label / role | Subnet | Gateway | Documented endpoint examples |
|---:|---|---|---|---|
| 10 | `VL_FLIGHT_CTRL` | `10.10.10.0/24` | `10.10.10.1` | `FMS-PC` `.10`, `FMS-BK` `.11` |
| 20 | `VL_ENG_SENS` | `10.10.20.0/24` | `10.10.20.1` | `ENG-SRV` `.10`, `ENG-BK` `.11` |
| 30 | `VL_COCKPIT_HUD` | `10.10.30.0/24` | `10.10.30.1` | `HUD-PC` `.10`, `HUD-BK` `.11` |
| 99 | `VL_MGMT_NATIVE` | `10.10.99.0/24` | `10.10.99.1` | `SW-A` `.10`, `SW-B` `.11` |

The documented design uses `Gig0/0` on the router for the primary trunk, `Fa0/23–24` for `Po1`, and a router-to-ASA inside link on `10.10.254.0/30`. The previously documented cabling places the router uplink on `SW-A`, with `SW-B` reaching it through `Po1`; no independent `SW-B`-to-router path is shown. This is a documented topology boundary, not a tested failover result. The README describes VLANs 10/20/30/99 as enterprise analogies for virtual links. Packet Tracer does not model AFDX bandwidth-allocation gaps, ARINC 653 scheduling or active-active frame deduplication; therefore this lab cannot demonstrate their deterministic delivery or safety properties.

## Setup

1. Install Cisco Packet Tracer (the project notes specify version 8.x or newer).
2. Clone the repository and open [`AeroNet Dual-Fabric.pkt`](https://github.com/S-elijah/AeroNet-Dual-Fabric/blob/main/AeroNet%20Dual-Fabric.pkt).
3. Inspect the saved device models, interfaces, VLANs, trunks, EtherChannel, routing and firewall configuration; model support can vary by Packet Tracer release.
4. Use a copy for experiments, then save and reopen it before recording results.

## Tests and existing evidence

The project notes report the following Packet Tracer observations: VLANs/trunks active; `Po1(SU)` bundled on `Fa0/23–24`; `SW-A` selected as root; router subinterfaces up/up; end-to-end ping and HTTP access to the engine telemetry page at `10.10.20.10`; and sticky-MAC port security configured on access ports. These are documented simulation results, not an independent re-test or proof of aircraft-grade redundancy/security.

The repository contains these screenshot files: [topology](https://github.com/S-elijah/AeroNet-Dual-Fabric/blob/main/screenshots/01-topology.png), [top view](https://github.com/S-elijah/AeroNet-Dual-Fabric/blob/main/screenshots/02-topology-top-view.png), [VLANs](https://github.com/S-elijah/AeroNet-Dual-Fabric/blob/main/screenshots/03-show-vlan-brief.png), [trunks](https://github.com/S-elijah/AeroNet-Dual-Fabric/blob/main/screenshots/04-show-interfaces-trunk.png), [EtherChannel](https://github.com/S-elijah/AeroNet-Dual-Fabric/blob/main/screenshots/05-show-etherchannel-summary.png), [spanning tree](https://github.com/S-elijah/AeroNet-Dual-Fabric/blob/main/screenshots/06-show-spanning-tree-vlan10.png), [interfaces](https://github.com/S-elijah/AeroNet-Dual-Fabric/blob/main/screenshots/07-show-ip-interface-brief.png), [routes](https://github.com/S-elijah/AeroNet-Dual-Fabric/blob/main/screenshots/08-show-ip-route.png), [ping test](https://github.com/S-elijah/AeroNet-Dual-Fabric/blob/main/screenshots/09-ping-test.png), [server ping](https://github.com/S-elijah/AeroNet-Dual-Fabric/blob/main/screenshots/10-pinging-the-server.png), [telemetry page](https://github.com/S-elijah/AeroNet-Dual-Fabric/blob/main/screenshots/11-engine-telemetry-web.png) and [port security](https://github.com/S-elijah/AeroNet-Dual-Fabric/blob/main/screenshots/12-port-security.png). Confirm screenshot contents and repeat the tests after configuration changes.

The [ping screenshot](screenshots/09-ping-test.png) shows FMS-PC reaching HUD-BK across VLANs: one reply times out on the first attempt, and the second shows 4/4 replies. This is reachability evidence, not an inter-VLAN access-control or isolation test. See [VALIDATION.md](VALIDATION.md) for the evidence inventory and proposed manual tests; the failure checks have not been run in this review.

## Security and publishing precautions

- Keep the `.pkt` file and screenshots free of real credentials, keys or sensitive information; use lab-only values and redact secrets before sharing.
- Do not connect the simulation to flight, industrial or production systems. The names and roles are illustrative.
- SSH and port security are configuration features, not a complete security assessment. Test intended access and failure cases in the isolated lab.

## Limitations and potential value

Packet Tracer models a limited subset of networking behaviour. VLANs, spanning tree and EtherChannel are not equivalent to AFDX virtual links, independent redundant avionics networks or certification. The lab has no measured timing, traffic shaping, fault-tolerance, failover, safety, environmental or real-hardware results. Its value is educational: it can help practise switching, segmentation and documenting the limits of a simulation.

## Possible improvements

- Record exact Packet Tracer version, device support and reproducible test steps.
- Test link/device failure and recovery separately; document what actually fails over and what does not.
- Add sanitized configuration excerpts and screenshots for each claimed feature.
- Keep the AFDX comparison explicitly conceptual and consult qualified avionics engineering sources for any real avionics work.
