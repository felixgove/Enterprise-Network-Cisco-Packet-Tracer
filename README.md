
# Enterprise Network Design – Cisco Packet Tracer

![Network Project](screenshots/network-topology.png)

## Project Overview

This project presents the design, configuration and simulation of an enterprise computer network using Cisco Packet Tracer.

The network connects four departments through VLAN segmentation, inter-VLAN routing and centralized network services.

## Network Architecture

The network is divided into four VLANs:

| VLAN | Department | Network | Default Gateway |
|---|---|---|---|
| 10 | Administration | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Finance | 192.168.20.0/24 | 192.168.20.1 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Servers | 192.168.40.0/24 | 192.168.40.1 |

## Technologies and Services

- Cisco Packet Tracer
- VLAN segmentation
- IEEE 802.1Q trunking
- Router-on-a-Stick
- Inter-VLAN routing
- DHCP with four address pools
- Centralized DNS service
- IP addressing and subnetting
- ICMP connectivity testing
- Simple PDU simulation

## Network Configuration

The network consists of one Cisco router, two switches, client computers and a centralized server.

The router uses subinterfaces to provide communication between VLANs. The central server provides DHCP and DNS services.

## Testing and Verification

The following tests were performed:

- DHCP address assignment
- Default gateway connectivity
- Communication between different VLANs
- DNS name resolution
- Ping tests between computers
- Simple PDU simulation

The tests confirmed successful communication between the tested network devices and departments.

## Project Files

The Cisco Packet Tracer simulation file (`.pkt`) is included in this repository.

## Author

**Félix Francisco Gove**

Electronics and Telecommunications Engineering Student

School of Nautical Sciences – ESCEN
