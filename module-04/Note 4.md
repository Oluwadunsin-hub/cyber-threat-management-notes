# Module 4 Notes: Endpoint Vulnerability Assessment

Cyber Threat Management, Cisco Networking Academy
Started 19 December 2026

This module is about knowing what normal looks like on a network and its servers, scoring vulnerabilities so the worst get fixed first, and managing the devices, risks and patches around them.

## Network and server profiling

### Network profiling

To spot a serious incident, an analyst has to know how the network behaves normally. A profile gives a statistical baseline. A deviation from the baseline that nobody can explain may mean a compromise.

Baseline data has to include everything that is normal, like the traffic jump during a nightly server backup. It also has to stay current. Traffic to an internal server that has since moved to the cloud should not be part of it. Sliding window anomaly detection handles this by choosing a window of time that best represents normal operation and dropping data that is out of date. The measurement is repeated so the baseline stays accurate.

Baselines should be taken over a long period, because demand changes by the time of day and the time of year. Tools for this include NetFlow and Wireshark.

Elements of a network profile:

- Session duration: the time between the start of a data flow and its end.
- Total throughput: the amount of data going from a given source to a given destination in a given time.
- Ports used: the TCP or UDP processes available to accept data.
- Critical asset address space: the IP addresses or logical location of essential systems and data.

Things in a baseline that can point to a compromise when they change:

- WAN links used heavily at unusual times, which can mean data is being exfiltrated.
- Hosts reaching obscure internet servers, resolving domains obtained through dynamic DNS, or using protocols and services the user does not need.
- Malware using unusual ports.
- A rise in traffic between clients. Most clients talk to servers, so more client-to-client traffic can mean malware is spreading sideways through the network.
- Changes in user behavior, seen through AAA, server logs or a profiling system like Cisco Identity Services Engine (ISE). A user suddenly logging in at odd hours from a remote location is an example.

### Server profiling

A server profile is the security baseline for one server. It records the network, user and application settings accepted for it, and it starts from understanding what the server is meant to do.

Elements of a server profile:

- Listening ports: the TCP and UDP daemons and ports normally allowed to be open.
- Logged in users and accounts: the parameters for user access and behavior.
- Service accounts: the type of service an application is allowed to run.
- Software environment: the tasks, processes and applications allowed to run.

### Network anomaly detection

Network behavior produces a lot of mixed data: packet flows, features of the packets and telemetry from many sources. Network behavior analysis (NBA) uses big data analytics, statistics and machine learning to compare normal baselines with current performance. Big deviations can be indicators of compromise. It can also pick up the scanning behavior of worms and find infected hosts that are scanning for other vulnerable machines.

The course gives a simple example with four values: X = 5, Y = 100, Z = 30, N = 500. It reads as: every 5th minute, take a sample of 1/100th of the flows during second 30. If the number of flows is greater than 500, raise an alarm. If not, do nothing. This is a simple use of a traffic profile to spot possible data loss.

There is also rule-based anomaly detection, which looks at decoded packets for attacks that match pre-defined patterns.

### Network vulnerability testing

Organizations connect to public networks and offer internet-facing services, so regular security testing is needed. The course names three kinds:

- Risk analysis: analysts evaluate the risk vulnerabilities pose to a specific organization. It covers how likely attacks are, who the likely threat actors are, and the impact of a successful exploit. Done by internal or external consultants using risk management frameworks.
- Vulnerability assessment: software scans internet-facing servers and internal networks for unknown infections, weaknesses in web-facing databases, missing patches, unnecessary listening ports and more. It goes beyond port scanning. Tools: OpenVAS, Microsoft Baseline Security Analyzer, Nessus, Qualys, Nmap, and FireEye Mandiant services.
- Penetration testing: authorized simulated attacks test the strength of network security. A pen test does not just show that a vulnerability exists, it exploits it to see the impact. Tools: Metasploit and CORE Impact. People: internal staff with hacker experience or professional ethical hackers.

I believe Microsoft Baseline Security Analyzer has been retired, so the list reflects what the course used when it was written.

## Common Vulnerability Scoring System (CVSS)

CVSS is a vendor-neutral, open, industry standard framework for rating how serious a vulnerability is. Each vulnerability gets a score based on a set of metrics. The score shows how urgent it is and helps set priority.

Benefits:

- standard scores that mean the same thing across organizations
- an open framework, with each metric's meaning available to everyone
- a way to prioritize risk that fits each organization

FIRST (Forum of Incident Response and Security Teams) looks after CVSS. Version 3 was developed with help from Cisco and other partners, and version 3.1 came out in June 2019.

An authority in CVSS is a computer entity that grants and manages access and privileges, like a database, an operating system or a virtual sandbox.

### The three metric groups

- Base: the characteristics that stay the same over time and across environments. It has exploitability metrics and impact metrics.
- Temporal: characteristics that change over time but not between organizations. A new vulnerability may be severe at first and drop as patches and signatures appear. Includes exploit code maturity, remediation level and report confidence.
- Environmental: characteristics specific to one organization. It lets an organization adjust the score for its own context. Includes modified base metrics and the confidentiality, integrity and availability requirements.

### Base metrics

Exploitability metrics:

- Attack vector (AV): how close the attacker has to be. The more remote the attacker can be, the higher the severity.
- Attack complexity (AC): how many things outside the attacker's control must be in place for the exploit to work.
- Privileges required (PR): the level of access the attacker needs.
- User interaction (UI): whether someone else has to do something for the exploit to work.
- Scope (S): whether the exploit crosses from one authority to another.

Impact metrics, all based on the CIA triad:

- Confidentiality impact (C): loss of limits on who can see the information.
- Integrity impact (I): loss of trustworthiness of the information.
- Availability impact (A): loss of access to information and network resources. Attacks that use up bandwidth, processor cycles or disk space hit availability.

Values for each metric:

- AV: N Network, A Adjacent, L Local, P Physical
- AC: L Low, H High
- PR: N None, L Low, H High
- UI: N None, R Required
- S: U Unchanged, C Changed
- C, I and A: H High, L Low, N None

### The CVSS process

An analyst uses the CVSS v3.1 calculator on the FIRST website. It works like a questionnaire. You choose one value per metric, hover over a metric to read what it means, and the Base score appears once the group is complete. Temporal and environmental scores can only be calculated after the Base group is done.

The calculator also builds a vector string, which sums up the choices so results can be shared and compared. Each metric is its initials, a colon and the value. Pairs are separated by slashes.

The course example is:

```
CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:L/I:L/A:N
```

Read it as: Network, Low complexity, High privileges required, no user interaction, scope unchanged, Low confidentiality impact, Low integrity impact, and no availability impact.

One mismatch in the course: the table for this string lists Availability impact as Low, but the string itself says A:N, meaning None. The string is the one to trust. I worked out the score myself. With A:N it comes to 3.8, which is Low. If Availability were Low (A:L), it would be 4.7, which is Medium. I should check both on the FIRST calculator.

### CVSS reports

- None: 0
- Low: 0.1 to 3.9
- Medium: 4.0 to 6.9
- High: 7.0 to 8.9
- Critical: 9.0 to 10.0

Vendors usually supply the Base and Temporal scores. The affected organization completes the Environmental group to fit the score to its own situation. The score guides how resources are spent, and the qualitative labels help when talking to people who do not relate to numbers. In general, any vulnerability above 3.9 should be addressed, and the higher the level, the more urgent the fix.

### Other vulnerability information sources

- CVE: a dictionary of common names (CVE identifiers) for known vulnerabilities. Threat intelligence services use them and they appear in security logs. The CVE Details website links CVSS scores with CVE information.
- NVD (National Vulnerability Database): built and run by the US National Institute of Standards and Technology (NIST). It uses CVE identifiers and adds CVSS scores, technical details, affected products and further resources.

## Secure device management

### Risk management

Risk management is the selection and specification of security controls, as part of an ongoing organization-wide security program. It is a cycle:

1. Risk identification: identify assets, vulnerabilities and threats.
2. Risk assessment: score, weigh and prioritize the risks.
3. Risk response planning: decide the response and plan actions.
4. Response implementation: put the response in place.
5. Monitor and assess results: continuously monitor and evaluate, then go back to the start.

Risk comes from the relationship between threat, vulnerability and the nature of the organization. A risk assessment asks who wants to attack us, which vulnerabilities they can exploit, how we would be affected and how likely different attacks are. NIST Special Publication 800-30 describes risk assessment as the process of identifying, estimating and prioritizing information security risks.

Threat-vulnerability (T-V) pairing matches threats with vulnerabilities. The pairs form a baseline for risk before controls are put in place. This is the inherent risk profile. Vulnerabilities linked to several threats, and pairs with the largest impact, get higher weightings.

Four ways to respond to a risk:

- Risk avoidance: stop the activity that creates the risk, because the risk outweighs the benefit.
- Risk reduction: reduce the vulnerability, for example by patching servers as soon as a vulnerability is found.
- Risk sharing: pass some of the risk to others, for example outsourcing security monitoring to a security as a service provider or buying insurance.
- Risk retention: accept the risk and its consequences. This suits low impact risks that cost a lot to reduce, and risks too big to avoid, reduce or share.

### Vulnerability management

NIST describes vulnerability management as a practice to proactively prevent the exploitation of IT vulnerabilities. It takes less time and money than dealing with an exploit afterward. It depends on identifying vulnerabilities from vendor bulletins and sources like CVE, assessing their impact, finding solutions, and testing that the vulnerability is gone.

The life cycle has six steps:

1. Discover: inventory all assets, find host details like operating systems and open services, build a network baseline, and scan for vulnerabilities on a regular automated schedule.
2. Prioritize assets: group assets by business unit and give each group a business value based on how critical it is.
3. Assess: set a baseline risk profile based on asset criticality, vulnerability, threats and classification.
4. Report: measure business risk against security policy, document a security plan, monitor suspicious activity and describe known vulnerabilities.
5. Remediate: fix vulnerabilities in order of business risk.
6. Verify: confirm with follow-up audits that the threats are gone.

### Asset management

Asset management tracks the location and configuration of networked devices and software across the enterprise. An organization has to know what equipment connects, where it is, and what software and data it holds or can reach. It also helps find devices that are not authorized. NIST's NISTIR 8011 Volume 2 specifies the records to keep for each device.

The process:

1. Automatically discover and inventory the actual state of devices.
2. State the desired state using policies, plans and procedures.
3. Find authorized assets that do not comply.
4. Correct the device, accept the risk, or update the policy for the desired state.
5. Repeat at regular intervals or continuously.

### Mobile device management (MDM)

Mobile devices cannot be physically controlled on the organization's premises, and they can be lost, stolen or tampered with. An MDM plan includes acting when a device leaves the custody of the responsible person: disabling the lost device, encrypting its data and requiring stronger authentication. Administrators should treat all mobile devices as untrusted until they have been secured. Systems like Cisco Meraki Systems Manager let security staff configure, monitor and update many kinds of mobile clients from the cloud.

### Configuration management

Configuration management covers the inventory and control of hardware and software configurations. Each extra computer widens the attack surface, so organizations create baseline software images and hardware configurations for each type of machine. They can include required software, endpoint security software and policies limiting user access to settings that could be made vulnerable. Hardware configurations can limit the network interfaces and external storage allowed.

It also covers networking devices and servers. NIST defines it as activities focused on establishing and maintaining the integrity of products and systems by controlling how their configurations are set up, changed and monitored (NIST SP 800-128). For network devices there are tools to back up configurations, detect changes and change many devices at once. For cloud and virtual servers, tools like Puppet, Chef, Ansible and SaltStack manage many servers efficiently.

### Enterprise patch management

Patch management means identifying the patches needed, getting them, distributing them, installing them and verifying the installation on every system that needs them. Installing patches is often the best way to fix a software vulnerability, and sometimes the only way. Compliance rules such as SOX and HIPAA require it, so failing to patch in a systematic and timely way can mean a failed audit and penalties. It depends on asset management data to know which systems run software that needs patching. Tools: SolarWinds, LANDesk, and Microsoft System Center Configuration Manager (SCCM) for Windows workstations and servers.

### Patch management techniques

- Agent-based: software on each host reports what is installed, talks to the patch server, and installs patches. It runs with enough privilege to install them. It is the preferred approach for mobile devices.
- Agentless scanning: the patch server scans the network for devices that need patches and installs them. Only devices on scanned network segments can be reached, which is a problem for mobile devices.
- Passive network monitoring: devices needing patches are found by watching network traffic. It only works for software that shows its version in its network traffic.

The patch examples in the course material mention Flash and Windows XP, which shows how old the material is. The method still applies.

## How a SOC uses this

- A baseline is what lets an analyst say something is abnormal, such as a server talking on a port it never used or a user logging in from somewhere new at 3 a.m.
- A CVSS score helps decide which vulnerability goes to the top of the queue, and the vector string tells the analyst why it scored that way.
- The environmental metrics are how a team says that a flaw on a critical server matters more than the same flaw on a test machine.
- Asset management data tells the team which machines are affected when a new CVE is published, which is what I noticed in Module 3.
- Patch status shows up in vulnerability scans, and unpatched systems are a common finding to report.
- Risk responses decide what happens next: patch (reduce), shut a service down (avoid), insure or outsource (share), or accept and document (retain).

## Quick revision

- Baselines must be current. Sliding window anomaly detection drops old data.
- Network profile: session duration, total throughput, ports used, critical asset address space.
- Server profile: listening ports, logged in users and accounts, service accounts, software environment.
- Risk analysis, vulnerability assessment and penetration testing are different. Only a pen test exploits the vulnerability.
- CVSS groups: Base, Temporal, Environmental. The Base group must be completed first.
- Base exploitability: AV, AC, PR, UI, Scope. Base impact: C, I, A.
- Scores: Low 0.1 to 3.9, Medium 4.0 to 6.9, High 7.0 to 8.9, Critical 9.0 to 10.0.
- The vector string lets assessments be shared and compared.
- CVE gives the name. NVD adds scores and details. NVD is run by NIST.
- Four risk responses: avoidance, reduction, sharing, retention.
- Vulnerability management: discover, prioritize assets, assess, report, remediate, verify.
- Patch techniques: agent-based, agentless scanning, passive network monitoring.

## Questions I still have

-
-
