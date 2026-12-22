# Module 6 Notes: Digital Forensics and Incident Analysis and Response

Cyber Threat Management, Cisco Networking Academy
Started 22 December 2026

This module covers what happens after an alert turns out to be real: handling evidence, working out who did it, modeling the attack, responding to the incident, and keeping the business running after a disaster.

## Evidence handling and attack attribution

### Digital forensics

Digital forensics is the recovery and investigation of information found on digital devices as it relates to criminal activity. Tier 1 analysts are often the first to find wrongdoing, so they need to know how to handle evidence and tie it to threat actors.

Indicators of compromise (IOCs) are the evidence that an incident has happened. They can be on storage devices, in volatile memory, or in network data such as pcaps and logs. All of them need to be preserved for later analysis and attribution.

Where the activity comes from changes how it is investigated:

- Inside the organization: a private investigation, if the person is only breaking user agreements or other non-criminal rules. If it involves theft or destruction of intellectual property, the organization may bring in law enforcement, and then the investigation becomes public. If an insider used the network for crimes unrelated to the organization, public officials investigate.
- Outside the organization: evidence is gathered to show the scope of the exploit. Regulators set actions the organization must take when certain data is compromised.

HIPAA example from the course: if a breach involves patient information, the affected individuals must be notified. If it involves more than 500 individuals in a state or jurisdiction, the media must be notified too. Forensics is what identifies and certifies who was affected, so the notification can be correct.

The organization itself can be the subject of an investigation. If an analyst handles evidence about the conduct of people in the organization, they must preserve it properly. Destroying evidence on purpose can bring criminal penalties for the organization and even the analyst.

### The digital forensics process

Organizations need well-documented forensic processes, because regulators may require them and authorities may inspect them. NIST SP 800-86 (Guide to Integrating Forensic Techniques into Incident Response) recommends four phases:

1. Collection: identify the possible sources of forensic data and acquire, handle and store the data. Take special care not to damage, lose or leave out important data.
2. Examination: assess and extract the relevant information from what was collected. This can involve decompressing or decrypting data and removing what is irrelevant. Finding real evidence in a huge pile of data is difficult and slow.
3. Analysis: draw conclusions. Document the people, places, times and events, and correlate data from several sources.
4. Reporting: present the results. Be impartial, offer alternative explanations where appropriate, state the limits of the analysis and the problems met, and suggest next steps.

### Types of evidence

Evidence is either direct or indirect. Direct evidence is something that was indisputably in the accused's possession, or an eyewitness who saw the criminal behavior. The course also lists:

- Best evidence: evidence in its original state, such as the storage devices used by the accused or archives of files that can be proven unaltered.
- Corroborating evidence: supports a claim built on the best evidence.
- Indirect evidence: in combination with other facts, establishes a hypothesis. Also called circumstantial evidence. For example, evidence that a person committed similar crimes supports the claim that they committed this one.

### Evidence collection order

IETF RFC 3227 gives guidelines for collecting digital evidence by how volatile it is. RAM is the most volatile, because it is lost when the device is turned off and can be overwritten by routine processes. So collection starts with the most volatile and moves to the least volatile:

1. Memory registers and caches
2. Routing table, ARP cache, process table, kernel statistics, RAM
3. Temporary file systems
4. Non-volatile media, fixed and removable
5. Remote logging and monitoring data
6. Physical interconnections and topologies
7. Archival media, tape and other backups

The course figure shows it as an arrow from volatile to non-volatile: contents of RAM, then contents of fixed disks, then archived backup data. Record details of the systems the evidence came from, including who has access and at what permission level, and the hardware and software configuration.

### Chain of custody

Someone can argue that evidence was altered or fabricated after it was collected. A strict chain of custody answers that. It covers the collection, handling and secure storage of evidence, and detailed records should show:

- who discovered and collected it
- all details of handling, including times, places and people
- who has primary responsibility, when responsibility was assigned and when custody changed
- who had physical access while it was stored, which should be limited to the people who really need it

### Data integrity and preservation

- Keep data in its original condition, including file timestamps.
- Copy the original and only analyze the copy. Avoid opening files on the original media, because that can change timestamps.
- Record how the copies were made. Whenever possible make direct bit-level copies, so the archived image can be compared with the investigated image to see if anything was tampered with.
- Protect and archive the original disk untouched.
- Volatile memory can hold evidence, so use special tools to preserve it before shutdown.
- Users should not disconnect, unplug or switch off an infected machine unless security staff tell them to.

### Attack attribution

Threat attribution means working out the individual, organization or nation responsible for an intrusion. Threat actors range from disgruntled individuals and hackers to criminal gangs and nation states. Some act from inside, some from the other side of the world. Some are highly trained and hide their tracks, and some brag.

Attribution should come from a principled, systematic investigation of the evidence. Guessing motives can help, but it must not bias the investigation. For example, blaming a commercial competitor could stop the team from seeing that a criminal gang or a nation state did it.

In an evidence-based investigation, the team correlates the TTPs (tactics, techniques and procedures) used in the incident with other known exploits, and threat intelligence helps map them to known sources of similar attacks. The problem is that evidence of cybercrime is seldom direct. Shared TTPs between known and unknown actors are circumstantial evidence.

Things that help attribution: where the originating hosts or domains are, features of the malware code, the tools used and other techniques. At the national security level, attacks sometimes cannot be openly attributed because that would expose methods and capabilities that need protecting.

For internal threats, asset management matters a lot. IP addresses, MAC addresses and DHCP logs can trace an address back to a specific device, and AAA logs show who accessed what and when.

### MITRE ATT&CK for attribution

ATT&CK models threat actor behavior. Tactics are the technical goals an attacker must reach, techniques are the means, and procedures are the specific actions threat actors take, documented from real use. It describes the behavior of the attacker, not the attack itself, and it is designed to allow automated information sharing. The course figure shows an ATT&CK matrix built from a ransomware sample analyzed in the ANY.RUN sandbox, with the techniques the malware used placed under each tactic. This builds on what I covered in Module 3.

## The Cyber Kill Chain

Lockheed Martin developed the Cyber Kill Chain to identify and prevent intrusions. It has seven steps. The aim in a response is to detect and stop the attack as early as possible, because the earlier it is stopped, the less damage is done and the less the attacker learns about the network. Stopping the attacker at any step breaks the chain, and the attacker only succeeds by completing step 7.

For each step, the course gives what the adversary does and what the SOC does:

1. Reconnaissance: the attacker researches and picks targets, often choosing neglected or unprotected ones.
   - Adversary: harvest email addresses, identify employees on social media, collect public relations information, find internet-facing servers, scan for IP addresses and open ports.
   - SOC: look at web log alerts and historical search data, build playbooks that detect recon behavior, prioritize defense around the technologies and people being targeted.
2. Weaponization: pair what was learned with a weapon, for example a remote malware and a backdoor combined into a payload. Zero-day attacks use a weapon unknown to defenders.
   - Adversary: get a weaponizer to deliver the payload, pick or create a document for the victim, pick or create a backdoor and command and control infrastructure.
   - SOC: keep IDS rules and signatures up to date, do full malware analysis, ask whether the malware is old and off the shelf or new and possibly tailored, collect files and metadata, find which artifacts are common to which campaigns.
3. Delivery: the weapon reaches the target through a website, USB media or an email attachment. Attackers encrypt, obfuscate or disguise code to get past sensors.
   - Adversary: attack web servers directly, or deliver indirectly through malicious email, a USB stick, social media or compromised websites.
   - SOC: analyze the delivery path, understand the targeted servers, people and data, infer intent from the targeting, collect email and web logs for forensic reconstruction.
4. Exploitation: the weapon is used to exploit a vulnerability in an application, an operating system or a user. A wrong exploit can cause side effects, like a DoS or repeated reboots, that attract attention.
   - Adversary: use a software, hardware or human vulnerability, either an adversary-triggered exploit against a server or a victim-triggered one, like opening an attachment or a link.
   - SOC: train employees and test with periodic email exercises, train web developers in secure code, run regular vulnerability scans and penetration tests, harden endpoints, audit endpoints to find where the exploit came from.
5. Installation: the attacker sets up a backdoor for continued access, which has to survive antimalware scans and reboots.
   - Adversary: install a webshell on a web server, add services or AutoRun keys for persistence, change the malware's timestamps to look like part of the operating system.
   - SOC: use HIPS to alert or block on common installation paths, find out whether the malware needs elevated privileges, audit endpoints for abnormal file creation, find out if it is a known threat or a new variant.
6. Command and Control (CnC or C2): compromised hosts beacon out to a controller on the internet, because most malware needs manual interaction to exfiltrate data. Signs include unauthorized IRC traffic or excessive traffic to suspect domains.
   - Adversary: open a two-way channel to the CnC infrastructure, most commonly over web, DNS and email protocols. The infrastructure can be the attacker's own or another victim's network.
   - SOC: this is the last chance to block the operation. Research new CnC infrastructure, discover it through malware analysis, isolate DNS traffic to suspect DNS servers (especially dynamic DNS), block or disable the channel, reduce the number of internet points of presence, customize rules that block CnC protocols on web proxies.
7. Actions on Objectives: the attacker gets what they came for.
   - Adversary: collect credentials, escalate privileges, do internal reconnaissance, move laterally, collect and exfiltrate data, destroy systems, overwrite or corrupt data.
   - SOC: set up an incident response playbook, detect exfiltration, lateral movement and unauthorized credential use, respond immediately to all alerts, do forensic analysis of endpoints for quick triage, use packet captures to recreate activity, assess the damage.

## The Diamond Model of Intrusion Analysis

The Diamond Model represents a security event. An event is a time-bound activity, limited to one step, in which an adversary uses a capability over infrastructure to attack a victim and get a specific result.

The four core features:

- Adversary: the parties responsible for the intrusion.
- Capability: the tool or technique the adversary uses.
- Infrastructure: the network paths used to set up and keep command and control over the capabilities.
- Victim: the target. A victim can later become part of the infrastructure used to attack others.

The adversary uses infrastructure to connect to the victim, and develops a capability to exploit the victim. For example, malware (capability) sent over email (infrastructure) by an adversary to exploit a victim.

Meta-features:

- Timestamp: start and stop time of the event, important for grouping activity.
- Phase: like the steps of the Cyber Kill Chain. Malicious activity has two or more steps in a row.
- Result: what the adversary gained, recorded as confidentiality, integrity and/or availability compromised.
- Direction: adversary to infrastructure, infrastructure to victim, victim to infrastructure, or infrastructure to adversary.
- Methodology: the general type of event, like port scan, phishing, content delivery attack or syn flood.
- Resources: external resources the adversary used, such as software, knowledge, usernames and passwords, hardware, funds, facilities and network access.

### Pivoting across the diamond

The model is good for showing how an adversary pivots from one event to the next. The course example in five steps:

1. The victim discovers malware (an employee says the computer is acting abnormally, and a host scan shows an infection).
2. The malware contains a list of CnC domain names (capability).
3. The domains resolve to CnC IP addresses (infrastructure).
4. Firewall logs show other victims in the organization contacting those IP addresses.
5. IP address ownership details point to the adversary.

### The Diamond Model and the Cyber Kill Chain

Adversaries do not work in a single event. Events are threaded together, each needing the one before to succeed, and a thread can be mapped onto the Cyber Kill Chain. The course example, in short:

1. The adversary searches for the victim company, Gadgets, Inc., and finds its domain.
2. A search for network administrators of that domain turns up forum posts and email addresses.
3. The adversary sends phishing emails with a Trojan attachment to the administrators.
4. One administrator (NA1) opens it, and the exploit runs.
5. NA1's host sends an HTTP POST to register with a CnC controller and gets a response.
6. Reverse engineering shows backup controller IP addresses configured in the malware.
7. A CnC response makes the malware act as a web proxy for new TCP connections.
8. Through the proxy, the adversary searches the web and finds a second victim, Interesting Research Inc.
9. The adversary checks NA1's email contacts and finds the Chief Research Officer there.
10. The Chief Research Officer gets a spear-phish from NA1's address with the same payload.

The adversary now has two compromised victims to attack from. This moves down the kill chain vertically (one thread) and across to another victim horizontally (a new thread).

## Incident response

Incident response is the methods, policies and procedures an organization uses to respond to a cyberattack. The aims are to limit the impact, assess the damage and carry out recovery. The reference is NIST SP 800-61 Revision 2, the Computer Security Incident Handling Guide. Correction, checked December 2026: NIST finalized SP 800-61 Revision 3 in April 2025 and withdrew Revision 2 on 3 April 2025. Revision 3 is titled Incident Response Recommendations and Considerations for Cybersecurity Risk Management. It is organized around the six functions of the NIST Cybersecurity Framework 2.0 (Govern, Identify, Protect, Detect, Respond, Recover), so its life cycle model looks different from the four phases below. The four-phase cycle is what the course teaches and tests, so I am keeping it in these notes.

The first step is to set up a computer security incident response capability (CSIRC), with a policy, a plan and procedures.

- Policy elements: management commitment, purpose and objectives, scope, definition of incidents and terms, structure with roles, responsibilities and levels of authority, severity prioritization, performance measures, reporting and contact forms.
- Plan elements: mission, strategies and goals, senior management approval, the organization's approach, how the team communicates inside and outside, metrics for measuring capacity, how the program fits into the organization.
- Procedure elements: technical processes, techniques, forms and checklists. These are standard operating procedures (SOPs), and they reduce mistakes by people working under stress. They should be shared and practiced.

### Stakeholders

Other groups help the Computer Security Incident Response Team (CSIRT), and it helps to get their cooperation before an incident starts.

- Management: creates policy, sets budget, staffs departments, coordinates the response.
- Information Assurance: may change things like firewall rules during containment or recovery.
- IT Support: understands the technology and is likely to take the right action or preserve evidence properly.
- Legal Department: reviews the policies, plans and procedures to avoid breaking laws and gets involved in prosecution, evidence collection or lawsuits.
- Public Affairs and Media Relations: handles informing the media and the public, for example when personal information is compromised.
- Human Resources: disciplinary action when an employee causes an incident.
- Business Continuity Planners: need to know the impact so they can update plans and risk assessments.
- Physical Security and Facilities Management: involved in physical attacks like tailgating or shoulder surfing, and secure the facilities where evidence is kept.

### CMMC and incident response

The Cybersecurity Maturity Model Certification (CMMC) assesses organizations working for the US Department of Defense, to protect the military supply chain. It was created because NIST standards were judged not enough against nation-state threats. The course says it has five levels and 17 domains, and that the incident response domain has four levels (2 to 5). Correction, checked December 2026: this describes the original CMMC 1.0. CMMC 2.0 cut the five levels down to three (Level 1 Foundational, Level 2 Advanced, Level 3 Expert). The program rule took effect on 16 December 2024, and the contract rule (DFARS) took effect on 10 November 2025, which started a three-year phase-in. I did not check the domain count, so I would not quote 17 domains as current. The level descriptions below are the course's CMMC 1.0 ones.

Capabilities in the incident response domain: plan incident response, detect and report events, respond to a declared incident, perform post-incident reviews, test incident response.

- Level 2: a plan that follows the NIST process, detect, report and prioritize events, respond using predefined procedures, analyze causes to prevent repeats.
- Level 3: document and report incidents to the stakeholders named in the plan, test the capability.
- Level 4: use knowledge of attacker TTPs to refine planning and execution, set up a SOC with 24/7 response.
- Level 5: use accepted forensic techniques with secure handling and storage of forensic data, develop manual and automated real-time responses to known patterns.

### NIST incident response life cycle

Four phases, shown as a cycle where each incident teaches the team for the next one:

1. Preparation
2. Detection and Analysis
3. Containment, Eradication and Recovery (this can loop back to detection and analysis to gather more information or widen the investigation)
4. Post-Incident Activity (which feeds back into preparation)

### Preparation

The CSIRT is created and trained and gets its tools. Examples:

- processes for communication: contact details for stakeholders, other CSIRTs and law enforcement, an issue tracking system, smartphones, encryption software
- facilities for the team and the SOC
- hardware and software for analysis and mitigation: forensic software, spare computers, servers and network devices, backup devices, packet sniffers and protocol analyzers
- risk assessments to put in controls that limit the number of incidents
- checking that security hardware and software is deployed on end-user devices, servers and network devices
- user awareness training material

Extra resources: a list of critical assets, network diagrams, port lists, hashes of critical files, baselines of system and network activity, and an image of a clean operating system and installation files for recovery.

A jump kit is a portable box with many of these things (a laptop with software, backup media, other hardware and information) for a quick response. Inspect it regularly, update it, and practice deploying it.

### Detection and analysis

Because incidents vary so much, there are no complete step-by-step instructions for every case. Organizations should focus on the common attack vectors:

- Web: initiated from a website or web application.
- Email: from an email or attachment.
- Loss or theft: equipment that gives someone the information to start an attack.
- Impersonation: replacing something or someone for malicious purposes.
- Attrition: brute force against devices, networks or services.
- Media: from external storage or removable media.

Detection can be automated (antivirus, IDS) or manual (user reports). Detection might be the hardest phase, and some incidents go undetected for months. Signs of an incident come in two kinds:

- Precursor: a sign an incident might happen in the future, such as log entries showing a response to a port scan or a newly found vulnerability in the web server. Acting on precursors can avoid an attack.
- Indicator: a sign an incident might already have happened or is happening, such as a malware-infected host, many failed logins from an unknown source or an IDS alert.

Analysis is hard because not all indicators are accurate. Large organizations use algorithms and machine learning to judge them. Profiling, which measures the characteristics of expected activity, makes changes easier to see (this connects to Module 4). A confirmed indicator is not always a security incident. A server that keeps crashing might have bad RAM and not a buffer overflow attack. Even ambiguous symptoms must be analyzed, following a predefined process and documenting each step.

Scoping: right away, work out which networks, systems or applications are affected, who or what started the incident and how it is happening. This lets the team prioritize containment and deeper analysis.

Notification: tell the people who need to play a part. Typical parties: CIO, head of information security, local information security officer, other internal response teams, external response teams where appropriate, the system owner, human resources (for employee cases like email harassment), public affairs, the legal department, US-CERT (required for federal agencies and systems run for them) and law enforcement where appropriate. Correction, checked December 2026: CISA retired US-CERT in February 2023 and moved its content to cisa.gov. Federal agencies now report incidents to CISA.

### Containment, eradication and recovery

Containment strategies must exist before an incident. For each type of incident, the strategy depends on questions like:

- how long will a solution take to implement and complete
- how much time and how many resources it needs
- how evidence will be preserved
- whether the attacker can be redirected to a sandbox so the team can safely document the methods
- the impact on availability of services
- the extent of the damage to assets
- how effective the strategy is

Containment can cause extra damage. Unplugging a compromised host is not always wise, because the malicious process may notice it lost contact with the CnC controller and trigger a data wipe or encryption.

Evidence must be gathered and accounted for under the chain of custody. Log: the location where evidence was recovered and stored, identifying details (serial number, MAC address, hostname, IP address), who collected or handled it, and the time and date of collection and of each handling.

Attacker identification comes second to containing, eradicating and recovering, but it limits the impact on critical assets. Actions to take:

- Check incident databases, in-house or shared ones like the VERIS community database.
- Validate the attacker's IP address. The host may ignore requests or the address may have been reassigned.
- Search the internet for information on the source address.
- Monitor communication channels attackers use, like IRC. What you learn there can be misleading, so treat it as leads, not facts.

Eradication, recovery and remediation: identify every host that needs remediation, and remove all the effects of the incident, including malware and compromised accounts. Fix or patch every vulnerability the attacker used. Restore hosts from clean, recent backups, or rebuild them from installation media if there are no backups or the backups are compromised. Fully update and patch operating systems and software, and change host passwords and passwords for critical systems under the password policy. Use the chance to review network security, backup strategy and security policies. Attackers often come back or use a similar attack, so focus on what can be fixed quickly and prioritize critical systems.

### Post-incident activities

Hold a lessons learned meeting with everyone involved to look at what was done right and wrong. Questions to answer:

- Exactly what happened, and when?
- How well did staff and management perform?
- Were the documented procedures followed, and were they adequate?
- What information was needed sooner?
- Did any steps get in the way of recovery?
- What would we do differently next time?
- How could information sharing with other organizations be better?
- What corrective actions can prevent similar incidents?
- Which precursors and indicators should be watched for?
- What extra tools or resources are needed?

### Incident data collection and retention

The data from these meetings can be used to work out the cost of an incident for budgeting, judge how effective the CSIRT is and find weaknesses. Only collect data that is actionable.

- A higher number of incidents might mean the process is not working, or a poor CSIRT. A lower number might mean security has improved, or that detection is lacking. Counting each type of incident separately shows where the weakness is.
- Time of each incident shows the labor used and the time in each phase, including time to first response and time to report and escalate.
- NIST SP 800-61 gives examples of an objective assessment: review the logs, forms and reports against policy, check which precursors and indicators were recorded, find out if damage happened before detection, check whether the real cause, vector and vulnerabilities were identified, check if it is a repeat incident, estimate the money lost, compare the initial and final impact assessments, and identify measures that could have prevented it.
- A subjective assessment has team members rate their own and each other's performance, and gets the opinion of the owner of the attacked resource.

How long to keep evidence is set by policy. Factors:

- Prosecution: keep it until all legal action is finished, which may take years. Policy may say evidence in legal cases must never be deleted.
- Data type: email or text might be kept 90 days. Incident response data with no legal action might be kept three years or more.
- Cost: lots of hardware and media is expensive to store, and old devices that can read outdated media must be kept too.

### Reporting requirements and information sharing

The legal team checks government regulations to see what the organization must report. Management decides what to tell other stakeholders like customers, vendors and partners. NIST also recommends coordinating with other organizations, for example by logging the incident in the VERIS community database. NIST's recommendations for sharing:

- Plan coordination with external parties before incidents happen.
- Consult the legal department before starting.
- Share information throughout the incident response life cycle.
- Automate as much of the sharing as possible.
- Balance the benefits of sharing with the drawbacks of sharing sensitive information.

## Disaster recovery

A disaster is any natural or human-caused event that damages assets or property and stops the organization from operating.

- Natural: geological (earthquakes, landslides, volcanoes, tsunamis), meteorological (hurricanes, tornadoes, snowstorms, lightning, hail), health (widespread illness, quarantines, pandemics), and miscellaneous (fires, floods, solar storms, avalanches).
- Human-caused: labor events (strikes, walkouts, slowdowns), sociopolitical events (vandalism, blockades, protests, sabotage, terrorism, war), materials events (hazardous spills, fires), and utility disruptions (power failures, communication outages, fuel shortages, radioactive fallout).

### Disaster recovery plan (DRP)

The DRP is put into action while the disaster is happening. It covers the activities to assess, salvage, repair and restore damaged facilities or assets. To build it, answer who is responsible, what they need, where they do it, what the process is, and why it is critical. A DRP must identify the most critical processes, and recovery should restore these mission-critical systems first.

Disaster recovery controls:

- Preventive: stop a disaster from happening by identifying and mitigating risks.
- Detective: discover unwanted events and uncover new potential threats.
- Corrective: restore the system after a disaster or event.

### Business continuity planning (BCP)

A business continuity plan is broader than a DRP. It can include moving critical systems to another location while the original facility is repaired, with staff carrying out business processes in an alternate way until things are normal.

A BCP starts with a business impact analysis (BIA), which identifies the critical business processes, resources and relationships between systems, and looks at the consequences of an interruption. Key measures:

- Recovery time objective (RTO): the maximum tolerable time a system, network or application can be unavailable after a failure or disaster.
- Recovery point objective (RPO): the course says it is the average lifespan of an asset before it fails. That is a mistake. The standard definition is the maximum amount of data loss an organization accepts, measured in time, such as the last 4 hours of data. It decides how often backups must run. The course's wording describes mean time to failure instead. I did not search for this one, it is the standard definition. If an exam question follows the course wording, answer the way the course expects, but know the real meaning.
- Mean time to repair (MTTR): the average time needed to repair a failed component.
- Mean time between failures (MTBF): the average time between one failure and the next.

Considerations beyond backups and redundant hardware:

- getting the right people to the right places
- documenting configurations
- alternate communication channels for voice and data
- providing power
- identifying all dependencies for applications and processes
- knowing how to carry out automated tasks manually

NIST's eight business continuity best practices:

1. Develop the policy statement.
2. Conduct the business impact assessment.
3. Calculate risk.
4. Identify preventive controls.
5. Develop recovery strategies.
6. Develop the contingency plan.
7. Test the plan.
8. Maintain the plan.

### Exercising the plan

- Tabletop exercise: people sit around a table with a facilitator who gives a scenario. Nothing is actually done, it is only discussed. It may show a type of incident the plans do not cover.
- Functional test: tests certain parts of the plan to see how well they work and how prepared people are.
- Operational exercise: a full simulation that interrupts services to check that every part of the plan is in place and enough for the simulated incident.

The course quiz at the end matches control types to descriptions: restores the system after a disaster is corrective, uncovers new potential threats is detective, and identifies and mitigates risks is preventive.

## How a SOC uses this

- The kill chain tells an analyst how early an attack was caught. A phishing email stopped at delivery never reaches exploitation.
- The Diamond Model gives a way to pivot: from a malware sample to its CnC domains, then to IP addresses, then to other victims in the firewall logs. That is what I did in a smaller way in the malware lab.
- The order of volatility decides what to capture first. If a host looks compromised, memory comes before the disk, and the machine should not be switched off.
- A chain of custody record is what makes evidence usable by lawyers and authorities.
- Precursors and indicators are the vocabulary of triage. A port scan in the logs is a precursor and an IDS alert on a host is an indicator.
- Containment choices have trade-offs. Unplugging a host can trigger a wipe, so the playbook matters more than instinct.
- The lessons learned meeting is where a SOC improves its detection rules.
- A DRP and BCP are the reasons backups, RTOs and alternate sites exist. They also tie back to the risk and controls work in Module 5.

## Quick revision

- NIST SP 800-86 forensic phases: collection, examination, analysis, reporting.
- Order of volatility (RFC 3227): registers and cache, then routing and ARP tables and RAM, then temporary files, then disks, then remote logs, then topology, then archives.
- Work on copies, use bit-level images, preserve timestamps, keep the original untouched.
- Do not power off an infected machine unless told to.
- Chain of custody: who, what, when, where, and who has had access.
- Best evidence is the original. Corroborating evidence supports it. Indirect evidence is circumstantial.
- Attribution is mostly circumstantial evidence. Do not let a guessed motive bias the investigation.
- Kill chain: reconnaissance, weaponization, delivery, exploitation, installation, command and control, actions on objectives.
- Diamond Model: adversary, capability, infrastructure, victim. Meta-features: timestamp, phase, result, direction, methodology, resources.
- NIST incident response life cycle: preparation, detection and analysis, containment eradication and recovery, post-incident activity.
- Precursor means it might happen. Indicator means it may have happened or is happening.
- Common attack vectors: web, email, loss or theft, impersonation, attrition, media.
- Do not always unplug a compromised host.
- Identifying the attacker is secondary to containing, eradicating and recovering.
- A DRP works while the disaster happens. A BCP is broader and keeps the business running.
- BIA measures: RTO, RPO, MTTR, MTBF. RPO is acceptable data loss measured in time, even though the course words it differently.
- Exercise types: tabletop, functional test, operational exercise.

## Questions I still have

-
-
