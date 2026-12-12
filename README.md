# 🏨 Panorama Hotel Network Infrastructure

An enterprise-grade, multi-layered network simulation built in **Cisco Packet Tracer** for **Panorama Hotel**, developed as part of the **NTI / ITIDA Network Infrastructure Training Program**.

The topology integrates **57 discrete network devices** and **54 physical links** across four architectural zones—delivering departmental VLAN segmentation, dynamic OSPF routing, HSRP gateway redundancy, LACP link aggregation, centralized network services (DHCP/DNS/HTTP), wireless roaming, management security, and PAT edge translation.

---

## 🏗️ Network Architecture & Zones

The infrastructure is structured into four functional layers:

1. **Access Layer (User-Facing):** Four **Cisco 2960** switches (`SW-L2-0` to `SW-L2-3`) providing standardized physical access ports per department and Layer-2 uplinks for wireless access points.
2. **Core & Distribution Layer (Routing Engine):** Five **Cisco 3650** multilayer switches (`SW-L3-1` to `SW-L3-4` operating at Layer 3 for Inter-VLAN routing and HSRP, plus `D-SW3 / SW-L3-5` handling Layer-2 service aggregation).
3. **Services Layer (Server Farm):** Dedicated `192.168.120.0/24` segment hosting centralized **DHCP** (`.2`), **DNS** (`.3`), and **HTTP** (`.4`) servers.
4. **Edge Layer (Border & WAN):** Dual **Cisco ISR4331** routers (`RTR-1` and `RTR-2`) connected over a `/30` WAN link (`209.165.200.232/30`), handling default route injection and PAT (NAT Overload).

---

## 🌐 IPv4 Addressing & VLAN Allocation

The network uses a role-based `/24` standard where the **3rd octet mirrors the VLAN ID**, paired with a `/30` point-to-point WAN link to conserve public IPv4 addresses.

| VLAN / Segment | Department / Role | Subnet | HSRP Virtual Gateway | Access Switch Port |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 1** | Wireless / Guest WLAN | `192.168.1.0/24` | `192.168.1.254` | AP Uplinks |
| **VLAN 5** | Reserved / Infrastructure | `192.168.5.0/24` | `192.168.5.254` | SVI Only |
| **VLAN 10** | Reception | `192.168.10.0/24` | `192.168.10.254` | `Fa0/1` (`SW-L2-0..3`) |
| **VLAN 20** | Accounts | `192.168.20.0/24` | `192.168.20.254` | `Fa0/2` (`SW-L2-0..3`) |
| **VLAN 30** | Human Resources (HR) | `192.168.30.0/24` | `192.168.30.254` | `Fa0/3` (`SW-L2-0..3`) |
| **VLAN 40** | Sales & Marketing | `192.168.40.0/24` | `192.168.40.254` | `Fa0/4` (`SW-L2-0..3`) |
| **VLAN 50** | IT Department | `192.168.50.0/24` | `192.168.50.254` | `Fa0/5` (`SW-L2-0..3`) |
| **VLAN 60** | Management | `192.168.60.0/24` | `192.168.60.254` | `Fa0/6` (`SW-L2-0..3`) |
| **VLAN 70** | Network Printers | `192.168.70.0/24` | `192.168.70.254` | `Fa0/7` (`SW-L2-0..3`) |
| **Transit A–D** | L3 Inter-Switch Links | `192.168.80.0` – `110.0/24` | Point-to-Point L3 | Routed Uplinks |
| **Server / Edge** | DHCP, DNS, HTTP & Border | `192.168.120.0/24` | `192.168.120.254` | `D-SW3` Aggregation |
| **WAN Link** | `RTR-1` ↔ `RTR-2` Edge | `209.165.200.232/30` | `.233` / `.234` | `Gi0/0/1` |

---

## ⚙️ Core Technologies & Protocols

* **Inter-VLAN Routing & HSRP:** Configured on `SW-L3-1` (Active, priority `150` with `preempt`) and `SW-L3-2` (Standby, priority `100`), providing seamless gateway failover at `.254`. Server segment HSRP (Group 120) runs between `SW-L3-3` (`.5`, priority `150`) and `SW-L3-4` (`.6`, priority `100`).
* **Dynamic Routing (OSPF Area 0):** Single-area `OSPF Process 1` runs across `SW-L3-1`, `SW-L3-2`, `SW-L3-3`, `SW-L3-4`, and `RTR-1`. `RTR-1` injects a default route (`default-information originate`) toward `RTR-2`.
* **Link Aggregation (EtherChannel):** `LACP` (`mode active`) bundles parallel trunk links (`Fa0/8` + `Fa0/11`) into `Port-channel1` between access-switch pairs (`SW-L2-0` ↔ `SW-L2-1` and `SW-L2-2` ↔ `SW-L2-3`).
* **Centralized Services & DHCP Relay:** Every user SVI uses `ip helper-address 192.168.120.2` to forward DHCP broadcasts to the central server. DNS resolves `www.panoramahotel.com` to `192.168.120.4`.
* **Wireless LAN (WLAN):** Four Access Points (`AP0`, `AP1`, `AP2`, `AP4`) broadcast the `Default` SSID mapped to `VLAN 1` (`192.168.1.0/24`) for seamless client roaming.
* **Edge Translation (PAT / NAT Overload):** `RTR-1` translates internal `192.168.0.0/16` traffic (matched via ACL 1) onto its external interface `Gi0/0/1` (`209.165.200.233`).
* **Management Hardening:** Devices are secured with encrypted **SSH** remote access, `enable secret`, local authentication, password encryption, and legal MOTD banners.

---

## 📦 Device Inventory

* **4×** Cisco 2960 Access Switches
* **5×** Cisco 3650 Multilayer Switches
* **2×** Cisco ISR4331 Routers
* **3×** Centralized Servers (DHCP, DNS, HTTP)
* **4×** Wireless Access Points
* **27×** Desktop PCs, **4×** Laptops, **2×** Smartphones, **4×** Printers

---

## 📂 Repository Contents

* `Project_FINAL2 معدل.pkt` — Complete Cisco Packet Tracer topology and device configurations.
* `Ponorama Hotel Final.pdf` — Full technical documentation, IP plan, CLI snippets, and verification test matrix (`T01`–`T09`).
* `Panorama_Hotel_Network_Architecture.pdf` — Executive architectural presentation and visual blueprints.

---

## 👨‍💻 Author

| Engineer | Student ID | Role | LinkedIn | GitHub |
| :--- | :--- | :--- | :--- | :--- |
| **Mohamed Ali Elsaeid** | `272552` | Full Project Architecture, Configuration & Implementation | [LinkedIn](https://www.linkedin.com/in/mohamed-ali-a881aa339) | [@mohamedali206800-hub](https://github.com/mohamedali206800-hub) |
