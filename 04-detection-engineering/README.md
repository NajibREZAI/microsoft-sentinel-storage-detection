# Phase 5 — KQL Detection Engineering

**Author:** Najib Rezai  
**Organisation:** FinRetail Global (Simulated)  
**Environment:** Azure for Students Account

## Business Objective

The organisation requires targeted monitoring of administrative
changes affecting sensitive customer storage infrastructure.

I developed and tested KQL detection logic to identify successful
storage account write operations while excluding unrelated resources.

## 1. Detection Development

I developed a resource-specific KQL query using Azure Activity Logs.

The detection focuses on successful administrative write operations
against the designated sensitive storage account.

**Why this matters:** Targeted detection helps security analysts
identify relevant activities without generating unnecessary noise.

![Detection Query](../screenshots-sanitised/05-01-sensitive-storage-detection-query.png)

## 2. Detection Scope Validation

I compared administrative activities across the monitored and
comparison storage accounts to validate the detection scope.

**Why this matters:** Accurate resource filtering helps reduce
irrelevant alerts and improves SOC investigation efficiency.

![Scope Validation](../screenshots-sanitised/05-02-detection-scope-validation.png)

## 3. Synthetic Detection Testing

I designed eight controlled synthetic test cases to evaluate
the behaviour of the detection logic.

These tests covered successful operations, failed operations,
case-insensitive matching and unrelated resources.

**Why this matters:** Testing detection logic before deployment
helps identify weaknesses and improves detection reliability.

![Detection Testing](../screenshots-sanitised/05-03-synthetic-detection-test-results.png)

## Detection Specification

| Component | Configuration |
|---|---|
| Data source | AzureActivity |
| Target | Sensitive storage account |
| Operation | Microsoft.Storage/storageAccounts/write |
| Operation outcome | Success or Succeeded |
| Proposed severity | Medium |
| Detection approach | Exact resource ID matching |
| Deployment | Scheduled analytics rule planned |

## Detection Limitations

A detected write operation does not automatically indicate
a security breach or unauthorised activity.

Further investigation is required to establish whether
the activity was approved and whether any security controls
or sensitive information were affected.

## Business Value

- Improved monitoring of sensitive cloud resources.
- Reduced irrelevant detection results.
- Improved detection reliability through structured testing.
- Established reusable detection logic for automated monitoring.

## Practical Skills Demonstrated

- KQL detection engineering
- Azure Activity Log analysis
- Detection scope validation
- Positive and negative testing
- Security detection documentation

## Supporting Evidence and Detection Code

Please review the practical screenshots above and explore
the following resources to assess my hands-on implementation.

- [Reusable KQL Detection](storage-write-detection.kql)
- [Synthetic Detection Tests](synthetic-detection-tests.kql)
- [Live Storage Investigation](../03-implementation/live-storage-monitoring.md)
- [All Practical Evidence](../screenshots-sanitised/)
