# OSPF Multi-Area Network – Test Results

## 1. Overview

This document records the verification and connectivity tests performed on the OSPF Multi-Area Network implemented in GNS3.

The tests were conducted to validate OSPF neighbor formation, route learning, route summarization, authentication, and end-to-end connectivity.

## 2. OSPF Neighbor Verification

**Command:**

```cisco
show ip ospf neighbor
```

**Expected Result:**

- OSPF neighbors successfully established.
- Router adjacencies reach the FULL state.

**Status:** PASS

## 3. OSPF Routing Table Verification

**Command:**

```cisco
show ip route ospf
```

**Expected Result:**

- Intra-area routes appear with the O code.
- Inter-area routes appear with the O IA code.
- Remote networks are reachable through learned OSPF routes.

**Status:** PASS

## 4. Route Summarization Verification

**Command:**

```cisco
show ip route 172.16.32.0
```

**Expected Result:**

The three Area 10 LAN networks are represented by the summarized route:

172.16.32.0/22

The summary route was observed on R1 as an inter-area OSPF route.

**Status:** PASS

## 5. OSPF Authentication Verification

**Verification:**

- MD5 authentication configured on all five router-to-router links.
- Matching authentication settings configured on both ends of each link.
- OSPF neighbor adjacencies remained established after authentication configuration.

**Status:** PASS

## 6. Passive Interface Verification

**Verification:**

- R2 configured with passive-interface default.
- GigabitEthernet0/0 explicitly configured as non-passive.
- LAN interfaces do not form unnecessary OSPF neighbor relationships.
- LAN networks remain advertised through OSPF.

**Status:** PASS

## 7. End-to-End Connectivity Testing

**Verification:**

- R6 successfully pinged the configured router loopback addresses.
- R1 successfully pinged the R2 LAN gateway at 172.16.32.1.
- Connectivity between the tested network segments was confirmed.

**Status:** PASS

## 8. Test Summary

| Test | Result |
|---|---|
| OSPF Neighbor Formation | PASS |
| OSPF Route Learning | PASS |
| Inter-Area Routing | PASS |
| Route Summarization | PASS |
| MD5 Authentication | PASS |
| Passive Interface Configuration | PASS |
| End-to-End Connectivity | PASS |

## 9. Conclusion

The OSPF Multi-Area Network passed the documented verification tests.

The implementation demonstrated successful dynamic routing across three OSPF areas, inter-area route summarization, authenticated OSPF adjacencies, passive interface configuration, and end-to-end connectivity between tested network segments.

