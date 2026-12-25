# RECONNAISSANCE REPORT

## 1. Introduction

Reconnaissance is the initial phase of cybersecurity assessment. It involves collecting information about a target system, network or organisation to understand its digital presence, identify potential entry points and gather information for further security analysis.

This activity focuses on both passive and active reconnaissance techniques using different tools and methods.

## 2. Objectives

1. Understand passive and active reconnaissance techniques.
2. Gather domain and DNS information using WHOIS and nslookup.
3. Explore publicly available information using Google Dorking.
4. Identify internet-exposed assets using Shodan.
5. Perform host discovery using Ping Sweep.
6. Identify running services through Banner Grabbing.

## 3. Passive Reconnaissance

Passive reconnaissance involves collecting information about a target without directly interacting with its systems or infrastructure.

### 3.1 WHOIS Lookup

WHOIS is used to retrieve publicly available domain registration information.

**Objective:** To identify domain registration details such as registrar, registration dates, name servers and other available information.

**Tool Used:** WHOIS

**Procedure:**

WHOIS lookup was performed to collect publicly available registration information about the target domain.

**Observations:**

[Add your actual WHOIS findings here.]

**Screenshot:**

![WHOIS Lookup](Screenshots/WHOIS.png)

### 3.2 DNS Lookup Using nslookup

nslookup is a command-line tool used to query DNS servers and retrieve information about domain names and their associated IP addresses.

**Objective:** To identify DNS records and resolve domain names into IP addresses.

**Tool Used:** nslookup

**Command:**

```bash
nslookup domain.com
```

**Observations:**

[Add your actual DNS lookup results here.]

**Screenshot:**

![nslookup Results](Screenshots/nslookup.png)

### 3.3 Google Dorking

Google Dorking uses advanced Google search operators to discover publicly indexed information about websites and domains.

**Objective:** To identify publicly accessible information through advanced search queries.

**Tool Used:** Google Search

**Examples of Search Operators:**

```text
site:example.com
filetype:pdf site:example.com
intitle:index.of
```

**Observations:**

[Add your actual search findings here.]

**Screenshot:**

![Google Dorking](Screenshots/Google_Dorking.png)

### 3.4 Shodan

Shodan is a search engine that identifies internet-connected devices and publicly exposed services.

**Objective:** To explore publicly available information about internet-facing hosts and services.

**Tool Used:** Shodan

**Observations:**

[Add your actual Shodan findings here.]

**Screenshot:**

![Shodan Results](Screenshots/Shodan.png)

## 4. Active Reconnaissance

Active reconnaissance involves directly interacting with the target system or network to collect information about its availability, services and configuration.

### 4.1 Ping Sweep

Ping Sweep is a network discovery technique used to identify active hosts within a specified IP address range.

**Objective:** To identify active devices in the target network.

**Tool Used:** Nmap / Ping

**Example Command:**

```bash
nmap -sn 192.168.56.0/24
```

**Observations:**

[Add your actual Ping Sweep results here.]

**Screenshot:**

![Ping Sweep](Screenshots/Ping_Sweep.png)

### 4.2 Banner Grabbing

Banner Grabbing is a technique used to collect information about services running on open ports. It can reveal service names, software versions and other server details.

**Objective:** To identify services and their version information on the target system.

**Tools Used:** Netcat / Nmap

**Example Command:**

```bash
nc -nv 192.168.56.101 21
```

**Observations:**

[Add your actual Banner Grabbing results here.]

**Screenshot:**

![Banner Grabbing](Screenshots/Banner_Grabbing.png)

## 5. Results and Findings

The reconnaissance activity covers passive and active information-gathering techniques.

Passive reconnaissance focuses on publicly available domain, DNS and internet exposure information.

Active reconnaissance focuses on identifying live hosts and collecting service information through direct interaction with the authorized lab network.

The actual findings and observations will be documented based on the results obtained from each activity.

## 6. Conclusion

The reconnaissance activity provides an understanding of different information-gathering techniques used in cybersecurity assessments.

WHOIS, nslookup, Google Dorking and Shodan help collect publicly available information, while Ping Sweep and Banner Grabbing help identify active hosts and running services.

These techniques provide useful information for understanding the target environment and preparing for further security assessment.
