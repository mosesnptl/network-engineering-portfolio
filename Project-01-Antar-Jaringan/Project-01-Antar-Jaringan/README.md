# Project 01 - Antar Jaringan

## Project Overview
This project focuses on designing and implementing a computer network connecting four departments: Akademik (AKA), Administrasi (ADM), Laboratorium (LAB), and Infrastruktur (INF).

The network uses IPv4 addressing and VLSM subnetting based on the network block `10.20.0.0/22`.

## Objectives
- Understand IPv4 addressing and subnetting.
- Apply VLSM to allocate IP addresses efficiently.
- Configure routers and switches using Cisco Packet Tracer.
- Test connectivity between different networks.

## Tools
- Cisco Packet Tracer

## Network Design
The network consists of:
- 2 Routers
- 4 Switches
- 8 PCs
- 4 Departmental LANs

## IP Addressing Plan
| Department | Network        | Subnet Mask     | Gateway     |
| ---------- | -------------- | --------------- | ----------- |
| AKA        | 10.20.0.0/24   | 255.255.255.0   | 10.20.0.1   |
| ADM        | 10.20.1.0/25   | 255.255.255.128 | 10.20.1.1   |
| LAB        | 10.20.1.128/26 | 255.255.255.192 | 10.20.1.129 |
| INF        | 10.20.1.192/27 | 255.255.255.224 | 10.20.1.193 |

## Implementation
Network topology and device configurations are implemented using Cisco Packet Tracer.

## Testing
Connectivity testing will be documented using ping results between PCs and their respective gateways, as well as between different departments.

## Conclusion
This project provides practical experience in IPv4 addressing, VLSM subnetting, network design, and basic network configuration.

## Network Topology
![Network Topology](topology.png)
