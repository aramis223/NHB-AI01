# NHB-AI01 — BIAN Service-Domain Mapping

**Project:** AI-Assisted Consumer Lending Enterprise Architecture
**Status:** v1.0 Release Candidate
**Reference:** BIAN Service Landscape 14.0

## 1. Purpose

This document describes the business architecture mapping for AI-assisted unsecured personal loan origination in a European retail bank.

The mapping uses BIAN service-domain responsibilities to establish architectural boundaries between underwriting, credit assessment, risk modeling, and decision governance.

## 2. Business Capability Scope

The parent capability is **Financing & Credit Management**.

The architecture identifies the following relevant capabilities:

- Credit Assessment & Decision Management
- Income & Affordability Verification
- Identity Verification
- Credit Bureau Information
- Credit Risk Models
- Limit & Exposure Management

These are project-specific business capability definitions, not a claim that BIAN defines an identical capability hierarchy.

## 3. BIAN Service-Domain Responsibilities

| Service Domain | Architecture Responsibility |
|---|---|
| Underwriting | Evaluation and management of underwriting assessments and decisions |
| Customer Credit Rating | Customer creditworthiness and rating-related information |
| Credit Risk Models | Credit risk model responsibilities and related assessments |
| Limit & Exposure Management | Credit limit and exposure-related responsibilities |
| Credit Decisioning | Credit decision-related responsibilities, subject to confirmation of exact BIAN 14 terminology and boundaries |

These mappings are conceptual architectural associations and do not establish that every service domain has been implemented.

## 4. Underwriting Service Domain

The **Underwriting** service domain is the central architectural responsibility for the project's underwriting assessment and override-governance scenario.

The architecture references the BIAN 14 semantic API operation:

`/Underwriting/Evaluate`

This operation provides a reference point for understanding the evaluation of an underwriting decision.

The project does not claim that a production BIAN API has been implemented.

## 5. AI-Assisted Assessment

AI-supported assessment may provide recommendations and supporting analysis to underwriting.

The AI recommendation does not independently authorize a final lending decision or override.

Final decision authority remains subject to the bank's underwriting policies, delegated authority framework, and applicable escalation controls.

## 6. Underwriting Override Governance

The architecture models a controlled underwriting override process involving:

1. Review of an AI-generated recommendation.
2. Validation of delegated decision authority.
3. Documentation of override justification and supporting evidence.
4. Evaluation of escalation criteria.
5. Supervisory review or authority referral where required.
6. Recording of the authorized outcome or reassessment disposition.

## 7. BPMN Architecture References

- `BP-AI01-01` — Underwriting Override and Escalation
- `BP-AI01-01A` — Assess Override Eligibility

The eligibility subprocess distinguishes normal completion, supervisory escalation, and authority referral.

## 8. Regulatory Traceability

The project links its controlled human override requirement to:

- EBA Guidelines on Loan Origination and Monitoring (EBA/GL/2020/06), paragraph 54(d).
- Manage Underwriting Override business process.
- BIAN Underwriting service-domain responsibility.

## 9. Modeling and Implementation Boundaries

The BIAN mapping is an enterprise architecture artifact.

It does not represent a deployed banking solution, certified BIAN implementation, executable integration, or production AI decision service.

The detailed service-domain definitions and operational contracts remain subject to the official BIAN 14 reference material.

---

**Baseline:** NHB-AI01 v1.0 Release Candidate