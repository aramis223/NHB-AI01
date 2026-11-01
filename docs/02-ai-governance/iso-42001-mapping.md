# NHB-AI01 — ISO/IEC 42001 Governance Mapping

**Project:** AI-Assisted Consumer Lending Enterprise Architecture
**Status:** v1.0 Release Candidate
**Reference:** ISO/IEC 42001:2023

## 1. Purpose

This document maps the governance considerations of NHB-AI01 to the AI management system concepts established by ISO/IEC 42001:2023.

The mapping is conceptual and does not constitute an ISO/IEC 42001 conformity assessment or certification.

## 2. Governance Scope

The architecture concerns AI-assisted unsecured personal loan origination in a European retail bank.

AI may support credit assessment and produce recommendations. Final credit decisions and underwriting overrides remain subject to authorized human decision-making, banking policies, and escalation controls.

## 3. Governance Mapping

| ISO/IEC 42001 Area | NHB-AI01 Architecture Response |
|---|---|
| Organizational context and scope | Defines the AI-assisted lending use case and architecture boundaries |
| Leadership and accountability | Retains final underwriting authority with authorized human decision-makers |
| Risk-based planning | Identifies override, authority, escalation, and decision-governance risks |
| Resources and competence | Recognizes the need for appropriately authorized and competent underwriting personnel |
| Operational controls | Models delegated authority validation, escalation, supervisory review, and decision recording |
| Monitoring and evaluation | Specifies auditable decision records as a foundation for governance oversight |
| Improvement | Supports review of override outcomes and governance effectiveness |

This is a thematic mapping, not a clause-by-clause compliance matrix.

## 4. Human Oversight

AI-generated recommendations shall not independently authorize credit decisions.

An authorized human underwriter shall evaluate the recommendation in accordance with applicable lending policies.

Where a proposed override exceeds delegated authority or meets escalation criteria, additional authorization or supervisory review shall be required.

## 5. Override Governance

The architecture establishes controls for:

- Validating delegated decision authority.
- Recording override justification.
- Referencing supporting evidence.
- Evaluating predefined escalation criteria.
- Obtaining supervisory review where required.
- Preserving approval, rejection, and reassessment outcomes.
- Maintaining an auditable decision history.

## 6. Business Process Controls

The principal BPMN architecture artifacts are:

- **BP-AI01-01:** Underwriting Override and Escalation.
- **BP-AI01-01A:** Assess Override Eligibility.

Together, these models describe the proposed human override governance process.

## 7. Regulatory Alignment

The project also considers the EBA Guidelines on Loan Origination and Monitoring (EBA/GL/2020/06), particularly paragraph 54(d), as a reference for model override procedures and escalation.

ISO/IEC 42001 and EBA guidance serve different purposes: the former provides an AI management system framework, while the latter addresses banking supervisory expectations.

## 8. Remaining Implementation Considerations

A production implementation would require additional controls and evidence, including:

- AI model inventory and ownership.
- Model validation and monitoring arrangements.
- Data quality and lifecycle governance.
- Bias and fairness assessment.
- Operational risk and incident management.
- Documented management system effectiveness.
- Applicable legal and regulatory compliance assessments.

These activities are outside the NHB-AI01 v1.0 conceptual architecture baseline.

## 9. Validation Limitations

The Sparx EA model validation reported zero errors and zero warnings for the configured rules and selected model scope.

This does not demonstrate ISO/IEC 42001 conformity, effectiveness of AI controls, or regulatory compliance.

---

**Baseline:** NHB-AI01 v1.0 Release Candidate