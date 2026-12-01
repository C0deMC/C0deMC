# Hello, I'm Miguel Carrera  
<a href="https://www.linkedin.com/in/mcarrera01/"><img src="https://img.shields.io/badge/-LinkedIn-0072b1?&style=for-the-badge&logo=linkedin&logoColor=white" /></a>  

---

## 🧭 Objective

I am a passionate and driven Cybersecurity and Computer Networking student focused on building a career in cybersecurity and networking. My academic journey and hands-on technical experience have fueled a deep interest in securing digital systems, understanding cyber threats, and protecting data integrity. I am actively expanding my skills in areas such as network configuration and troubleshooting, system administration, and network security, with a goal of contributing to the field through continuous learning, practical application, and professional growth.

---

## 💡 Skills

| Skill                                             | Associated Coursework or Project                        |
|--------------------------------------------------|----------------------------------------------------------|
| Cisco Switch & Router Configuration (IOS CLI)     | [Cisco Networking Labs](#-cisco-networking-labs)         |
| VLANs, 802.1Q Trunking & Inter-VLAN Routing       | [Cisco Networking Labs](#-cisco-networking-labs)         |
| Network Troubleshooting                           | [Fixing a Broken Multi-VLAN Network](#-featured-fixing-a-broken-multi-vlan-network) |
| DHCP, EtherChannel & Switch Security              | [Cisco Networking Labs](#-cisco-networking-labs)         |
| Wireless Network Configuration                    | [Cisco Networking Labs](#-cisco-networking-labs)         |
| Operating System Installation & Configuration    | Operating Systems Course                                 |
| Functional Testing & Root Cause Analysis         | Manufacturing Test Technician                            |
| SQL and Relational Databases                     | SQL & Database Theory Course                             |
| HTML/CSS for Front-End Web Development           | Web Development Coursework                               |
| Hardware Assembly and System Integration         | Manufacturing Test Technician                            |
| Quality Assurance and Documentation              | Manufacturing Test Technician                            |
| Virtualization & Lab Environment Setup           | <a href="https://github.com/C0deMC/Virtual-Machine-Setup">Virtual Machine Setup Guide</a> |


---

## 🧰 Tools

### Networking
<div>
  <img src="https://img.shields.io/badge/-Cisco_IOS-1BA0D7?&style=for-the-badge&logo=Cisco&logoColor=white" />
  <img src="https://img.shields.io/badge/-Packet_Tracer-1BA0D7?&style=for-the-badge&logo=Cisco&logoColor=white" />
</div>

### System & Hardware
<div>
  <img src="https://img.shields.io/badge/-Windows_10-0078D6?&style=for-the-badge&logo=Windows&logoColor=white" />
  <img src="https://img.shields.io/badge/-Linux-000000?&style=for-the-badge&logo=Linux&logoColor=white" />
  <img src="https://img.shields.io/badge/-VirtualBox-183A61?&style=for-the-badge&logo=VirtualBox&logoColor=white" />
</div>

### Databases & Languages
<div>
  <img src="https://img.shields.io/badge/-SQL-4479A1?&style=for-the-badge&logo=MySQL&logoColor=white" />
  <img src="https://img.shields.io/badge/-Microsoft_Access-A4373A?&style=for-the-badge&logo=Microsoft&logoColor=white" />
  <img src="https://img.shields.io/badge/-HTML5-E34F26?&style=for-the-badge&logo=HTML5&logoColor=white" />
  <img src="https://img.shields.io/badge/-CSS3-1572B6?&style=for-the-badge&logo=CSS3&logoColor=white" />
</div>

### Project & Workflow
<div>
  <img src="https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=Jira&logoColor=white" />
</div>


---

## 🏫 Education

**Associate Degree in Cybersecurity and Computer Networking**  
**North Shore Community College** — Lynn, MA  
_In Progress_ · GPA: 3.9/4.0 · Phi Theta Kappa Honor Society

### Relevant Coursework

**Completed:**
- Computer Networks  
- Advanced Computer Networks  
- Cisco  
- Internet Networking and Security  
- Information Systems Disaster Recovery  
- Computer Hardware  
- Windows  
- Unix  
- Database Theory and Applications  
- Database Administration  
- SQL  
- Microsoft Access  
- HTML & CSS  
- Web Programming with PHP & MySQL

---

## 🛠️ Experience

**Manufacturing Test Technician**  
*908 Devices — Boston, MA (Oct 2021 – May 2025)*

- Assembled and configured field forensics and life science devices, including hardware, cabling, and system setup  
- Installed operating systems and testing software on production builds  
- Troubleshot hardware, firmware, and system issues; conducted diagnostics and quality assurance  
- Created and managed issues in Jira, tracking them from first report through resolution  
- Prepared test reports and collaborated with the New Product Introduction (NPI) team on technical resolutions

---

## 🧪 Projects

### 🌐 Cisco Networking Labs

Hands-on Cisco Packet Tracer labs completed for my Cisco networking coursework at North Shore Community College. Each lab involved building or repairing a small enterprise network from the Cisco IOS command line and verifying the result with `show` commands and connectivity tests.

| Lab | Project | What I Did |
|-----|-------|------------|
| 1.1.7 | Locking Down a New Switch | Secured switch access with console and VTY passwords, moved management off the default VLAN 1, and used SSH instead of Telnet so credentials are not sent in plaintext |
| 1.6.2 | Bringing a Router Online | Configured and verified router interfaces using `show ip interface brief` and `show running-config` |
| 3.4.6 / 3.6.1 | Segmenting a Network with VLANs & Trunks | Created VLANs, assigned access ports, and configured 802.1Q trunks between switches |
| 4.2.7 | Connecting VLANs with Router-on-a-Stick | Configured router subinterfaces with 802.1Q encapsulation and a trunk link so hosts on separate VLANs and subnets could communicate |
| 4.4.9 | Fixing a Broken Multi-VLAN Network | Found and fixed five configuration faults in a broken network ([write-up below](#-featured-fixing-a-broken-multi-vlan-network)) |
| 4.5.1 | Inter-VLAN Routing Build Challenge | Built inter-VLAN routing for a multi-VLAN network |
| 6.4.1 | Bundling Switch Links with EtherChannel | Bundled multiple physical links between switches into a single logical link |
| 7.4.1 | Automating IP Addressing with DHCPv4 | Configured a router as a DHCPv4 server to assign addresses to hosts |
| 11.6.1 | Hardening Switch Ports | Applied Layer 2 security features to harden switch ports |
| 13.1.10 | Setting Up a Small-Office Wireless Network | Configured a wireless router and access point, managed DHCP address ranges, and re-addressed the LAN, renewing client leases afterward |

### 🔧 Featured: Fixing a Broken Multi-VLAN Network

In this lab, a network of one router, two switches, and several VLANs had stopped working: none of the devices could reach each other. I used ping tests along with `show running-config`, `show ip interface brief`, `show vlan brief`, `show interfaces trunk`, `show interfaces switchport`, `show spanning-tree`, and `show arp` to track down the problems, fixing one issue at a time and re-testing after each change.

**Problems found and fixed:**
1. **Router-facing port misconfigured:** The switch port connected to the router was set as an access port instead of a trunk. I converted it to a static trunk with the correct native VLAN and allowed-VLAN list.
2. **Wrong native VLAN on the router:** A router subinterface was incorrectly set as the native VLAN. I corrected its 802.1Q encapsulation and assigned the native VLAN to the proper subinterface, then verified the gateway address and confirmed connectivity.
3. **Missing VLAN:** One VLAN had never been created on a switch. I created and named it.
4. **Native VLAN mismatch:** The two ends of a switch-to-switch trunk disagreed on the native VLAN. I aligned both ends.
5. **VLAN blocked on a trunk:** A required VLAN was not allowed across the inter-switch trunk. I corrected the allowed-VLAN list while keeping an unauthorized VLAN off the trunks as required.

> _Skills Demonstrated: Structured Troubleshooting, VLANs, 802.1Q Trunking, Router-on-a-Stick, Cisco IOS Verification Commands, Documentation_

### [🖥️ Virtual Machine Setup Guide](https://github.com/C0deMC/Virtual-Machine-Setup)

This project provides a comprehensive guide to understanding, creating, and configuring virtual machines using VirtualBox. It covers BIOS setup, downloading ISO files, configuring hardware settings, and installing operating systems such as Kali Linux or Ubuntu. The project demonstrates key skills in virtualization, secure lab environments, and system configuration—essential foundations for cybersecurity, IT, and systems administration.

**Key Topics:**
- Type 1 vs Type 2 Hypervisors  
- VirtualBox installation and configuration  
- Operating system installation and VM resource allocation  
- Secure lab design for cybersecurity and experimentation  
- VirtualBox features like snapshots, shared folders, and NAT/bridged networking

> _Skills Demonstrated: Virtualization, Lab Setup, OS Configuration, Technical Documentation_

---

## 📜 Certifications

**Passed:**
- ✅ CompTIA A+ Core 1

**Planned:**

<div>
<img src="https://img.shields.io/badge/-A%2B_Core_2-C8202F?&style=for-the-badge&logo=CompTIA&logoColor=white" />
<img src="https://img.shields.io/badge/-Network%2B-007ACC?&style=for-the-badge&logo=CompTIA&logoColor=white" />
<img src="https://img.shields.io/badge/-Security%2B-FF0000?&style=for-the-badge&logo=CompTIA&logoColor=white" />
</div>

---

## 📫 Contact

- **Email:** carreramiguel92@gmail.com  
- **Phone:** 781-535-7215  
- **LinkedIn:** https://www.linkedin.com/in/mcarrera01/

---

Thank you for visiting my portfolio. I look forward to connecting and sharing more as my skills and experience continue to grow.
