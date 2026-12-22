# Cyber Threat Management Notes

My study notes from the Cyber Threat Management course on Cisco Networking Academy. I started on 1 December 2026 and I write up each module after I finish it, including the labs.

I am a 300-level Cybersecurity student at Lead City University, Ibadan, working towards a SOC analyst role. I keep these notes in public for two reasons. Writing things in my own words is how I learn them, and I want a visible record of the work.

## What the course is about

The course covers how an organization finds, measures and handles cyber threats. The modules follow one loop: set the rules, test the defenses, learn about the threats, find and fix the weaknesses, manage the risk, and respond when something goes wrong.

## Modules

Each folder has a `notes.md` file. Click a folder to read it.

1. [module-01](module-01/): Governance, policies, ethics and security frameworks. Data roles, policy types, cyber laws, ISO 27000, the CIS controls, SOC 2 and the policy-writing lab.
2. [module-02](module-02/): Network security testing. Vulnerability scanners, penetration testing, SIEM and SOAR, Packet Tracer diagnostic commands and the Wireshark lab comparing Telnet and SSH.
3. [module-03](module-03/): Threat intelligence. Intelligence sources, CVE, STIX and TAXII, and the lab on CVE research, MITRE ATT&CK and investigating a suspicious file with a hash.
4. [module-04](module-04/): Endpoint vulnerability assessment. Network and server profiling, CVSS scoring, risk management, and asset and patch management.
5. [module-05](module-05/): Risk management and security controls. Risk analysis (including ALE), risk matrices, and the types of security controls.
6. [module-06](module-06/): Digital forensics and incident response. Evidence handling, the Cyber Kill Chain, the Diamond Model, the NIST incident response life cycle and disaster recovery.

More will be added as I finish them.

## How the notes are written

- They are in my own words, not copied from the course.
- Commands from the labs are in code blocks so they can be copied.
- Each module ends with a short section on how a SOC analyst would use it, a quick revision list and a space for questions I still have.
- Where I think the course is wrong or out of date, I say so in the notes instead of quietly changing it.

## Things I found that the course gets wrong or has not updated

I checked these while writing the notes. They are marked in the module files too.

- Module 3: the course says MITRE ATT&CK has 14 tactics. The website I opened lists 15.
- Module 4: the CVSS example vector ends in `A:N`, but the course table says Availability impact is Low. I worked out the score both ways and wrote down the difference.
- Module 6: the course defines recovery point objective (RPO) as the average lifespan of an asset before it fails. The standard definition is how much data loss is acceptable, measured in time.
- Module 6 and Module 1: the course describes CMMC with five levels. CMMC 2.0 reduced them to three.
- Module 6: the incident response phases come from NIST SP 800-61 Revision 2. NIST replaced it with Revision 3 in April 2025, which is built around the NIST Cybersecurity Framework 2.0.
- Module 6: the course names US-CERT, which CISA retired in February 2023.

If you spot a mistake in my own notes, please open an issue.

## Write-ups

I also turned the Module 3 lab into a three-part series on LinkedIn: reading a CVE, thinking like an attacker with MITRE ATT&CK, and investigating a suspicious file with a hash.

Link to the series: 

https://lnkd.in/p/dSFX9c9Z

https://lnkd.in/p/dYZPjCW6

https://lnkd.in/p/d63TVUcX

## Credit

Thank you to MOBA CyberSafety Nexus Academy and Olabimpe A. Adeloro for the training, and to Cisco Networking Academy for the course.

The course material belongs to Cisco. These are my own unofficial study notes, and Cisco has not reviewed or endorsed them.

## Contact

- GitHub: [Oluwadunsin-hub](https://github.com/Oluwadunsin-hub)
- X: [@JosephOjoCyber](https://x.com/JosephOjoCyber)
- LinkedIn: (https://www.linkedin.com/in/josephojocyber)
