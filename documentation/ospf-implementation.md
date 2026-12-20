# OSPF Implementation

## 1. Overview

OSPFv2 was implemented across six Cisco IOSv routers using a multi-area architecture.

The network consists of three OSPF areas:

- Area 0 – Backbone
- Area 10 – Branch network
- Area 20 – Remote network

The implementation provides dynamic route exchange, inter-area communication, route summarization, and OSPF adjacency security.

## 2. Router ID Assignment

Each router was assigned a unique OSPF Router ID.

| Router | Router ID |
|---|---|
| R1 | 1.1.1.1 |
| R2 | 4.4.4.4 |
| R3 | 2.2.2.2 |
| R4 | 3.3.3.3 |
| R5 | 5.5.5.5 |
| R6 | 6.6.6.6 |

## 3. OSPF Area Membership

| Router | Connected OSPF Areas | Role |
|---|---|---|
| R1 | Area 0 | Internal Router |
| R2 | Area 10 | Internal Router |
| R3 | Area 0, Area 10 | ABR |
| R4 | Area 0, Area 20 | ABR |
| R5 | Area 20 | Internal Router |
| R6 | Area 20 | Internal Router |

## 4. OSPF Neighbor Establishment

OSPF neighbor relationships were established over the router-to-router links.

Neighbor adjacency formation was verified using:

```cisco
show ip ospf neighbor
```

The expected FULL state was confirmed on the configured adjacencies.

## 5. Inter-Area Route Summarization

Route summarization was implemented on R3 for the Area 10 LAN networks.

Configuration:

```cisco
router ospf 1
 area 10 range 172.16.32.0 255.255.252.0
```

This allows R3 to advertise the summarized network 172.16.32.0/22 into Area 0 instead of advertising the three individual /24 LAN networks.

## 6. OSPF MD5 Authentication

MD5 message-digest authentication was configured on all five router-to-router links.

Example configuration:

```cisco
interface GigabitEthernet0/0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 network123
```

The authentication key ID and key value were configured consistently on both ends of each link.

OSPF neighbor relationships remained established after authentication was enabled.

## 7. Passive Interface Configuration

Passive interfaces were configured on R2 to prevent OSPF Hello packets from being sent toward LAN segments.

Configuration:

```cisco
router ospf 1
 passive-interface default
 no passive-interface GigabitEthernet0/0
```

This allows R2 to maintain its OSPF adjacency with R3 while advertising its LAN networks without forming unnecessary neighbor relationships on LAN interfaces.

## 8. Verification Commands

The following commands were used during implementation and verification:

```cisco
show ip ospf neighbor
show ip route ospf
show ip ospf database
show ip ospf interface
show ip protocols
show running-config
```

## 9. Implementation Outcome

The implementation successfully demonstrated:

- Multi-area OSPF operation.
- OSPF neighbor adjacency formation.
- Inter-area route exchange.
- Route summarization.
- MD5 authentication.
- Passive interface configuration.

