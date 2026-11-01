# NHB-AI01 — Architecture Principles

**Project:** AI-Assisted Consumer Lending Enterprise Architecture
**Status:** v1.0 Release Candidate
**Scope:** AI-assisted unsecured personal loan origination in a European retail bank

## AP-01 — Human Accountability

AI-generated credit assessments and recommendations shall remain advisory. Final credit decisions shall be made by authorized human decision-makers in accordance with applicable banking policies and delegated authority.

## AP-02 — Controlled Human Override

An authorized underwriter may override an AI-generated credit recommendation only where the override is supported by documented justification, relevant evidence, and validated delegated authority.

Overrides meeting predefined escalation criteria shall require supervisory review before authorization.

## AP-03 — Explicit Business Responsibilities

Business capabilities, processes, and application responsibilities shall be modeled with clear architectural boundaries.

BIAN Service Landscape 14.0 shall provide the reference structure for banking service-domain responsibilities.

## AP-04 — Regulatory Traceability

Relevant regulatory guidance shall be traceable to architecture requirements, affected business processes, and responsible banking service domains.

EBA/GL/2020/06, including paragraph 54(d), is a reference for override governance and escalation.

## AP-05 — Auditable Decisions

Underwriting override outcomes shall be recorded with decision-maker identity, authority validation, justification, supporting evidence references, outcome, and timestamp.

Where supervisory review is required, the corresponding supervisory decision shall also be referenced.

## AP-06 — Separation of AI Recommendation and Decision Authority

The AI assessment function shall not independently approve lending decisions, authorize overrides, or bypass mandatory controls.

Decision authority shall remain with appropriately authorized human roles.

## AP-07 — Governance by Design

AI governance requirements shall be incorporated into business architecture, decision processes, responsibilities, and traceability artifacts rather than treated solely as post-implementation compliance activities.

ISO/IEC 42001:2023 provides the reference framework for AI management system considerations.

## AP-08 — Architecture Before Implementation

The project shall prioritize coherent business architecture, service-domain responsibilities, process governance, and regulatory traceability.

Production AI deployment, executable credit decisioning, and technical integration are outside the v1.0 architecture baseline.

## Architecture References

- BIAN Service Landscape 14.0
- ISO/IEC 42001:2023
- TOGAF Standard, 10th Edition
- ArchiMate 3
- BPMN 2.0
- EBA Guidelines on Loan Origination and Monitoring (EBA/GL/2020/06)

---

**Validation note:** These principles document the proposed architecture. They do not constitute regulatory certification or a claim of ISO/IEC 42001 conformity.