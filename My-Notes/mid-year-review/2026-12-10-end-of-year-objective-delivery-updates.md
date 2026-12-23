---
title: End of Year Objective Report - Delivery Updates and Stakeholder Responsiveness
tags:
  - end-of-year-review
  - performance-review
  - stakeholder-management
created: 2026-12-10
updated: 2026-12-10
status: draft
type: review
---

# End of Year Report: Delivery Updates and Stakeholder Responsiveness

## Objective
Provide timely delivery updates and respond to stakeholder queries within agreed timeframes.

## Review Period
January to December 2026

## Summary
I have met this objective. I kept stakeholders informed of progress, risks and trade-offs through the channels they already use (Microsoft Teams, email, Jira and pull request comments), and I responded to queries, escalations and on-call requests promptly. Feedback recorded at mid-year named responsiveness, clarity of communication and reliable follow-through as my strongest areas. I carried the same practices into the second half, when my work widened from GCP into Azure AI Foundry and production edge controls.

## Approach
- **Updates tied to delivery points.** I gave updates when work started, when a constraint or dependency changed the plan, and when work was ready for review or handover. Stakeholders did not have to chase for status.
- **Risks and trade-offs raised early.** I stated constraints and options plainly so owners could decide with full context, and I did not wait for a deadline to surface a problem.
- **Queries and escalations answered quickly.** I treated on-call and escalation channels as a priority. I acknowledged requests, set expectations on timing, and followed up until the requester was unblocked.
- **Updates matched to the audience.** I wrote for technical reviewers (Terraform plans, pull requests, Jira) and for non-technical stakeholders (impact, timing, what is needed from them).
- **Work traceable end to end.** Each change ran from Jira ticket to pull request to pipeline, and I kept branch work logs, so any stakeholder could see current status.

## Evidence

### First half (GCP service delivery and engagement)
- Delivered requests for Security, Engineering, TSD, Data, Product, and Risk and Audit across IAM, VPC Service Controls, BigQuery, Composer and Looker. Examples: PLD-194, PLD-223, PET-12631, PET-12595, PET-12525, PET-12489, PET-12254.
- Responded on escalation channels and on-call responsibilities, which reduced unattended tickets and unacknowledged chats.

### Second half (examples where timely updates and clear communication mattered)
- **Azure AI Foundry onboarding for the Payments tribe (non-prod and prod).** I corrected deployment configuration issues as they appeared, then restructured the setup into a shared configuration and deployment matrix. I explained the reasons for each change to the consuming team.
- **Workload access and perimeter controls.**
  - Fixed workload identity federation for an Azure Container Apps managed identity.
  - Explained why a separate scoped VPC Service Controls ingress rule was also needed, since VPC-SC filters on identity and the federation fix alone would not unblock the workload (PLD-451).
  - Added Vertex AI viewer access in non-production and production.
- **Data access.** Added the `rpt_payments` dataset to the Looker service account's access configuration, and worked on restricting the Looker service account (PLD-886).
- **Production edge controls.** Added Front Door WAF rules restricting a production VAS webhook path to approved sources.
- **Partner onboarding.** For the SFTP storage onboarding (PLD-945), I split the work into non-prod and prod, opened a draft PR, and recorded the open dependencies. These were the partner's SSH public key, confirmation of the storage account name, and a Security/Compliance decision on malicious blob handling. Stakeholders could see exactly what was blocking progress.
- **Platform housekeeping.** Raised and progressed Composer decommissioning (PLD-906 / PLD-907), Certificate Manager API enablement (PET-14236), a non-prod load balancer proxy subnet (PET-14237), and service account creation (PLD-666).

## Measures
Before submitting, add the figures below. My work logs record what was delivered, but not response or acknowledgement times, so I have not estimated any.

| Measure | Agreed target | Actual | Source |
|---|---|---|---|
| Time to first response on stakeholder queries | [add] | [add] | Teams / Jira |
| Escalation and on-call acknowledgement time | [add] | [add] | On-call tooling |
| Tickets resolved within SLA | [add] | [add] | Jira |
| Written stakeholder updates issued | [add] | [add] | Teams / email |

## Feedback
- Mid-year: strongest feedback was on responsiveness, clarity of communication and reliable follow-through.
- Since June: [add any specific colleague or stakeholder feedback, anonymised if it names individuals].

## Areas for development
- Capture response-time and SLA measures routinely so impact can be assessed against numbers, not only examples.
- Make status updates more regular for longer-running work (for example Foundry restructuring and the partner onboarding), even when nothing has changed, so stakeholders never have to ask.
- Ask partner teams for feedback at the end of each major onboarding.

## Self-assessment
I met this objective. I kept stakeholders informed, raised risks and trade-offs early, and answered queries and escalations promptly. The mid-year feedback and the second-half delivery support this. The gap is measurement: I should add the SLA and response-time figures above before submission.

## Related
- [[My-Notes/mid-year-review/2026-11-17-end-of-year-review|End of Year Review - 2026-11-17]]
- [[My-Notes/mid-year-review/2026-06-11-midyear-review|Mid-Year Review - 2026-06-11]]
- [[My-Notes/Work-Log/index|Work Log Index]]
