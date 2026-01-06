# Secure Enterprise Network Design – Cisco Packet Tracer

## Project Overview
This project presents the design and implementation of a secure enterprise network using **Cisco Packet Tracer**. The network simulates a real-world organizational environment with multiple departments, security zones, and remote connectivity while applying core networking and network security concepts.

The project focuses on ensuring secure communication, proper routing, centralized authentication, traffic control, monitoring, and encrypted connectivity between network segments.

## Network Design & Implementation
The network is built using an efficient **subnetting and IP addressing scheme** to optimize address utilization and ensure scalability. All devices are assigned IP addresses correctly, and internal connectivity is verified using ICMP (ping).

Dynamic routing is implemented using **OSPF (Open Shortest Path First)** to enable automatic route exchange between routers. To enhance routing security, **OSPF authentication** is configured on all interfaces, protecting the network from unauthorized routing updates.

## Security Configuration
All network devices are secured by configuring strong passwords and enabling **SSH** for secure remote access. Device configurations are saved to ensure persistence after reloads.

The project applies **AAA (Authentication, Authorization, and Accounting)** to control access to network devices. Local AAA authentication is implemented alongside centralized authentication using **TACACS+** and **RADIUS** servers, providing improved security, centralized user management, and better access control.

## Monitoring & Management
To support monitoring and troubleshooting, a **Syslog server** is configured to collect logs from network devices in a centralized location. Additionally, an **NTP server** is deployed to synchronize time across all devices, ensuring accurate timestamps for logs and security events.

## Traffic Control & Firewall
Traffic filtering and access control are enforced using **Access Control Lists (ACLs)** to restrict and permit traffic based on defined security policies.  
A **Zone-Based Policy Firewall (ZPF)** is implemented to provide stateful firewall inspection between different security zones, including internal networks and the DMZ. Public-facing services are isolated within the DMZ to reduce potential security risks.

## VPN Configuration
To ensure secure communication between remote sites, a **site-to-site VPN** is configured. The VPN provides encrypted data transmission over untrusted networks, ensuring confidentiality and integrity of exchanged data.

## Features Summary
- Subnetting and IP address distribution
- Internal and inter-network connectivity testing
- OSPF routing with authentication
- Secure device access using passwords and SSH
- AAA authentication (Local, TACACS+, RADIUS)
- Syslog server configuration
- NTP server configuration and time synchronization
- Access Control Lists (ACLs)
- Zone-Based Policy Firewall (ZPF)
- Site-to-site VPN
- Configuration saved on all devices

## Technologies Used
- Cisco Packet Tracer  
- OSPF Routing Protocol  
- AAA (Local, TACACS+, RADIUS)  
- ACLs & Zone-Based Firewall  
- VPN  
- Syslog & NTP  

## Project Objectives
- Apply network security concepts in a practical scenario
- Design a scalable and secure enterprise network
- Understand centralized authentication and access control
- Implement monitoring, firewall, and VPN technologies

## Author
Computer & Artificial Intelligence Student  
Network Security Project
