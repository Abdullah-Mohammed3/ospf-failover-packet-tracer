# OSPFv2 path selection and automatic failover

**Cisco Packet Tracer · 4 Cisco 2911 routers · 2 PCs · Area 0**

What happens when the primary path fails one hop away from HQ? I shut down the link between R2 and R4 while both of R1's neighbors stayed FULL. R1 switched to R3, then returned to R2 when I restored the link. The branch route's OSPF cost changed from **21 → 61 → 21**.

![HQ and branch connected through two parallel paths, R2 above and R3 below](images/01-network-topology.png)

[Packet Tracer lab](ospf-failover.pkt) · [Router configurations](config/) · [All 20 screenshots](images/) · [Repeat the test](#repeat-the-test)

## Observed results

R1's route to the branch LAN, `192.168.40.0/24`, changed as follows. Click any test result to inspect the output.

| Stage | Next hop on R1 | OSPF cost | PC-HQ test |
|---|---|---:|---|
| [Before OSPF](images/02-routing-table-before-ospf.png) | No matching route or default | — | [Gateway 4/4, branch 0/4](images/03-connectivity-before-ospf.png) |
| [Equal-cost paths](images/05-ospf-ecmp.png) | 10.0.12.2 and 10.0.13.2 | 3 each | [Branch 4/4](images/07-connectivity-after-ospf.png) |
| [Preferred path](images/09-primary-routing-table.png) | 10.0.12.2 | 21 | [Trace via R2](images/10-primary-traceroute.png) |
| [R2–R4 link down](images/14-backup-routing-table.png) | 10.0.13.2 | 61 | [Trace via R3](images/15-backup-traceroute.png) · [Branch 4/4](images/16-connectivity-after-failure.png) |
| [Link restored](images/19-primary-route-restored.png) | 10.0.12.2 | 21 | [Trace via R2](images/20-recovery-traceroute.png) |

The ping test confirms reachability after convergence. I did not measure packet loss during the switch or how long convergence took.

## Why the route changed

With the [initial interface costs](images/06-ospf-interfaces.png), each path cost 1 + 1 + 1. R1 installed both next hops using equal-cost multipath (ECMP). I then [set the WAN costs](images/08-ospf-cost-configuration.png) on both ends of each link. The last unit of cost comes from R4's interface toward PC-Branch.

| Path | Calculation | Total |
|---|---|---:|
| R1 → R2 → R4 → Branch LAN | 10 + 10 + 1 | 21 |
| R1 → R3 → R4 → Branch LAN | 30 + 30 + 1 | 61 |

![Failed link between R2 and R4, with both HQ links still up](images/11-link-failure-topology.png)

Compare R1's neighbors [before](images/04-ospf-neighbors.png) and [after the failure](images/13-ospf-neighbors-after-failure.png). Both adjacencies stayed FULL. R2 could still reach R1, but its direct link to R4 was down. OSPF flooded the topology change through area 0, and R1 recalculated its shortest path through R3.

## Addressing and configuration

All transit links use /30 and the OSPF point-to-point network type. The table lists the configured cost in each direction.

| Link | First endpoint | Second endpoint | Cost |
|---|---|---|---:|
| R1–R2 | R1 G0/1 · 10.0.12.1 | R2 G0/1 · 10.0.12.2 | 10 |
| R2–R4 | R2 G0/2 · 10.0.24.1 | R4 G0/2 · 10.0.24.2 | 10 |
| R1–R3 | R1 G0/2 · 10.0.13.1 | R3 G0/2 · 10.0.13.2 | 30 |
| R3–R4 | R3 G0/1 · 10.0.34.1 | R4 G0/1 · 10.0.34.2 | 30 |

| Host | IPv4 address | Gateway |
|---|---|---|
| PC-HQ | 192.168.10.10/24 | R1 G0/0 · 192.168.10.1 |
| PC-Branch | 192.168.40.10/24 | R4 G0/0 · 192.168.40.1 |

All routers run OSPF process 1. R1 and R4 advertise their LANs with G0/0 set to passive, so they send no OSPF Hellos toward the PCs.

**Running configurations and router IDs**  
[R1 HQ · 1.1.1.1](config/R1.txt) · [R2 Primary · 2.2.2.2](config/R2.txt) · [R3 Backup · 3.3.3.3](config/R3.txt) · [R4 Branch · 4.4.4.4](config/R4.txt)

## Repeat the test

1. Open the lab in Cisco Packet Tracer. Wait for R1 to form two FULL adjacencies. Confirm that the branch route uses 10.0.12.2 with metric 21.
2. On R2, disable the interface toward R4. [Check the shutdown state](images/12-interface-shutdown.png).

```text
enable
configure terminal
interface GigabitEthernet0/2
 shutdown
end
show ip interface brief
```

3. On R1, run the following commands. Look for two FULL neighbors and a single branch route via 10.0.13.2 with metric 61.

```text
show ip ospf neighbor
show ip route ospf
```

4. On PC-HQ, open **Desktop → Command Prompt**. The second hop should be 10.0.13.2.

```text
ping 192.168.40.10
tracert 192.168.40.10
```

5. Restore the link on R2 from privileged EXEC mode.

```text
configure terminal
interface GigabitEthernet0/2
 no shutdown
end
show ip interface brief
show ip ospf neighbor
```

6. Verify [G0/2 is up/up](images/17-link-recovery.png) and [R4 is FULL again](images/18-adjacency-restored.png). Repeat steps 3 and 4. R1 should prefer R2 again, and the second hop should return to 10.0.12.2.
