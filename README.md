# Dynamic Routing with OSPF (Cisco Packet Tracer)

This project demonstrates a redundant, three-router enterprise network topology configured with **OSPF (Open Shortest Path First)** dynamic routing in **Cisco Packet Tracer**. It showcases automatic route discovery, neighbor adjacency formation, and load balancing across multiple WAN links.

## 🌐 Network Topology
![Network Topology](topology.png)

## 📋 IP Addressing Table

| Device / Segment | Interface | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **Router R0** | Fa2/0 | `192.168.1.1` | `255.255.255.0` | N/A |
| **Router R0** | Se0/0 (DCE) | `10.0.0.1` | `255.0.0.0` | N/A |
| **Router R0** | Se1/0 (DCE) | `12.0.0.1` | `255.0.0.0` | N/A |
| **Router R1** | Fa2/0 | `192.168.2.1` | `255.255.255.0` | N/A |
| **Router R1** | Se1/0 (DTE) | `10.0.0.2` | `255.0.0.0` | N/A |
| **Router R1** | Se0/0 (DCE) | `11.0.0.1` | `255.0.0.0` | N/A |
| **Router R2** | Fa2/0 | `192.168.3.1` | `255.255.255.0` | N/A |
| **Router R2** | Se1/0 (DTE) | `11.0.0.2` | `255.0.0.0` | N/A |
| **Router R2** | Se0/0 (DTE) | `12.0.0.2` | `255.0.0.0` | N/A |
| **PC0 / PC1 (LAN 1)** | NIC | `192.168.1.10` / `.11` | `255.255.255.0` | `192.168.1.1` |
| **PC2 / PC3 (LAN 2)** | NIC | `192.168.2.12` / `.13` | `255.255.255.0` | `192.168.2.1` |
| **PC4 / PC5 (LAN 3)** | NIC | `192.168.3.14` / `.15` | `255.255.255.0` | `192.168.3.1` |

## ⚙️ Key Configurations Implemented
* **Hardware Modularity:** Customized `Router-PT` devices with Serial and FastEthernet modules for full-mesh connectivity.
* **Redundant WAN Mesh:** Interconnected `R0`, `R1`, and `R2` via Serial point-to-point links (`10.0.0.0/8`, `11.0.0.0/8`, `12.0.0.0/8`) with `clock rate 64000` configured on DCE interfaces.
* **Single-Area OSPF (`Area 0`):** Enabled `router ospf 1` on all routers and advertised directly connected networks using inverse wildcard masks (`0.0.0.255` and `0.255.255.255`).

## 📂 Repository Contents
* `r0-config.txt` - Running configuration (`show running-config`) for Router R0.
* `r1-config.txt` - Running configuration (`show running-config`) for Router R1.
* `r2-config.txt` - Running configuration (`show running-config`) for Router R2.
* `topology.png` - Network topology diagram.

## ✅ Verification & Testing
* **`show ip ospf neighbor`:** Verified `FULL` neighbor adjacencies across all connected router interfaces.
* **`show ip route`:** Confirmed dynamic learning of remote subnets (`O` routes) and equal-cost load balancing.
* **`ping`:** Validated end-to-end reachability across all three LAN segments (`192.168.1.0/24`, `192.168.2.0/24`, and `192.168.3.0/24`).
