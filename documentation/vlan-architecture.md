# VLAN Architecture – Law Firm Network

## 1. Overview

The network uses VLAN segmentation to separate departments and network services. This improves network organization, reduces unnecessary broadcast traffic, and provides a foundation for access control.

## 2. VLAN Design

| VLAN ID | VLAN Name | Purpose |
|---|---|---|
| 10 | Attorney | Attorney workstations |
| 20 | Paralegal | Paralegal workstations |
| 30 | Reception | Reception workstation |
| 40 | Printer | Shared printer |
| 50 | Guest_Wifi | Guest wireless access |
| 60 | Voice | IP telephony |
| 99 | Management | Network device management |

## 3. Inter-VLAN Routing

The multilayer switch performs inter-VLAN routing using Switch Virtual Interfaces (SVIs).

The configured default gateways are:

- VLAN 10: 192.168.10.1
- VLAN 20: 192.168.20.1
- VLAN 30: 192.168.30.1
- VLAN 40: 192.168.40.1
- VLAN 50: 192.168.50.1
- VLAN 60: 192.168.60.1
- VLAN 99: 192.168.99.1

## 4. Trunking

The access switch connects to the multilayer switch through an IEEE 802.1Q trunk.

Allowed VLANs:

10, 20, 30, 40, 50, 60, 99

## 5. Guest Network Security

An extended ACL named GUEST_RESTRICTION is applied inbound on VLAN 50.

Configured policy:

- Deny traffic from 192.168.50.0/24 to 192.168.0.0/16.
- Permit other IP traffic from 192.168.50.0/24.

This is intended to prevent guest devices from accessing internal law firm networks while allowing access to external networks.

## 6. Voice Network

VLAN 60 is dedicated to IP phones.

The access switch assigns Voice VLAN 60 to the user-facing ports that connect IP phones.

EDGE-ROUTER provides Cisco telephony services with directory numbers 1001–1005.

## 7. Management Network

VLAN 99 is reserved for network device management.

The access switch management address is 192.168.99.2/24, with gateway 192.168.99.1.
