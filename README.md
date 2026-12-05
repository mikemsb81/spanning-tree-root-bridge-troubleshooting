# Spanning Tree Root Bridge Troubleshooting

Cisco Packet Tracer lab by Michael Bessard.

## Overview

Verified the initial spanning tree for VLANs 10 and 20, configured an intended root and backup switch, and simulated a priority mistake that made SW2 the root for VLAN 10. Diagnosed the change using Root ID, Bridge ID, and port roles, then restored SW1 as root for both VLANs. Confirmed the LACP EtherChannel and host connectivity after recovery.

The unintended election did not cause a connectivity failure in the observed tests. This lab demonstrates why successful pings alone do not confirm the intended spanning-tree design.

## Lab file

[Open the Packet Tracer lab](spanning-tree-root-bridge-troubleshooting.pkt).

The lab was saved as a separate copy of the completed LACP EtherChannel lab.

## Topology and scope

| Connection | Purpose |
|---|---|
| SW1 Fa0/23 to SW2 Fa0/23 | First member of LACP Port-channel 1 |
| SW1 Fa0/24 to SW2 Fa0/24 | Second member of LACP Port-channel 1 |
| Port-channel 1 | Layer 2 trunk carrying VLANs 10 and 20 |
| SW1 Gi0/2 to R1 Gi0/0 | Router-on-a-stick trunk for VLAN gateways |
| PC1 on SW1 Fa0/1 | VLAN 10 test source |
| PC3 on SW2 Fa0/1 | VLAN 10 destination, 192.168.10.13 |
| R1 VLAN 10 gateway | 192.168.10.1 |

The original SW1-to-SW2 Gi0/1 trunk remained administratively shut down from the preceding lab. STP saw the two EtherChannel members as one logical Po1 interface. There was no additional active redundant interswitch path in this exercise, so no alternate-port blocking or alternate-path failover was demonstrated.

Inherited DHCP snooping configuration was outside this exercise: it remained disabled on SW2 following the previous lab's workaround. This exercise changed STP priorities, not DHCP settings.

## 1. Establish the default baseline

On both switches:

```text
enable
show spanning-tree vlan 10
show spanning-tree vlan 20
```

| Switch | Bridge MAC address | Base priority | Initial result |
|---|---|---:|---|
| SW1 | 0060.2F47.43EB | 32768 | Root for VLANs 10 and 20 |
| SW2 | 00E0.F7CA.1C46 | 32768 | Po1 is Root FWD for both VLANs |

Both switches had equal base priorities. SW1 won the election because its bridge MAC address was lower. On SW1, the output stated `This bridge is the root`. On SW2, Root ID identified SW1, and the root path used Po1 with cost 12.

The displayed bridge priority includes the VLAN ID:

| VLAN | Calculation | Displayed default priority |
|---|---|---:|
| 10 | 32768 + 10 | 32778 |
| 20 | 32768 + 20 | 32788 |

## 2. Configure the intended root placement

On SW1:

```text
configure terminal
spanning-tree vlan 10,20 priority 24576
end
```

On SW2:

```text
configure terminal
spanning-tree vlan 10,20 priority 28672
end
```

Verify on both switches:

```text
show spanning-tree vlan 10
show spanning-tree vlan 20
```

| VLAN | SW1 displayed priority | SW2 displayed priority | Root |
|---|---:|---:|---|
| 10 | 24586 | 28682 | SW1 |
| 20 | 24596 | 28692 | SW1 |

Lower bridge priority wins. SW1 now won because of its configured priority, rather than relying on a MAC-address tie-breaker. SW2's higher priority established the intended backup preference among these two switches; a root-switch outage was not tested.

## 3. Introduce an unintended VLAN 10 root election

On SW2 only:

```text
configure terminal
spanning-tree vlan 10 priority 4096
end
```

Verify on both switches:

```text
show spanning-tree vlan 10
show spanning-tree vlan 20
```

| VLAN | Root switch | Root displayed priority | SW1 Po1 role | SW2 Po1 role |
|---|---|---:|---|---|
| 10 | SW2 | 4106 | Root FWD | Desg FWD |
| 20 | SW1 | 24596 | Desg FWD | Root FWD |

For VLAN 10, both switches identified root MAC `00E0.F7CA.1C46`. SW2 displayed `This bridge is the root`, while SW1 selected Po1 as its root port with cost 12. VLAN 20 continued to identify SW1 as root.

The cause was SW2's VLAN 10 base priority of 4096, which was lower than SW1's 24576. The change affected VLAN 10 only, demonstrating separate spanning-tree elections for each VLAN.

## 4. Check connectivity during the unintended election

From PC1:

```text
ping 192.168.10.13
ping 192.168.10.1
```

| Destination | Purpose | Observed result |
|---|---|---|
| 192.168.10.13 | Reach PC3 across the interswitch EtherChannel | 4 sent, 4 received, 0% loss |
| 192.168.10.1 | Reach the VLAN 10 gateway | 4 sent, 4 received, 0% loss |

Both tests succeeded after the election changed. The fault was a departure from the intended root placement, not an observed connectivity outage. These pings were not continuous across the election, so they do not measure packet loss or convergence time during the transition.

## 5. Restore the intended root

On SW2:

```text
configure terminal
spanning-tree vlan 10 priority 28672
end
```

On both switches:

```text
show spanning-tree vlan 10
show spanning-tree vlan 20
```

Recovery outputs confirmed:

- SW1 was root for both VLANs, with displayed priorities 24586 and 24596.
- Both switches identified root MAC `0060.2F47.43EB` for VLANs 10 and 20.
- SW2's displayed bridge priorities returned to 28682 and 28692.
- SW2's Po1 was Root FWD with root path cost 12 for both VLANs.
- SW1's Po1 was Desg FWD for both VLANs.

## 6. Verify the EtherChannel and connectivity

On both switches:

```text
show etherchannel summary
```

Both showed:

```text
Group  Port-channel  Protocol  Ports
1      Po1(SU)       LACP      Fa0/23(P) Fa0/24(P)
```

`S` indicates a Layer 2 port-channel, `U` indicates it is in use, and `P` indicates each physical port is bundled in the channel.

From PC1:

```text
ping 192.168.10.13
ping 192.168.10.1
```

Both destinations again returned 4 of 4 replies with 0% loss.

## 7. Save the recovered configuration

On both switches:

```text
copy running-config startup-config
```

Accept the destination filename, then save the Packet Tracer project with Ctrl+S. Saving was confirmed after recovery. A reload and post-reload verification were not performed.

## Evidence

| Screenshot | Evidence |
|---|---|
| [01 - SW1 default baseline](01-sw1-default-root-baseline.png) | SW1 is root for both VLANs at default priority |
| [02 - SW2 default baseline](02-sw2-default-root-baseline.png) | SW2 reaches SW1 through Po1 |
| [03 - SW1 configured priority](03-sw1-configured-root-priority.png) | SW1 base priority 24576 |
| [04 - SW2 backup priority](04-sw2-configured-backup-priority.png) | SW2 base priority 28672 |
| [05 - SW1 unintended election](05-sw1-unintended-root-election.png) | SW1 uses SW2 as VLAN 10 root |
| [06 - SW2 unintended election](06-sw2-unintended-root-election.png) | SW2 becomes root for VLAN 10 only |
| [07 - Connectivity during root change](07-connectivity-during-root-change.png) | PC3 and gateway pings succeed despite unintended root |
| [08 - SW1 root restored](08-sw1-root-restored.png) | SW1 is root for both VLANs again |
| [09 - SW2 root path restored](09-sw2-root-path-restored.png) | SW2 uses Po1 toward SW1 for both VLANs |
| [10 - SW1 EtherChannel verified](10-sw1-etherchannel-verified.png) | Po1(SU), both members bundled |
| [11 - SW2 EtherChannel verified](11-sw2-etherchannel-verified.png) | Po1(SU), both members bundled |
| [12 - Recovery connectivity](12-recovery-connectivity-verified.png) | Both final ping tests return 4/4 replies |

## Lessons learned

- Verify the elected root against the intended design, even when users can still communicate.
- Compare Root ID with the local Bridge ID to determine whether a switch is root.
- A lower priority takes precedence over the MAC-address tie-breaker.
- Include the VLAN ID when interpreting displayed bridge priorities.
- Root and designated port roles can change independently for each VLAN.
- STP operates on the logical EtherChannel interface, while the member ports remain bundled through LACP.

This exercise did not test root-switch failure, Root Guard, a rogue third switch, redundant-path blocking, throughput, inter-VLAN connectivity, or transition convergence timing.
