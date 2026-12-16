# VLAN segmentation | Verifying trunk paths and router access controls

**Project 06 · Cisco Packet Tracer · Switching and routing verification**

## Investigation

Two switches had parallel links. On SW2, both gigabit interfaces reported trunking, but only one forwarded traffic for the listed VLANs. I compared the VLAN, trunk and spanning-tree tables before deciding whether the second link needed a configuration change.

## Logical topology

```mermaid
flowchart TD
    R[Lab router] --- A[Switch 1]
    A ---|SW2 Gi0/1 forwarding| B[Switch 2]
    A -.-|SW2 Gi0/2 blocking| B
    A --- C[Management workstation]
    B --- D[User workstation]
    B --- E[IP phone]
```

This simplified diagram labels the parallel links from SW2's perspective. The dotted link represents a connected trunk with a blocked forwarding path.

## Evidence

I used `show vlan brief` to compare the port lists on both switches.

| VLAN | Purpose | SW1 ports listed | SW2 ports listed |
| --- | --- | --- | --- |
| 100 | Management | Fa0/1 | None shown |
| 150 | Voice | Fa0/2–22 | Fa0/1–24 |
| 200 | Data | Fa0/2–23 | Fa0/1–24 |

Both switches showed all three VLANs as active. SW2 listed no local access ports for VLAN 100, yet its forwarding trunk included VLAN 100.

### Why Gi0/2 was blocking

1. **Trunk status.** On SW2, `show interfaces trunk` showed both links using 802.1Q with native VLAN 1. Both allowed VLANs 1–1005 and listed 1, 100, 150 and 200 as active.
2. **Forwarding status.** Gi0/1 forwarded all four active VLANs. Gi0/2 showed none. An allowed-list difference did not explain the discrepancy.
3. **Spanning tree.** For each of the four VLANs, `show spanning-tree` identified Gi0/1 as Root FWD and Gi0/2 as Altn BLK. Both links had a cost of 4. The same root bridge ID address appeared across all four VLANs.

**Decision:** Leave the alternate link in place. Spanning Tree Protocol blocked the redundant path on SW2 to prevent a Layer 2 loop. I verified the alternate role without testing failover.

## Router verification

I compared `show ip interface brief` with `show ip route`. The parent Gi0/0 was up/up with no address. Its three subinterfaces were up/up and each had a connected /24 route and a local /32 entry.

| Lab VLAN | Subinterface | Router address | Connected network |
| --- | --- | --- | --- |
| 100 · Management | Gi0/0.100 | 192.168.100.1 | 192.168.100.0/24 |
| 150 · Voice | Gi0/0.150 | 192.168.150.1 | 192.168.150.0/24 |
| 200 · Data | Gi0/0.200 | 192.168.200.1 | 192.168.200.0/24 |

This layout is consistent with router-on-a-stick. One physical interface supports three logical gateways. The subinterface numbers match the design, but the router output does not display the actual VLAN tags.

Gi0/1 was up/up on a separate /30 transit network. The routing table showed a static default route (S*) through a next hop on that network. A packet for the voice subnet matches the connected /24. A destination without a more specific match uses the default route. I did not test external connectivity.

## Access control review

I compared the five ACL definitions in `show access-lists` with the inbound and outbound assignments in `show ip interface`.

| Interface | Role | Inbound IPv4 ACL | Outbound IPv4 ACL |
| --- | --- | --- | --- |
| Gi0/0.100 | Management | None | None |
| Gi0/0.150 | Voice | None | None |
| Gi0/0.200 | Data | None | None |
| Gi0/1 | Provider uplink | PROTECT | None |

The only displayed rule in PROTECT permits TCP from a specified source host to the router's uplink address on destination port 1720. The other lists (INSIDE, VTY, VOIP-Control and VOIP-RTP) appear in the definitions. Their use by other features remains unverified.

### Does the uplink ACL protect the management VLAN?

Consider a packet routed from a data workstation to a management workstation. It would enter Gi0/0.200 and leave Gi0/0.100. It would never enter Gi0/1, so the inbound PROTECT filter would not evaluate it. Neither subinterface showed a filter for that path. This establishes a gap in interface ACL coverage. Actual access remains untested.

## Recommendations and limits

- Document which sources should reach management services. Compare an authorized management session and a restricted user session against that policy in the simulator.
- Verify whether the VTY list is applied to remote administration lines before claiming access is limited to administrators.
- Review the trunk allow lists against each link's requirements. All five trunk interfaces allowed a broader range than the active VLANs.

This was a configuration review. I did not change the course network, test failover or verify end-to-end access. The diagram and tables omit credentials and provider addresses.

**Lesson** — A trunk can be up while spanning tree blocks forwarding. An ACL can exist without filtering a particular path. In both cases, checking the operational details changed what I could conclude.

