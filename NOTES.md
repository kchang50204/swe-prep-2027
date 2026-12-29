 Day 1 - CS50 Python Notes | December 26, 2026

 Day 2 - Finish CS50P Lecture 0 Notes | December 28, 2026

Day 3 - Security + Notes | December 29, 2026
CIA Triad - Confidentiality, Integrity, and Availability

1.2 | CIA
Confidentiality: Measures taken to ensure that sensitive information is not disclosed to unauthorized individuals, entities, or processes. In means to protect personal privacy and proprietary information

- Certain information should only be known to certain people
    - Prevent unauthorized information disclosure
Some ways to ensure this:
- Encryption: Encode messages so only certain people can read it.
- Access controls: Selectively restrict access to a resources
- Two-factor authentication: Additional confirmation before information is released

Integrity: It is about protecting data from unauthorized changes to ensure that it is reliable and correct. (Refers to trustworthiness and accuracy of data)
Integrity within IT security:
Data Accuracy, Data Consistency, and Data Trustworthiness

Data is stored and transferred as intended
- any modification to the data should be identified
Some ways to ensure this:
- Hashing: Map data of an arbitrary length to data of a fixed length
- Digital Signatures: Mathematical scheme to verify the integrity of data
- Certificates: Combine within a digital signature to verify an individual
- Non-repudiation: Proof of integrity, can be asserted to be genuine


Availability: Ensuring that data, systems, and services are accessible to authorized users when needed (Systems and Networks must be up and running)
Availability within IT Security:
Fault Tolerance (Building systems that can continue operating properly even if some of their components fail)
Backup Systems (Regularly backing up data and systems to enable recovery in case of data loss or corruption)

Information is accessible to authorized users
    - Always at your fingertips

- Redundancy: Build Services that will always be available to you
- Fault Tolerance: System will continue to run, even when a failure occurs
- Patching: 
    - Stability
    - Close Security Holes


DAD Triade - Disclosure, Alteration, and Denial


1.1 | Security Controls:
- Security risks are out there
Many different categories and types to consider
- Assets are also varied: 
Data, physical property, computer systems
- Prevent Security events, minimize the impact, and limit the damage
- Security Controls

Broad categories of Security Controls:
Control categories:

- Technical controls:
    - Controls implemented using systems
    - Operating System Controls
    - Firewalls. anti-virus

- Mangerial controls:
    - Administratice controls associated with security design and implementation
    - Security policies, standard operating procedures

- Operational controls (unlike technologies to control you use people to control)
    - Security guards, awareness programs

- Physical controls
    - Limit physical access
    - Guard shack
    - Fences, locks
    - Badge Readers

Preventive Control Types:
- Preventive: Block access to a resource you shall not pass
- Prevent Access:
    - Firewall rules (Technical Category)
    - Follow security policy (Mangerial Category)
    - Guard Shack checks all identification (Operational Category)
    - Enable door locks (Physical Category)


Deterrent control types:
- Deterrent: Discourage an intrustion attempt
- Does not directly prevent access

It makes an attacker think twice:
- Application of splash screens (Technical)
- Threat of demotion (Managerial)
- Front reception desk (Operational)
- Posted warning signs (Physical)

Detective control types:
- Identify and log an intrusion attempt
- May not prevent access

Find the issue:
- Collect and review system logs (Technical)
- Review login reports (Managerial)
- Regularly patrol the property (Operational)
- Enable motion detectors (Physical)

Corrective control types:
Corrective:
- Apply a control after an event has been detected
- Reverse the impact of an event
- Continue operating with minimal downtime

Correct the problem:
- Restoring from backups can mitigate a ransomware infection (Technical)
- Create policies for reporting security issues (Managerial)
- Contact law enforcement to manage criminal activity (Operational)
- Use a fire extinguisher (Physical)

Compensating Control types:
Compensating (Category):
- Control using other means
- Existing controls aren't sufficient
- May be temporary

Prevent the exploitation of a weakness:
- Firewall blocks a specific application instead of patching the app (Technical)
- Implement a separation of duties (Managerial)
- Require simultaneous guard duties (Operational)
- Generator used after power outage (Physical)

Directive control type
Directive (Category):
- Direct a subject towards security compliance
- A relatively weak security control

Do this, please
- Store all sensitive files in a protected folder (Technical)
- Create compliance policies and procedures (Managerial)
- Train users on proper security policy (Operational)
- Post a sign for "Authorized Personnel Only" (Physical)

These are not inclusive lists. 
- There are many categories of control and some organizations will combine types. 

Some security controls may exist where there may have multiple types or categories. Depends on your organization.

1.2 | Non-Repudiation
You can't deny what you've said
- Sign a contract:
    - Your signature adds non-repudiation
    - You really did sign the contract
    - Others can see your signature
Adds a different perspective for cryptography:
- Proof of integrity
- Proof of origin, with high assurance of authenticity

What is proof of integrity?
- Verify data does not change (Remains accurate and consistent)
- In Cryptography, we use a hash
    - Represent data as a short string of text
    - A message digest, a fingerprint
- If the data changes, the hash changes
    - If the person changes, you get a different fingerprint
- Doesn't necessarily associate data with an individual
    - Only tells you if the data has changed

If the hash is different, something has changed from the original. Data integrity has been compromised.

Proof of origin:
- Prove the message has not changed (Integrity)
- Prove the source of the message (Authentication)
- Make sure the signature isn't fake (Non-repudiation)
- Sign with the private key (Message doesn't need to be encrypted and nobody else can sign this)
- Verify with the public key (Any change to the message will invalidate the signature)

1.2 | Authentication, Authorization, and Accounting 
AAA Framework
Identification: This is who you claim to be (username)
Authentication: Proves you are who you say you are 
Authorization: Based on your identification and authentication, what access do you have
Accounting: Resources used: Login time, data sent and received, logout time

Example Question: 
1) A system checks whether a logged-in usser has read-only or admin access to a folder -> Authorization
2) Reviewing system logs to see which user deleted a file at 2:00AM -> Accounting

1.2 | Gap Analysis (Scenario based questions)
Gap Analysis: Where you are compared with where you want to be (Requires extensive research and a lot to consider)
- Takes weeks or months to compile

Example Question:
1) A company wants to achieve compliance with a new security standard. before buying new tools, they document all existing controls and compare them against the standard's checklist to see what is missing. What process are they performing? -> Gap Analysis (Trigger Phrase: Current state v.s Desired state or Baseline v.s Benchmark/Framework)

CompTIA loves using these four distractors for each other:
- Gap analysis: Compares your setup to a standard policy or goal (e.g., NIST, ISO 27001, PCI DSS)
- Risk assessment: identifies threats, likelihood, and buisness impact
- Vulnerability Scan: Automated tool looking for known technical flaws/missing patches
- Penetration test: Simulated active attack to see if flaws can actually be exploited

Example question: After completing a gap analysis, the security team creates a prioritized list of missing controls, assigns owners, and sets target completion dates. What should they do with low-priority gaps that are too expensive to fix right now? -> Document the finding and either implement a compensating control (temporary workaround) or formally accept the risk.

1.2 | Zero Trust
Many networks are relaticely open on the inside
- Once you're through the firewall, there are few security controls
- Zero trust is a holistic approach to network security (Covers every device, every process, every person)
- Everything must be verified:
    - Nothing is inherently trusted
    - Multi-factor authentication, encryption, system permissions, additional firewalls, monitoring and analytics, etc. 

Control Plane vs. Data Plane:
Control Plane: The "brains" that decide who gets in and what they can access (rules, policies, authentication checks).
Data Plane: The actual "roads" where user traffic and data flow after access is approved.

Example Question: Which plane handles the forwarding of network traffic between a verified user and an application? → Data plane.

The 3 Key Components (NIST Zero Trust Architecture)
- Policy Engine (PE): Makes the ultimate allow/deny decision based on enterprise policies, threat intelligence, and risk. (Control Plane)
- Policy Administrator (PA): Acts on the PE's decision by creating or terminating the session (issuing credentials/tokens) between the user and the resource. (Control Plane)
- Policy Enforcement Point (PEP): The actual gatekeeper sitting in front of the resource that lets approved traffic through or blocks it. (Data Plane)

Trigger: PE = decides | PA = sets up/tears down the connection | PEP = enforces/forwards traffic.

Core Zero Trust Concepts to Recognize
- Adaptive Identity: Continuously re-evaluating trust based on context (location, device health, time of day, behavior)—not just a one-time login.
- Threat Scope Reduction: Limiting how far an attacker can move laterally (using microsegmentation and least privilege) if they get in.
- Policy-Driven Access Control: Granting access dynamically using rules rather than static network locations.
- Removing Implicit Trust Zones: Being on the office Wi-Fi or corporate VPN does not automatically mean a device is trusted.

Sample Question: A remote employee logs in with a valid password, but their laptop is missing a critical OS patch. The system blocks access to the finance app until the device is updated. Which Zero Trust concept is this demonstrating? -> Adaptive identity (or continuous verification / posture checking)—because access depends on current device context, not just valid credentials.

1.2 | Physical Security
- Barricades/Bollards
- Access Control Vestibules
- Fencing
- Video Surveillance (CCTV)
- Guards and access badges
- Lighting (illumination)
- Sensors

Protecting Equipment Inside the building:
- Equipment locks / Cable locks: Physical locks that stop someone from walking off with a laptop or workstation.
- Server cage / Locked rack: Keeps shared equipment or sensitive servers isolated from general staff or contractors.
- Tamper-evident seals / stickers: Won't stop someone from opening a device, but they leave obvious proof if a case or port was tampered with.
- Faraday cage / RF shielding: Blocks wireless signals (Wi-Fi, cellular, RFID) from entering or leaving a room or container.

Sample Question: 
1) Employees often hold the lobby door open for strangers walking behind them into a restricted data center. Which physical control best prevents this? -> Access Control Vestibules
2) A company wants to ensure an attacker cannot read wireless signals leaking from a sensitive conference room. What should they install? -> Faraday cage/RF shielding
3) After a breach, investigators want to confirm whether someone physically opened a backup server's chassis. Which control provides that evidence? -> Tamper-evident seal, not a cable lock, which prevents theft rather than proving tampering.

1.2 | Deception and Disruption
Honeypots: A way to trap and attract the attackers (Machines)

CompTIA tests the four "honey" decoys directly. Almost every question gives you a scenario and asks you to pick which decoy is being used:

- Honeypot: A single decoy system, server, or service (often intentionally vulnerable) designed to attract attackers.

- Honeynet: A network of multiple honeypots connected together to look like a real corporate environment.

- Honeyfile: A fake file (e.g., admin_passwords.xlsx or 2026_payroll.pdf) placed in a directory that triggers an alert the moment someone opens or reads it.

- Honeytoken: Fake data (such as bogus API keys, fake user accounts, or fake credit card numbers) planted inside a database or code repo to alert you if stolen or used.

Notes:
Honeypot = 1 fake system | Honeynet = fake network | Honeyfile = fake file | Honeytoken = fake data/creds

Sample Scenario Questions:
1) Question: A security engineer places a fake database credential inside a GitHub repository so the SOC gets an alert if anyone tries to log in with it. What is this? -> Honeytoken (fake data)

2) To study how attackers move laterally across an environment, a company builds an isolated virtual segment containing fake web servers, workstations, and a domain controller. What is this? -> Honeynet (multiple decoy systems working together, not just one honeypot)

3) An analyst puts a decoy document named CEO_SSN_List.docx on a shared drive to catch insider snooping. What is this? -> Honeyfile