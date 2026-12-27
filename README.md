<div align="center">

# 🌐 Multi-Site Enterprise Network
### GRE over IPsec · BGP · OSPF · RIPv2 · EIGRP · HSRP · VRRP – EVE-NG

![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![EVE-NG](https://img.shields.io/badge/EVE--NG-Lab-blue?style=for-the-badge)
![CCNP](https://img.shields.io/badge/Level-CCNP-orange?style=for-the-badge)
![VPN](https://img.shields.io/badge/VPN-GRE%20over%20IPsec-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

</div>

---

## 🎯 Project Overview

Two company sites and an ISP, each running a different routing protocol, joined by an **encrypted GRE tunnel** across the ISP.

- **Site A**: OSPF, an HSRP gateway pair and four VLANs
- **Site B**: RIPv2, a VRRP gateway pair and four VLANs
- **ISP**: iBGP with both site edge routers, EIGRP towards its own LAN with two VLANs
- **Between the sites**: a GRE tunnel protected by IPsec (AES-256), OSPF over the tunnel, and redistribution at each site edge

| Item | Detail |
|---|---|
| Platform | EVE-NG, Cisco IOL (IOS XE 17.18) |
| Devices | 8 routers, 3 Layer-2 switches, 10 VPCS |
| VLANs | 10 (Router-on-a-stick, 802.1Q trunks) |
| Tunnel | GRE `200.100.100.0/24` with IPsec tunnel protection |
| Lab date | 25 Dec 2026 · verified 27 Dec 2026 |

## 🗺️ Topology

![Topology in EVE-NG](topology.png)

**Diagram with addresses, protocols and the tunnel:**

![Topology diagram](topology-diagram.png)

| Device (EVE node) | Interface | Address | Connects to |
|---|---|---|---|
| R1 (Router2) | S4/0 | 1.1.1.1/24 | R2 (ISP) |
| R1 | E0/0 · E0/1 | 10.1.1.1/24 · 20.1.1.1/24 | HSRP-2 · HSRP-1 |
| R1 | Tunnel1 | 200.100.100.1/24 | R3 |
| R2 – ISP (Router9) | S4/0 · S4/1 | 1.1.1.2/24 · 2.1.1.1/24 | R1 · R3 |
| R2 – ISP | E0/0 | 100.100.100.1/24 | Router10 |
| R3 (Router1) | S4/1 | 2.1.1.2/24 | R2 (ISP) |
| R3 | E0/0 · E0/1 | 30.1.1.1/24 · 40.1.1.1/24 | VRRP-2 · VRRP-1 |
| R3 | Tunnel1 | 200.100.100.2/24 | R1 |
| HSRP-1 (Router3) | E0/0 · E0/2.10–.40 | 20.1.1.2 · 192.168.1–4.2 | R1 · SW-1 |
| HSRP-2 (Router4) | E0/0 · E0/2.10–.40 | 10.1.1.2 · 192.168.1–4.3 | R1 · SW-1 |
| VRRP-1 (Router5) | E0/0 · E0/2.70–.100 | 40.1.1.2 · 192.168.7–10.2 | R3 · Switch8 |
| VRRP-2 (Router6) | E0/0 · E0/2.70–.100 | 30.1.1.2 · 192.168.7–10.3 | R3 · Switch8 |
| Router10 | E0/0 · E1/0.50 · E1/0.60 | 100.100.100.2 · 192.168.5.1 · 192.168.6.1 | R2 · Switch7 |

| VLAN | Subnet | Gateway | Switch | PC |
|---|---|---|---|---|
| 10 · 20 · 30 · 40 | 192.168.1–4.0/24 | `.1` HSRP virtual IP | SW-1 | VPC14 · VPC23 · VPC20 · VPC24 |
| 50 · 60 | 192.168.5–6.0/24 | `.1` Router10 | Switch7 | VPC35 · VPC37 |
| 70 · 80 · 90 · 100 | 192.168.7–10.0/24 | `.1` VRRP virtual IP | Switch8 | VPC30 · VPC32 · VPC33 · VPC27 |

Every PC uses `192.168.X.10/24`.

## 🧭 Routing Design

| Part | Protocol | Routers |
|---|---|---|
| Site A | OSPF 1, area 0 | R1, HSRP-1, HSRP-2 |
| Site B | RIPv2 | R3, VRRP-1, VRRP-2 |
| ISP LAN | EIGRP AS 1 | R2, Router10 |
| WAN | iBGP AS 10 (R1–R2, R2–R3) | R2 advertises the WAN subnets `1.1.1.0/24` and `2.1.1.0/24` |
| Tunnel | OSPF 2 on Tunnel1 | R1, R3 |
| Redistribution | R1: OSPF 1 ↔ OSPF 2 · R3: RIP ↔ OSPF 2 | One boundary router per site, so no loops |

---

## 🔧 Troubleshooting: Why the Tunnel Was Down

![Before the fix](00-before-fix-r1-tunnel-down.png)

Tunnel1 was **up/down** on both edge routers, and R1 had no route to the tunnel destination (`% Network not in table`). A GRE tunnel only comes up when the router can reach the far end of the tunnel. R1 and R3 received **0 prefixes** from R2 over iBGP, for two reasons:

1. R2 never advertised its own WAN links into BGP.
2. An iBGP router does not pass a route learned from one iBGP peer to another (iBGP split horizon). So R2 could not hand R1's routes to R3.

> The screenshot shows the original fault, reproduced by removing the fix for a moment.

| Problem found | Fix |
|---|---|
| Tunnel1 up/down: no route to the tunnel destination | R2 advertises `1.1.1.0/24` and `2.1.1.0/24` in BGP |
| The design said GRE over IPsec, but no IPsec was configured | IKEv1 policy, IPsec profile and `tunnel protection` on Tunnel1 |
| OSPF 2 on the tunnel carried only `200.100.100.0/24`, so the sites could not reach each other's VLANs | Redistribution on R1 and R3 |
| HSRP-1 ran no routing protocol, so a failover would leave the LANs without routes | OSPF 1 on HSRP-1, the same networks as HSRP-2 |
| The PC addresses were not saved | Addresses set and saved on all 10 VPCS |

---

## ⚙️ Key Configuration

```cisco
! R2 (ISP): make the tunnel endpoints reachable
router bgp 10
 network 1.1.1.0 mask 255.255.255.0
 network 2.1.1.0 mask 255.255.255.0

! R1 (R3 is the mirror image, peer 1.1.1.1)
crypto isakmp policy 10
 encryption aes 256
 hash sha256
 authentication pre-share
 group 14
crypto isakmp key <pre-shared-key> address 2.1.1.2
crypto ipsec transform-set P1-TS esp-aes 256 esp-sha256-hmac
 mode transport
crypto ipsec profile P1-GRE
 set transform-set P1-TS
!
interface Tunnel1
 ip address 200.100.100.1 255.255.255.0
 tunnel source Serial4/0
 tunnel destination 2.1.1.2
 tunnel protection ipsec profile P1-GRE
!
router ospf 2
 network 200.0.0.0 0.255.255.255 area 0
 redistribute ospf 1 subnets
router ospf 1
 redistribute ospf 2 subnets

! R3
router ospf 2
 network 200.0.0.0 0.255.255.255 area 0
 redistribute rip subnets
router rip
 redistribute ospf 2 metric 2

! HSRP-1
router ospf 1
 network 20.0.0.0 0.255.255.255 area 0
 network 192.0.0.0 0.255.255.255 area 0
```

**Gateway redundancy** (one VLAN shown, the others follow the same pattern):

```cisco
! HSRP-2: active gateway (HSRP-1 uses priority 150)
interface Ethernet0/2.10
 encapsulation dot1Q 10
 ip address 192.168.1.3 255.255.255.0
 standby version 2
 standby 1 ip 192.168.1.1
 standby 1 priority 160
 standby 1 preempt

! VRRP-1: master (VRRP-2 uses priority 150)
interface Ethernet0/2.70
 encapsulation dot1Q 70
 ip address 192.168.7.2 255.255.255.0
 vrrp 1 ip 192.168.7.1
 vrrp 1 priority 160
```

The full running configuration of every router and switch is in [`configs/`](configs).

---

## 🧪 Testing

### 1. The tunnel is up and encrypted

![Tunnel up](01-r1-tunnel-up-ipsec.png)

Tunnel1 is up/up, uses GRE/IP, is protected by the IPsec profile `P1-GRE`, and the route to `2.1.1.2` comes from BGP.

![ISAKMP and IPsec SA](02-r1-isakmp-ipsec-sa.png)

Phase 1 is `QM_IDLE ACTIVE` in both directions. The packet counters climb on both sides (`#pkts encaps: 75`, `#pkts decaps: 72`) with `esp-256-aes esp-sha256-hmac`.

![R3 crypto session](03-r3-crypto-session.png)

R3 sees the same session from the other side: `UP-ACTIVE`, peer `1.1.1.1`.

### 2. Routes cross the tunnel

![R1 OSPF over the tunnel](04-r1-ospf-over-tunnel.png)

R1 has an OSPF neighbor on **Tunnel1** (FULL) and learns Site B's VLANs `192.168.7–10.0` as `O E2` through the tunnel. Site A's VLANs are reachable through both HSRP routers (equal-cost paths).

![R3 routing table](05-r3-routing-table.png)

R3 learns Site A's VLANs through Tunnel1 and its own VLANs from RIP through both VRRP routers.

### 3. Site to site through the tunnel

![VPC14 to VPC30](16-vpc14-ping-trace-over-tunnel.png)

```text
VPCS> trace 192.168.7.10
 1   192.168.1.3      HSRP-2, the active gateway
 2   10.1.1.1         R1
 3   200.100.100.2    R3, through Tunnel1
 4   40.1.1.2         VRRP-1, the VRRP master
 5   192.168.7.10     VPC30
```

The ISP router never appears in the trace: the packet crossed it inside GRE and ESP.

![VPC27 to Site A](17-vpc27-ping-left-site.png)

VLAN 100 (Site B) reaches VLAN 40 and VLAN 10 (Site A).

### 4. HSRP failover

![HSRP-1 becomes active](19-failover-hsrp-1-active.png)

HSRP-2's LAN port was shut down. HSRP-1 became **Active** for all four VLANs and still has a route to Site B, thanks to the OSPF fix.

![Traffic still flows](20-failover-vpc14-still-reaches-vlan70.png)

The same PC still reaches VLAN 70. The first hop is now `192.168.1.2` (HSRP-1) and the path continues through `20.1.1.1` and the tunnel. When the port came back, HSRP-2 took over again (preempt).

---

## ✅ Verification

| Screenshot | What it shows |
|---|---|
| ![](06-r2-isp-bgp.png) | R2 (ISP): two iBGP neighbors with 6 prefixes each, and the full BGP table |
| ![](07-r2-isp-eigrp.png) | R2 (ISP): EIGRP neighbor Router10, routes to VLAN 50 and 60 |
| ![](08-router10-eigrp-vlans.png) | Router10: EIGRP neighbor, subinterfaces for VLAN 50 and 60 |
| ![](09-hsrp-2-active.png) | HSRP-2: Active for all four groups, OSPF neighbors |
| ![](10-hsrp-1-standby-ospf.png) | HSRP-1: Standby for all four groups, OSPF neighbors after the fix |
| ![](11-vrrp-1-master.png) | VRRP-1: Master for all four groups, Site A routes learned through RIP |
| ![](12-vrrp-2-backup.png) | VRRP-2: Backup for all four groups |
| ![](13-sw1-vlans-trunks.png) | SW-1: VLAN 10–40, trunks to both HSRP routers |
| ![](14-switch8-vlans-trunks.png) | Switch8: VLAN 70–100, trunks to both VRRP routers |
| ![](15-switch7-vlans-trunks.png) | Switch7: VLAN 50–60, trunk to Router10 |
| ![](18-vpc35-eigrp-site.png) | VPC35: reaches VLAN 60 and the ISP router |

---

## 🏆 Key Takeaways

1. A GRE tunnel needs only one thing from the network in between: a route to the tunnel destination. Without it the tunnel stays up/down.
2. iBGP split horizon: a route learned from one iBGP peer is not passed on to another iBGP peer.
3. GRE carries multicast, so OSPF runs over it. IPsec encrypts it. GRE over IPsec gives both.
4. With a single redistribution point per site, three different routing protocols share routes without loops.
5. A standby gateway must run the routing protocol too, or the failover breaks the path back.

## 🚀 Possible Improvements

- `passive-interface` on the VLAN subinterfaces (the HSRP routers form OSPF adjacencies over every VLAN).
- Give the sites a route to the ISP LAN (VLAN 50–60).
- IKEv2 instead of IKEv1.
- Hostnames on Router10, Switch7 and Switch8.

## 📁 Files

| File | Description |
|---|---|
| `topology.png` | Topology in EVE-NG |
| `topology-diagram.png` | Diagram with addresses, protocols and the tunnel |
| `00` – `20` `.png` | Troubleshooting, test and verification screenshots |
| `configs/` | Running configuration of all 11 routers and switches (pre-shared key removed) |
| `eve-ng-lab.zip` | EVE-NG lab file |

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7)

</div>
