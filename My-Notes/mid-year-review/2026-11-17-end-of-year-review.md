---
title: End of Year Review - 2026-11-17
tags:
  - end-of-year-review
  - performance-review
  - self-assessment
created: 2026-11-17
updated: 2026-11-17
status: draft
type: note
---

# End of Year Self Assessment

## Review Period
2026

## 1. Values - Self Evaluation

Across 2026, I have aimed to demonstrate Allica's values through dependable delivery, open communication, and collaboration across teams. This includes the GCP service and stakeholder work from the first half of the year, as well as additional platform and AI infrastructure work since the mid-year review.

- **In it together:** I worked with Security, Engineering, TSD, Data, Product, and Risk and Audit on shared priorities. Since mid-year, I have also supported the Payments tribe's Azure AI Foundry onboarding and worked across the Azure and GCP components needed for AI workloads.
- **Lead by example:** I stayed close to implementation and governance across GCP and Azure. Examples include delivering Foundry Terraform and pipeline changes, restructuring Foundry configuration into a shared deployment pattern, and applying least-privilege access.
- **Need for speed:** I prioritised GCP requests and responded to escalations in the first half. Later in the year, I diagnosed and corrected Foundry deployment configuration issues and delivered targeted access and connectivity changes to unblock workloads.
- **Straight bat:** I have aimed to make status, constraints, risks, and trade-offs clear. In the Foundry work, I checked configuration against supported API behaviour and corrected invalid settings rather than relying on assumptions; I also kept GCP changes scoped to the required identity, permissions, and services.
- **Own it:** I have taken work through analysis, implementation, validation, and handover. Since mid-year, examples include troubleshooting workload identity federation, adding a scoped VPC Service Controls ingress rule, updating Looker dataset access, and implementing Front Door WAF rules for a production webhook path.

The feedback captured in my mid-year review highlighted responsiveness, clarity of communication, and reliable follow-through. I have continued to apply those behaviours across the work above. I should include any additional colleague feedback received since June when finalising this assessment.

## 2. Performance - Self Evaluation

Across the full year, I have contributed to stakeholder engagement, GCP service delivery, and responsible AI adoption, while expanding my work into Azure AI Foundry and production platform controls. I have made progress through structured prioritisation, end-to-end ownership, and controlled infrastructure-as-code and pipeline delivery.

In the first half of the year, I delivered GCP requests across IAM, VPC Service Controls, BigQuery, Composer, and Looker in `PET-gcp_governance` and `PET-gcp_infra`. Examples included PLD-194, PLD-223, PET-12631, PET-12595, PET-12525, PET-12489, and PET-12254. I also maintained stakeholder updates, surfaced delivery risks and technical trade-offs, and used AI-assisted engineering and documentation workflows.

Since the mid-year review, my documented work has included:

- **Azure AI Foundry:** Onboarded the Payments tribe across non-production and production, creating Terraform and pipeline configuration. I resolved deployment configuration issues, then restructured the Foundry setup from multiple tribe-specific roots into a shared configuration and deployment matrix. I also tightened group permissions to support required access with more limited roles.
- **GCP governance and workload access:** Added Vertex AI viewer access in non-production and production; corrected workload identity federation configuration for an Azure Container Apps managed identity; and created a narrowly scoped VPC Service Controls ingress rule for the Voice of Customer agent's BigQuery access.
- **GCP data access:** Added the `rpt_payments` dataset to the Looker service account's access configuration.
- **Production edge controls:** Added Front Door WAF rules to restrict a production VAS webhook path to approved source traffic.

These changes addressed concrete onboarding, deployment, access, and security-control requirements. I delivered them through Terraform and pipeline changes, checked configuration against platform constraints, and recorded implementation details through work logs and pull requests where available. Alongside this delivery, I continued the stakeholder communication and responsible AI practices described in my mid-year assessment.

Overall, I am pleased with the breadth of work delivered across GCP and Azure AI platforms and with the care taken to balance delivery with governance and least privilege. The main opportunity is to make the impact easier to assess by capturing service and delivery measures, and to continue seeking feedback from partner teams. The feedback recorded at mid-year highlighted responsiveness, communication clarity, and follow-through; I should add any specific feedback received since then and any measurable outcomes before submitting.

## Related
- [[My-Notes/mid-year-review/2026-06-11-midyear-review|Mid-Year Review - 2026-06-11]]
- [[changelog|Vault Change Log]]
