# CG-Security

[![Focus](https://img.shields.io/badge/Focus-Cybersecurity-blue)]()
[![Disciplines](https://img.shields.io/badge/Areas-GRC%20%7C%20Cloud%20Security%20%7C%20AppSec-lightgrey)]()
[![Maintained](https://img.shields.io/badge/Maintained-Yes-brightgreen)]()
[![License](https://img.shields.io/badge/License-MIT-yellow)]()

[![NIST80053](https://img.shields.io/badge/Framework-NIST%20800--53-lightgrey)]()
[![NISTCSF](https://img.shields.io/badge/Framework-NIST%20CSF-lightgrey)]()
[![NISTAIRMF](https://img.shields.io/badge/Framework-NIST%20AI%20RMF-lightgrey)]()
[![CIS](https://img.shields.io/badge/Framework-CIS%20Controls-lightgrey)]()
[![AWS](https://img.shields.io/badge/Cloud-AWS-orange)]()

[![CISSP](https://img.shields.io/badge/Certification-CISSP-green)]()
[![Security+](https://img.shields.io/badge/Certification-Security%2B-red)]()
[![PenTest+](https://img.shields.io/badge/Certification-PenTest%2B-red)]()

[![PowerShell](https://img.shields.io/badge/Language-PowerShell-blue)]()
[![Python](https://img.shields.io/badge/Language-Python-yellow)]()
[![Splunk](https://img.shields.io/badge/SIEM-Splunk-lightgrey)]()
[![Nessus](https://img.shields.io/badge/Vulnerability%20Scanning-Nessus-green)]()
[![KACE](https://img.shields.io/badge/Endpoint%20Mgmt-KACE-blueviolet)]()
[![CrowdStrike](https://img.shields.io/badge/EDR-CrowdStrike-red)]()

This profile contains security-focused projects, documentation, and reference material across governance, cloud security, application security, and operational security practices. The goal is to present practical, repeatable workflows and tools that strengthen real-world security programs.

---

## Top Skills

### Governance, Risk, and Compliance (GRC)

- Policy development and security documentation
- Access reviews and identity lifecycle governance
- Vendor and SaaS security assessments
- Risk analysis and operational security workflows
- Alignment with NIST 800-53, NIST CSF, and CIS Controls

### AI Governance and Adoption

- AI use case review and risk assessment using NIST AI RMF 1.0
- AI acceptable use policy and data handling rules
- AI vendor evaluation and contract security requirements
- Pilot testing, staff training, and enrollment planning
- Testing AI coding agents for indirect prompt injection

### Cloud Security

- AWS IAM, MFA, identity boundaries, and least-privilege design
- Secure configuration of EC2, ALB, S3, RDS, and VPC components
- Encryption, KMS usage, and automation fundamentals
- Hands-on labs to reinforce real-world cloud security practices

### Application and Supply-Chain Security

- Software supply-chain risk identification
- Dependency/package auditing workflows
- PowerShell tools to detect malicious npm packages and vulnerable Java and PHP versions
- Indicator of compromise (IOC) scanning and incident documentation
- Secure development and OWASP awareness training

### Operational Security and Tooling

- Vulnerability management and patch lifecycle workflows
- Endpoint protection and EDR visibility
- Log analysis, SIEM queries, and monitoring expectations
- Security process automation and checklist-driven execution

### Technical Tools and Languages

- **GRC:** CISO Assistant (home lab)
- **SIEM and log analysis:** Splunk
- **Vulnerability scanning:** Nessus, Qualys
- **Patch and endpoint management:** KACE, PDQ, Ivanti Neurons
- **Endpoint protection and EDR:** CrowdStrike, Trend Micro Apex One and Deep Security
- **Web and access security:** Zscaler
- **Cloud:** AWS (IAM, EC2, S3, CloudWatch, CLI)
- **Scripting:** PowerShell, Python
- **Hardening:** Secure configuration baselines

---

## Repositories by Category

### Cloud Security

**[AWS-Security-Labs](https://github.com/CG-Security/AWS-Security-Labs)** is my largest hands-on project: 32 AWS labs with step-by-step screenshots and security takeaways. They cover IAM, EC2, storage, load balancing, Auto Scaling, databases, and S3.

| Area | Lab | What I did |
|---|---|---|
| IAM | [Using an IAM Role with EC2](https://github.com/CG-Security/AWS-Security-Labs/tree/main/lab05-iam-role-for-ec2) | Replaced stored access keys with temporary role credentials |
| IAM | [Auditing IAM Access](https://github.com/CG-Security/AWS-Security-Labs/tree/main/lab06-iam-audit-reports) | Used a credential report to find and fix a user without MFA |
| Network | [Securing a Load Balancer](https://github.com/CG-Security/AWS-Security-Labs/tree/main/lab18-securing-the-alb) | Blocked direct access to EC2 so traffic must go through the load balancer |
| Compute | [Auto Scaling Policies](https://github.com/CG-Security/AWS-Security-Labs/tree/main/lab21-auto-scaling-policies) | Load-tested an instance and watched the group scale out |
| Compute | [Custom Machine Images](https://github.com/CG-Security/AWS-Security-Labs/tree/main/lab14-amazon-machine-images) | Built a reusable server image for faster, consistent launches |
| Encryption | [Encrypting an Existing EBS Volume](https://github.com/CG-Security/AWS-Security-Labs/tree/main/lab15-ebs-encryption) | Used snapshots and AWS KMS to encrypt unencrypted storage |
| Encryption | [S3 Encryption](https://github.com/CG-Security/AWS-Security-Labs/tree/main/lab30-s3-encryption) | Compared SSE-S3 and SSE-KMS and tested changing an object's encryption |
| Data access | [S3 Bucket Policies](https://github.com/CG-Security/AWS-Security-Labs/tree/main/lab25-s3-bucket-policy) | Showed how Block Public Access and bucket policies work together |
| Data access | [S3 Presigned URLs](https://github.com/CG-Security/AWS-Security-Labs/tree/main/lab32-s3-presigned-urls) | Shared a private file with a temporary link |
| Resilience | [S3 Cross-Region Replication](https://github.com/CG-Security/AWS-Security-Labs/tree/main/lab28-s3-replication) | Copied data to a second Region and tested how deletions replicate |
| Monitoring | [S3 Event Notifications](https://github.com/CG-Security/AWS-Security-Labs/tree/main/lab29-s3-event-notifications) | Sent upload events to SQS and fixed the queue's access policy |

[See all 32 labs](https://github.com/CG-Security/AWS-Security-Labs#labs)

### GRC and Security Operations

- **[grc-irm-home-lab](https://github.com/CG-Security/grc-irm-home-lab)**
  Hands-on GRC lab in CISO Assistant for a fictional company. Scores 10 AI risks, maps them to NIST 800-53 controls, tests each control, and follows one failure through the fix, retest, and closure. Built with Claude.

- **[Security-SOP-Runbooks](https://github.com/CG-Security/Security-SOP-Runbooks)**
  A complete library of security Standard Operating Procedures (SOPs) covering IAM, access reviews, patching, vendor onboarding/offboarding, vulnerability management, incident triage, audit evidence collection, and logging/monitoring. Includes a Templates folder for operational execution.

- **[GRC-Practical-Checklists](https://github.com/CG-Security/GRC-Practical-Checklists)**
  Practical GRC checklists for access reviews, patching workflows, vendor assessments, system onboarding, and incident intake procedures.

- **[enterprise-ai-adoption](https://github.com/CG-Security/enterprise-ai-adoption)**
  Case study on rolling out generative AI across a workplace, based on the NIST AI Risk Management Framework. Covers use cases, risk assessment, policy, vendor selection, pilot testing, staff enrollment, and monitoring, with reusable templates.

### AI Security

- **[prompt-injection-lab](https://github.com/CG-Security/prompt-injection-lab)**
  A safe, repeatable lab for testing whether AI coding agents obey instructions hidden in the files they read. Includes six harmless planted cases, a clean control, a check script, a locked-down Docker setup, and a results template. Built with Claude.

- **[attack-explainer](https://github.com/CG-Security/attack-explainer)** ([live site](https://cg-security.github.io/attack-explainer/))
  A website that explains vulnerabilities in plain English, with attack diagrams, step-by-step attack flows, CVSS breakdowns, and fixes. Reports are written with AI and link to their sources. Built with Claude.

### Application and Supply-Chain Security

- **[npm-shai-hulud-audit-tools](https://github.com/CG-Security/npm-shai-hulud-audit-tools)**
  PowerShell-based detection toolkit for identifying Node.js installations and scanning for malicious npm packages associated with the Shai-Hulud supply-chain incident.

- **[npm-axios-audit-tools](https://github.com/CG-Security/npm-axios-audit-tools)**
  PowerShell-based detection toolkit for identifying npm installations, scanning for IOC artifacts, and auditing Node.js projects for compromised Axios package versions associated with the UNC1069 supply chain attack (March 2026).

- **[java4shell-audit-tools](https://github.com/CG-Security/java4shell-audit-tools)**
  PowerShell-based detection toolkit for finding vulnerable Java runtimes on Windows hosts, including ones bundled with other software, and scanning for signs of exploitation of the Java4Shell remote code execution vulnerability (November 2026).

- **[php2shell-audit-tools](https://github.com/CG-Security/php2shell-audit-tools)**
  PowerShell-based detection toolkit for finding vulnerable PHP installations on Windows hosts and scanning for indicators associated with the PHP2Shell remote code execution vulnerabilities (October 2026).

### Documentation and Reference

- **[CISSP-Study-Notes](https://github.com/CG-Security/CISSP-Study-Notes)**
  Study notes covering architecture, governance, risk management, software security, network security, cloud concepts, and more.

---

## Purpose

These repositories emphasize clarity, practicality, and repeatability. Each project is designed to support:

- More consistent security operations
- Documented processes aligned with security frameworks
- Hands-on exploration of cloud and application security concepts
- Lightweight tools to aid security assessments

---

## Current Work

- Expanding SOP and template coverage for the Security-SOP-Runbooks project
- Adding secure coding scenarios to AppSec repositories
- Expanding GRC checklist coverage and evidence examples
- Continuing development in AWS security lab exercises
- Building automation scripts to support GRC and SecOps workflows
- Responding to and documenting active npm supply chain incidents including the March 2026 Axios compromise attributed to UNC1069

---

## Contact

Questions, suggestions, or collaboration discussions can be initiated through GitHub issues on any public repository.
