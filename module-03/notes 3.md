# Module 3 Notes: Threat Intelligence

Cyber Threat Management, Cisco Networking Academy
Started 5 December 2026

Threat intelligence is information about threats that helps an organization defend itself: who is attacking, how, and what to watch for. This module covers where analysts get that information, the services that share it, and the standards that let machines exchange it.

## Information sources

### Network intelligence communities

- SANS (SysAdmin, Audit, Network, Security) Institute. Most resources are free on request. They include the Internet Storm Center (an internet early warning system), NewsBites (a weekly digest of security news), @RISK (a weekly digest of new attack vectors and vulnerabilities with active exploits), flash security alerts, and the Reading Room with more than 1,200 research papers. SANS also develops security courses.
- Mitre. Maintains the list of Common Vulnerabilities and Exposures (CVE) that major security organizations use.
- FIRST (Forum of Incident Response and Security Teams). Brings together incident response teams from government, business and education to share information, prevent incidents and react quickly.
- SecurityNewsWire. A news portal that collects breaking news on alerts, exploits and vulnerabilities.
- (ISC)2. Vendor-neutral education and career services for security professionals. The course says 75,000+ members in 135+ countries, which is probably out of date now.
- CIS (Center for Internet Security). A focal point for cyber threat prevention, protection, response and recovery for state, local, tribal and territorial governments, through the MS-ISAC (Multi-State Information Sharing and Analysis Center). The MS-ISAC offers 24x7 warnings and advisories, vulnerability identification, and mitigation and incident response.

A network security professional has to keep up with the latest threats and keep upgrading skills. That means subscribing to real-time threat feeds, reading security websites, following blogs and podcasts, and going to training, workshops and conferences. The course points out that network security has a steep learning curve and needs a commitment to continuous learning.

### Cisco cybersecurity reports

Cisco publishes an Annual Cybersecurity Report and a Mid-Year Cybersecurity Report. They cover the state of security preparedness, expert analysis of top vulnerabilities and what is behind the rise in attacks using adware, spam and more. Analysts should read them to see how threat actors are targeting networks and how to reduce the risk.

### Security blogs and podcasts

Blogs and podcasts give advice, research and recommended mitigations. Cisco runs security blogs from industry experts and the Talos group, and you can subscribe by email. Talos also has more than 80 podcasts.

## Threat intelligence services

These services share threat information such as vulnerabilities, indicators of compromise (IOCs) and mitigation techniques. It is shared with people and also directly with security systems. When a new threat appears, the service creates and distributes firewall rules and IOCs to the devices subscribed to it.

### Cisco Talos

One of the largest commercial threat intelligence teams in the world, made up of researchers, analysts and engineers. Its goal is to protect users, data and infrastructure from active adversaries by collecting information on active, existing and emerging threats and giving subscribers protection against them. Cisco security products use Talos intelligence in real time. Talos also offers free software, services and data, and maintains the detection rule sets for Snort.org, ClamAV and SpamCop.

### FireEye

A security company that uses three things together: security intelligence, security expertise and technology. Its Helix Security Platform is a cloud-hosted operations platform that offers SIEM and SOAR, with behavioral analysis and advanced threat detection, backed by the Mandiant threat intelligence network. The FireEye Security System blocks attacks across web and email, including latent malware on file shares. It uses a signature-less engine with stateful attack analysis to detect zero-day threats at every stage of the attack lifecycle.

The course describes FireEye as it was when written. I believe the company has since been split up (Mandiant and the products business went separate ways), so I should check the current names before I mention them elsewhere.

### Automated Indicator Sharing (AIS)

A free service from the US Department of Homeland Security. It allows real-time exchange of cyber threat indicators, such as malicious IP addresses or the sender address of a phishing email, between the US federal government and the private sector. As soon as a threat is recognized it is shared with the whole community.

### CVE database

The US government sponsored MITRE to create and maintain a catalog of known security threats called Common Vulnerabilities and Exposures. It works as a dictionary: each publicly known vulnerability gets a unique CVE identifier, which makes it easier to share data.

### Threat intelligence communication standards

These open standards let organizations exchange cyber threat intelligence (CTI) in an automated, consistent, machine-readable format.

- STIX (Structured Threat Information Expression): a set of specifications for exchanging cyber threat information between organizations. CybOX has been folded into it.
- TAXII (Trusted Automated Exchange of Indicator Information): an application layer protocol that carries CTI over HTTPS. It is designed to support STIX.
- CybOX (Cyber Observable Expression): standard schemas for describing, capturing and communicating events and properties of network operations.

A simple way to remember it: STIX is the language, TAXII is the delivery.

MISP (Malware Information Sharing Platform) is an open source platform for sharing IOCs about newly discovered threats. It is supported by the European Union and used by more than 6,000 organizations. It shares IOCs between people and machines using STIX and other formats.

### Threat intelligence platforms (TIP)

There are many sources of threat intelligence and each can use its own data format, so using them all takes a lot of time. A threat intelligence platform collects threat data from many sources and formats in one place and presents it in a form that is usable. The three main types of data:

1. Indicators of compromise (IOCs)
2. Tools, techniques and procedures (TTPs)
3. Reputation information about internet destinations and domains

Organizations can add to threat intelligence by sharing their own intrusion data, usually automatically. Many services use subscriber data to improve their products.

Honeypots are simulated networks or servers built to attract attackers. What they collect about attacks can be shared with TIP subscribers. A honeypot is itself a risk to host. Putting it in the cloud keeps it away from the production network, which makes that a good option.

## Lab: Identify relevant threat intelligence

Scenario: I am a Tier 1 analyst at XYZ, Inc. My job is to answer tickets and alerts, so I research each threat using threat intelligence websites.

### Part 1: MITRE CVEs

Terms from the CVE website:

- CVE Program: an international, community-driven effort to catalog vulnerabilities. MITRE created the CVE database in 1999 and NIST endorsed it in 2002.
- CVE Numbering Authority (CNA): an organization that assigns CVE IDs and publishes the information about a vulnerability in the CVE record. Each CNA has its own scope.
- Authorized Data Publisher (ADP): an organization allowed to add extra information to a CVE record a CNA already published, like risk scores and affected product lists.
- CVE List: the catalog of all CVE records.
- CVE record: the descriptive data about one vulnerability. It is in one of three states. Reserved is the first state. Published means the record has a CVE ID, a description and at least one public reference. Rejected means the ID should no longer be used, and the record stays on the list so people know it is invalid.
- CVE ID: a unique identifier like CVE-year-number, so everyone talks about the same vulnerability.

The advisory I picked was Cisco's "ClamAV Vulnerabilities Affecting Cisco Products: November 2026". Its CVE ID is CVE-2026-76411. It is rated High with a CVSS base score of 7.5, and there is no workaround.

I searched the ID on the CVE site. The record says the flaw is in the phishcheck feature of ClamAV. It is caused by improper memory allocation while processing URLs. An unauthenticated remote attacker can send a URL to be processed, which makes the ClamAV scanning process terminate and causes a denial of service. The CNA for the record is Cisco Systems.

### Part 2: MITRE ATT&CK

The ATT&CK matrix lists tactics (the column titles, the attacker's goal) and under each one the techniques (how they do it). Each technique page has details and mitigations.

The course says there are 14 tactics and that Command and Control is the 12th. The site I saw now lists 15 tactics, including Stealth and Defense Impairment, so Command and Control is further along. The site changes over time, so the course text is behind.

Technique counts I found: Reconnaissance has 12, Command and Control has 18, Impact has 15.

Phishing for Information (T1598), under Reconnaissance:
- The goal is to trick people into giving up information, often credentials, to use later in targeting. It is different from normal phishing because it does not try to run malicious code.
- It can be targeted (spearphishing) or mass credential harvesting. It uses social engineering such as posing as a trusted source, sending urgent messages, or spoofing the sender's email.
- Four sub-techniques: T1598.001 Spearphishing Service, T1598.002 Spearphishing Attachment, T1598.003 Spearphishing Link, T1598.004 Spearphishing Voice.
- Mitigations: anti-spoofing and email authentication (SPF, DKIM, DMARC) and user training.

Data Encoding, under Command and Control:
- Attackers encode command and control traffic so it is harder to detect. They use things like ASCII, Unicode, Base64 and MIME, and some encodings also compress the data, like gzip.
- Mitigation: network IDS and IPS with signatures that recognize the traffic of known malware.

Disk Wipe (T1561), under Impact:
- The attacker wipes or corrupts raw disk data on one system or many, including the master boot record, to cut off availability.
- Wiper malware can spread across a network like a worm using valid accounts, credential dumping and SMB or Windows admin shares. On network devices, commands like erase can wipe configuration files.
- Mitigation: IT disaster recovery with regular backups stored off the system and protected from attackers.

### Part 3: Investigate potential malware

Scenario: the SIEM sends an IPS alert about the host 10.8.19.101. I pivot to Wireshark and see that the host downloaded a file. I export it with File, Export Objects, HTTP, save it as ooiwy.pdf, and then hash it:

```
sha256sum ooiwy.pdf
```

The SHA256 hash was f25a780095730701efac67e9d5b84bc289afea56d96d8aff8a44af69ae606404. I searched this hash on Cisco Talos File Reputation and on VirusTotal.

What I found:
- Talos weighted file reputation score: the lab answer I recorded is 100. VirusTotal agrees the file is bad, so I treat it as malicious.
- VirusTotal: 58 of 69 security vendors flagged it as malicious. The popular threat label is trojan.trickbot/trickster, the categories are trojan, banker and PUA, and the family labels are trickbot, trickster and trickbotcrypt.
- Behavior tags included persistence, spreader, checks-disk-space, detect-debug-environment, checks-user-input, long-sleeps and idle. A lot of these look like tricks to avoid being analyzed in a sandbox.
- The file was created on 2021-07-06 at 13:28:40 UTC and first submitted to VirusTotal on 2021-08-19. Compile timestamps can be faked, so I would not rely on that alone.
- Other names it is known by: RegistryDemo, RegistryDemo.EXE, ooiwy.txt, justchecking.exe, testrun.exe, malware.exe, ooiwy.dll, ooiwy, and a .dll named after its own hash.
- Target machine: Intel 386 or later processors and compatible processors.

What I learned from this one: the file was saved as a .pdf but is really a Win32 DLL. A file name and extension prove nothing. The same file shows up under many names, but the hash stays the same, so the hash is what an analyst searches. Hashing also lets you check a file without opening it.

## How a SOC uses this

- When an alert fires, an analyst checks the IP address, domain or file hash against threat intelligence to decide if it is known to be malicious. That is what an IOC is for.
- CVE identifiers are how analysts and vendors talk about the same vulnerability. A scanner finding says which CVE, and then the analyst looks up how serious it is and whether a patch exists.
- A SIEM can take in threat feeds through STIX and TAXII so that matches are flagged automatically.
- Subscribing to feeds like @RISK, MS-ISAC and Talos helps a team learn about a new exploit before it shows up in their own logs.
- Honeypot data shows what attackers are trying right now, which helps tune detection rules.
- A TIP stops analysts jumping between ten different websites by putting the data in one place.

## Quick revision

- CVE is the dictionary of vulnerability identifiers, maintained by MITRE.
- STIX is the format for sharing threat information. TAXII carries it over HTTPS. CybOX describes observable events.
- AIS is the free DHS service for real-time indicator sharing.
- MS-ISAC is run by CIS for state, local, tribal and territorial governments.
- Talos keeps the rule sets for Snort, ClamAV and SpamCop.
- The three types of TIP data: IOCs, TTPs, reputation information.
- A cloud-based honeypot keeps the risk away from production.
- Threat intelligence is shared with people and with security systems.

## Questions I still have

-
-
