# 📡 Cisco Packet Tracer – Multi-LAN Network with Static Routing, DHCP, DNS & Web Servers

## 📌 Project Overview

This project simulates a **multi-LAN enterprise network** in Cisco Packet Tracer, using multiple routers and switches to interconnect four LANs. The network includes:

- **Two user LANs** (LAN A and LAN B)
- **A server LAN** (LAN C) acting as a "public network" with DNS + Web servers
- **A services LAN** (LAN D) providing DHCP and TFTP services

The goal is to allow PCs from LAN A and LAN B to communicate across networks and access services such as DNS resolution (google.com, facebook.com, etc.), HTTP servers, and DHCP addressing.

---

## 🧩 Network Topology

The topology is divided into **4 LAN segments**:

### 🔹 LAN A (Users)
- **PCs:** PC1 – PC6
- **Switch:** 2960-24TT
- **Router:** RouterA
- **Network:** `192.168.1.0/24`
- **Gateway:** `192.168.1.1`

### 🔹 LAN B (Users + Private DNS Server)
- **PCs:** PC7 – PC15
- **Switch:** 2960-24TT
- **Router:** RouterB
- **Network:** `192.168.2.0/24`
- **Gateway:** `192.168.2.1`
- **Private DNS Server:** `192.168.2.8`

### 🔹 LAN C (Public DNS + Web Servers)
- **Switch:** 2960-24TT
- **Router:** RouterCentral (R3)
- **Network:** `192.168.3.0/24`
- **Gateway:** `192.168.3.1`
- **Public DNS Server:** `192.168.3.8`

**Web servers hosted in this LAN:**
- google.com
- facebook.com
- x.com
- instagram.com

### 🔹 LAN D (DHCP + TFTP + Users)
- **Switch:** 2960-24TT
- **Router:** RouterCentral (R3)
- **Network:** `192.168.4.0/24`
- **Gateway:** `192.168.4.1`

**Services hosted in this LAN:**
- DHCP Server
- TFTP Server
- **PCs:** PC16 – PC20

---

## 🔗 WAN Links (Serial Connections)

Routers are interconnected using serial links:

| Connection | Network | RouterB | RouterCentral |
|------------|---------|---------|---------------|
| **RouterB ↔ RouterCentral** | `11.0.0.0/8` | `11.0.0.1` | `11.0.0.2` |
| **RouterA ↔ RouterCentral** | `12.0.0.0/8` | `12.0.0.1` | `12.0.0.2` |

---

## ⚙️ Main Configuration Implemented

### ✅ Static Routing (Inter-LAN Connectivity)
Static routes were configured to ensure full communication between LANs.

**Example (RouterB):**
- Routes to LAN C and LAN D via RouterCentral

**Example (RouterCentral):**
- Routes back to LAN A and LAN B via RouterA / RouterB

### ✅ DHCP Server (LAN D)
LAN D uses DHCP to automatically assign IP addresses to PC16–PC20.

**DHCP settings:**
- Network: `192.168.4.0/24`
- Default Gateway: `192.168.4.1`
- DNS Server: `192.168.3.8`
- Start IP: `192.168.4.10`

### ✅ DNS Services
Two DNS approaches were tested:

**1) Private DNS (LAN B)**
- Server IP: `192.168.2.8`
- Stores local A records for internal PCs

**2) Public DNS (LAN C)**
- Server IP: `192.168.3.8`
- Stores domain records:
  - `google.com`
  - `www.google.com`
  - `facebook.com`
  - `x.com`
  - `instagram.com`

### ✅ HTTP Web Servers
Each domain is hosted on a dedicated server in LAN C, with HTTP service enabled.

---

## 🛠️ Troubleshooting & Fixes

During implementation, common network issues were detected and resolved:

| Issue | Solution |
|-------|----------|
| **Duplicate IP Address (DUPADDR)** error caused by assigning `192.168.4.10` to a router interface | ✅ Changed router LAN D interface to `192.168.4.1` |
| **Incorrect DNS configuration** on DHCP clients | ✅ Set DHCP option DNS = `192.168.3.8` |
| **Missing routes** between routers | ✅ Configured static routes in all routers |

---

## 🧪 Testing & Verification

From **LAN B (PC7)**, the following tests were performed:

```bash
ping 192.168.2.1          # Ping to gateway
ping 11.0.0.2             # Ping to RouterCentral WAN interface
ping 192.168.3.8          # Ping to Public DNS
ping google.com           # DNS resolution test
```

**Web access** was verified using the browser (HTTP).

---

## 🛠️ Tools Used

- **Cisco Packet Tracer**
- **Routers:** Cisco 1941
- **Switches:** Cisco 2960-24TT
- **Servers:** Server-PT (DNS, DHCP, HTTP, TFTP)

---

## 📂 Project Files

- `network-project.pkt` – Packet Tracer project file
- `README.md` – This documentation

---

## 🎯 Skills Demonstrated

- Network design with multiple LANs
- Static routing between routers
- DHCP configuration and IP addressing
- DNS configuration (private + public)
- Web server (HTTP) setup
- Troubleshooting:
  - Duplicate IP conflicts
  - Missing routing entries
  - DNS resolution failures

---

## 👨‍💻 Author

**Leonardo Armando Amaro Aguilar**  
*Electronics Engineering Student*  
*Networking & IT Projects*

---

## 📜 License

This project is open source and available for educational purposes.