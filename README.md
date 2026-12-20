# OSPF Multi-Area Network Design and Implementation

## 1. Project Overview

This project demonstrates the design, configuration, and implementation of a multi-area Open Shortest Path First (OSPF) network using Cisco IOSv routers in GNS3.

The network consists of six routers distributed across three OSPF areas (Area 0, Area 10, and Area 20). It demonstrates how OSPF supports scalable routing through hierarchical network design and route summarization.

## 2. Project Objectives

- Design and implement a multi-area OSPF network.
- Configure OSPF neighbor relationships.
- Implement OSPF MD5 authentication.
- Configure passive interfaces.
- Implement inter-area route summarization.
- Verify routing information and end-to-end connectivity.
- Document configurations and testing results.

## 3. Network Architecture
![OSPF Multi-Area Network Topology](topology/ospf-multi-area-topology.png)

The topology consists of six routers:

- R1 – Core router
- R2 – Area 10 router
- R3 – Area 0 / Area 10 ABR
- R4 – Area 0 / Area 20 ABR
- R5 – Area 20 router
- R6 – Area 20 router

### OSPF Area Distribution

- Area 0 – Backbone area
- Area 10 – Connected through R3
- Area 20 – Connected through R4

## 4. Technologies and Tools

- GNS3
- Cisco IOSv Routers
- OSPF
- MD5 Authentication
- Route Summarization
- Passive Interface Configuration
- IPv4 Addressing and Subnetting

## 5. Key Implementations

### OSPF Multi-Area Routing
Configured three OSPF areas to demonstrate hierarchical routing.

### OSPF Authentication
Implemented MD5 authentication on router-to-router OSPF links to authenticate routing protocol communication.

### Passive Interfaces
Configured passive interfaces to prevent unnecessary OSPF neighbor formation on LAN-facing interfaces.

### Route Summarization
Configured inter-area route summarization on the Area 10 ABR to advertise multiple LAN networks as a summarized route.

## 6. Verification and Testing

The following tests were performed:

- OSPF neighbor adjacency verification.
- OSPF routing table inspection.
- MD5 authentication verification.
- Passive interface verification.
- Route summarization verification.
- End-to-end connectivity testing.

Screenshots and command outputs are available in the `evidence/` directory.

## 7. Repository Structure

- `public-configurations/` – Sanitized router configurations.
- `documentation/` – Network design, addressing plan, implementation, and test results.
- `evidence/command-outputs/` – Saved command outputs.
- `evidence/screenshots/` – Screenshots showing implementation and verification.
- `topology/` – Network topology documentation.

## 8. Learning Outcomes

This project provided practical experience in:

- Enterprise network design.
- OSPF multi-area implementation.
- Routing protocol security.
- Network troubleshooting.
- Route summarization.
- Technical documentation and configuration management.

## 9. Author

Telecommunication Engineering Portfolio Project

**Project:** OSPF Multi-Area Network Design and Implementation
