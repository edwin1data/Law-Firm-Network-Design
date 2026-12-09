# Enterprise Law Firm Network Design

A simulated enterprise network designed and implemented for a law firm using Cisco Packet Tracer. The project demonstrates departmental network segmentation, inter-VLAN routing, voice networking, guest Wi-Fi isolation, WAN connectivity, NAT/PAT, and access to a public web server.

## Project Overview

The network is designed to support different departments within a law firm while separating internal users, voice devices, printers, and guest wireless clients.

The implementation uses a multilayer switch for inter-VLAN routing, an access switch for endpoint connectivity, and an edge router for WAN connectivity and NAT/PAT.

## Network Topology

![Law Firm Network Topology](screenshots/lawfirm-topology.png)

## Technologies and Concepts

- Cisco Packet Tracer
- VLAN configuration
- Inter-VLAN routing using SVIs
- IEEE 802.1Q trunking
- DHCP
- Voice VLAN and IP telephony
- Spanning Tree Protocol (PVST)
- Access Control Lists (ACLs)
- Static routing
- Network Address Translation (NAT/PAT)
- Guest network segmentation
- WAN connectivity
- HTTP server access

## VLAN Architecture

| VLAN ID | VLAN Name | Purpose |
|---|---|---|
| 10 | Attorney | Attorney workstations |
| 20 | Paralegal | Paralegal workstations |
| 30 | Reception | Reception workstation |
| 40 | Printer | Shared printer |
| 50 | Guest_Wifi | Guest wireless clients |
| 60 | Voice | IP phones |
| 99 | Management | Network device management |

## Network Architecture

### Switching and Routing

- Multilayer switching provides inter-VLAN routing.
- Departmental networks are separated using VLANs.
- An IEEE 802.1Q trunk carries the configured VLANs between switches.
- The edge router provides connectivity to the simulated ISP network.

### DHCP

DHCP is used to assign IP addressing information to client devices.

### Voice Networking

- A dedicated Voice VLAN (VLAN 60) is configured.
- Cisco telephony services are configured on the edge router.
- Five directory numbers are configured: 1001–1005.

### Guest Network Security

An extended ACL named `GUEST_RESTRICTION` is configured to restrict guest network access to internal networks.

### WAN and NAT/PAT

- Static routing connects the internal network to the ISP.
- NAT overload translates internal addresses for external connectivity.
- A simulated public web server is used to test external HTTP access.

## Testing and Verification

The following functions were tested in Cisco Packet Tracer:

| Test | Result |
|---|---|
| VLAN configuration | Verified |
| Trunk configuration | Verified |
| DHCP assignment | Successful |
| Inter-VLAN gateway connectivity | Successful |
| Printer connectivity | Successful |
| IP phone registration and calling | Successful |
| NAT/PAT translations | Verified |
| Public web server HTTP access | Successful |
| WAN connectivity | Successful |

## Screenshots

The `screenshots/` directory contains evidence of:

- Complete network topology
- DHCP configuration
- VLAN configuration
- Trunk configuration
- Inter-VLAN connectivity
- NAT translations
- Printer connectivity
- Public web server access

## Project Files

| Directory | Contents |
|---|---|
| `topology/` | Cisco Packet Tracer project file |
| `configurations/` | Router and switch configurations |
| `documentation/` | IP addressing, VLAN architecture and network testing documentation |
| `screenshots/` | Network topology and verification screenshots |

## How to Explore

1. Clone or download this repository.
2. Open the `.pkt` file using Cisco Packet Tracer.
3. Inspect the network topology.
4. Open individual router and switch devices to examine their configurations.
5. Reproduce the connectivity and verification tests.

## Learning Outcomes

Through this project, I practised:

- Designing a segmented enterprise network.
- Configuring VLANs and trunk links.
- Implementing inter-VLAN routing.
- Configuring DHCP and IP telephony.
- Implementing guest network access restrictions.
- Configuring static routing and NAT/PAT.
- Testing network connectivity and troubleshooting.

## Tools Used

**Cisco Packet Tracer**

---

*This is a simulated enterprise network created for networking practice and portfolio development.*
