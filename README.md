# Linux System Information & Network Connectivity Diagnostics

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Networking](https://img.shields.io/badge/Networking-00599C?style=for-the-badge)
![Cybersecurity](https://img.shields.io/badge/Cybersecurity-20232A?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## Project Overview

This project demonstrates practical Linux system administration,
system information gathering, and basic network connectivity
diagnostics using a Kali Linux virtual machine.

The project focuses on using the Linux Command Line Interface
(CLI) to retrieve system information, inspect hardware resources,
verify network connectivity, and analyse network performance
through Internet Control Message Protocol (ICMP) testing.

It was completed as part of my cybersecurity training to develop
foundational technical skills relevant to cybersecurity,
network engineering, system administration, and Security
Operations Centre (SOC) environments.

## Table of Contents

- [Problem Statement](#problem-statement)
- [Project Objectives](#project-objectives)
- [Key Features](#key-features)
- [Technologies and Tools](#technologies-and-tools)
- [Lab Environment](#lab-environment)
- [Project Workflow](#project-workflow)
- [Installation and Setup](#installation-and-setup)
- [Implementation and Usage](#implementation-and-usage)
- [Testing and Results](#testing-and-results)
- [Key Findings](#key-findings)
- [Screenshots and Documentation](#screenshots-and-documentation)
- [Skills Demonstrated](#skills-demonstrated)
- [Future Improvements](#future-improvements)
- [Contributing](#contributing)
- [Author](#author)

## Problem Statement

Effective cybersecurity and network administration require
professionals to understand their operating environment,
identify available system resources, and verify network
connectivity.

Without these foundational skills, diagnosing connectivity
issues, identifying resource limitations, and investigating
system-related problems becomes significantly more difficult.

This project addresses these challenges by applying essential
Linux commands and network diagnostic techniques to collect,
interpret, and document system and network information within
a controlled virtual environment.

## Project Objectives

- Develop practical proficiency in the Linux command line.
- Identify the active user, hostname, and working directory.
- Retrieve Linux kernel and system architecture information.
- Inspect available RAM and disk storage.
- Verify external network connectivity using ICMP.
- Observe domain name resolution.
- Analyse round-trip time (RTT) and packet loss.
- Compare connectivity results across different destinations.
- Document technical findings using terminal screenshots.

## Key Features

| Feature | Description |
|---|---|
| System Identification | Retrieves username and hostname. |
| Directory Inspection | Identifies the current working directory. |
| Kernel Analysis | Retrieves kernel and architecture information. |
| Memory Analysis | Inspects RAM and swap memory utilisation. |
| Storage Analysis | Examines filesystem capacity and available storage. |
| Network Diagnostics | Verifies connectivity using ICMP echo requests. |
| DNS Resolution | Observes the IP address resolved from a domain name. |
| Latency Analysis | Compares average network response times. |
| Technical Documentation | Provides screenshot-based evidence of results. |

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Kali Linux | Primary operating system for the lab. |
| Virtual Machine | Controlled environment for practical exercises. |
| Linux CLI | System administration and diagnostics. |
| ICMP | Network reachability testing. |
| TCP/IP | Underlying network communication framework. |
| DNS | Domain name resolution. |
| Google Public DNS | External connectivity test destination. |
| GitHub | Project documentation and portfolio presentation. |

## Lab Environment

The project was conducted within a Kali Linux virtual machine.

### Recorded System Specifications

| Parameter | Recorded Value |
|---|---|
| Operating System | Kali Linux |
| Username | kali |
| Hostname | kali |
| Working Directory | /home/kali |
| Kernel Version | 7.1.5+kali-amd64 |
| System Architecture | x86_64 |
| Total RAM | 1.9 GiB |
| Swap Memory | 953 MiB |
| Main Disk Partition | /dev/sda1 |
| Total Partition Capacity | 79 GiB |
| Used Disk Space | 16 GiB |
| Available Disk Space | 59 GiB |
| Disk Utilisation | 22% |
| Virtualisation Platform | [Insert virtualisation software] |

These values represent the system configuration recorded
during the practical exercise.

## Project Workflow

```mermaid
flowchart TD
    A[Start Kali Linux Virtual Machine] --> B[Retrieve System Information]
    B --> C[Inspect RAM and Disk Resources]
    C --> D[Verify Kernel and Architecture]
    D --> E[Perform IP Connectivity Test]
    E --> F[Perform Domain Connectivity Test]
    F --> G[Analyse RTT and Packet Loss]
    G --> H[Compare and Document Results]
```

## Installation and Setup

This is a practical cybersecurity lab rather than a standalone
software application. No custom application installation or
source code compilation is required.

### Prerequisites

- A computer capable of running a virtual machine.
- A virtualisation platform.
- Kali Linux installed or available as a virtual machine image.
- Access to the Linux terminal.
- An active internet connection.
- Permission to perform network connectivity tests.

### Environment Setup

1. Download Kali Linux from the official website:

   https://www.kali.org/get-kali/

2. Install a compatible virtualisation platform if required.

3. Create or import a Kali Linux virtual machine.

4. Configure the virtual machine's network adapter to allow
   internet connectivity.

5. Start the virtual machine and open the Linux terminal.

6. Execute the commands documented in the implementation section.

## Implementation and Usage

### Part 1: System Information Gathering

#### 1. Identify the Current User

```bash
whoami
```

Displays the username associated with the current session.

**Recorded output:**

```text
kali
```

#### 2. Identify the System Hostname

```bash
hostname
```

Displays the hostname assigned to the operating system.

**Recorded output:**

```text
kali
```

#### 3. Identify the Current Working Directory

```bash
pwd
```

Displays the absolute path of the current working directory.

**Recorded output:**

```text
/home/kali
```

#### 4. Retrieve Kernel and System Information

```bash
uname -a
```

Displays system information, including the kernel version,
hostname, and system architecture.

**Recorded findings:**

- Kernel version: 7.1.5+kali-amd64
- Architecture: x86_64
- Operating system family: GNU/Linux

#### 5. Inspect System Memory

```bash
free -h
```

Displays RAM and swap memory information in a human-readable
format.

**Recorded findings:**

| Memory Parameter | Value |
|---|---|
| Total RAM | 1.9 GiB |
| Used RAM | 877 MiB |
| Free RAM | 237 MiB |
| Total Swap | 953 MiB |
| Used Swap | 106 MiB |
| Free Swap | 847 MiB |

This command is useful for monitoring system resources and
identifying potential memory limitations.

#### 6. Inspect Disk Storage

```bash
df -h
```

Displays filesystem storage capacity, utilisation, and
available disk space in a human-readable format.

**Recorded findings:**

| Storage Parameter | Value |
|---|---|
| Main Partition | /dev/sda1 |
| Total Capacity | 79 GiB |
| Used Space | 16 GiB |
| Available Space | 59 GiB |
| Utilisation | 22% |

### Part 2: Network Connectivity Diagnostics

#### Test 1: Direct IP Connectivity

```bash
ping -c 2 8.8.8.8
```

This command sends two ICMP echo requests to Google's public
DNS server to verify external IP connectivity.

The `-c` option specifies the number of echo requests to send
before the command terminates.

**Recorded results:**

- Destination: 8.8.8.8
- Packets transmitted: 2
- Packets received: 2
- Packet loss: 0%
- Minimum RTT: 85.824 ms
- Average RTT: 101.735 ms
- Maximum RTT: 117.647 ms

**Result:** Successful network connectivity.

#### Test 2: Domain Name Connectivity

```bash
ping -c 4 google.com
```

This command sends four ICMP echo requests to the IP address
resolved from the domain name google.com.

The test demonstrates successful domain name resolution
and external network reachability.

**Recorded results:**

- Destination: google.com
- Resolved IP address: 142.250.117.138
- Packets transmitted: 4
- Packets received: 4
- Packet loss: 0%
- Minimum RTT: 47.294 ms
- Average RTT: 62.644 ms
- Maximum RTT: 79.211 ms

**Result:** Successful name resolution and network connectivity.

## Testing and Results

### Network Performance Comparison

| Metric | 8.8.8.8 | google.com |
|---|---:|---:|
| Resolved IP | 8.8.8.8 | 142.250.117.138 |
| Packets Sent | 2 | 4 |
| Packets Received | 2 | 4 |
| Packet Loss | 0% | 0% |
| Minimum RTT | 85.824 ms | 47.294 ms |
| Average RTT | 101.735 ms | 62.644 ms |
| Maximum RTT | 117.647 ms | 79.211 ms |
| Test Status | Passed | Passed |

### Average Latency Comparison

```mermaid
xychart-beta
    title "Average Round-Trip Time (ms)"
    x-axis ["8.8.8.8", "google.com"]
    y-axis "Latency (ms)" 0 --> 120
    bar [101.735, 62.644]
```

During the recorded tests, google.com returned an average
round-trip time approximately 39.09 ms lower than 8.8.8.8.

Potential explanations include:

- Differences in network routing.
- Geographical distance between network endpoints.
- Destination server location.
- Network conditions at the time of testing.

These factors are possible explanations rather than verified
causes, as network route analysis was not performed.

Both destinations recorded zero packet loss during the
respective tests.

## Key Findings

- System information was successfully retrieved using Linux
  command-line utilities.
- Memory and disk resources were successfully identified.
- The virtual machine demonstrated external IP connectivity.
- Domain name resolution was successful.
- Both connectivity tests recorded 0% packet loss.
- Network latency differed between the two destinations.
- Linux CLI utilities provided useful information for
  foundational system and network troubleshooting.

### Testing Limitations

The connectivity tests used a limited number of ICMP echo
requests. Therefore, the results represent network conditions
at the time of testing rather than long-term performance.

Successful ICMP responses do not independently confirm that
application-layer services are available or that a network
is secure.

The resolved IP address and response times may also change
when the tests are repeated.

## Screenshots and Documentation

The original project documentation contains terminal
screenshots demonstrating command execution and recorded
results.

### System Information Evidence

- Username and hostname identification.
- Working directory verification.
- Kernel and system architecture information.
- RAM and swap memory inspection.
- Disk storage inspection.

### Network Connectivity Evidence

- ICMP connectivity test to 8.8.8.8.
- Domain connectivity test to google.com.
- Packet transmission and reception statistics.
- Round-trip time analysis.

### Full Project Report

[Insert link to the uploaded project PDF]

### Screenshot Gallery

<!--
Upload your screenshots to the screenshots directory,
then remove the comment markers to display them.

![System Information](screenshots/system-information.png)

![Memory Analysis](screenshots/memory-analysis.png)

![Disk Storage Analysis](screenshots/disk-analysis.png)

![Direct IP Connectivity](screenshots/ip-connectivity.png)

![Domain Connectivity](screenshots/domain-connectivity.png)
-->

## Recommended Repository Structure

The following structure is recommended when publishing
the project files to GitHub.

```text
linux-system-information-and-network-diagnostics/
│
├── README.md
│
├── documentation/
│   └── system-information-and-network-connectivity.pdf
│
└── screenshots/
    ├── system-information.png
    ├── memory-analysis.png
    ├── disk-analysis.png
    ├── ip-connectivity.png
    └── domain-connectivity.png
```

## Skills Demonstrated

### Linux and System Administration

- Linux command-line proficiency.
- Operating system information gathering.
- Filesystem navigation.
- Kernel and architecture identification.
- Memory and storage resource analysis.
- Virtual machine operation.

### Networking

- TCP/IP fundamentals.
- ICMP connectivity testing.
- DNS resolution fundamentals.
- Network reachability verification.
- Packet loss interpretation.
- Network latency analysis.
- Basic network troubleshooting.

### Cybersecurity

- Foundational system reconnaissance.
- Operating environment awareness.
- Technical information gathering.
- System and network diagnostics.
- Evidence collection and documentation.
- Analytical problem-solving.

## Cybersecurity Relevance

Understanding system information and network behaviour is
an essential foundation for cybersecurity professionals.

The techniques demonstrated in this project are relevant to
activities such as:

- Security Operations Centre (SOC) investigations.
- Initial system and network assessments.
- Endpoint troubleshooting.
- Network availability monitoring.
- Incident investigation support.
- System resource monitoring.

This project establishes foundational skills that can support
more advanced cybersecurity and network security exercises.

## Future Improvements

The following enhancements are proposed for future development
and were not implemented in the current project.

- [ ] Perform network route analysis using traceroute.
- [ ] Inspect network interfaces using ip addr.
- [ ] Conduct detailed DNS analysis using dig and nslookup.
- [ ] Capture and analyse ICMP traffic using Wireshark.
- [ ] Automate system information gathering using Bash scripts.
- [ ] Perform extended network latency and packet loss tests.
- [ ] Generate automated system health reports.
- [ ] Investigate network troubleshooting scenarios.

## Contributing

Suggestions, technical feedback, and recommendations for
improving this educational project are welcome.

To propose an improvement:

1. Fork the repository.
2. Create a new branch.
3. Make your proposed changes.
4. Commit the changes with a descriptive message.
5. Submit a pull request for review.

Alternatively, open a GitHub issue to suggest improvements
or report documentation errors.

## Ethical Use

This project was developed for educational purposes within
a controlled virtual environment.

All system and network diagnostic techniques should be used
responsibly and only on systems and networks where appropriate
authorisation exists.

## License

[Insert preferred project license]

## Author

**Emmanuel Osayande Omonjade**

Cybersecurity Student | Aspiring Cybersecurity Professional

Passionate about cybersecurity, network engineering,
Linux system administration, and continuous technical development.

### Connect With Me


- LinkedIn: www.linkedin.com/in/emmanuel-omonjade-053722183
- Email: emmyjaidson7@gmail.com

## Acknowledgements

- Cybersecurity course instructors.
- Kali Linux community.
- Linux documentation and manual pages.
- Open-source cybersecurity community.

## Project Status

**Completed — Foundational Cybersecurity Practical Lab**

---

*Building practical cybersecurity expertise through hands-on
learning, technical investigation, and continuous improvement.*

If you find this project helpful, consider giving the
repository a star.
