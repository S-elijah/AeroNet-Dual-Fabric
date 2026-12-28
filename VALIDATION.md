# AeroNet validation notes

This is a **manual test plan**, not a report of new Packet Tracer runs. I reviewed the tracked README and screenshots only; the `.pkt` lab was not opened or executed during this review. The expected results below are hypotheses from the documented topology and must be confirmed in Packet Tracer.

## What the repository already documents

| Area | Existing evidence | What it supports |
| --- | --- | --- |
| VLANs and trunks | `screenshots/03-show-vlan-brief.png`, `04-show-interfaces-trunk.png` | Normal-state VLAN and trunk checks, as described by the README |
| LACP and spanning tree | `screenshots/05-show-etherchannel-summary.png`, `06-show-spanning-tree-vlan10.png` | The screenshot shows `Po1(SU)` with `Fa0/23(P)` and `Fa0/24(P)`; SW-A is shown as the VLAN 10 root |
| Router-on-a-stick and routes | `screenshots/07-show-ip-interface-brief.png`, `08-show-ip-route.png` | Normal-state interface and route checks, as described by the README |
| Cross-VLAN connectivity | `screenshots/09-ping-test.png` | FMS-PC pings `10.10.30.11` (HUD-BK in VLAN 30). The first attempt shows one timeout; the second shows 4/4 replies. This demonstrates cross-VLAN reachability in the shown state, not traffic isolation. |
| HTTP and port security | `screenshots/11-engine-telemetry-web.png`, `12-port-security.png` | The README describes the normal-state HTTP page and a port-security status check |

These are existing project artifacts, not results independently reproduced for this review.

## Boundaries and gaps to resolve

- The previously documented cabling shows `R1 Gig0/0` connected only to `SW-A`; `SW-B` reaches the router through `Po1`. No independent `SW-B`-to-router path is documented. The current screenshots therefore do not establish gateway, whole-channel, or whole-switch failover.
- The two Po1 member links are one LACP bundle. Test a single-member failure separately from losing the entire bundle; they are different cases.
- An earlier README described the VLANs as isolated, while the committed ping screenshot shows successful routing from VLAN 10 to a VLAN 30 host. VLANs provide Layer-2 segmentation, but no intended allow/deny policy or ACL negative test is documented. If security isolation is a goal, define the allowed flows and test both permitted and blocked traffic before describing it as enforced.
- The repository has no automated tests or captured failure-path outcomes; the `.pkt` file is the lab itself, so these checks need Packet Tracer.

## Safe manual test matrix

**Before testing:** make a separate copy of `AeroNet Dual-Fabric.pkt`, note the Packet Tracer version, and change only the copy. Capture the command output and ping result before and after each single change. Restore each interface with `no shutdown` before starting the next case.

| Case | Action | Expected behavior to verify (not yet run) |
| --- | --- | --- |
| Baseline | On SW-A run `show etherchannel summary` and `show spanning-tree vlan 10`; on R1 run `show ip interface brief` and `show ip route`. From FMS-PC ping `10.10.30.11`. | Compare with the committed normal-state screenshots. Repeat the ping after the initial attempt and record the final packet-loss result. |
| One LACP member down | On SW-A, shut `Fa0/23` only; check `show etherchannel summary` and repeat the ping. Then restore `Fa0/23`. | Confirm whether `Po1` stays up using `Fa0/24`, and whether cross-VLAN reachability returns/remains after convergence. |
| Whole inter-switch bundle down | On SW-A, shut both `Fa0/23` and `Fa0/24`; test from an SW-B host. Restore both ports. | The documented topology has no other SW-B-to-SW-A path, so expect SW-B hosts to lose their path to the router. Confirm this in Packet Tracer; do not describe it as successful failover. |
| Router-to-SW-A link down | On R1, shut `Gig0/0`; test a gateway/inter-VLAN ping, then restore the interface. | The documented topology has no second gateway uplink, so expect routed reachability to fail. Confirm and record the exact scope of the outage. |
| Inter-VLAN policy | From VLAN 10 and VLAN 30 hosts, test only after writing down which flows should be allowed or denied. | Record both positive and negative results. Do not call the VLANs security-isolated unless the intended blocked flows are actually blocked. |

Example for the single-member case on SW-A:

```text
enable
configure terminal
interface FastEthernet0/23
shutdown
end
show etherchannel summary
```

Restore it before continuing:

```text
configure terminal
interface FastEthernet0/23
no shutdown
end
```

For the router-link case, use `interface GigabitEthernet0/0` on R1 and restore it with `no shutdown` after recording the result. Do not save a changed topology over the original project file.
