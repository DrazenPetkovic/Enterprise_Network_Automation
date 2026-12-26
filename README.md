# Enterprise Network Automation with Python & Netmiko
**[Watch the full run and code walkthrough](https://www.linkedin.com/feed/update/urn:li:activity:7520031006200995840/)**

![Network Topology](Topology.JPG)

## Project Overview
This repository contains an end-to-end network automation project developed to configure and manage a complex Cisco enterprise network environment simulated in GNS3. The core of this project is a robust, Object-Oriented Python script (`ConfigureNetwork.py`) utilizing the `netmiko` library to push configurations to multiple routing and switching devices dynamically. 

This project demonstrates scalable infrastructure management by separating Python logic from configuration data, ensuring a clean and modular architecture.

## Technologies & Tools
* **Programming:** Python 3
* **Libraries:** Netmiko (SSH connection handling)
* **Simulation Environment:** GNS3 (Cisco IOU/vIOS images, Docker Automation Container, VPCS)
* **Design Pattern:** Object-Oriented Programming (OOP)

## Automated Network Features
* VLAN Configuration and Inter-VLAN Routing
* OSPF Dynamic Routing & Passive Interfaces
* DHCP Server Provisioning
* Access Control Lists (ACLs) for security
* Network Address Translation (NAT)
* EtherChannel and 802.1Q Trunking

## Repository Structure
* `ConfigureNetwork.py`: Main automation script.
* `Documentation.docx`: Step-by-step explanation of how the script works.
* `Topology.JPG`: Network topology.

Device configuration files are not included. See the video for a full run.

## Deployment Notes
* **Spanning Tree Protocol (STP) Convergence:** PortFast is not explicitly configured on edge ports in this specific lab. After booting the full GNS3 topology, it is highly recommended to wait at least one minute for STP to converge before executing the Python script.
* **Separation of Concerns:** The script reads device settings from external text files, so network parameters can change without editing the Python code.

## Video Demonstration
https://www.linkedin.com/feed/update/urn:li:activity:7520031006200995840/
