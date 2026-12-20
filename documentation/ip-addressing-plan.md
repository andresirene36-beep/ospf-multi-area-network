# IP Addressing Plan

## 1. Overview

This document describes the IPv4 addressing scheme used in the OSPF Multi-Area Network.

The network uses /30 subnets for point-to-point router links, /32 addresses for loopback interfaces, and /24 subnets for LAN segments.

## 2. Router Loopback Addresses

| Router | Interface | IP Address | OSPF Area |
|---|---|---|---|
| R1 | Loopback0 | 192.168.1.1/32 | Area 0 |
| R2 | Loopback0 | 192.168.2.2/32 | Area 10 |
| R3 | Loopback0 | 192.168.3.3/32 | Area 0 |
| R4 | Loopback0 | 192.168.4.4/32 | Area 0 |
| R5 | Loopback0 | 192.168.5.5/32 | Area 20 |
| R6 | Loopback0 | 192.168.6.6/32 | Area 20 |

## 3. Point-to-Point Link Addressing

| Link | Router Interface | IP Address | Subnet | OSPF Area |
|---|---|---|---|---|
| R1–R3 | R1 G0/0 | 10.0.0.1/30 | 10.0.0.0/30 | Area 0 |
| R1–R3 | R3 G0/0 | 10.0.0.2/30 | 10.0.0.0/30 | Area 0 |
| R1–R4 | R1 G0/1 | 10.0.0.5/30 | 10.0.0.4/30 | Area 0 |
| R1–R4 | R4 G0/0 | 10.0.0.6/30 | 10.0.0.4/30 | Area 0 |
| R3–R2 | R3 G0/1 | 10.0.10.2/30 | 10.0.10.0/30 | Area 10 |
| R3–R2 | R2 G0/0 | 10.0.10.1/30 | 10.0.10.0/30 | Area 10 |
| R4–R5 | R4 G0/1 | 10.0.20.1/30 | 10.0.20.0/30 | Area 20 |
| R4–R5 | R5 G0/0 | 10.0.20.2/30 | 10.0.20.0/30 | Area 20 |
| R5–R6 | R5 G0/1 | 10.0.20.5/30 | 10.0.20.4/30 | Area 20 |
| R5–R6 | R6 G0/0 | 10.0.20.6/30 | 10.0.20.4/30 | Area 20 |

## 4. LAN Addressing – Area 10

| Router | Interface | IP Address | Network |
|---|---|---|---|
| R2 | G0/1 | 172.16.32.1/24 | 172.16.32.0/24 |
| R2 | G0/2 | 172.16.33.1/24 | 172.16.33.0/24 |
| R2 | G0/3 | 172.16.34.1/24 | 172.16.34.0/24 |

## 5. Route Summarization

The three Area 10 LAN networks are summarized at R3 using the following configuration:

```cisco
router ospf 1
 area 10 range 172.16.32.0 255.255.252.0
```

The resulting summary route is:

**172.16.32.0/22**

This summary covers the address range from 172.16.32.0 to 172.16.35.255.

## 6. Addressing Design Considerations

- /30 subnets conserve IPv4 addresses on point-to-point links.
- /32 loopback addresses provide stable logical addresses for router identification and reachability testing.
- /24 subnets separate LAN segments.
- Route summarization reduces the number of individual routes advertised between OSPF areas.

