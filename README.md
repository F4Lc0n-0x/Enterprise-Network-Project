# Enterprise Network Project

This project simulates a small enterprise network using **Cisco Packet Tracer**.  
It demonstrates essential networking concepts and services including VLANs, DHCP, DNS, and ACLs.

---

## 🔹 Features
- VLAN segmentation (Sales, IT, HR)
- Inter-VLAN routing (Router-on-a-stick)
- DHCP server for dynamic IP allocation
- DNS server for name resolution
- Access Control Lists (ACLs) to control the traffic
- Network testing with ping, DNS lookup, and browser access

---

## 🔹 Network Topology
![Topology Screenshot](NetworkTopology.png)

- **Green Network (192.168.1.0/24)** → VLAN10 (Sales), VLAN20 (IT)  
- **Yellow Network (192.168.2.0/24)** → DHCP & DNS servers  
- Router R1 & R2 connecting the networks  
- ACL blocking host `192.168.1.2` from accessing Yellow Network  

---

## 🔹 Files
- `The Network Project2.pdf` → Project documentation (full report with configs & screenshots)   
- `screenshots/` → Screenshot of topology 

---

## 👨‍💻 Author
**MAZEN BAYOUMI**  
- LinkedIn: [https://www.linkedin.com/in/mazen-mohamed-134844366](#)  
- GitHub: [https://github.com/F4Lc0n-0x?tab=repositories](#)
