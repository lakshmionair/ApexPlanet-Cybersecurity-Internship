# APEXPLANET CYBERSECURITY AND ETHICAL HACKING INTERNSHIP

# TASK 1 – LAB SETUP REPORT

**Internship Domain:** Cybersecurity and Ethical Hacking  
**Task:** Foundation and Environment Setup  
**Organization:** ApexPlanet Software Pvt. Ltd.  
**Name:** LAKSHMI O 


---

## 1. Introduction

A cybersecurity laboratory provides a safe environment to learn and practise cybersecurity techniques.

The objective of this task was to establish a virtual cybersecurity lab using Kali Linux and Metasploitable 2. The lab was configured using Oracle VirtualBox to practise basic network connectivity testing, network scanning, and packet analysis.

## 2. Objectives

- Install and configure Kali Linux.
- Set up Metasploitable 2 as a vulnerable target machine.
- Configure a Host-only network between virtual machines.
- Verify connectivity between the machines.
- Perform network scanning using Nmap.
- Capture and analyse network packets using Wireshark.

## 3. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Oracle VirtualBox | Virtual machine management |
| Kali Linux | Security testing environment |
| Metasploitable 2 | Intentionally vulnerable lab target |
| Nmap | Network scanning and service detection |
| Wireshark | Network packet analysis |

## 4. Kali Linux Installation

Kali Linux is a Debian-based Linux distribution widely used for penetration testing and cybersecurity activities.

Steps performed:
1. Downloaded the Kali Linux virtual machine image.
2. Installed Oracle VirtualBox.
3. Imported and configured Kali Linux in VirtualBox.
4. Started the Kali Linux virtual machine.
5. Verified that Kali Linux was running successfully.

**Screenshot 1: Kali Linux running in VirtualBox**

![Kali Linux](Screenshots/Kali%20linux.png)

## Figure 1: Kali Linux Installation

## 5. Metasploitable 2 Installation

Metasploitable 2 is an intentionally vulnerable virtual machine designed for cybersecurity training and penetration-testing practice.

Steps performed:
1. Downloaded Metasploitable 2.
2. Extracted the downloaded archive.
3. Created a new virtual machine in VirtualBox.
4. Attached the existing Metasploitable virtual disk.
5. Started the virtual machine.
6. Logged in using the default credentials.

**Default login:**
- Username: msfadmin
- Password: msfadmin

**Screenshot 2: Metasploitable 2 running successfully**

![Metasploitable](Screenshots/Metasploitable.png)

## 6. Virtual Network Configuration

Both Kali Linux and Metasploitable 2 were configured using the same Host-only Adapter in Oracle VirtualBox.

Host-only networking allows the virtual machines to communicate with each other through a private virtual network.

Configuration:
- Kali Linux: Host-only Adapter
- Metasploitable 2: Host-only Adapter
- Same Host-only network adapter selected for both machines.

The vulnerable target was not configured using Bridged networking.

**Screenshot 3: Kali Linux network settings**

![Kali Network](Screenshots/4%20kali%20linux%20network.png)

**Screenshot 4: Metasploitable 2 network settings**

![Metasploitable Network](Screenshots/Metasploitable%20network%20settings.png)

## 7. IP Address Configuration

IP addresses were checked on both virtual machines to identify their network addresses.

Command used in Kali Linux:

```bash
ip a
```

The Metasploitable 2 IP address was identified and used as the target address for connectivity testing and network scanning.

**Kali Linux IP Address:** 192.168.56.102

**Metasploitable 2 IP Address:** 192.168.56.101

**Screenshot 5: IP address information**

![Kali IP](Screenshots/5%20kali%20ip%20ad.png)
![Metasploitable IP](Screenshots/Metasploitable%20ip%20ad.png)

## 8. Network Connectivity Testing Using Ping

The ping command was used to verify communication between Kali Linux and Metasploitable 2.

Command:

```bash
ping -c 4 TARGET_IP
```

The command sends four ICMP packets to the target machine.

**Result:** Successful communication between the two virtual machines was verified.

**Screenshot 6: Successful ping connectivity test**

![Ping Test](Screenshots/Ping%20test.png)

## 9. Network Scanning Using Nmap

Nmap (Network Mapper) is a cybersecurity tool used for network discovery, port scanning, and service detection.

An Nmap service version detection scan was performed from Kali Linux against the Metasploitable 2 lab target.

Command:

```bash
nmap -sV TARGET_IP
```

The scan was used to identify open ports and the services running on the target machine.

## 10. Packet Capture and Analysis Using Wireshark

Wireshark is a network protocol analyzer used to capture and inspect network traffic.

Steps performed:
1. Opened Wireshark in Kali Linux.
2. Selected the active network interface.
3. Started packet capture.
4. Generated network traffic using the ping command.
5. Applied the display filter `icmp`.
6. Observed ICMP Echo Request and Echo Reply packets.
7. Saved the packet capture file in PCAPNG format.

**Result:** ICMP traffic generated during the connectivity test was captured and inspected using Wireshark.

**Screenshot 8: Wireshark ICMP packet capture**

![Wireshark Capture](Screenshots/Wireshark.png)

![Wireshark Analysis](Screenshots/9.wireshark.png)

**Packet Capture File:** ApexPlanet_Task1_Packetcapture.pcapng

## 11. Challenges Faced

During the lab setup, the following activities required attention:

- Configuring the virtual machines correctly.
- Attaching the existing Metasploitable virtual disk.
- Configuring both machines to use the same Host-only network.
- Verifying network connectivity.
- Performing network scanning and packet capture.

These activities helped improve my understanding of virtual machine configuration and basic network troubleshooting.

## 12. Learning Outcomes

Through this practical task, I learned:

- How to install and configure Kali Linux.
- How to set up Metasploitable 2 in VirtualBox.
- How Host-only networking works.
- How to verify connectivity using ping.
- How to perform service detection using Nmap.
- How to capture and analyse ICMP packets using Wireshark.
- How to establish a basic cybersecurity practice environment.

## 13. Conclusion

I successfully established a basic cybersecurity laboratory using Oracle VirtualBox, Kali Linux, and Metasploitable 2.

Both virtual machines were configured using Host-only networking, and their communication was verified using ping. I also performed an Nmap service scan and captured ICMP traffic using Wireshark.

This practical exercise provided valuable hands-on experience with virtual environments, network scanning, and packet analysis, forming a foundation for further cybersecurity learning.

---

**END OF LAB SETUP REPORT**
