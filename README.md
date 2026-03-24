# tryhackme-network-fundamentals

#  Network Fundamentals – TryHackMe Writeup

##  Overview
This repository contains my notes and understanding from the Network Fundamentals room on TryHackMe.  
It covers the core concepts of networking required for cybersecurity beginners.

------

##  Objectives
- Understand how networks operate  
- Learn OSI & TCP/IP models  
- Identify common protocols and ports  
- Understand IP addressing and DNS  
- Build a foundation for cybersecurity  

---

##  What is a Network?
A network is a group of connected devices that communicate with each other to share data.

### Types of Networks:
- **LAN (Local Area Network)** – Small networks (home, office)  
- **WAN (Wide Area Network)** – Large networks (Internet)  
- **MAN (Metropolitan Area Network)** – City-wide networks  

---------------

## OSI Model (7 Layers)

| Layer | Name | Function |
|------|------|---------|
| 7 | Application | User interaction |
| 6 | Presentation | Encryption & formatting |
| 5 | Session | Session management |
| 4 | Transport | Data transfer (TCP/UDP) |
| 3 | Network | IP addressing |
| 2 | Data Link | MAC addressing |
| 1 | Physical | Hardware transmission |

--------------

## TCP/IP Model

| Layer | Description |
|------|------------|
| Application | Top 3 OSI layers combined |
| Transport | TCP/UDP |
| Internet | IP routing |
| Network Interface | Physical network |

-----------

##  Common Protocols & Ports

| Protocol | Port | Description      |
|----------|------|------------------|
| HTTP     | 80   | Web traffic      |
| HTTPS    | 443  | Secure web       | 
| FTP      | 21   | File transfer    | 
| SSH      | 22   | Secure login     |
| DNS      | 53   | Domain resolution|
| SMTP     | 25   | Sending emails   |
| POP3     | 110  | Receiving emails |

--------

##  IP Addressing

An IP address identifies a device on a network.

### Types:
- **IPv4** – Example: 192.168.1.1  
- **IPv6** – Advanced addressing system  

### Private IP Ranges:
- 192.168.x.x  
- 10.x.x.x  
- 172.16.x.x – 172.31.x.x  

---

##  DNS (Domain Name System)

DNS converts domain names into IP addresses.

Example: google.com → 142.250.x.x

---

##  Packet Flow

1. DNS resolves domain → IP  
2. Request sent to server  
3. Data split into packets  
4. Packets travel through routers  
5. Reassembled at destination  

------

## TCP vs UDP

| Feature     | TCP        | UDP               |
|-------------|------------|-------------------|
| Reliability | High       | Low               |
| Speed       | Slower     | Faster            |
| Usage       | Web, Email | Streaming, Gaming |

---

##  Network Devices

- Router – Connects networks  
- Switch – Connects devices in LAN  
- Firewall – Filters traffic  
- Access Point – Provides WiFi  

----

##  Importance in Cybersecurity

- Network scanning  
- Traffic analysis  
- Exploitation  
- Defense mechanisms  

----

## Tools

- Wireshark – Packet analysis  
- Nmap – Network scanning  
- Netcat – Network communication  

---

##  Key Takeaways
- Networking is fundamental for cybersecurity  
- OSI & TCP/IP models are essential  
- Protocols & ports are critical in attacks and defense  
- Understanding traffic flow is important  

----

##  Future Learning Path
- Network Services  
- Web Fundamentals  
- Linux Fundamentals  

----

## Author
- Name: Your Name  
- Platform: TryHackMe  

------

##  Notes
This repository is part of my cybersecurity learning journey.  
More projects and writeups will be added soon.
