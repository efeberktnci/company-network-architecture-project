# Company Network Architecture Project

![Project Type](https://img.shields.io/badge/Project-Cisco%20Packet%20Tracer-blue)
![Focus](https://img.shields.io/badge/Focus-Network%20Architecture-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Overview

This repository contains my Cisco Packet Tracer final network project for the Network Technologies course.

The project represents a segmented network design for a small school environment. The network was designed, configured, and tested in Cisco Packet Tracer with multiple subnets, routers, switches, end devices, and centralized network services.

The goal of the project was to build a realistic small-scale school network that supports communication between different departments while keeping the network organized through segmentation and subnetting.

## Project Scenario

The designed network represents a small educational environment with separate network areas for:

- Classroom 1
- Classroom 2
- Laboratory
- Principal’s Office

Each area is placed in its own subnet. The network uses multiple routers and switches to connect these segments through a central routing structure.

A centralized server provides key services across the network:

- DHCP
- DNS
- HTTP

Connectivity between different subnets was tested using ping and routing verification commands.

## Main Features

- Segmented school network design
- Multiple subnet architecture
- Cisco Packet Tracer implementation
- Router and switch configuration
- IP addressing plan
- Centralized DHCP, DNS, and HTTP services
- Inter-subnet communication
- Connectivity testing with ping
- Routing verification
- Final PDF report with screenshots and explanations
- Packet Tracer `.pkt` project file included

## Network Design Summary

The network is divided into four main subnets:

| Network Area | Purpose |
|---|---|
| Classroom 1 | Student classroom network |
| Classroom 2 | Student classroom network |
| Laboratory | Lab environment with more devices |
| Principal’s Office | Administrative network |

The project uses private IP addressing and subnetting to separate traffic between the different areas. A central router connects the subnet routers and allows controlled communication between all network segments.

## Services Configured

The project includes a dedicated server configured for:

### DHCP

Used to automatically assign IP addresses to devices in the network.

### DNS

Used to provide domain name resolution inside the simulated network.

### HTTP

Used to provide basic web access through the internal server.

## Devices Used

The project includes:

- Cisco 2911 routers
- Cisco 2960 switches
- Central server
- End-user PCs
- Multiple subnet routers
- Cisco Packet Tracer network links

## Files

| File | Description |
|---|---|
| [`report/Tanci_E_2.pdf`](report/Tanci_E_2.pdf) | Full project report with addressing plan, topology, configurations, tests, and conclusions |
| [`packet-tracer/Project.pkt`](packet-tracer/Project.pkt) | Cisco Packet Tracer project file |

## Logical Network Diagram

If available, the logical topology diagram is included below:

![Logical Network Diagram](assets/logical-network-diagram.png)

## What I Learned

Through this project, I practiced:

- Designing a segmented network architecture
- Planning IP addressing and subnetting
- Configuring routers and switches
- Setting up basic network services
- Testing connectivity between subnets
- Understanding routing between network segments
- Documenting a technical network project clearly

## Tools Used

- Cisco Packet Tracer
- Cisco routers and switches
- DHCP, DNS, HTTP services
- Windows command-line testing tools such as `ping` and `ipconfig`

## Project Status

Completed.

The network was designed, configured, and tested successfully in Cisco Packet Tracer.
