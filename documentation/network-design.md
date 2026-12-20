# OSPF Multi-Area Network Design

## 1. Project Overview

This project focuses on designing and implementing a multi-area Open Shortest Path First (OSPF) network using Cisco IOSv routers in GNS3.

The network consists of six routers distributed across three OSPF areas: Area 0, Area 10, and Area 20.

The primary objective is to demonstrate scalable OSPF network design, inter-area routing, route summarization, and OSPF security.

## 2. Project Objectives

- Design and implement a multi-area OSPF network.
- Establish OSPF neighbor relationships between routers.
- Configure Area Border Routers (ABRs).
- Implement inter-area route summarization.
- Secure OSPF adjacencies using MD5 authentication.
- Configure passive interfaces to prevent unnecessary OSPF neighbor formation.
- Verify end-to-end connectivity and routing operations.

## 3. Network Architecture

The network uses a hierarchical OSPF architecture with three areas.

### Area 0 – Backbone Area

Area 0 acts as the backbone of the OSPF network.

Routers:
- R1
- R3
- R4

### Area 10 – Branch Network

Area 10 connects to the backbone through R3.

Routers:
- R2
- R3 (ABR)

### Area 20 – Remote Network

Area 20 connects to the backbone through R4.

Routers:
- R4 (ABR)
- R5
- R6

## 4. Area Border Routers

Two Area Border Routers are implemented:

- R3 connects Area 0 and Area 10.
- R4 connects Area 0 and Area 20.

These routers facilitate inter-area routing and the advertisement of summarized routes.

## 5. Routing and Security Features

The following features are implemented:

- OSPF Process ID: 1
- OSPF Router IDs: Unique for all six routers.
- Route Summarization: Area 10 routes summarized as 172.16.32.0/22.
- OSPF Authentication: MD5 message-digest authentication.
- Passive Interfaces: Configured on R2 LAN-facing interfaces.
- Routing Protocol: OSPFv2.

## 6. Implementation Environment

- Network Simulator: GNS3
- Router Platform: Cisco IOSv
- Routing Protocol: OSPFv2
- Host Operating System: Linux Mint

## 7. Expected Outcomes

- Successful OSPF neighbor establishment.
- Correct intra-area and inter-area route learning.
- Successful route summarization.
- Secure OSPF adjacency formation.
- End-to-end connectivity between network segments.

