# Module 5 Notes: Risk Management and Security Controls

Cyber Threat Management, Cisco Networking Academy
Started 20 December 2026

This module goes deeper into risk: what it is, how an organization measures it with numbers or with a matrix, how it responds to it, and which security controls it uses to bring it down to a level it can live with.

## Risk management

### Risk types

Risk is the probability of loss caused by a threat, which can be a malicious act or an unexpected event that damages information systems or organizational assets. Risk impact is the damage done by an event that causes loss of assets or disruption of services. The goal of risk management is to bring these threats down to an acceptable level and put controls in place to keep it there.

The course shows three levels:

- High risk: negligence. No actions or controls are taken to lower the risk. The threat is very high and an incident could be catastrophic.
- Lower risk: due care. Reasonable steps are taken, so the risk is still there but the potential loss is smaller.
- Acceptable risk: due diligence. Reasonable steps are taken to eliminate risk and several controls are in place. Some risk remains.

Risk can be internal, external or both, and its impact can spread through the whole organization and to outside parties. Promoting risk awareness helps employees understand what risks exist, how much they could hurt and how the organization manages them.

### The risk management process

Risk management is a formal process that weighs the impact of a threat against the cost of the controls that would reduce it. Risk cannot be removed completely. Every organization accepts some, and the cost of a countermeasure should not be more than the value of the asset it protects.

The four steps:

1. Frame the risk. Identify the threats across the organization that raise risk, such as loss or damage of processes and products, attacks, failure or disruption of services, harm to reputation, legal liability and loss of intellectual property.
2. Assess the risk. Analyze how severe each identified threat is. Some could stop the whole organization and others are minor inconveniences. Risks can be prioritized by actual financial impact (quantitative) or by a scaled impact on operations (qualitative). The course text says "Access the Risk" here, but it means assess.
3. Respond to the risk. Management ranks and prioritizes threats, and a team decides how to respond to each. A risk can be eliminated, mitigated, transferred or accepted.
4. Monitor the risk. Keep reviewing how well the eliminate, mitigate and transfer actions are working. Accepted risks need close watching. A risk register is software or a cloud service that records each identified risk with details of the controls or response used.

A wording note for exams. This course uses different words for the same four responses in different places. Module 4 listed avoid, reduce, share and retain. Here the list is eliminate or avoid, mitigate or reduce, transfer or share, and accept or retain. They match one to one.

## Risk assessment

### Threat source types

Threat assessment is the foundation of risk assessment. A threat is the potential for a vulnerability to be found and exploited. A threat vector is the path an attacker uses to affect the target. Threat sources can be internal or external and fall into four types:

- Adversarial: individuals, groups, organizations or nations.
- Accidental: actions with no malicious intent.
- Structural: equipment and software failures.
- Environmental: external disasters, natural or human-caused, like fires and floods.

### Risk assessment methodology

Organizations assess their operational risks to make sure their risk management meets business objectives. Three things get estimated:

- Probability of an attack. For a human threat source this is hard to judge and can involve skill level, motive, opportunity and size.
- Vulnerability. Factors include ease of discovery, how easy it is to exploit, how widely known it is and whether intrusion detection would notice. Estimation plus historical data gives the most accurate probability.
- Magnitude of impact. A simple scale runs from very low to very high, or from insignificant to catastrophic.

### Risk analysis

Risk analysis examines the dangers that natural and human-caused events pose to an organization's assets. It starts with asset identification to decide which assets to protect. It has four goals:

1. Identify assets and their value.
2. Identify vulnerabilities and threats.
3. Quantify the probability and impact of the threats.
4. Balance the impact of the threat against the cost of the countermeasure.

### Quantitative risk analysis

This puts numbers on the risk.

- Asset value (AV): the replacement cost of the asset, or the income gained through using it.
- Exposure factor (EF): a subjective percentage of the asset lost because of a particular threat. Total loss is 1.0 (100%).
- Single loss expectancy (SLE) = asset value x exposure factor.
- Annualized rate of occurrence (ARO): how often the threat is expected to occur in a year. It can be above 100% if the loss can happen more than once a year.
- Annualized loss expectancy (ALE) = SLE x ARO.

The course example is a file server that fails. Asset value is $15,000 and the exposure factor is 1.0, so SLE is $15,000. The ARO is 15%, so ALE is $15,000 x 0.15 = $2,250.

The ALE gives management guidance on how much to spend protecting the file server. On the numbers alone, a control that costs more than $2,250 a year to guard against that failure would be hard to justify.

A practice example of my own: a $20,000 server, a threat that would destroy half of its value (EF 0.5) and happens about once every five years (ARO 0.2). SLE is $20,000 x 0.5 = $10,000. ALE is $10,000 x 0.2 = $2,000.

### Qualitative risk analysis

This uses opinions and scenarios and plots how likely a threat is against how much it would hurt. A server failure might be likely but only marginal in impact.

A risk matrix helps prioritize risks so the organization knows which ones need a response. When the matrix is color-coded it is called a risk heat map. In the course matrix:

- Impact categories: Catastrophic (4), Critical (3), Marginal (2), Negligible (1).
- Likelihood categories: Frequent (5), Likely (4), Occasional (3), Seldom (2), Unlikely (1).
- Each cell is the two numbers multiplied, so the top end is 20 and the bottom is 1. High numbers are red and low ones are green.
- The server failure sits at Marginal x Likely, which is 2 x 4 = 8, in the yellow zone.

### Risk mitigation

Mitigation means reducing the likelihood or severity of a loss. Many technical controls do this, such as authentication systems, file permissions and firewalls. Mitigation has positive and negative effects, so the aim is a balance between the cost and inconvenience of controls and the benefit of lower risk.

The four common ways:

1. Accept the risk and reassess it regularly. A short-term strategy that needs contingency plans.
2. Reduce the risk by implementing controls, for example developing software in increments and applying regular updates and patches.
3. Avoid the risk by changing the approach completely.
4. Transfer the risk to a third party, through outsourcing, insurance or maintenance contracts. Hiring specialists for critical tasks can give better results with less long-term investment.

A good mitigation plan can combine two or more of these.

## Security controls

Inherent risk is the risk a system carries by itself, with no people, process or technology controls in place. Security controls are safeguards or countermeasures an organization uses to avoid, detect, counteract or minimize security risks to its assets.

### Control types (by what they are)

- Administrative: procedures and policies for handling sensitive information. They determine how people act.
- Technical: hardware or software that manages risk and protects, such as firewalls and access control systems.
- Physical: mechanisms like fences and locks that protect facilities, systems, people and resources by physically separating people or threats from them.

### Functional controls (by what they do)

- Preventive: stop unwanted or unauthorized activity or limit authorized users. Examples: user-specific privileges, a firewall blocking a port an attacker could exploit.
- Deterrent: discourage something from happening but cannot stop it completely. They put off attackers from unauthorized access, data theft and spreading malicious code.
- Detective: identify unauthorized activity. They do not prevent anything, they find a breach after it happens. They can be simple like a motion detector or a security guard, or complex like an intrusion detection system, and they can record or alert operators.
- Corrective: counteract something undesirable and restore the system to a state of confidentiality, integrity and availability after a threat. The course lists security policies, alarms, antivirus software, intrusion detection systems, mantraps and business continuity planning as examples.
- Recovery: restore resources, functions and capabilities to normal after a policy violation. They can repair damage and stop further damage, with more advanced abilities than corrective controls. Examples: backup and restore, fault tolerant drive systems, server clustering, database shadowing.
- Compensative: support other controls, or stand in when the ideal control is not possible. The course example is a company that cannot have a guard dog and uses a motion detector with a spotlight and a barking sound instead. Other examples: policies, personnel supervision, monitoring and work task procedures.

The same control can fit more than one category. The course lists security policies under both corrective and compensative controls, so the labels are about the purpose in a given situation.

### Controls and compliance

The Center for Internet Security (CIS) maps its 18 critical security controls to common compliance frameworks: PCI DSS, the NIST Cybersecurity Framework, FISMA, HIPAA, GDPR and ISO/IEC 27001. This helps professionals build and maintain compliance. CIS members also get the CIS-CAT Pro tool, which helps assess compliance through those mappings.

This connects back to Module 1, where I noted the CIS controls in two groups, basic and foundational.

## How a SOC uses this

- A risk register tells an analyst which assets matter most, so alerts about a critical server get attention before alerts about a low-value machine.
- The ALE and the risk matrix are how management decides whether a control is worth buying, and an analyst's incident reports feed those numbers.
- Detective controls are the SOC's own territory. The SIEM, the IDS and log review all exist to discover a breach that preventive controls did not stop.
- Corrective and recovery controls are what the team falls back on after an incident, like restoring from backup.
- Knowing the threat source types helps an analyst sort an event: an attacker, a mistake, a failing device or a disaster.
- Compliance mappings are why a control may be required by an auditor, not just recommended.

## Quick revision

- Risk = probability of loss due to a threat. Risk impact = the damage.
- Negligence is high risk, due care is lower risk, due diligence is acceptable risk.
- Four steps: frame, assess, respond, monitor.
- Four responses: eliminate or avoid, mitigate or reduce, transfer or share, accept or retain.
- A risk register records risks and the response used.
- Threat sources: adversarial, accidental, structural, environmental.
- SLE = asset value x EF. ALE = SLE x ARO.
- ARO can be above 100%.
- Quantitative uses numbers. Qualitative uses a matrix. A color-coded matrix is a heat map.
- The cost of a countermeasure should not exceed the value of the asset.
- Control types: administrative, technical, physical.
- Functional controls: preventive, deterrent, detective, corrective, recovery, compensative.
- Detective controls find a breach after it happens. They do not prevent it.
- Inherent risk is risk with no controls in place.
- CIS has 18 critical controls mapped to PCI DSS, NIST CSF, FISMA, HIPAA, GDPR and ISO 27001.

## Questions I still have

-
-
