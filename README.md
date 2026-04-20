# Enterprise Networking Labs

## Overview
This repository contains my hands-on enterprise networking labs, troubleshooting writeups, and SBA practice work.

## Included Work
- W10 Standard ACLs and OSPF
- W11 OSPF, NAT, Syslog, and NTP
- W12 Extended ACLs
- W12 ACL audit fixes
- W13 troubleshooting challenge
- Final SBA practice

## Skills Demonstrated
- Cisco IOS configuration
- OSPFv2
- Standard ACLs
- Extended ACLs
- NAT / PAT
- Syslog and NTP
- Network troubleshooting
- Audit and remediation
- TFTP submission workflow

## Repository Layout
- docs/labs
- docs/audit-and-challenge
- docs/sba-practice

## 🖧 Network Topology

The following topology was used across multiple Enterprise Networking labs and the final SBA. It represents a multi-segment network including CORE and EDGE routers, internal LANs, and a simulated remote network.

![SBA Network Topology](docs/images/SBA-Network-Topology.png)

### Key Design Highlights
- Multi-segment enterprise topology (PC LAN, VM LAN, Loopback LAN)
- Dynamic routing using OSPF
- NAT/PAT for external connectivity
- ACL-based traffic filtering and security enforcement
- Integration with external services (DNS, HTTP, TFTP)

