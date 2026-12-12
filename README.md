# Enterprise Multi-Router NAT, PAT & DMZ Architecture (22-Device Cisco Packet Tracer Lab)

## 1. Project Overview

In this lab project, I designed, built, configured, and verified a realistic **22-device enterprise network** from scratch in **Cisco Packet Tracer** to simulate how medium-to-large organizations share public internet access and publish internal services securely.

Instead of connecting a single PC directly to a router, I architected a **three-tier routed topology** consisting of:
- An **Internal Core Router (`RTR-CORE`)** handling inter-department routing and automated **DHCP** leasing for both the **Sales (`10.20.30.0/24`)** and **Engineering (`10.20.40.0/24`)** departments.
- A **Perimeter Edge Router (`RTR-EDGE`)** simultaneously running all **three enterprise NAT mechanisms**:
  1. **PAT (NAT Overload)** for outbound internet sharing across all internal departments.
  2. **1:1 Static NAT** publishing a dedicated public IP (`203.0.113.10`) for a DMZ web server (`DMZ-WEB-01`).
  3. **Port Forwarding (Static PAT / DNAT)** mapping external TCP port `8080` on `203.0.113.2` to internal port `80` on `DMZ-APP-01`.
- A **Simulated ISP Router (`RTR-ISP`)** intentionally configured with **zero routes** to my internal RFC 1918 networks (`10.20.x.x`), guaranteeing that every successful ping and web connection proves authentic NAT translation rather than plain routing.

---

## 2. Network Topology Diagram
<img src="Screenshots/Enterprise_22_Device_Topology.png" alt="Enterprise 22-Device Topology" width="700">

```text
   [ SALES LAN: 10.20.30.0/24 ]            [ ENGINEERING LAN: 10.20.40.0/24 ]
   INT-SRV-01 (.10) + 5 DHCP Clients       4 DHCP Clients (PC1-3, Laptop1)
                 |                                        |
           [ SW-SALES ]                               [ SW-ENG ]
                 | (Fa0/24 -> G0/0)                       | (Fa0/24 -> G0/1)
                 +-------------------+--------------------+
                                     |
                              [  RTR-CORE  ]  (Cisco 2911 + DHCP Server)
                              G0/0: 10.20.30.1/24
                              G0/1: 10.20.40.1/24
                              G0/2: 10.20.255.2/30
                                     |
                      Cross-Over Link (10.20.255.0/30)
                                     |
                              G0/0: 10.20.255.1/30 (ip nat inside)
   [ DMZ: 10.20.50.0/24 ]     [  RTR-EDGE  ]  (Cisco 2911 — PAT + Static NAT + DNAT)
   DMZ-WEB-01 (.20) <---> [SW-DMZ] --- G0/1: 10.20.50.1/24 (ip nat inside)
   DMZ-APP-01 (.21)           G0/2: 203.0.113.2/28 (ip nat outside)
                                     |
                      WAN Link (203.0.113.0/28)
                                     |
                              G0/0: 203.0.113.1/28
                              [  RTR-ISP   ]  (Cisco 2911 — No RFC 1918 Routes!)
                              G0/1: 198.51.100.1/24
                                     |
                                [ SW-ISP ]
                                     |
   [ PUBLIC INTERNET: 198.51.100.0/24 ]
   Google-Web (.10) | Cloud-Server (.20) | External-User-PC (.50)
```

---

## 3. Device Inventory & IP Addressing Plan (22 Devices)

I specifically chose **Cisco `2911`** routers over `1941` models because each `2911` ships with **three built-in GigabitEthernet interfaces (`G0/0`, `G0/1`, `G0/2`)**, eliminating the need to install add-on HWIC cards.

### 3.1 Subnet & Device Matrix

| Network Segment | Subnet / Mask | Switch (`2960-24TT`) | Connected Devices & Addressing |
| :--- | :--- | :--- | :--- |
| **Sales Department** | `10.20.30.0/24` (`255.255.255.0`) | `SW-SALES` | `INT-SRV-01` (`10.20.30.10` Static) + `Sales-PC1..4` & `Sales-Laptop1` (**DHCP**: `.100–.104`) |
| **Engineering Dept.** | `10.20.40.0/24` (`255.255.255.0`) | `SW-ENG` | `Eng-PC1..3` & `Eng-Laptop1` (**DHCP**: `.100–.103`) |
| **Core-to-Edge Transit** | `10.20.255.0/30` (`255.255.255.252`) | Direct Link | `RTR-EDGE` (`.1`) &harr; `RTR-CORE` (`.2`) |
| **DMZ Server Zone** | `10.20.50.0/24` (`255.255.255.0`) | `SW-DMZ` | `DMZ-WEB-01` (`10.20.50.20` &rarr; Static NAT `203.0.113.10`)<br>`DMZ-APP-01` (`10.20.50.21` &rarr; DNAT `203.0.113.2:8080`) |
| **Enterprise WAN Link** | `203.0.113.0/28` (`255.255.255.240`) | Direct Link | `RTR-ISP` (`.1`) &harr; `RTR-EDGE` (`.2`) *(Public IP block)* |
| **Simulated Internet** | `198.51.100.0/24` (`255.255.255.0`) | `SW-ISP` | `Google-Web` (`.10`), `Cloud-Server` (`.20`), `External-User-PC` (`.50`) |

### 3.2 Physical Cabling Matrix

| Source Device & Port | Cable Type | Destination Device & Port | Interface IP |
| :--- | :--- | :--- | :--- |
| `RTR-CORE` (`G0/0`) | Copper Straight-Through | `SW-SALES` (`Fa0/24`) | `10.20.30.1/24` |
| `RTR-CORE` (`G0/1`) | Copper Straight-Through | `SW-ENG` (`Fa0/24`) | `10.20.40.1/24` |
| `RTR-CORE` (`G0/2`) | Copper Cross-Over | `RTR-EDGE` (`G0/0`) | `10.20.255.2` &harr; `10.20.255.1/30` |
| `RTR-EDGE` (`G0/1`) | Copper Straight-Through | `SW-DMZ` (`Fa0/24`) | `10.20.50.1/24` |
| `RTR-EDGE` (`G0/2`) | Copper Cross-Over | `RTR-ISP` (`G0/0`) | `203.0.113.2` &harr; `203.0.113.1/28` |
| `RTR-ISP` (`G0/1`) | Copper Straight-Through | `SW-ISP` (`Fa0/24`) | `198.51.100.1/24` |

*(All PCs, laptops, and servers were connected to their local switches using **Copper Straight-Through** cables starting from `Fa0/1`.)*

---

## 4. Step-by-Step Build & Configuration (How I Built It)

### Step 1: Configuring `RTR-CORE` (Internal Routing + Dual DHCP Pools)
To avoid manually configuring 9 client workstations, I configured `RTR-CORE` as the DHCP server for both Sales and Engineering, excluding `.1`–`.99` in each subnet for infrastructure and static servers, and pointed its default route (`0.0.0.0/0`) toward `RTR-EDGE`.

```cisco
enable
configure terminal
hostname RTR-CORE

interface GigabitEthernet0/0
 description LAN_SALES
 ip address 10.20.30.1 255.255.255.0
 no shutdown
 exit

interface GigabitEthernet0/1
 description LAN_ENGINEERING
 ip address 10.20.40.1 255.255.255.0
 no shutdown
 exit

interface GigabitEthernet0/2
 description LINK_TO_RTR_EDGE
 ip address 10.20.255.2 255.255.255.252
 no shutdown
 exit

ip route 0.0.0.0 0.0.0.0 10.20.255.1

ip dhcp excluded-address 10.20.30.1 10.20.30.99
ip dhcp pool SALES_POOL
 network 10.20.30.0 255.255.255.0
 default-router 10.20.30.1
 exit

ip dhcp excluded-address 10.20.40.1 10.20.40.99
ip dhcp pool ENG_POOL
 network 10.20.40.0 255.255.255.0
 default-router 10.20.40.1
 exit

end
write memory
```
<p align="center">
  <img src="Screenshots/RTR-CORE-CONFIG-CLI-01.png" alt="RTR-CORE LAN Sales Interface Configuration" width="680"><br><br>
  <img src="Screenshots/RTR-CORE-CONFIG-CLI-02.png" alt="RTR-CORE Transit Link, Default Route, and Sales DHCP Pool" width="680"><br><br>
  <img src="Screenshots/RTR-CORE-CONFIG-CLI-03.png" alt="RTR-CORE Engineering DHCP Pool Configuration" width="680">
</p>

### Step 2: Configuring `RTR-EDGE` (PAT + 1:1 Static NAT + Port Forwarding)
This router serves as the perimeter NAT boundary. I marked **both** `G0/0` (transit from Core) and `G0/1` (DMZ) as `ip nat inside`, marked `G0/2` (WAN) as `ip nat outside`, added static return routes back to `10.20.30.0/24` and `10.20.40.0/24`, and deployed all three NAT rules.

```cisco
enable
configure terminal
hostname RTR-EDGE

interface GigabitEthernet0/0
 description LINK_FROM_RTR_CORE
 ip address 10.20.255.1 255.255.255.252
 ip nat inside
 no shutdown
 exit

interface GigabitEthernet0/1
 description DMZ_SERVERS
 ip address 10.20.50.1 255.255.255.0
 ip nat inside
 no shutdown
 exit

interface GigabitEthernet0/2
 description WAN_TO_ISP
 ip address 203.0.113.2 255.255.255.240
 ip nat outside
 no shutdown
 exit

ip route 10.20.30.0 255.255.255.0 10.20.255.2
ip route 10.20.40.0 255.255.255.0 10.20.255.2
ip route 0.0.0.0 0.0.0.0 203.0.113.1

access-list 10 permit 10.20.30.0 0.0.0.255
access-list 10 permit 10.20.40.0 0.0.0.255
access-list 10 permit 10.20.50.0 0.0.0.255

! 1. Outbound PAT (NAT Overload) for all internal subnets
ip nat inside source list 10 interface GigabitEthernet0/2 overload

! 2. 1:1 Static NAT for DMZ-WEB-01
ip nat inside source static 10.20.50.20 203.0.113.10

! 3. Inbound Port Forwarding (DNAT / Static PAT) for DMZ-APP-01 (:8080 -> :80)
ip nat inside source static tcp 10.20.50.21 80 203.0.113.2 8080

end
write memory
```
<p align="center">
  <img src="Screenshots/RTR-EDGE-CONFIG-CLI-01.png" alt="RTR-EDGE NAT, PAT, Static NAT, and Port Forwarding CLI Configuration" width="680">
</p>

### Step 3: Configuring `RTR-ISP` (Public Internet Simulation)
I intentionally kept `RTR-ISP` unaware of any `10.20.x.x` subnets and only configured the public WAN/Internet interfaces plus a `/32` route directing Contoso's dedicated Static NAT IP (`203.0.113.10`) to `RTR-EDGE`.

```cisco
enable
configure terminal
hostname RTR-ISP

interface GigabitEthernet0/0
 description WAN_TO_CONTOSO_EDGE
 ip address 203.0.113.1 255.255.255.240
 no shutdown
 exit

interface GigabitEthernet0/1
 description PUBLIC_INTERNET_SERVERS
 ip address 198.51.100.1 255.255.255.0
 no shutdown
 exit

ip route 203.0.113.10 255.255.255.255 203.0.113.2

end
write memory
```

### Step 4: Configuring Servers & Endpoints
- **Static Servers & External Client:** I assigned static IPs and Default Gateways to `INT-SRV-01` (`10.20.30.10`), `DMZ-WEB-01` (`10.20.50.20`), `DMZ-APP-01` (`10.20.50.21`), `Google-Web` (`198.51.100.10`), `Cloud-Server` (`198.51.100.20`), and `External-User-PC` (`198.51.100.50`).
- **Visual HTTP Verification:** I edited `index.html` under **Services &rarr; HTTP** on `DMZ-WEB-01`, `DMZ-APP-01`, and `Google-Web` so I could instantly confirm in the browser which server answered each request.
- **DHCP Clients:** I switched all 9 internal PCs/laptops (`Sales-PC1..4`, `Sales-Laptop1`, `Eng-PC1..3`, `Eng-Laptop1`) to **DHCP** and verified each received an IP in `.100–.104` with the correct department gateway.

---

## 5. Verification & Live NAT Table Proof

### Test 1: Multi-Department Outbound PAT (Many-to-One)
I simultaneously initiated HTTP and ICMP traffic from `Sales-PC1` (`10.20.30.100`), `Sales-PC2` (`10.20.30.101`), `Eng-PC1` (`10.20.40.100`), and `Eng-Laptop1` (`10.20.40.103`) to `198.51.100.10` (`Google-Web`) and `198.51.100.20` (`Cloud-Server`). Every request succeeded.

### Test 2: Inbound DMZ Access & Internal LAN Protection
From `External-User-PC` (`198.51.100.50` on the public internet):
- Browsing to `http://203.0.113.10` loaded **`DMZ-WEB-01`** via **1:1 Static NAT**.
- Browsing to `http://203.0.113.2:8080` loaded **`DMZ-APP-01`** via **Port Forwarding (DNAT)**.
- Running `ping 10.20.30.100` timed out as expected, proving internal workstations behind PAT are shielded from unsolicited external traffic.

#### Proof of 1:1 Static NAT (`DMZ-WEB-01` via `203.0.113.10`)
<p align="center">
  <img src="Screenshots/DMZ-WEB-STATIC-NAT-UP.png" alt="External User Accessing DMZ-WEB-01 via Static NAT 203.0.113.10" width="720">
</p>

#### Proof of Port Forwarding / DNAT (`DMZ-APP-01` via `203.0.113.2:8080`)
<p align="center">
  <img src="Screenshots/EXTERNAL-USER-FORWARDING-DMZ.png" alt="External User Accessing DMZ-APP-01 via Port Forwarding 203.0.113.2:8080" width="750">
</p>

### Test 3: Inspecting `show ip nat translations` on `RTR-EDGE`
Running `show ip nat translations` and `show ip nat statistics` on `RTR-EDGE` produced the following live translation table:

```text
Pro  Inside global       Inside local        Outside local       Outside global
tcp  203.0.113.2:1025    10.20.30.100:1025   198.51.100.10:80    198.51.100.10:80
tcp  203.0.113.2:1026    10.20.40.100:1025   198.51.100.10:80    198.51.100.10:80
icmp 203.0.113.2:1       10.20.30.101:1      198.51.100.20:1     198.51.100.20:1
icmp 203.0.113.2:2       10.20.40.103:1      198.51.100.10:1     198.51.100.10:1
tcp  203.0.113.2:8080    10.20.50.21:80      198.51.100.50:1028  198.51.100.50:1028
---  203.0.113.10        10.20.50.20         ---                 ---
```

**Key Takeaway I Observed:** Both `Sales-PC1` (`10.20.30.100`) and `Eng-PC1` (`10.20.40.100`) happened to originate HTTP traffic from the exact same ephemeral source port (`1025`) to the same web server (`198.51.100.10:80`). `RTR-EDGE` automatically rewrote the second session's public port to `1026` (`203.0.113.2:1026`) so return packets never collided!

---

## 6. Challenges, Potential Mistakes & Troubleshooting Notes (Lessons Learned)

While building and validating a multi-router NAT topology of this scale, here are the exact pitfalls I watched out for (and troubleshot) that can easily break the lab:

1. **Forgetting `ip nat inside` on BOTH Internal Interfaces of `RTR-EDGE`:**
   - *The Trap:* Marking only `G0/0` (from `RTR-CORE`) as `ip nat inside` and forgetting `G0/1` (DMZ) causes outbound PAT for Sales/Engineering to work, while Static NAT and Port Forwarding to the DMZ silently fail!
   - *My Fix:* I explicitly verified `ip nat inside` on both `G0/0` and `G0/1` and `ip nat outside` on `G0/2` using `show ip nat statistics`.
2. **Missing Return Static Routes on `RTR-EDGE` Back to `RTR-CORE`:**
   - *The Trap:* Because `10.20.30.0/24` and `10.20.40.0/24` sit behind `RTR-CORE`, forgetting `ip route 10.20.30.0 255.255.255.0 10.20.255.2` and `ip route 10.20.40.0 255.255.255.0 10.20.255.2` causes `RTR-EDGE` to drop return internet packets immediately after NAT un-translation.
   - *My Fix:* Verified `show ip route` on `RTR-EDGE` to confirm both `S` (static) routes pointed cleanly to `10.20.255.2`.
3. **Using Subnet Mask Instead of Wildcard Mask in ACL 10:**
   - *The Trap:* Writing `access-list 10 permit 10.20.30.0 255.255.255.0` instead of the inverted wildcard mask `0.0.0.255` breaks NAT matching completely, leaving `show ip nat translations` empty.
4. **Omitting the `overload` Keyword in the PAT Command:**
   - *The Trap:* Without `overload` at the end of `ip nat inside source list 10 interface G0/2 overload`, the router maps only one internal host at a time and drops all other workstations!
5. **Missing the `/32` Host Route on `RTR-ISP` for `203.0.113.10`:**
   - *The Trap:* Because `203.0.113.10` is a virtual Static NAT IP (not directly assigned to `RTR-EDGE`'s `G0/2` interface), adding `ip route 203.0.113.10 255.255.255.255 203.0.113.2` on `RTR-ISP` guarantees reliable routing for inbound connections to `DMZ-WEB-01`.
6. **Missing Default Gateway on DMZ Servers (`DMZ-WEB-01` / `DMZ-APP-01`):**
   - *The Trap:* Without `10.20.50.1` set as Default Gateway on the DMZ servers, internal tests succeed, but external traffic from `198.51.100.50` arrives with an off-subnet source IP and the server drops the `SYN-ACK` reply.
7. **Accidental False-Positive Testing by Routing RFC 1918 on `RTR-ISP`:**
   - *The Trap:* If I had added routes for `10.20.x.x` on `RTR-ISP`, pings would work even if NAT was completely misconfigured. Keeping `RTR-ISP` blind to private networks ensured an honest test.
8. **Hardware & Cabling Pitfalls (`1941` vs. `2911` & Cross-Over Cables):**
   - Using `2911` routers provided 3 native Gigabit ports. Also, router-to-router links (`RTR-CORE` &harr; `RTR-EDGE` and `RTR-EDGE` &harr; `RTR-ISP`) required **Cross-Over** cables, and every router interface needed `no shutdown` plus `write memory` to persist.

---

## 7. Skills Demonstrated & Portfolio Checklist

- [x] Multi-tier enterprise subnetting (`/24`, `/28`, `/30`) and inter-router static routing
- [x] Cisco IOS DHCP server deployment with address exclusions across multiple subnets
- [x] Simultaneous implementation of **PAT (NAT Overload)**, **1:1 Static NAT**, and **Port Forwarding (DNAT)**
- [x] Live state verification using `show ip nat translations`, `show ip nat statistics`, and `show ip route`
