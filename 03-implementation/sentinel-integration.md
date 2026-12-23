# Phase 3 — Microsoft Sentinel and Azure Activity Integration

**Author:** Najib Rezai  
**Environment:** Azure for Students Account
**Organisation:** FinRetail Global (Simulated)

## Business Objective

The organisation requires centralised visibility into administrative changes affecting its Azure cloud infrastructure, particularly resources supporting sensitive business operations.

The objective of this phase was to establish a security monitoring environment capable of collecting, analysing and investigating Azure administrative activities.

---

## 1. Log Analytics Deployment

I deployed an Azure Log Analytics workspace to provide a central location for collecting and analysing security-related logs.

**Why this matters:** Centralised logging allows security analysts to investigate activities across cloud resources without having to examine each resource individually.

![Log Analytics Deployment](../screenshots-sanitised/03-01-log-analytics-workspace-deployed.png)

---

## 2. Microsoft Sentinel Deployment

I enabled Microsoft Sentinel on the Log Analytics workspace to establish a cloud-based Security Information and Event Management (SIEM) platform.

**Why this matters:** Microsoft Sentinel enables security teams to monitor suspicious activities, investigate security incidents and develop automated detection rules.

![Sentinel Deployment](../screenshots-sanitised/03-02-microsoft-sentinel-workspace-enabled.png)

---

## 3. Unified Security Operations

I accessed the Microsoft Sentinel workspace through the Microsoft Defender portal to explore the unified security operations environment.

**Why this matters:** Bringing security monitoring and investigation into a central platform helps SOC analysts work more efficiently and reduces the need to switch between multiple security tools.

![Defender Portal Integration](../screenshots-sanitised/03-03-sentinel-defender-portal-workspace.png)

---

## 4. Azure Activity Integration

I installed the Azure Activity solution and configured diagnostic settings to forward Azure administrative activity to the designated Log Analytics workspace.

**Why this matters:** Administrative activities, such as resource creation, deletion and configuration changes, can introduce security risks. Collecting these logs provides visibility into what changed, when it changed and who initiated the operation.

### Azure Activity Solution

![Azure Activity Solution](../screenshots-sanitised/03-04-azure-activity-solution-installed.png)

### Diagnostic Settings

![Diagnostic Settings](../screenshots-sanitised/03-05-azure-activity-log-export.png)

---

## 5. KQL Ingestion Validation

I used Kusto Query Language (KQL) to verify that Azure Activity logs were successfully reaching the Log Analytics workspace.

**Why this matters:** Configuring a data connection alone does not guarantee that logs are being collected. Validation helps confirm that security analysts have the data required to perform investigations.

![Ingestion Validation](../screenshots-sanitised/03-06-azure-activity-kql-ingestion-validation.png)

---

## 6. Security Activity Investigation

I used KQL to investigate administrative activities associated with the project's Azure resource group, reviewing operation names, timestamps, caller information and operation outcomes.

**Why this matters:** This demonstrates how a SOC analyst can investigate administrative changes, establish accountability and identify potentially suspicious activities.

![Project Investigation](../screenshots-sanitised/03-07-project-azure-activity-investigation.png)

---

## Business Value

This implementation establishes the foundation for:

- Centralised cloud security monitoring.
- Administrative visibility and accountability.
- Investigation of suspicious configuration changes.
- Improved security auditing and governance.
- Development of automated threat detection rules.
- Reduced risk of unnoticed administrative changes.

## Practical Skills Demonstrated

- Microsoft Sentinel deployment
- Azure Log Analytics configuration
- SIEM data ingestion
- Azure diagnostic settings
- KQL query development
- Security log analysis
- Cloud security monitoring
- SOC investigation techniques

---

## Supporting Evidence

This phase was completed as a hands-on implementation within a live Azure environment, using a simulated enterprise business scenario.
Please review the screenshots above and explore the supporting documentation to assess my practical implementation and understanding of cloud security operations.

- [Business Requirements](../01-requirements/business-requirements.md)
- [Azure Storage Deployment](azure-storage-deployment.md)
- [All Practical Evidence](../screenshots-sanitised/)
