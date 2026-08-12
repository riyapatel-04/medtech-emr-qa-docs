# MedTech-EMR Clinical System — QA Documentation Project

**Course:** INFO6255 – Software Quality Control and Management, Northeastern University
**Term:** Summer 2026
**Deliverable Type:** QA Documentation Suite (Test Plan, Test Condition Matrix, Test Scenarios/Cases, Traceability Matrix)

## Overview

MedTech-EMR (Electronic Medical Record) Clinical System v1.0 is a fictional healthcare application designed to replace a legacy patient-admission and treatment system. This project is **not** a coding/automation assignment — it's a full QA documentation exercise: given a Business Requirements Document (BRD) and Functional Specification Document (FSD), the team analyzed the application's workflow and produced the complete test documentation a QA team would need before execution begins.

### Application Workflow Covered

1. **Patient Admission** — New/Existing patients, financial clearance (`Fin_Accept` flag), demographic distribution to 3 downstream systems (eFinancial, eInsurance, Cambridge Lab)
2. **Patient Treatments** — Two treatment locations (InCenter, Residence), three modalities, each tied to a specific insurance carrier and drug
3. **Lab Orders & Results** — Cambridge Lab integration during treatment
4. **Treatment & Lab Charges** — Daily batch billing to the eFinancial system
5. **Financial Billing & Payments** — Claims sent to insurance carriers (United, Tufts, Reliant)
6. **Reconciliation** — Weekly reconciliation between the Fin_Recon company and the eFinancial system, including retry/escalation logic

## Project Structure

```
MedTech-EMR-QA-Project/
├── Test_Plan.docx                          # Full QA test plan (strategy, entrance/exit criteria, environments, dependencies)
└── MedTech_EMR_Test_Documentation.xlsx
    ├── BRD                                  # Business Requirements
    ├── FSD                                  # Functional Requirements
    ├── Test Condition Matrix                # Test conditions across all 6 workflow areas
    ├── Test Scenarios & Cases               # 40 test scenarios, 100+ test cases
    └── Traceability Matrix                  # BRD → FSD → Test Scenario → Test Case → Defect mapping
```

## What's in Each Artifact

- **Test Plan** — Purpose, scope, testing strategy (unit/functional/UAT/regression/performance), QA entrance & exit criteria, defect management process, environment requirements (3 environments: QA1-Functional, QA2-UAT, PERF), and project dependencies.
- **Test Condition Matrix** — Every test condition derived from the FSD, organized by the 6 workflow areas above (e.g., patient type × insurance type × Fin_Accept flag combinations for Patient Admission).
- **Test Scenarios & Test Cases** — 40 test scenarios (TS_01–TS_40) covering positive, negative, and boundary conditions across all workflow areas, expanding into 100+ individual test cases. Two test cases are written out in full with step-by-step actions, expected results, actual results, and pass/fail status, per the assignment's requirement.
- **Traceability Matrix** — Maps every Business Requirement through its Functional Requirement(s) to the Test Scenario(s), Test Case(s), and any logged defects — so coverage can be verified in either direction.

## Methodology

- **Hybrid Agile/Waterfall** project timeline: requirements review and test plan review up front, followed by 4 two-week Agile sprints for execution, with performance/load testing running in parallel.
- Test design followed **Equivalence Class Partitioning** to reduce the full combinatorial space (patient type × treatment location × modality × insurance × Fin_Accept/Patient_Treat flags) down to a manageable, representative set of scenarios.

## Presentation Format

Per the assignment guidelines, this was presented in class (≤15 minutes) in a fixed order:
1. Test Plan — brief overview (≤3 min)
2. Test Condition Matrix — walkthrough
3. Test Scenarios & Test Cases — walkthrough
4. Traceability Matrix — walkthrough

All team members presented a section and contributed to the spreadsheet.

## Team

Riya Patel · Tanmay Devraj Pillai · Gunashree Rajakumar

---
*Note: This repository contains coursework documentation only — no proprietary or real patient data is involved. MedTech-EMR is a fictional application used for instructional purposes.*
