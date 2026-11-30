# Enterprise Network Infrastructure Lab

A hands-on project focused on designing and configuring a multi-site enterprise network for a headquarters office and a remote dark store.

The project demonstrates network segmentation, routing, DHCP, NAT/PAT, static NAT, WAN connectivity, and server infrastructure configuration.

> **Project type:** Educational network infrastructure lab  
> **Environment:** Cisco Packet Tracer

## Network Topology

![Enterprise Network Topology](topology/enterprise-network-topology.png)

## Project Overview

The company infrastructure consists of two locations:

- **HQ** — headquarters with IT and Management departments, as well as core server infrastructure.
- **Darkstore** — a remote office with Logistics and Storage departments, two local servers, and a separate shipping area.

The locations are connected through a dedicated WAN link. Internal users can access company services, communicate between locations, and access the internet through NAT.

## Implemented Features

- VLAN segmentation for departments and server networks.
- Access port and 802.1Q trunk configuration.
- Restricted allowed VLANs on trunk links.
- Inter-VLAN routing using router subinterfaces.
- DHCP address allocation for user networks.
- Static IP addressing for servers.
- Static routing between HQ and Darkstore through a dedicated WAN link.
- NAT/PAT for internet access from internal VLANs.
- Static NAT to publish the internal web server on TCP port 8080.
- Network connectivity validation with ping, routing table checks, and NAT verification commands.

## VLAN and IP Addressing Plan

| VLAN | Network Name | Subnet | Default Gateway |
|---:|---|---|---|
| 10 | IT | 10.10.1.0/24 | 10.10.1.1 |
| 20 | Management | 10.10.2.0/24 | 10.10.2.1 |
| 30 | Logistics | 10.10.3.0/24 | 10.10.3.1 |
| 40 | Storage | 10.10.4.0/24 | 10.10.4.1 |
| 50 | HQ-Servers | 10.10.5.0/24 | 10.10.5.1 |
| 60 | DS-Servers | 10.10.6.0/24 | 10.10.6.1 |

Internal address space: `10.10.0.0/16`

## Server Infrastructure

### HQ

| Server | Purpose |
|---|---|
| DC | Active Directory / Domain Controller |
| DNS | Domain name resolution |
| Ansible | Configuration automation |
| Mail | Email service |
| Web | Internal web application |
| FS-HQ | File storage |

### Darkstore

| Server | Purpose |
|---|---|
| Portal | Internal business portal |
| FS-Darkstore | File storage |

## WAN and Internet Connectivity

- HQ is connected to the ISP using the public address `55.55.55.101/30`.
- Darkstore is connected to the ISP using the public address `55.55.55.105/30`.
- Internal traffic between HQ and Darkstore is routed through a dedicated WAN connection.
- NAT/PAT provides internet access for internal VLANs.
- The HQ web server at `10.10.5.60` is published externally through TCP port `8080`.

## Security and Segmentation

The network is segmented by department and server role using separate VLANs. This design reduces broadcast domains and helps control access between user groups and infrastructure services.

Server networks are separated from user VLANs. Trunk links allow only the VLANs required by connected devices. External access to the internal web service is limited to the configured static NAT rule.

## Validation

The following tests were completed:

- Connectivity between devices in the same VLAN.
- Inter-VLAN routing within each location.
- DHCP address assignment for user devices.
- Internet access from internal VLANs using NAT/PAT.
- External access to the published web server through TCP port `8080`.
- End-to-end connectivity between HQ and Darkstore across the WAN link.
- Routing table verification on HQ, Darkstore, WAN, and ISP routers.
- NAT translation and NAT statistics verification.

Detailed test results and screenshots are available in the [`evidence`](evidence/) directory.

## Repository Structure

```text
├── topology/     # Network topology image and Packet Tracer file
├── configs/      # Router and switch running configurations
├── docs/         # IP plan and segmentation documentation
└── evidence/     # Validation screenshots and test results
```

## Technologies

Cisco Packet Tracer · VLAN · 802.1Q Trunk · Router-on-a-Stick · TCP/IP · DHCP · DNS · Static Routing · NAT/PAT · Static NAT · WAN · Network Segmentation
