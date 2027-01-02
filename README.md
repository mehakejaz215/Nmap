# Nmap(Network Mapper)
Developed an Nmap Network Scanning Project to identify active hosts, detect open ports, and analyze network services. The project demonstrates basic network reconnaissance, service detection, and security assessment to identify potential vulnerabilities and improve network security.
# Nmap Network Scanning and Enumeration

## Introduction
Nmap (Network Mapper) is an open-source network scanning tool used for network discovery, security auditing, and information gathering. It helps identify active hosts, open ports, operating systems, and running services.

## Project Objective
The objective of this project is to understand the installation and practical usage of Nmap on Kali Linux using four important scanning commands.

## Environment
- Operating System: Kali Linux
- Terminal User: kali@kali
- Tool: Nmap
- Platform: Linux

## 1. Installation and Configuration

First, the Kali Linux terminal was opened.

**Step 1: Update package repositories**
```bash
sudo apt update
```

**Step 2: Install Nmap**
```bash
sudo apt install nmap -y
```

**Step 3: Verify installation**
```bash
nmap --version
```

After successful installation, Nmap version information is displayed.


## 2. Practical Demonstration

All practical scans were intended for authorized lab targets.

### Command 1: Host Discovery (-sn)

```bash
nmap -sn 10.0.2.2
```
<img width="990" height="627" alt="image" src="https://github.com/user-attachments/assets/ef974908-2902-4cc1-a891-6df0cf9b4d1f" />

**Functionality:** Discovers active devices on a network without performing port scanning.

**Result:** Displays the IP addresses of hosts that respond to discovery probes.

### Command 2: Operating System Detection (-O)

```bash
sudo nmap -O 10.0.2.2
```
<img width="980" height="356" alt="image" src="https://github.com/user-attachments/assets/ae702484-34d4-488d-a28c-4ac4eff01c01" />


**Functionality:** Attempts to identify the operating system running on the target machine.

**Result:** Provides an operating system guess and related fingerprint information.

### Command 3: Aggressive Scan (-A)

```bash
nmap -sV 10.0.2.2
```
<img width="986" height="318" alt="image" src="https://github.com/user-attachments/assets/8e55361d-14cf-4201-b0f7-7e0741d4eacf" />

**Functionality:** Combines OS detection, service version detection, script scanning, and traceroute.

**Result:** Provides detailed information about the target system and its network services.

### Command 4: Service Version Detection (-sV)

```bash
sudo nmap -A 10.0.2.2 
```
<img width="1002" height="622" alt="image" src="https://github.com/user-attachments/assets/625fe097-ad16-472f-a2a6-e621eaad8925" />

**Functionality:** Detects services running on open ports and attempts to identify their software versions.

**Result:** Displays detected services, port numbers, and possible service versions.

*Note: Replace the example IP addresses with the IP address of your authorized lab target.*

## 3. Results and Observations

| Command | Purpose |
|---|---|
| -sn | Host discovery |
| -O | OS detection |
| -A | Aggressive scanning |
| -sV | Service version detection |

The practical demonstrated different Nmap scanning capabilities and how they help gather network information.

## 4. Common Issues and Troubleshooting

- Command not found: Install Nmap using APT.
- Permission denied: Use sudo where required.
- Host seems down: Verify that the target is online.
- OS detection failure: Ensure the target provides sufficient network responses.

## 5. Real-World Applications

- Network inventory and asset discovery.
- Identifying exposed network services.
- Security auditing.
- Operating system identification.
- Network troubleshooting.

## 6. Conclusion

This project provided practical experience with Nmap installation and network scanning on Kali Linux. By using four important commands, I learned how to discover active hosts, identify operating systems, detect running services, and gather detailed information about network devices.

Nmap is an important tool in cybersecurity and network administration, especially during authorized security assessments.

## References
- https://nmap.org/
- https://www.kali.org/tools/nmap/
- https://nmap.org/book/man.html
