# Threat Hunting

- Who is the threat actor?
  - Two groups
    - Based on skills
      - Script kiddie
      - Hacking professionals
      - APTs
    - Based on intentions
      - Black hat
      - White hat
      - Grey hat
  - Goals
    - Exploitation
    - Stealing
    - Tampering
    - Denying services
    - Eavesdropping
    - Gain access and escalate privileges
- Tools and Exploits
  - Usually use legitimate native tools for exploiting systems
    - Powershell
    - PsExec
    - SoftPerfect Network Scanner
    - ProcDump
- How to Defend
  - IDS/IPS
  - Perform a forensics analysis
  - Execute standard countermeasures
  - Threat hunting
    - Proactive strategies to discover attackers before they do their attack
- Recommendations
  - Complex passwords
  - Avoid management interfaces exposed to the internet
  - Allow remote access for necessary external services with MFA with necessary privileges only
  - Regular system audits
  - Tune security tools to avoid false positives
  - Powerful audit policy
  - Monitor and investigate all alerts
- What is Threat Hunting?
  - Process to discover the threats or vulnerabilities before actions are performed
  - Need three basic pieces of info
    - Data
    - Baseline of the environment
    - Threat intelligence
- Why do we need threat hunting?
  - Proactively uncover security incidents
  - Reduced investigation time
  - Prevented spread of infection or lateral movement through network
  - Improve the speed of response
  - Reduced frequency and number of malware infections
  - Understanding the company&#39;s environment very well
  - Improve defense system
  - Forces the company to have specialized, skillful professionals on their team
  - Reduce damage and overall risks to the company
  - Reduce false positives
# Network Security Monitoring

- NSM: Collection, analysis, and escalation of indications and warnings (I&amp;W) to detect and respond to intrusions
- Systems and networks are not 100% secure
- Security is an ongoing process with continued updates needed
  - Defense in-depth

## Incident Response

- IR: process of acquiring, analyzing, and then taking a suitable response for a violation that happened in the organization
- Any organization needs to take action for the incident to reduce damage in its system or network

## Attack Life Cycle

1. Initial Recon
2. Initial Compromise
3. Establish Foothold
4. Escalate Privileges
5. Internal Recon
6. Complete Mission

## CIRT or Hunters

- Security breaches are inevitable, and you need a computer incident response teams (CIRT) to counter
- CIRT are responsible for responding to breaches, viruses, and other catastrophic events
- Hunters are proactive CIRTS
  - Single individual
  - Small group or large group or security professionals

## Network Forensics

- ProjectSauron APT discovered by Kaspersky in 2016 and was active since 2011
- Found using Network Forensics
- Why NSM?
  - Time is a key factor
  - Adversaries need time to complete their objectives
  - Detection is critical in curbing an adversary

## NSM Strategy

- Technologies used to filter or block intruders are focused on control (Prevention)
- NSM reports every process and makes the traffic visible which focuses on visibility (Detection)
- If defenders are able to disrupt an intrusion and contain it -\&gt; They win

## NSM Setup

- Monitoring a network
- Can be software or hardware
- May have agent deployed
- Network architecture needs to be well studied before deploying sensors

## Privacy Policy

- Focus on adversaries not the activity of users

## NSM Data Types

- Full content
- Extracted content
- Statistical data
- Metadata
- Session data
- Alert data
- Transaction data

## Drawbacks and Difficulties

- Encrypted network traffic
- Networks heavily using NAT
- Wireless platforms
- Traffic volume
- Privacy concerns

