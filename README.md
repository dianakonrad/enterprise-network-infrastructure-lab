# Enterprise Network Infrastructure Lab

A hands-on project focused on designing and configuring a multi-site enterprise network for a headquarters office and a remote darkstore.

The project demonstrates network segmentation, VLANs, inter-VLAN routing, DHCP, NAT/PAT, static NAT, WAN connectivity, server infrastructure, and network validation.

> **Project type:** Educational network infrastructure lab  
> **Environment:** Cisco Packet Tracer

## Network Topology

![Enterprise Network Topology](topology/enterprise-network-topology.png)

The complete Cisco Packet Tracer project file is available in the [`topology`](topology/) directory.

## Project Overview

The infrastructure consists of two locations:

- **HQ** — headquarters with IT and Management departments and core server infrastructure.
- **Darkstore** — remote office with Logistics and Storage departments, local servers, and a separate goods shipping area.

The locations are connected through a dedicated WAN link. Internal users can access company services, communicate between locations, and access the internet through NAT.

## Implemented Features

- VLAN segmentation for departments and server networks.
- Access port configuration for end devices.
- 802.1Q trunk configuration between network devices.
- Restricted allowed VLANs on trunk links.
- Inter-VLAN routing using router subinterfaces.
- DHCP address allocation for user networks.
- Static IP addressing for servers.
- Static routing between HQ and Darkstore through a dedicated WAN link.
- NAT/PAT for internet access from internal VLANs.
- Static NAT for publishing the internal web server through TCP port `8080`.
- End-to-end connectivity testing with ping.
- Routing table and NAT translation verification.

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

- HQ connects to the ISP through `55.55.55.101/30`.
- Darkstore connects to the ISP through `55.55.55.105/30`.
- Internal traffic between HQ and Darkstore is routed through a dedicated WAN link.
- NAT/PAT provides internet access for internal VLANs.
- The HQ web server `10.10.5.60` is published externally through TCP port `8080`.

## Security and Segmentation

The network is divided into separate VLANs by department and server role. This reduces broadcast domains and improves traffic isolation.

Server networks are separated from user networks. Trunk links allow only the VLANs required by each connection. External access to the internal web server is limited to the configured static NAT rule.

## Validation Evidence

The [`evidence`](evidence/) directory contains screenshots proving:

- Same-VLAN connectivity.
- Inter-VLAN routing.
- DHCP address assignment.
- Routing table operation.
- NAT/PAT internet access.
- NAT statistics and translations.
- External access to the web server through TCP port `8080`.
- End-to-end connectivity between HQ and Darkstore over WAN.

## Device Configurations

The [`configs`](configs/) directory contains the running configurations of the routers and switches used in the project:

- R-HQ
- R-Darkstore
- WAN
- ISP
- SW1-HQ
- SW2-HQ
- SW1-Darkstore
- SW2-Darkstore
- SW3-Darkstore

The configurations demonstrate VLANs, trunking, DHCP, router subinterfaces, static routing, NAT/PAT, static NAT, and WAN connectivity.

## Repository Structure

```text
├── README.md
├── topology/
│   ├── enterprise-network-topology.png
│   ├── enterprise-network-lab.pkt
│   └── README.md
├── configs/
│   ├── R-HQ-running-config.txt
│   ├── R-Darkstore-running-config.txt
│   ├── WAN-running-config.txt
│   ├── ISP-running-config.txt
│   ├── SW1-HQ-running-config.txt
│   ├── SW2-HQ-running-config.txt
│   ├── SW1-Darkstore-running-config.txt
│   ├── SW2-Darkstore-running-config.txt
│   └── SW3-Darkstore-running-config.txt
└── evidence/
    ├── 01-vlan-connectivity-logistics.png
    ├── 02-vlan-connectivity-it.png
    ├── 03-inter-vlan-routing-darkstore.png
    ├── 04-inter-vlan-routing-hq.png
    ├── 05-dhcp-darkstore.png
    ├── 06-dhcp-hq.png
    ├── 07-routing-table-r-darkstore.png
    ├── 08-routing-table-r-hq.png
    ├── 09-nat-darkstore.png
    ├── 10-nat-hq.png
    ├── 11a-dnat-external-access.png
    ├── 11b-dnat-translations.png
    ├── 12-wan-end-to-end-connectivity.png
    └── README.md
