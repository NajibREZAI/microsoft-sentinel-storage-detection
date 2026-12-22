# Phase 1 — Azure Environment Readiness Assessment

**Author:** Najib Rezai

**Organisation:** FinRetail Global (Simulated)

**Role:** SOC Analyst / Detection Engineer

## 1. Business Objective

Before implementing Microsoft Sentinel, I conducted
an initial assessment of the Azure environment to
identify available infrastructure, security monitoring
capabilities and deployment prerequisites.

This assessment establishes a baseline for the
subsequent cloud security implementation.

## 2. Azure Subscription Assessment

I verified that an active Azure subscription was
available within the authorised lab environment.

Resource deployment permissions require further
validation before implementation.

![Azure Subscription Readiness](../screenshots-sanitised/01-01-azure-subscription-readiness.png)

**Business value:** Establishes subscription availability
before deploying cloud security resources.

## 3. Resource Group Assessment

I reviewed the available Azure resource groups.

No resource groups were visible within the selected
subscription and current access scope.

![Resource Group Assessment](../screenshots-sanitised/01-02-resource-group-assessment.png)

**Next action:** Establish a dedicated project resource
group, subject to authorised deployment permissions.

## 4. Log Analytics Workspace Assessment

I reviewed the existing Log Analytics workspaces
to determine whether centralised log collection
infrastructure was available.

No workspaces were visible in the selected scope.

![Log Analytics Assessment](../screenshots-sanitised/01-03-log-analytics-workspace-assessment.png)

**Next action:** Provision an authorised Log Analytics
workspace to support security monitoring.

## 5. Microsoft Sentinel Assessment

I examined Microsoft Sentinel to identify existing
security monitoring instances.

No Sentinel workspaces were visible in the selected
subscription scope.

![Microsoft Sentinel Assessment](../screenshots-sanitised/01-04-sentinel-workspace-readiness.png)

**Next action:** Enable Microsoft Sentinel on the
designated Log Analytics workspace.

## 6. Environment Assessment Results

| Assessment Area | Observed Result |
|---|---|
| Azure subscription | Active |
| Resource groups | None visible |
| Log Analytics workspaces | None visible |
| Microsoft Sentinel | None visible |
| Deployment permissions | Further validation required |
| Practical evidence | Four screenshots captured |

## 7. Lessons Learned

This assessment reinforced the importance of
understanding the existing cloud environment before
implementing a security monitoring solution.

Checking infrastructure availability, permissions
and service dependencies helps prevent unnecessary
deployment costs and configuration errors.

## 8. Supporting Evidence

I encourage prospective employers and cybersecurity
professionals to review the screenshots above and
explore the supporting project documentation.

- [Browse All Practical Evidence](../screenshots-sanitised/)
- [Business Requirements](../01-requirements/business-requirements.md)
- [Project Overview](../README.md)

## Environment Transition

The initial environment assessment was conducted
within a temporary Azure lab subscription.

To maintain better continuity throughout the project,
I transitioned to my authorised Azure for Students (FREE Account)
subscription for the subsequent implementation.

This allows me to manage the project infrastructure,
monitor resource usage and continue security testing
within a more consistent environment.

![Azure Student Subscription](../screenshots-sanitised/02-00-azure-student-subscription.png)
