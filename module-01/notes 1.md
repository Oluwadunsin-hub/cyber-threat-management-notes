# Module 1 Notes: Governance, Policies, Ethics and Frameworks

Cyber Threat Management, Cisco Networking Academy
Started 1 December 2026

## Governance

IT security governance is about who gets to make decisions on cybersecurity risk in an organization. It makes people accountable, keeps oversight in place, and makes sure the security strategy fits the business goals and the law.

It is not the same as IT security management. Governance decides and oversees. Management defines and puts the controls in place. Data governance is the same idea applied to data: who is allowed to make decisions about it.

Roles in a data governance program:

- Data owner: makes sure policies are followed, assigns the classification, and decides who can access the asset.
- Data controller: decides why and how personal data is processed.
- Data processor: processes personal data on behalf of the controller.
- Data custodian: puts the classification and security controls in place, following the owner's rules. This is the technical side.
- Data steward: makes sure the data supports business needs and meets regulations.
- Data protection officer: oversees the whole data protection strategy.

## Cybersecurity policies

A cybersecurity policy is a high-level document. It sets out the organization's goals, scope and responsibilities for security. It shows management is serious about security, sets the standard of behavior, keeps systems consistent across the organization, states the legal consequences of breaking the rules, and gives the security team backing from senior management.

Three kinds of policy:

- Master policy: the blueprint for the whole security program.
- System-specific policy: for particular devices or systems, like approved software and OS configurations.
- Issue-specific policy: for a particular operational issue that needs more detail.

Common policies in the course:

- Identification and authentication: who can access network resources and how they are verified.
- Password: minimum requirements and how often to change.
- Acceptable use: the rules for using network resources and the consequences of breaking them.
- Remote access: how people connect from outside and what they can reach.
- Network maintenance: updating operating systems and applications.
- Incident handling: how to report and respond to security incidents.
- Data: where data is stored, how it is classified (high, medium, low, confidential, public, private) and how it is handled and disposed of.
- Credential: rules for building credentials, like minimum and maximum password length.
- Organizational: how work gets done, for example change management and asset management.

## Policy hierarchy (from the video)

It starts with the drivers, which are laws, regulations and best practices. From those you write the organizational policy, which is management's statement on security. Then come the functional policies for specific business issues and systems. From those you build standards, baselines, procedures and guidelines.

Standards, baselines and procedures are mandatory. Guidelines are the only one that is not. This is a CISSP exam point, so I want to remember it.

- Standards say how hardware and software must be used.
- Baselines set the minimum security level on every device.
- Procedures give step-by-step actions for a task.
- Guidelines are recommendations only.

Policies also come in types: regulatory (make sure the organization follows industry rules), advisory (warn against unacceptable behavior and list punishments) and informative (information only, not enforceable).

## Writing a good policy (SANS paper by Lindley)

1. Answer who, what, where, when and why. A policy says what must be done and why, not how.
2. Keep the subject and verb close together and use active voice. Staying under about 25% passive voice is the guide.
3. Write for the audience, around a 10th grade reading level. Word can show the Flesch-Kincaid grade level.
4. Keep it short. One topic per policy, ideally one page. Long policies end up as shelfware that nobody reads.
5. Use one font, put the common content in a shared preamble, and have one signature sheet.

The paper also says to review policies every year, collect signatures again each year, and build in industry laws like HIPAA. It was written in 2001, so some of the tools it mentions are old, but the advice still holds.

## Sample: Data Inventory Management Policy (SANS and CRF template)

The template has four parts: Purpose, Scope, Safeguards and Policy Sanctions. The safeguards run from DTA-01 to DTA-19 and fall into groups:

- DTA-01 to 03 and 15: keep a data inventory for data the organization controls and data held by third parties, linked to the asset inventory.
- DTA-04 to 09: define data categories, owners, why the data is needed, what must be masked, and the classification and sensitivity.
- DTA-10 to 14: record where data lives, and automate discovery and classification, including finding private data that is exposed publicly.
- DTA-16 and 17: log and alert on access, changes and deletions of data and config files.
- DTA-18 and 19: set retention periods and an archiving process.

The sanctions go from refresher training and warnings up to suspended access, termination and legal action.

## Lab: ACME Healthcare policies

ACME runs more than 25 medical facilities and has had several breaches. A penetration test found 15 problems. Some of them: accounts of former employees still active, privilege escalation, unsecure remote access, 40% of passwords cracked in 6 hours, unencrypted sensitive files and email, WEP on wireless hotspots, IDS logs rarely reviewed, unpatched servers, and firewall rules that allow everything unless denied.

The lab has four parts: review the scenario, rank the findings, write policy documents, and plan how to roll them out and check them.

My draft top five, most serious first. I will adjust it once I research more:

1. Weak passwords. Fix with a password and credential policy. This is the easiest route to account takeover.
2. Unauthorized and escalated privileges. Fix with an authentication and access control policy. It breaks need to know and exposes patient data.
3. Unsecure remote access. Fix with a remote access policy. It is a direct way in from outside.
4. Unencrypted sensitive files and email. Fix with a data policy. This is patient data and HIPAA risk.
5. Unpatched servers. Fix with a network maintenance policy. Known flaws are easy to exploit.

## Human resources and user threats

- Phishing: security awareness training, posters and email reminders.
- Employees seeing too much: apply the need to know principle with user access controls. Each person only gets what their job needs.
- Unauthorized downloads: automatic virus scans on attachments and downloads, plus IDS/IPS monitoring.
- Unauthorized VPNs on work devices: watch for odd behavior like erratic performance or use outside normal hours.

Other measures from the course: link security awareness to performance reviews, use content filtering, disable CD drives and USB ports, scan inserted media automatically, and give write and delete permission only to the data owner.

## Ethics

Three ways of looking at ethics:

- Utilitarian: judge an action by its results. The best choice is the greatest good for the most people.
- Rights approach: people have the right to make their own choices, and rights like truth, privacy and safety must be respected.
- Common good: ethical actions are the ones that benefit the whole community.

The Computer Ethics Institute's ten commandments, in my own words:

1. Do not use a computer to harm people.
2. Do not interfere with other people's computer work.
3. Do not snoop around in other people's files.
4. Do not use a computer to steal.
5. Do not use a computer to lie about things.
6. Do not use software you have not paid for.
7. Do not use other people's computer resources without permission or payment.
8. Do not take other people's intellectual work as your own.
9. Think about the social effects of the programs and systems you build.
10. Use computers in a way that is considerate and respectful.

Cybercrime comes in three types:

- Computer-targeted: the computer is the target, like malware, hacking and denial of service.
- Computer-assisted: the computer is the tool, like theft or fraud.
- Computer-incidental: the computer only holds incidental evidence, like storing illegally downloaded videos.

US law has three sources: statutory law from Congress, administrative law from agencies like the FCC and FTC, and common law built from court cases.

## Laws and regulations

- FISMA (2002): federal agencies must run a security program with risk assessments, an annual inventory of IT systems, policies and procedures, awareness training, control testing, incident response and a continuity plan.
- GLBA: affects the financial industry and gives people opt-out rights over how their information is shared with third parties.
- SOX (2002): reforms financial and accounting standards for public companies.
- PCI DSS: contractual rules for protecting cardholder data. Non-compliance can mean higher fees, fines up to $500,000 and losing the ability to process cards.
- Cryptography: import and export of encryption products is regulated by the Bureau of Industry and Security.
- CFAA (1986): makes unauthorized access to computers a crime, including trafficking in passwords and sending damaging code.
- ECPA (1986): protects electronic communications like email and phone calls from unauthorized interception.
- Privacy Act of 1974: fair information practices for personal data held by federal agencies.
- FOIA: public access to government records, with nine exemptions.
- FERPA: education records. Rights move from parents to the student at 18 or on entering college.
- COPPA: parental consent is needed to collect data from children under 13.
- CIPA: protects children under 17 from offensive online content.
- VPPA: protects video rental records, amended in 2013.
- HIPAA: national standards for health information, including electronic signature integrity and nonrepudiation.
- California SB 1386: the first US state law requiring disclosure of a personal data breach.

A privacy impact assessment (PIA) has six steps: set the scope, identify stakeholders, document how PII is handled, review legal requirements, document gaps between the rules and current practice, and review findings with stakeholders.

Internationally, the Convention on Cybercrime is the first treaty on cybercrime, ratified by 65 states. EPIC is a nonprofit that promotes digital privacy worldwide. Laws differ from country to country, which makes cross-border cases hard to prosecute.

Two things in the course that do not look right to me. It lists ECPA and CFAA under breach notification, but they are really about interception and unauthorized access. It also writes FERPA as "Family Education Records and Privacy Act", and the official name is Family Educational Rights and Privacy Act.

## IT security management frameworks

ISO/IEC 27000 is a family of standards for an information security management system (ISMS). The course says it has twelve domains:

1. Risk assessment
2. Security policy
3. Organization of information security
4. Asset management
5. Human resources security
6. Physical and environmental security
7. Communications and operations management
8. Information systems acquisition, development and maintenance
9. Access control
10. Information security incident management
11. Business continuity management
12. Compliance

The domains are a peer model, not layers like OSI. I should check this number later, because ISO 27002:2013 lists 14 clauses and the 2022 version groups controls into 4 themes. For the course exam I will use twelve.

ISO 27001 gives the control objectives, which say what to achieve and work as an audit checklist. ISO 27002 gives the controls, which say how to achieve them. Example: the objective is to control network access with proper authentication, and the control is to use strong passwords of at least eight characters with mixed types.

A statement of applicability (SOA) is how an organization picks the objectives and controls that fit it. Priorities differ. Amazon puts availability first because no site means no sales. The controls cover data in process, at rest and in transit, and they cover people, technology and policy. Management sets the policy and IT staff implement it.

NIST National Cybersecurity Workforce Framework has seven categories: operate and maintain, protect and defend, investigate, collect and operate, analyze, oversee and govern, and securely provision.

CIS Critical Security Controls:

- Basic controls: hardware inventory, software inventory, continuous vulnerability management, controlled use of admin privileges, secure configurations, and maintaining and analyzing audit logs.
- Foundational controls add: email and browser protection, malware defense, limiting ports and services, data recovery, secure network device configs, boundary defense, data protection, need to know access, wireless access control and account monitoring.

Cloud Controls Matrix (Cloud Security Alliance): 197 control objectives in 17 domains, mapped to major standards. It is treated as a de facto standard for cloud security assurance.

Compliance programs:

- SOC 2 (SSAE 18): an independent audit of security, availability, processing integrity, confidentiality and privacy. Type I confirms controls exist at one point in time. Type II confirms they were managed over at least six months.
- CMMC: for providers working with the US Department of Defense. The course describes five levels, from basic cyber hygiene to advanced practices against APTs. That is the original CMMC 1.0. CMMC 2.0 reduced it to three levels (Foundational, Advanced, Expert), with the program rule effective 16 December 2024.

## How a SOC uses this

- Many alerts come from policy violations like USB use, unauthorized VPNs or access at odd hours. The policy defines what counts as a violation.
- Data classification decides how serious an incident is. Leaked patient data is worse than leaked public data.
- Reviewing audit logs and IDS output is a CIS basic control. Unreviewed logs were one of ACME's findings.
- The incident handling policy tells an analyst who to report to and how to escalate.
- Breach notification laws and HIPAA decide who has to be told, and when, after a confirmed incident.
- The CFAA idea of authorization matters for ethical testing. Stay in scope and get written permission.

## Quick revision

- Governance decides, management implements.
- The custodian handles technical control. The owner decides classification and access.
- Guidelines are the only supporting document that is not mandatory.
- ISO 27001 is objectives, ISO 27002 is controls.
- SOC 2 Type I is a point in time, Type II is six months or more.
- Need to know means the minimum access to do the job.
- Policies say what and why. Procedures say how.

## Questions I still have

-
-
