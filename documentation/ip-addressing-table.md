# IP Addressing Plan – Law Firm Network

## 1. Internal VLAN Addressing

| VLAN ID | Department / Purpose | Network Address | Default Gateway |
|---|---|---|---|
| 10 | Attorney | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Paralegal | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Reception | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Printer | 192.168.40.0/24 | 192.168.40.1 |
| 50 | Guest Wi-Fi | 192.168.50.0/24 | 192.168.50.1 |
| 60 | Voice | 192.168.60.0/24 | 192.168.60.1 |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 |

## 2. Network Infrastructure Addressing

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| EDGE-ROUTER | Fa0/0 | 203.0.113.2 | 255.255.255.252 |
| EDGE-ROUTER | Fa0/1 | 10.0.0.1 | 255.255.255.252 |
| Multilayer Switch | Gi0/1 | 10.0.0.2 | 255.255.255.252 |
| Access Switch | VLAN 99 | 192.168.99.2 | 255.255.255.0 |
| ISP-Router | Gi0/0 | 203.0.113.1 | 255.255.255.252 |
| ISP-Router | Gi0/1 | 198.51.100.1 | 255.255.255.0 |
| Public Web Server | Fa0 | 198.51.100.10 | 255.255.255.0 |

## 3. Routing and NAT

- Inter-VLAN routing is performed by the multilayer switch.
- EDGE-ROUTER provides WAN connectivity.
- NAT overload (PAT) translates internal network addresses to the WAN interface address.
- EDGE-ROUTER uses 203.0.113.1 as its default next hop.
- ISP-Router has a static route to 192.168.0.0/16 through 203.0.113.2.

## 4. Notes

- The public IP ranges used in this Packet Tracer project are documentation ranges for lab simulations.
- VLAN gateways are configured on the multilayer switch.
- Printer addressing should be verified against the actual Packet Tracer configuration.
- The public web server uses a static IP address.
