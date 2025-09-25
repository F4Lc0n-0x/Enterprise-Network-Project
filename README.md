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
![Topology Screenshot](screenshots/topology.png)

- **Green Network (192.168.1.0/24)** → VLAN10 (Sales), VLAN20 (IT)  
- **Yellow Network (192.168.2.0/24)** → DHCP & DNS servers  
- Router R1 & R2 connecting the networks  
- ACL blocking host `192.168.1.2` from accessing Yellow Network  

---

## 🔹 Files
- `The Network Project2.pdf` → Project documentation (full report with configs & screenshots)  
- `lab.pkt` → Packet Tracer file  
- `screenshots/` → Screenshots of topology, configs, and testing  

---

## 🔹 How to Use
1. Download the `.pkt` file and open it in Cisco Packet Tracer.  
2. Test connectivity between PCs in different VLANs.  
3. Check DHCP & DNS configuration.  
4. Verify ACL rules (host 192.168.1.2 blocked from Yellow network).  

---

## 🔹 Future Improvements
- Add NAT for internet access  
- Integrate ASA Firewall  
- Setup Syslog/Monitoring for traffic logs  

---

## 👨‍💻 Author
**Your Name**  
- LinkedIn: [Your LinkedIn Profile](#)  
- GitHub: [Your GitHub Profile](#)
