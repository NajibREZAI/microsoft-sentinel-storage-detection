# Microsoft Sentinel — Cloud Security & Detection Engineering

### Sensitive Azure Storage Change Detection

**Author:** Najib Rezai

![Microsoft](https://img.shields.io/badge/Microsoft-Sentinel-0078D4?style=for-the-badge)
![Azure](https://img.shields.io/badge/Cloud-Microsoft_Azure-0078D4?style=for-the-badge)
![KQL](https://img.shields.io/badge/Language-KQL-663399?style=for-the-badge)
![SOC](https://img.shields.io/badge/Security-Detection_Engineering-2E8B57?style=for-the-badge)
![Project](https://img.shields.io/badge/Project-In_Progress-orange?style=for-the-badge)

---

## Executive Summary

This project focuses on detecting and investigating
administrative changes to sensitive Azure storage
accounts using Microsoft Sentinel and KQL.

The objective is to demonstrate how a Security
Operations Centre can identify potentially suspicious
cloud activity, evaluate security alerts and determine
whether administrative changes are authorised.

## Business Scenario

FinRetail Global, a simulated financial services
organisation, previously experienced a security incident
involving the exposure of sensitive customer records.

The organisation now requires improved monitoring of
administrative changes affecting critical Azure storage
resources.

As the assigned SOC Analyst, my responsibility is to
develop, implement and validate a detection mechanism
that supports effective security investigations.

## Project Objectives

- Establish centralised Azure security monitoring.
- Collect and investigate Azure Activity Logs.
- Develop a targeted KQL detection query.
- Configure automated security detection.
- Perform positive and negative security tests.
- Investigate and classify security events.
- Document practical evidence and security findings.

## Proposed Security Architecture

```mermaid
flowchart TD
    A[Azure Administrator] --> B[Monitored Storage Account]
    A --> C[Comparison Storage Account]
    B --> D[Azure Activity Logs]
    C --> D
    D --> E[Log Analytics Workspace]
    E --> F[Microsoft Sentinel]
    F --> G[KQL Detection Query]
    G --> H[Scheduled Analytics Rule]
    H --> I[Security Alert and Incident]
    I --> J[SOC Analyst Investigation]
    J --> K{Authorised Change?}
    K -->|Yes| L[Document and Close]
    K -->|No or Unknown| M[Investigate and Escalate]
```

The diagram represents the proposed target
architecture for the simulated environment.

## Project Roadmap

| Phase | Activity | Status |
|---|---|---|
| 01 | Environment preparation | Completed |
| 02 | Azure storage deployment | Completed |
| 03 | Azure Activity integration | Completed |
| 04 | Live security monitoring | Completed |
| 05 | KQL detection engineering | Completed |
| 06 | Analytics rule implementation | In-progress |
| 07 | Security validation | Planning |
| 08 | Incident investigation | Planning |
| 09 | Detection tuning and review | Planning |
| 10 | Portfolio completion | Planned |

## Practical Implementation and Evidence

This project demonstrates hands-on cybersecurity implementation
within a live Microsoft Azure environment, supported by technical
documentation, KQL queries and sanitised screenshots.

| Phase | Practical Implementation | Documentation & Evidence |
|---|---|---|
| 01 | Environment Assessment | [View Evidence](03-implementation/environment-readiness.md) |
| 02 | Secure Azure Storage Deployment | [View Evidence](03-implementation/azure-storage-deployment.md) |
| 03 | Microsoft Sentinel Integration | [View Evidence](03-implementation/sentinel-integration.md) |
| 04 | Live Cloud Security Monitoring | [View Evidence](03-implementation/live-storage-monitoring.md) |
| 05 | KQL Detection Engineering | [View Detection Development](04-detection-engineering/) |

> I invite prospective employers and cybersecurity professionals to review the practical documentation, technical implementation and supporting evidence provided throughout this repository.

[Browse All Supporting Screenshots](screenshots-sanitised/)


| Phase | Documentation |
|---|---|
| 01 — Environment Assessment | [View Practical Implementation](03-implementation/environment-readiness.md) |

[Browse All Supporting Screenshots](screenshots-sanitised/)

## Technologies

- Microsoft Sentinel
- Microsoft Azure
- Azure Storage
- Azure Activity Logs
- Log Analytics
- Microsoft Defender
- Kusto Query Language (KQL)

## Related Cybersecurity Projects

- [Microsoft Defender Endpoint Security](https://github.com/NajibREZAI/microsoft-defender-endpoint-security)
- [Microsoft Entra Identity Security](https://github.com/NajibREZAI/microsoft-entra-identity-security)
- [Enterprise Security Architecture](https://github.com/NajibREZAI/enterprise-security-architecture)
- [Cybersecurity SOC Portfolio](https://github.com/NajibREZAI/Cybersecurity-SOC-Portfolio)
