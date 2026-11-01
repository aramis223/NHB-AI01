# NHB-AI01 — Architecture Reference Register

**Project:** AI-Assisted Consumer Lending Enterprise Architecture
**Baseline:** v1.0 Release Candidate
**Reference Date:** November 2026

## 1. Purpose

This register identifies the external standards, banking architecture references, and regulatory guidance considered during the development of NHB-AI01.

References provide architectural context and do not imply certification, endorsement, or full regulatory compliance.

## 2. Architecture and Governance References

| ID | Reference | Version | Application |
|---|---|---|---|
| REF-001 | BIAN Service Landscape | 14.0 | Banking service-domain boundaries and responsibilities |
| REF-002 | ISO/IEC 42001 | 2023 | AI management system governance considerations |
| REF-003 | TOGAF Standard | 10th Edition | Enterprise architecture methodology |
| REF-004 | ArchiMate | 3 | Enterprise architecture modeling |
| REF-005 | BPMN | 2.0 | Underwriting override and escalation process modeling |
| REF-006 | EBA Guidelines on Loan Origination and Monitoring | EBA/GL/2020/06 | Banking lending governance and override controls |

## 3. Detailed Reference — BIAN

**Organization:** Banking Industry Architecture Network (BIAN)

**Reference:** BIAN Service Landscape 14.0

**Project Application:**
- Underwriting service-domain responsibilities.
- Related credit assessment and risk-related service domains.
- Reference to the Underwriting semantic API and `/Underwriting/Evaluate` operation.

Official source: https://bian.org/

BIAN references are used for conceptual architecture modeling. No production BIAN API implementation is claimed.

## 4. Detailed Reference — ISO/IEC 42001

**Reference:** ISO/IEC 42001:2023 — Artificial intelligence management system.

**Project Application:**
- Human accountability.
- AI governance responsibilities.
- Risk-based control considerations.
- Operational oversight and auditability.

Official source: https://www.iso.org/standard/81230.html

NHB-AI01 does not claim ISO/IEC 42001 certification or conformity.

## 5. Detailed Reference — EBA Loan Origination and Monitoring

**Reference:** EBA/GL/2020/06

**Project Application:**
- Controlled underwriting overrides.
- Model override procedures.
- Delegated authority.
- Supervisory escalation.
- Documented justification and decision records.

**Specific reference:** Paragraph 54(d).

Official source: https://www.eba.europa.eu/

The project uses this guidance as a regulatory design reference. Legal applicability and implementation compliance have not been independently assessed.

## 6. Modeling Standards

**TOGAF Standard, 10th Edition**

Used as an enterprise architecture methodology reference.

Official source: https://www.opengroup.org/togaf

**ArchiMate 3**

Used for enterprise architecture modeling concepts and relationships.

Official source: https://www.opengroup.org/archimate

**BPMN 2.0**

Used to represent underwriting override and escalation processes.

Official source: https://www.omg.org/spec/BPMN/2.0/

## 7. Architecture Artifacts

Relevant internal artifacts include:

- NHB-AI01 Project Charter
- NHB-AI01 Architecture Principles
- BIAN Service-Domain Mapping
- ISO/IEC 42001 Governance Mapping
- ADR-001 — AI-First Credit Assessment
- ADR-002 — Human Underwriting Authority and Override Governance
- BP-AI01-01 — Underwriting Override and Escalation
- BP-AI01-01A — Assess Override Eligibility
- NHB-AI01 Regulatory Traceability Diagram

## 8. Reference Management

External sources are maintained as architecture references.

The repository does not reproduce proprietary standards in full.

Changes to relevant standards or regulatory guidance should be assessed before applying this architecture to a production banking environment.

---

**Status:** Prepared for NHB-AI01 v1.0 baseline review.