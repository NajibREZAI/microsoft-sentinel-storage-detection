# Phase 6 — Microsoft Sentinel Analytics Rule Implementation

**Author:** Najib Rezai  
**Organisation:** FinRetail Global (Simulated)  
**Environment:** Azure for Students (FREE Account)

## Business Objective

The organisation requires automated detection of administrative
changes affecting sensitive Azure storage infrastructure.

I implemented a custom Microsoft Sentinel analytics rule to
reduce reliance on manual security monitoring.

## 1. Analytics Rule Configuration

I configured a scheduled detection rule with Medium severity
to identify successful write operations affecting sensitive storage.

**Why this matters:** Automated detection helps security teams
identify relevant activities without continuously checking logs manually.

![Rule Configuration](../screenshots-sanitised/06-01-analytics-rule-general-configuration.png)

## 2. KQL Detection Logic

I incorporated resource-specific KQL detection logic into
the Sentinel analytics rule.

**Why this matters:** Targeted filtering helps reduce irrelevant
alerts and improves monitoring accuracy.

![KQL Configuration](../screenshots-sanitised/06-02-analytics-rule-kql-configuration.png)

## 3. Entity Mapping

I configured resource and IP address entity mappings to provide
additional investigation context.

**Why this matters:** Entity mapping helps SOC analysts identify
affected resources and investigate the source of administrative activity.

![Entity Mapping](../screenshots-sanitised/06-03-analytics-rule-entity-mapping.png)

## 4. Detection Scheduling

I configured Sentinel to execute the detection query automatically.

| Setting | Configuration |
|---|---|
| Severity | Medium |
| Query frequency | 15 minutes |
| Lookback period | 1 hour |
| Alert threshold | Greater than zero |
| Incident creation | Enabled |

![Query Scheduling](../screenshots-sanitised/06-04-analytics-rule-scheduling.png)

## 5. Rule Simulation

I used the Sentinel simulation capability to review
the behaviour of the scheduled detection.

![Rule Simulation](../screenshots-sanitised/06-05-analytics-rule-simulation.png)

## 6. Incident Configuration

I enabled incident creation to support SOC investigation
and response workflows.

![Incident Configuration](../screenshots-sanitised/06-06-analytics-rule-incident-settings.png)

## 7. Deployment

The scheduled analytics rule was successfully deployed
and enabled within the Microsoft Sentinel environment.

![Enabled Analytics Rule](../screenshots-sanitised/06-07-analytics-rule-enabled.png)

## Limitations

A detected storage write operation does not establish that
a security breach has occurred.

Overlapping query windows may also generate duplicate alerts.

Live alert validation and detection tuning will be performed
during subsequent project phases.

## Business Value

- Automated monitoring of sensitive cloud infrastructure.
- Improved administrative visibility.
- Reduced reliance on manual log investigation.
- Established a foundation for SOC incident response.

## Supporting Evidence

Please review the screenshots above and the supporting
documentation to assess my practical security implementation.

- [KQL Detection Engineering](../04-detection-engineering/)
- [Live Storage Investigation](live-storage-monitoring.md)
- [All Practical Evidence](../screenshots-sanitised/)
