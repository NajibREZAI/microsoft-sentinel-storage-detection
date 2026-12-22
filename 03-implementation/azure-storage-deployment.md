# Phase 2 — Secure Azure Storage Deployment

**Author:** Najib Rezai

**Organisation:** FinRetail Global (Simulated)

**Environment:** Azure for Students (Free Account)

## Business Objective

Two separate Azure storage accounts were established
to support the development and validation of a
targeted Microsoft Sentinel detection rule.

## 1. Resource Group Deployment

A dedicated Azure resource group was created to
organise and manage the project infrastructure.

![Resource Group](../screenshots-sanitised/02-01-resource-group-created.png)

## 2. Monitored Storage Account

The monitored account represents sensitive customer
storage within the simulated organisation.

![Monitored Storage](../screenshots-sanitised/02-04-monitored-storage-deployment.png)

### Security Configuration

![Security Configuration](../screenshots-sanitised/02-02-monitored-storage-security-configuration.png)

![Network Restrictions](../screenshots-sanitised/02-03-monitored-storage-network-restrictions.png)

## 3. Comparison Storage Account

A second account was deployed to support negative
testing and validate the accuracy of the future
detection rule.

![Comparison Storage](../screenshots-sanitised/02-05-comparison-storage-deployment.png)

![Comparison Security](../screenshots-sanitised/02-06-comparison-storage-security-configuration.png)

![Comparison Network Restrictions](../screenshots-sanitised/02-06b-comparison-storage-network-restrictions.png)

## 4. Security Controls

| Security Control | Configuration |
|---|---|
| Anonymous blob access | Disabled |
| Public network access | Disabled |
| Secure transfer | Enabled |
| Performance | Standard |
| Redundancy | LRS |

## 5. Final Resource Inventory

![Resource Inventory](../screenshots-sanitised/02-07-storage-resource-inventory.png)

## 6. Business Value

Separating monitored and comparison resources
provides a controlled environment for validating
detection accuracy and reducing unnecessary alerts.

No real customer data was uploaded.

## Supporting Evidence
Please explore the implementation screenshots above and review
the supporting project documentation.

- [Business Requirements](../01-requirements/business-requirements.md)
- [Environment Assessment](environment-readiness.md)
- [All Practical Evidence](../screenshots-sanitised/)
