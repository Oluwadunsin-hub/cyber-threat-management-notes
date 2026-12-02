# Module 2 Notes: Network Security Testing

Cyber Threat Management, Cisco Networking Academy
Started 2 December 2026

## Security assessments

### Vulnerability scanners

A vulnerability scanner checks computers, networks and applications for weaknesses. It automates security auditing and gives a prioritized list of what to fix first.

What it looks for:

- default or common passwords
- missing patches
- open ports
- misconfigurations in operating systems and software
- active IP addresses, including devices that should not be there

Examples from the course are Nessus, Retina, Core Impact and GFI LanGuard. Their functions include compliance auditing, providing patches and updates, finding misconfigurations, supporting mobile and wireless devices, tracking malware and identifying sensitive data.

### Types of scans

When choosing a scanner, check its accuracy, reliability, scalability and reporting. It can be software based or cloud based.

Categories:

- Network scanners probe hosts for open ports, list users and groups and look for known vulnerabilities.
- Application scanners read the source code to test an application from the inside. They do not run it.
- Web application scanners find vulnerabilities in web applications.

Intrusive scans try to exploit the vulnerability and can even crash the target. Non-intrusive scans try not to cause harm.

Credentialed scans use a username and password, so the scanner can collect more information. Non-credentialed scans are less invasive and show the view of an outsider.

Any scanner can make mistakes. A false positive is a vulnerability reported where none exists. A false negative is a real vulnerability that was missed. Credentialed scans give fewer of both. Logs and configurations still need to be reviewed by a person.

### Command line diagnostic tools

- ipconfig: shows TCP/IP settings (IP address, subnet mask, default gateway, DNS, MAC). Linux and Mac use ifconfig.
- ping: sends an ICMP request to test connectivity and whether a route exists.
- arp: shows the table that maps MAC addresses to IP addresses.
- tracert: traces the route a packet takes and lists each hop. Linux and Mac use traceroute.
- nslookup: queries a DNS server to troubleshoot the DNS database. Linux and Mac use dig.
- netstat: shows listening ports and active connections.
- nbtstat: troubleshoots NetBIOS name resolution on Windows.
- nmap: used in security auditing to find hosts, detect operating systems and identify services.
- netcat: reads TCP and UDP connections. Used for port scanning, monitoring, banner grabbing and copying files.
- hping: builds and analyzes packets. Used for port scanning, path discovery, OS fingerprinting and firewall testing.

### Security automation

SIEM (Security Information and Event Management) collects log data from security devices, network devices, servers and applications. It combines similar events to cut down the volume, spots deviations from normal, and then acts.

Goals of a SIEM:

- identify internal and external threats
- monitor activity and resource use
- produce compliance reports for audits
- support incident response

When it finds a possible issue it can log extra information, raise an alert, or tell other controls to stop the activity. Advanced SIEMs add user and entity behavior analytics. SIEMs are costly to buy and run, so they only make sense when an organization produces millions of events a day.

SOAR (Security Orchestration, Automation and Response) collects threat data from many sources and responds to low-level events without a person. Its three capabilities are threat and vulnerability management, security incident response and security operations automation. It can be built into a SIEM.

## Lab: Packet Tracer, use diagnostic commands

Goal: gather device settings, gather network device information and diagnose connectivity problems. The network is a headquarters (HQ) site with an ISP link.

### Part 1: end device settings

Commands used on HQ-Laptop-1 and Net-Admin:

```
ipconfig
ipconfig /all
```

- HQ-Laptop-1 had the IPv4 address 192.168.10.3 on Wireless0.
- An address in 169.254.0.0/16 means the device could not get an address from DHCP and gave itself one (APIPA). After waiting a few seconds and running ipconfig again, the real address showed up.
- Plain ipconfig did not show a DNS server. ipconfig /all showed it: 10.2.0.125.

### Part 2: network device information

Commands on the HQ-Edge router (CLI):

```
enable
show ip route | begin Gateway
show running-config | begin ip route
show cdp neighbors detail
ping 10.0.0.49
show arp
```

Commands on the end devices:

```
ipconfig
arp -a
ping <device>
tracert 10.2.0.125
```

What I took from it: show ip route and the running config show where the default route goes (towards the ISP). CDP neighbors detail shows the upstream device. arp -a filled up only after I pinged the other devices, because ARP entries are created when devices talk to each other. tracert showed the path to the DNS server hop by hop.

### Part 3: diagnosing problems

Web page by IP but not by name. The page opened at 192.168.75.2 but not at test.ptsecurity.com. So the web server is fine and the problem is name resolution.

```
ping test.ptsecurity.com
nslookup test.ptsecurity.com
nslookup test.ptsecurity.com 192.168.99.3
```

- The ping failed with "could not find host", and nslookup against the default DNS server (10.2.0.125) said the domain did not exist. That DNS server has no record for the name.
- Asking the other DNS server, 192.168.99.3, returned the address 192.168.75.2 as a non-authoritative answer. The first attempt timed out and the second worked.
- Lesson: nslookup lets you test a name against different DNS servers, which separates a DNS problem from a network problem.

Reading ping results:

- ping mail.cybercloud.com: 4 requests timed out, 100% loss. No reply at all, so the host is down, unreachable, or blocking ICMP.
- ping www.ptsecurity.com: "Destination host unreachable" and 100% loss, yet the website opened in the browser. So the server is working and ICMP (ping) is being blocked. A failed ping does not always mean the host is down.

netstat on PC 1-1 and the FTP server:

```
netstat
```

- On PC 1-1 it showed one established TCP connection to 10.0.0.3 on port 80, which is the web connection.
- On the FTP server, ports 25, 110 and 8443 showed as CLOSED before anything connected.
- After starting an FTP session from PC 1-1, a new ESTABLISHED line appeared for port 21 (the FTP control connection).
- After logging in and running dir, and after uploading a file with put, new lines appeared, including a second connection used for the data transfer. After quit, the lines changed again.
- When I browsed to 192.168.75.2, a new entry appeared, which I think is the HTTP connection on port 80.

The takeaway: netstat gives a live view of who is connected to a machine and on which ports.

## Network security testing techniques

### Operations security

Operations security is the day-to-day work needed to deploy a system securely and keep it secure. It starts at planning and implementation, where the team reviews designs and identifies risks, and carries on through continual maintenance. People who run security tests need knowledge of operating systems, basic programming, TCP/IP, network vulnerabilities and risk mitigation, device hardening, firewalls and IPSs.

### Testing and evaluating network security

Network security testing checks that security measures work as expected, without waiting for a real attack. It is done during implementation and in operation, and the results should be documented and shared with other IT staff.

After a network is fully running, a Security Test and Evaluation (ST&E) is done. Its objectives:

- find design, implementation and operational flaws that could break the security policy
- check that the security mechanisms are adequate to enforce the policy
- check that the system documentation matches how the system is really set up

Tests should be repeated regularly and after any change. Systems protecting critical data or exposed to constant threats need testing more often.

### Types of network tests

Testers use reconnaissance to see what an attacker could learn.

- Active reconnaissance: interacting directly with systems, using the same tools as pen testing and vulnerability assessment.
- Passive reconnaissance: learning indirectly from sources like social media or leaked passwords on the dark web, often through OSINT (open-source intelligence).

Tests that can be run on an operational network:

- Penetration testing: simulates attacks from malicious sources to see how feasible an attack is and what the consequences would be. It can include social engineering.
- Network scanning: pings computers, scans for listening TCP ports and shows available resources.
- Vulnerability scanning: looks for misconfigurations, blank or default passwords and possible DoS targets.
- Password cracking: finds weak passwords that need changing.
- Log review: administrators check security logs, with filtering software to deal with long files.
- Integrity checkers: detect and report changes in the system, mostly in the file system.
- Virus detection: antimalware software to find and remove malware.

Wardialing and wardriving are legacy methods but still worth remembering.

Test results are used to plan fixes, to measure progress against security requirements, to check how far security requirements have been implemented, to weigh the cost and benefit of improvements, to support risk assessments and certification, and as a reference for corrective action.

### Network testing tools

The course says the list changes fast and includes older tools:

- Nmap and Zenmap: discover computers and services and build a map of the network.
- SuperScan: Windows port scanner for open TCP and UDP ports, with extras like whois, ping and traceroute.
- SIEM: real-time reporting and long-term analysis of security events.
- GFI LANguard: network and security scanner that finds vulnerabilities.
- Tripwire: checks IT configurations against internal policies, compliance standards and best practices.
- Nessus: vulnerability scanner focused on remote access, misconfigurations and DoS against the TCP/IP stack.
- L0phtCrack: password auditing and recovery.
- Metasploit: gives information about vulnerabilities and helps with penetration testing and IDS signature development.

Nmap can do TCP and UDP port scans, port sweeps (the same service across many hosts), stealth scans that are harder to detect, and OS fingerprinting. It can also scan at Layer 3 to find protocols like GRE and OSPF, and it can use decoy hosts to hide the source of a scan. The course says it has no application layer features. I think that is out of date because of the Nmap scripting engine, so I will check that later.

SuperScan version 4 has adjustable speed, unlimited IP ranges, TCP SYN scanning, two UDP scan methods, HTML reports, banner grabbing, host enumeration on Windows, and randomized IP and port order. It needs administrator privileges.

Network testing cannot prepare an administrator for every security problem.

A SIEM does four things:

- correlation: looks across logs from different systems to speed up detection
- aggregation: merges duplicate event records to cut data volume
- forensic analysis: searches logs from across the organization
- retention: keeps data for real-time views and long-term summaries

It also gives details about user (name, authentication status, location, group), device (model, OS, MAC address, connection method) and posture (antivirus version, patches, policy compliance). This helps an analyst answer questions like who is behind the event, whether the user is important, whether they are authorized, and whether it is a compliance issue.

## Penetration testing

A pen test simulates the methods an attacker would use to get into a network, with permission, to see how well the organization would hold up. It is not the same as vulnerability testing, which only identifies possible problems. It is a technique used in ethical hacking.

Levels:

- Black box: the tester knows nothing about the inside. Quickest and cheapest. It shows the view of an ordinary outsider.
- Gray box: some limited knowledge, a mix of the two.
- White box: full knowledge of the system. The most time consuming and most expensive. It models an insider or someone who already gathered information.

The four phases:

1. Planning: set the rules of engagement.
2. Discovery: reconnaissance. Passive (footprinting from public sources) and active (port scanning).
3. Attack: use the information to get in, escalate privileges, move laterally by pivoting through systems, and set up persistence such as a backdoor. Then clean up and remove traces.
4. Reporting: document the vulnerabilities found, what was done and the results.

Exercise teams:

- Red team: the attackers, trying not to be noticed.
- Blue team: the defenders.
- White team: neutral referee that sets goals and rules. Less technical but knows governance and compliance.
- Purple team: red and blue working together to find weaknesses and improve controls.

## Packet analyzers

Packet analyzers (sniffers) capture and log network traffic. Legitimate uses: analyzing network problems, detecting intrusion attempts, isolating exploited systems, logging traffic and detecting misuse. They can also be used to steal data.

Sniffing means looking at all traffic passing through a network card, whether or not it is addressed to you. Physical security helps keep sniffers off the internal network. Administrators also sniff to find bandwidth and other problems.

## Lab: Wireshark, compare Telnet and SSH

Goal: capture web, Telnet and SSH traffic and compare them. Done on the CSE-LABVM in VirtualBox.

Start Wireshark with administrator rights so it can capture in promiscuous mode:

```
sudo wireshark
```

Step 2: capture on the any interface, browse to www.cisco.com in Firefox, then stop. The window has three panes: the packet list (number, time, source, destination, protocol, length, info), the packet details (protocol fields) and the packet bytes (hex on the left, ASCII on the right).

Step 3: unencrypted Telnet. In a terminal:

```
telnet localhost
exit
```

In Wireshark, the display filter `telnet` shows only Telnet packets. I searched the packet details for the string `labvm login:` to find the login prompt. The username and password showed up one character per packet in the Data field of the Telnet section. They are readable because Telnet sends everything in plain text. Each packet appears twice because the source and destination are both the loopback interface.

Step 4: encrypted SSH. In a terminal:

```
ssh localhost
exit
```

I changed the display filter to `ssh`. The first connection warns that the host authenticity cannot be established and asks you to accept the key. In the packet details, the data for the SSH protocol is encrypted and cannot be read.

Result: Telnet exposes usernames, passwords and everything typed. SSH encrypts it. This is the reason SSH replaced Telnet for remote access.

## How a SOC uses this

- Alerts often start with scan activity. Seeing many connection attempts across ports or hosts from one source can mean someone is running Nmap against the network.
- Knowing netstat, arp and nslookup helps check a suspicious host, for example unexpected connections, a wrong MAC mapping, or odd DNS answers.
- A failed ping does not prove a host is down. ICMP may just be blocked.
- SIEM is the main tool in a SOC. Correlation and aggregation are what turn millions of log lines into a few alerts worth reading.
- SOAR handles the repetitive low-level events so analysts can spend time on serious incidents.
- Wireshark and packet analysis help confirm what really happened on the wire, and show why plain text protocols like Telnet are a risk.
- False positives are the daily reality of a SOC, so the difference between a false positive and a false negative matters.

## Quick revision

- False positive: reported but not real. False negative: real but missed.
- Credentialed scans give fewer false positives and fewer false negatives.
- Intrusive scans can crash a target. Non-intrusive scans try not to.
- Pen test is not the same as a vulnerability scan. A pen test tries to exploit.
- Black box is the cheapest, white box is the most expensive.
- Four pen test phases: planning, discovery, attack, reporting.
- Red attacks, blue defends, white referees, purple combines red and blue.
- Passive recon does not touch the target. Active recon does.
- SIEM correlates, aggregates, supports forensics and retains. SOAR automates the response.
- Telnet is plain text. SSH is encrypted.
- 169.254.0.0/16 means the device did not get an address from DHCP.

## Questions I still have

-
-
