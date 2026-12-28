# CG-Security

[![Focus](https://img.shields.io/badge/Focus-Cybersecurity-blue)]()
[![Disciplines](https://img.shields.io/badge/Areas-GRC%20%7C%20Cloud%20Security%20%7C%20AppSec-lightgrey)]()
[![Maintained](https://img.shields.io/badge/Maintained-Yes-brightgreen)]()
[![License](https://img.shields.io/badge/License-MIT-yellow)]()

[![NIST80053](https://img.shields.io/badge/Framework-NIST%20800--53-lightgrey)]()
[![NISTCSF](https://img.shields.io/badge/Framework-NIST%20CSF-lightgrey)]()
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

### Cloud Security

- AWS IAM, MFA, identity boundaries, and least-privilege design
- Secure configuration of EC2, ALB, S3, RDS, and VPC components
- Encryption, KMS usage, and automation fundamentals
- Hands-on labs to reinforce real-world cloud security practices

### Application and Supply-Chain Security

- Software supply-chain risk identification
- Dependency/package auditing workflows
- Scripted scanning and validation tools (e.g., npm malicious package detection)
- Secure coding and input validation examples

### Operational Security and Tooling

- Vulnerability management and patch lifecycle workflows
- Endpoint protection and EDR visibility
- Log analysis, SIEM queries, and monitoring expectations
- Security process automation and checklist-driven execution

### Technical Tools and Languages

- PowerShell and Python scripting
- Splunk, Nessus, KACE, and CrowdStrike
- AWS CLI and cloud automation fundamentals
- Secure configuration baselines and environment hardening

---

## Repositories by Category

### GRC and Security Operations

- **Security-SOP-Runbooks**
  A complete library of security Standard Operating Procedures (SOPs) covering IAM, access reviews, patching, vendor onboarding/offboarding, vulnerability management, incident triage, audit evidence collection, and logging/monitoring. Includes a Templates folder for operational execution.

- **GRC-Practical-Checklists**
  Practical GRC checklists for access reviews, patching workflows, vendor assessments, system onboarding, and incident intake procedures.

- **enterprise-ai-governance**
  Vendor-neutral GRC framework for auditing, controlling, and monitoring AI tool deployments in enterprise environments, mapped to the NIST AI Risk Management Framework.

### Application and Supply-Chain Security

- **npm-shai-hulud-audit-tools**
  PowerShell-based detection toolkit for identifying Node.js installations and scanning for malicious npm packages associated with the Shai-Hulud supply-chain incident.

- **npm-axios-audit-tools**
  PowerShell-based detection toolkit for identifying npm installations, scanning for IOC artifacts, and auditing Node.js projects for compromised Axios package versions associated with the UNC1069 supply chain attack (March 2026).

- **php2shell-audit-tools**
  PowerShell-based detection toolkit for finding vulnerable PHP installations on Windows hosts and scanning for indicators associated with the PHP2Shell remote code execution vulnerabilities (October 2026).

- **AppSec-Input-Validation**
  Application security reference demonstrating secure input validation patterns and safe handling of untrusted data across common development scenarios.

### Cloud Security

- **AWS-Security-Labs**
  Hands-on AWS security exercises focused on IAM fundamentals, secure password policy configuration, MFA requirements, access key management, and identity boundaries. Future labs will expand into EC2, S3, encryption, and automated auditing.

### Documentation and Reference

- **CISSP-Notes-Raw**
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
