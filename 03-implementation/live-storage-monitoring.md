# Phase 4 — Live Azure Storage Security Monitoring

**Author:** Najib Rezai  
**Environment:** Azure for Students  
**Organisation:** FinRetail Global (Simulated)

## Business Objective

The organisation requires visibility into administrative changes
affecting sensitive Azure storage resources.

In this phase, I investigated real Azure Activity Logs and
performed controlled configuration changes to demonstrate how
a SOC analyst can monitor and investigate cloud activities.

## 1. Storage Activity Monitoring

I used KQL to investigate existing storage-related operations
within the dedicated project resource group.

**Why this matters:** Establishing visibility into existing
activities helps security analysts understand normal administrative
behaviour and identify potentially suspicious changes.

![Storage Activity Baseline](../screenshots-sanitised/04-01-storage-activity-baseline.png)

## 2. Controlled Configuration Change

I performed an authorised configuration change on the
monitored storage account without weakening its security controls.

**Why this matters:** Generating a controlled event allows
security teams to validate monitoring capabilities without
exposing sensitive business information.

![Configuration Change](../screenshots-sanitised/04-02-monitored-storage-configuration-change.png)

## 3. Azure Activity Log Investigation

I investigated the corresponding administrative operation,
reviewing its timestamp, caller, affected resource and outcome.

**Why this matters:** Administrative logs establish accountability
and provide valuable evidence during security investigations.

![Activity Log Investigation](../screenshots-sanitised/04-03-monitored-storage-activity-log.png)

## 4. Comparison Account Testing

I performed a similar authorised change on a separate
comparison storage account.

**Why this matters:** A comparison resource helps determine
whether future detection rules accurately identify the intended
resource rather than generating unnecessary alerts.

![Comparison Account](../screenshots-sanitised/04-04-comparison-storage-activity-log.png)

## 5. KQL Investigation

I developed KQL queries to investigate successful storage
account write operations across the project environment.

**Why this matters:** KQL allows security analysts to turn raw
cloud telemetry into useful investigation evidence.

![KQL Investigation](../screenshots-sanitised/04-05-storage-change-kql-investigation.png)

## 6. Targeted Storage Monitoring

I refined the query using the monitored storage account's
unique Azure resource ID.

**Why this matters:** Targeted monitoring improves detection
accuracy and helps reduce irrelevant security events.

![Targeted Monitoring](../screenshots-sanitised/04-06-targeted-storage-monitoring.png)

## Business Value

- Improved visibility into cloud administrative activities.
- Greater accountability for sensitive resource changes.
- Improved accuracy of resource-specific monitoring.
- Established the foundation for automated security detection.

## Practical Skills Demonstrated

- Azure Activity Log investigation
- Kusto Query Language (KQL)
- Cloud security monitoring
- Administrative activity analysis
- Controlled security testing
- Resource-specific detection logic

## Supporting Evidence

This project was conducted in a live Azure environment
using a simulated enterprise cybersecurity scenario.

All test activities were authorised and performed against
dedicated laboratory resources. No real customer data was exposed.

Please review the supporting screenshots above and explore
the following documentation for further evidence of my practical work.

- [Business Requirements](../01-requirements/business-requirements.md)
- [Secure Azure Storage Deployment](azure-storage-deployment.md)
- [Microsoft Sentinel Integration](sentinel-integration.md)
- [All Practical Evidence](../screenshots-sanitised/)
