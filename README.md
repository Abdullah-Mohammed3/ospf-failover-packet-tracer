# OSPFv2 Path Selection with Link Failover (Packet Tracer)

## Objective

Connect HQ and a branch using two paths, configure OSPF to prefer one path, then test what happens when the primary link fails and comes back up.

## Topology

![Topology](images/01-network-topology.png)

- 4 x Routers (Cisco 2911): R1, R2, R3, R4
- 2 x PCs: PC-HQ, PC-Branch
- R1 connects HQ to both R2 and R3.
- R4 connects the branch to both R2 and R3.
- All four routers are in Area 0.

## Port Assignment

| Device | Port | IP Address | Connected To | OSPF Cost |
|--------|------|------------|--------------|-----------|
| R1 | G0/0 | 192.168.10.1/24 | PC-HQ | 1 |
| R1 | G0/1 | 10.0.12.1/30 | R2 G0/1 | 10 |
| R1 | G0/2 | 10.0.13.1/30 | R3 G0/2 | 30 |
| R2 | G0/1 | 10.0.12.2/30 | R1 G0/1 | 10 |
| R2 | G0/2 | 10.0.24.1/30 | R4 G0/2 | 10 |
| R3 | G0/1 | 10.0.34.1/30 | R4 G0/1 | 30 |
| R3 | G0/2 | 10.0.13.2/30 | R1 G0/2 | 30 |
| R4 | G0/0 | 192.168.40.1/24 | PC-Branch | 1 |
| R4 | G0/1 | 10.0.34.2/30 | R3 G0/1 | 30 |
| R4 | G0/2 | 10.0.24.2/30 | R2 G0/2 | 10 |

## PC Addressing

| PC | IP Address | Default Gateway |
|----|------------|-----------------|
| PC-HQ | 192.168.10.10/24 | 192.168.10.1 |
| PC-Branch | 192.168.40.10/24 | 192.168.40.1 |

## What I Configured

1. Assigned IP addresses to the router interfaces and configured the default gateway on each PC.
2. Configured OSPF process 1 on all four routers and advertised the networks in Area 0.
3. Set the router IDs manually: R1 `1.1.1.1`, R2 `2.2.2.2`, R3 `3.3.3.3`, R4 `4.4.4.4`.
4. Configured the links between routers as point-to-point.
5. Configured `passive-interface G0/0` on R1 and R4.
6. Tested both paths with the default cost, then changed the cost on both ends of each link:
   - R1 to R2 and R2 to R4: `ip ospf cost 10`
   - R1 to R3 and R3 to R4: `ip ospf cost 30`

## Why

- **Point-to-point:** each link connects only two routers, so there is no DR/BDR election.
- **Passive interface:** R1 and R4 advertise the LANs without sending OSPF Hello packets to the PCs.
- **OSPF cost:** both paths have the same number of hops. I changed the cost to make R2 the primary path and R3 the backup.

## Results

### Before (without OSPF)

PC-HQ could ping its default gateway but could not reach PC-Branch.

[R1's routing table](images/02-routing-table-before-ospf.png) had no route to `192.168.40.0/24` and no default route.

![Ping before OSPF](images/03-connectivity-before-ospf.png)

### After (with OSPF)

R1 formed [FULL adjacencies with R2 and R3](images/04-ospf-neighbors.png). With the [default interface costs](images/06-ospf-interfaces.png), both paths to the branch had a cost of 3.

R1 installed both next hops in the routing table. This is Equal-Cost Multi-Path (ECMP).

![Two equal-cost routes to the branch](images/05-ospf-ecmp.png)

[Ping from PC-HQ to PC-Branch](images/07-connectivity-after-ospf.png): 4 packets sent, 4 received, 0 lost.

### After Changing the OSPF Cost

I [changed the interface costs](images/08-ospf-cost-configuration.png) and checked the route to the branch again.

| Path | Cost Calculation | Total Cost |
|------|------------------|------------|
| R1 → R2 → R4 → Branch LAN | 10 + 10 + 1 | 21 |
| R1 → R3 → R4 → Branch LAN | 30 + 30 + 1 | 61 |

The last 1 is the cost of G0/0 on R4.

R1 installed only the route through R2. I used [tracert from PC-HQ](images/10-primary-traceroute.png) to verify the path.

![Primary route through R2](images/09-primary-routing-table.png)

## Tests

### 1. Link Failover

- Shut down [G0/2 on R2](images/12-interface-shutdown.png) using `shutdown`.
- The link between R2 and R4 went down.
- [Both neighbors on R1](images/13-ospf-neighbors-after-failure.png) stayed FULL.
- R1 changed the next hop from `10.0.12.2` to `10.0.13.2`. The cost changed from 21 to 61.
- [Traceroute](images/15-backup-traceroute.png) showed that traffic went through R3.
- [Ping after failover](images/16-connectivity-after-failure.png): 4 packets sent, 4 received, 0 lost.

![Link failure between R2 and R4](images/11-link-failure-topology.png)

![Backup route through R3](images/14-backup-routing-table.png)

### 2. Link Recovery

- Enabled [G0/2 on R2](images/17-link-recovery.png) again using `no shutdown`.
- [R2 and R4](images/18-adjacency-restored.png) returned to the FULL state.
- R1 selected the lower-cost route through R2 again.
- [Traceroute from PC-HQ](images/20-recovery-traceroute.png) confirmed the original path.

![Primary route restored](images/19-primary-route-restored.png)

| Test | R2 G0/2 | Next Hop on R1 | Exit Interface | Cost |
|------|---------|----------------|----------------|------|
| Normal | Up | 10.0.12.2 | G0/1 | 21 |
| Link failure | Down | 10.0.13.2 | G0/2 | 61 |
| Link recovery | Up | 10.0.12.2 | G0/1 | 21 |

I ran the ping after OSPF switched to R3. I did not measure packet loss during the switch.

## Verification Commands

- `show ip interface brief`
- `show ip protocols`
- `show ip ospf neighbor`
- `show ip ospf interface brief`
- `show ip route ospf`
- `ping 192.168.40.10`
- `tracert 192.168.40.10`

## Device Configs

- [R1 (HQ)](config/R1.txt)
- [R2 (Primary)](config/R2.txt)
- [R3 (Backup)](config/R3.txt)
- [R4 (Branch)](config/R4.txt)

## What I Learned

- OSPF can install more than one route to the same network when the costs are equal.
- OSPF adds the outgoing interface costs along the path, including the interface connected to the destination LAN.
- R1 can change its route even when both of its neighbors stay FULL. In this lab, the failed link was between R2 and R4.
- When the link came back up, OSPF selected the lower-cost path again without any manual route changes.

## Tools

- Cisco Packet Tracer
- [Packet Tracer Lab File](ospf-failover.pkt)
