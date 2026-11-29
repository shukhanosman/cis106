# Deliverable 2 – Setting Up the Web Server

## 1. Server Hardware Specifications (Virtual Machine Settings)

The Debian Web Server virtual machine was created using Oracle VirtualBox. The virtual machine settings are shown in the screenshot below.

![img](webserver_properties.png)

**Virtual Machine Specifications:**

- **Operating System:** Debian 13 Trixie (64-bit)
- **Memory (RAM):** 2048 MB (2 GB)
- **Processors:** 2
- **Video Memory:** 256 MB
- **Storage:** 20 GB
- **Network Adapter:** Intel PRO/1000 MT Desktop (NAT)
- **Graphics Controller:** VMSVGA

---

## 2. Debian Login Screen

The screenshot below shows the Debian server console after logging in to the server.

<img src="debian_login_screen.png" width="700" alt="Debian login screen">

---

## 3. IP Address of the Debian Server Virtual Machine

To find the IP address of my Debian Server virtual machine, I used the following command:

```bash
ip -br addr

