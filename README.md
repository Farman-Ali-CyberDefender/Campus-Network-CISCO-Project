# Albion University Network Topology

Design, implementation, and evaluation of a two-campus network topology for **Albion University** using **Cisco Packet Tracer**. The topology provides end-to-end connectivity across administrative departments, academic faculties, student labs, and internal/external servers using **VLANs**, **RIPv2**, **DHCP**, and **Static Routing**.

---

## Project Overview

- **Objective:** Ensure scalability, performance, reliability, and logical security across two campuses.
- **Tool:** Cisco Packet Tracer.
- **Core Technologies:** VLAN Segmentation, Inter-VLAN Routing (Layer 3 Switch), DHCP, RIPv2, Static Routing.

---

## Network Design Architecture

### Main Campus
- **Building A:** Administrative departments (HR, Finance, Management) and Faculty of Business. Each department runs on its own VLAN with DHCP provided by the router.
- **Building B:** Faculty of Engineering/Computing and Faculty of Art/Design, separated by distinct VLANs and IP subnets.
- **Building C:** Student labs and IT Department hosting the internal Web Server and FTP Server on a dedicated secure VLAN.

### Branch / Smaller Campus
- **Faculty of Health and Sciences:** Divided across floors, with each floor assigned its own VLAN and IP subnet for logical traffic separation.

### Core Routing & External Access
- **Dynamic Routing (RIPv2):** Configured between main and branch campus routers for inter-subnet communication.
- **Static Routing:** Used to reach the external Email Server hosted in the cloud.

---

## VLAN & Subnet Allocation

| VLAN | Department / Role | Subnet |
| :--- | :--- | :--- |
| VLAN 10 | HR | `192.168.1.0/24` |
| VLAN 20 | Finance | `192.168.2.0/24` |
| VLAN 30 | Business | `192.168.3.0/24` |
| VLAN 40 | Engineering & Computing (E&C) | `192.168.4.0/24` |
| VLAN 50 | Art & Design (A&D) | `192.168.5.0/24` |
| VLAN 60 | Student Lab / Dept | `192.168.6.0/24` |
| VLAN 70 | IT Department / Servers | `192.168.7.0/24` |
| VLAN 80 | Staff / Dept | `192.168.8.0/24` |
| VLAN 90 | Branch Campus Subnet | `192.168.9.0/24` |
| VLAN 100 | Branch Campus Subnet | `192.168.10.0/24` |

*(Note: Report documentation examples also reference `192.168.10.0/24` and `192.168.20.0/24` for DHCP and RIPv2 snippets.)*

---

## Key Configurations

### 1. VLAN Configuration (Switch)
See [`configs/switch-vlan.cfg`](configs/switch-vlan.cfg) for creating VLANs (`10` HR, `20` Finance, `30` Business) and assigning access ports (`gigabitethernet 0/1-24`).

### 2. DHCP Configuration (Building A Router)
See [`configs/router-dhcp.cfg`](configs/router-dhcp.cfg) for the `AdminPool` DHCP configuration, default gateway, DNS (`8.8.8.8`), and excluded address range.

### 3. Routing Configuration (RIPv2 & Static Route)
See [`configs/router-ripv2.cfg`](configs/router-ripv2.cfg) for RIPv2 dynamic routing and the default static route (`0.0.0.0 0.0.0.0`) to the external email server.

---

## Verification & Testing

Connectivity was verified using **ICMP Ping** and **Cisco Packet Tracer Simulation Mode (PDU list)**:
- **Ping `192.168.9.3`:** 4 sent, 4 received, 0% packet loss (Min: `1ms`, Max: `11ms`, Avg: `8ms`).
- **Ping `192.168.10.3`:** 4 sent, 4 received, 0% packet loss (Min: `1ms`, Max: `11ms`, Avg: `4ms`).
- **PDU Verification:** Successful ICMP exchanges between `PC1` <-> `MAIL-SERVER`, `MAIL-SERVER` <-> `PC8`, and `PC9` <-> `PC0`.

---

## Evaluation Summary

- **Performance:** VLAN segmentation and RIPv2 reduce broadcast domains and optimize traffic routing.
- **Scalability:** New departments and devices can be added easily via VLANs, DHCP, and dynamic routing.
- **Reliability:** Logical isolation contains department-level issues; failover/redundancy can be added in future upgrades.
- **Security:** Isolates sensitive departments (IT, HR) from student networks, with support for future ACL enforcement.
