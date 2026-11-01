# ADR-001 — AI-First Credit Assessment

**Project:** NHB-AI01
**Status:** Accepted
**Decision Date:** October 2026
**Scope:** AI-Assisted Consumer Loan Origination

## Context

The bank intends to incorporate AI-assisted credit assessment into unsecured personal loan origination.

The architecture must improve the availability and consistency of assessment recommendations while retaining banking policy controls, explainability, accountability, and appropriate human oversight.

## Decision

Adopt an AI-first assessment approach in which AI-supported capabilities may generate credit assessment recommendations and supporting analysis.

AI recommendations shall remain advisory.

The final lending decision shall be made by an appropriately authorized human underwriter, subject to applicable banking policies and delegated authority.

## Rationale

This approach establishes a clear separation between AI-generated recommendations and formal credit decision authority.

It also permits the introduction of AI-supported assessment without delegating final lending authorization to an AI system.

## Consequences

**Positive**

- Establishes a clear role for AI in the lending assessment process.
- Preserves accountability for formal underwriting decisions.
- Supports integration of AI governance into business process architecture.
- Allows banking control requirements to remain explicit.

**Limitations**

- Requires human review and appropriate decision authority.
- Requires governance of AI-generated recommendations.
- Does not eliminate the need for independent model validation, monitoring, and operational controls.

## Architecture Implications

The architecture shall distinguish AI assessment capabilities from the business responsibilities of the Underwriting Service Domain.

Formal decisions and overrides shall remain subject to delegated authority validation, escalation controls, and auditable decision recording.

## References

- ISO/IEC 42001:2023
- BIAN Service Landscape 14.0
- EBA Guidelines on Loan Origination and Monitoring (EBA/GL/2020/06)
- NHB-AI01 Architecture Principles

---

**Decision:** Accepted for NHB-AI01 v1.0 architecture baseline.