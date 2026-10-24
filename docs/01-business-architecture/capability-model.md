# NHB-AI01 — Business Capability Model

**Document ID:** BA-AI01-01
**Version:** 0.1
**Status:** Draft — pending connector metadata validation
**Date:** 2026-10-24

## 1. Purpose

Define the business capability scope for AI-assisted
unsecured personal loan origination.

The architecture reuses established banking capability
definitions from NHBCAP01.

## 2. Architecture References

- NHBCAP01 — Existing Banking Capability Model
- BIAN Service Landscape 14.0
- TOGAF Standard, 10th Edition
- ArchiMate 3

BIAN Service Domain mappings will be documented separately.

## 3. Capability Structure

Parent Capability:
- Financing & Credit Management

Child Capabilities:
- Financing Origination Management
- Credit Assessment and Decision Management
- Financing Agreement Management

Each child is modeled as a constituent of the parent
using an ArchiMate Composition relationship.

## 4. Architecture Rationale

Credit Assessment and Decision Management is the primary
business capability being transformed.

AI-assisted assessment will change the business processes,
application services, information flows, and controls
supporting this capability.

AI does not replace the existing banking business capability.

## 5. Business Scope

In Scope:
- Personal loan origination
- Creditworthiness assessment
- Human underwriting determination
- Loan agreement preparation and offer

Out of Scope:
- Loan servicing
- Collections and recovery
- Collateral management
- Sharia-compliant financing processes

## 6. Architecture Decisions

ADR-AI01-001:
Underwriting retains responsibility for underwriting
determinations.

ADR-AI01-002:
AI provides initial analytical assessment while an
authorized human underwriter makes the final determination.

## 7. Diagram

![Consumer Lending Capability Scope](../../models/diagrams/BA-AI01-01.png)

## 8. Validation

- Capability names reconciled with NHBCAP01.
- ArchiMate Capability symbols visually confirmed.
- Composition diamonds visually confirmed at parent.
- Connector metadata validation remains pending.
- No independent AI business capability introduced.
