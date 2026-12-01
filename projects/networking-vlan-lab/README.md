
# Networking VLAN Lab

## Overview
A hands-on Cisco Packet Tracer lab focused on network segmentation using VLANs and 802.1Q trunking.

## Objectives
- Create VLANs for HR, Sales, and IT.
- Assign switch ports to the correct VLANs.
- Configure an 802.1Q trunk.
- Verify the switch configuration.

## VLAN and Port Plan

| VLAN | Department | Switch Port |
|---|---|---|
| 10 | HR | Fa0/2 |
| 20 | Sales | Fa0/3 |
| 30 | IT | Fa0/4 |

## Configuration
- Fa0/1: 802.1Q trunk.
- Native VLAN: 1.
- Allowed VLANs: 1–1005.
- Router connection: Gig0/2.

## Verification

```text
show vlan brief
show interfaces trunk
show running-config
```

## What I Practiced
- VLAN creation and segmentation.
- Access-port assignment.
- Trunk configuration.
- Native VLAN and allowed VLAN concepts.
- Configuration verification.

## Lab Environment
Cisco Packet Tracer.

## Notes
This is a learning lab. IP addressing, inter-VLAN routing, and connectivity results will be added after verification.
