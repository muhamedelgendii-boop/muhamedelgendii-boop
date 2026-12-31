# ACL Testing & Verification

## Test 1: HTTP Access
- Source: Guest VLAN (192.168.50.0/24)
- Destination: Web Server (192.168.40.10)
- Protocol: HTTP (TCP Port 80)
- Expected Result: Allowed

## Test 2: Access to Other Servers
- Source: Guest VLAN
- Destination: Servers VLAN
- Expected Result: Denied

## Test 3: Other Network Traffic
- Expected Result: Permitted according to ACL rules

## Verification Commands

```cisco
show access-lists
show ip interface g0/0.50
show running-config
