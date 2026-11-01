# NHB-AI01
## AI-Assisted Consumer Lending Enterprise Architecture

An enterprise architecture and business transformation case study for AI-assisted unsecured personal loan origination in a European retail bank.

**Status:** v1.0 release candidate — architecture baseline review

### 1. Project Objective

Demonstrate how AI-assisted lending can be incorporated into a banking enterprise architecture while preserving human accountability, regulatory governance, and clearly defined business responsibilities.

The project focuses on architecture design and governance rather than implementing a production credit decisioning system.

### 2. Architecture References

- BIAN Service Landscape 14.0
- ISO/IEC 42001:2023
- TOGAF Standard, 10th Edition
- ArchiMate 3
- BPMN 2.0
- EBA Guidelines on Loan Origination and Monitoring (EBA/GL/2020/06)

### 3. Target Operating Model

The proposed operating model combines:

- AI-assisted credit assessment and recommendations
- Human underwriting accountability and final decision authority
- Delegated authority validation
- Mandatory banking policy and escalation controls
- Documented override justification and supporting evidence
- Supervisory review when required
- Auditable underwriting decision records

AI recommendations are advisory and do not independently authorize lending decisions.

### 4. Architecture Scope

**Business Architecture**

Business capability modeling for Financing & Credit Management, with particular attention to underwriting, customer credit rating, credit risk models, and decision governance.

**BIAN Architecture**

Service-domain identification and responsibility mapping, including the Underwriting Service Domain and relevant BIAN 14 semantic API references.

**AI Governance**

Architecture principles and controls informed by ISO/IEC 42001 and European banking supervisory guidance.

**Business Process Architecture**

BPMN 2.0 models covering underwriting override eligibility, supervisory escalation, authority referral, decision authorization, and reassessment.

**Regulatory Traceability**

Traceability from EBA guidance to architecture requirements, business processes, and BIAN service-domain responsibilities.

### 5. Architecture Diagrams

- [Underwriting Override and Escalation](docs/diagrams/BP-AI01-01-Underwriting-Override-and-Escalation.png)
- [Assess Override Eligibility](docs/diagrams/BP-AI01-01A-Assess-Override-Eligibility.png)
- [Regulatory Traceability](docs/diagrams/NHB-AI01-Regulatory-Traceability.png)

### 6. Tools and Methods

- Sparx Enterprise Architect 16
- ArchiMate 3
- BPMN 2.0
- BIAN Service Landscape 14.0
- Markdown documentation
- Git and GitHub

### 7. Governance Design Decisions

The architecture adopts the following principles:

1. AI recommendations remain advisory.
2. Final underwriting decisions require appropriate human authority.
3. Human overrides require documented justification and supporting evidence.
4. Delegated authority limits must be enforced.
5. Defined escalation conditions trigger supervisory review or authority referral.
6. Approval, rejection, and reassessment outcomes must remain auditable.

### 8. Validation and Limitations

The underwriting override model was reviewed for process consistency and validated using Sparx Enterprise Architect 16, with zero errors and zero warnings reported by the configured model-validation rules in the selected scope.

This does not constitute full BPMN execution testing, certification against ISO/IEC 42001, or a determination of regulatory compliance.

The project is an architecture case study and does not include a deployed AI model or production lending platform.

### 9. Documentation

- [Project Charter](docs/00-project/project-charter.md)
- [Architecture Principles](docs/00-project/architecture-principles.md)

### 10. Related Project

**NHBCAP01 — Murabaha Financing Architecture (v1.0)**

NHB-AI01 is an independent architecture project focused on AI-assisted consumer lending and underwriting governance.