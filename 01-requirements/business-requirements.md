# Business Requirements — Sensitive Azure Storage Monitoring

**Organisation:** FinRetail Global (Simulated)

**Prepared by:** Najib Rezai

**Assigned Role:** SOC Analyst / Detection Engineer

## 1. Business Problem

FinRetail Global requires improved security visibility
following a previous incident involving the exposure
of sensitive customer information.

The organisation must identify administrative changes
to designated Azure storage accounts and investigate
potentially unauthorised activity.

## 2. Business Requirements

| ID | Requirement |
|---|---|
| BR-01 | Monitor administrative changes to sensitive storage |
| BR-02 | Identify the administrator responsible for each change |
| BR-03 | Detect successful storage-account-level writes |
| BR-04 | Exclude unrelated storage accounts and operations |
| BR-05 | Generate security alerts requiring SOC review |
| BR-06 | Reconcile observed activity with approved changes |
| BR-07 | Document investigation findings and supporting evidence |
| BR-08 | Maintain data confidentiality throughout testing |

## 3. Security Risks

| Risk | Potential Business Impact |
|---|---|
| Unauthorised configuration changes | Exposure of sensitive information |
| Insufficient security monitoring | Delayed incident detection |
| Excessive false-positive alerts | Increased SOC workload |
| Unauthorised administrative activity | Compromised cloud security |
| Weak investigation procedures | Incorrect incident classification |

## 4. Scope

The project will use two private Azure storage accounts:

- A monitored account representing sensitive customer storage.
- A comparison account used to validate detection accuracy.

Only authorised administrative actions and synthetic
data will be used.

## 5. Expected Security Outcome

The security operations team should be able to identify
successful administrative changes to the monitored account,
determine whether the activity is authorised and escalate
suspicious or unexplained events.

A successful configuration change alone does not prove
that customer data was accessed or exposed.
