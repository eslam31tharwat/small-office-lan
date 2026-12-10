# Small Office LAN — Cisco Packet Tracer

A small office network built in Cisco Packet Tracer: 3 departments, each isolated in its own VLAN, with inter-VLAN routing through a router-on-a-stick setup.

## Topology
- 1 × Router (2911) — router-on-a-stick, trunk link to the switch
- 1 × Switch (2960)
- 6 × PCs (2 per department) + 1 × Server

## VLANs & Addressing
| VLAN | Department | Network | Gateway |
|------|-----------|---------|---------|
| 10 | HR | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Finance | 192.168.20.0/24 | 192.168.20.1 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 |

- PC0: 192.168.10.10 | PC1: 192.168.20.10 | PC2: 192.168.10.11
- PC3: 192.168.20.11 | PC4: 192.168.30.10 | PC5: 192.168.30.11
- Server0: 192.168.10.100

## What was configured
- VLANs 10/20/30 on the switch with access ports per department
- Trunk port (Fa0/3) between switch and router
- Router sub-interfaces Gi0/0.10, Gi0/0.20, Gi0/0.30 with 802.1Q encapsulation
- Static IP addressing on all hosts

## Verification
Successful ping tests between all VLANs (e.g. PC0 in VLAN 10 → PC1 in VLAN 20 → PC4 in VLAN 30), confirming inter-VLAN routing works.

## Files
- `first_project.pkt` — open it in Cisco Packet Tracer to explore the topology.
