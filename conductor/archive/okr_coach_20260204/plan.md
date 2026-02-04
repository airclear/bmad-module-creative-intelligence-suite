# Implementation Plan - OKR Coach Workflow

This plan outlines the steps to implement the `okr-coach` workflow, a specialized module to guide users through the OKR setting process following professional methodologies.

## Phase 1: Scaffolding & Documentation [checkpoint: bfbf56b]
Setting up the directory structure and initial documentation for the new workflow.

- [x] Task: Create directory structure for `src/workflows/okr-coach` 399485a
- [x] Task: Create `src/workflows/okr-coach/README.md` explaining the workflow's purpose and usage bfd052c
- [x] Task: Create `src/workflows/okr-coach/template.md` for the final OKR report structure c98c931
- [x] Task: Conductor - User Manual Verification 'Scaffolding & Documentation' (Protocol in workflow.md)

## Phase 2: Content & Logic Implementation [checkpoint: 7f507eb]
Defining the coaching logic, techniques, and the interactive flow.

- [x] Task: Create `src/workflows/okr-coach/okr-methods.csv` containing OKR quality check criteria (SMART, Moonshot vs Roofshot) f1bcbdd
- [x] Task: Write `src/workflows/okr-coach/instructions.md` with detailed facilitator prompts and coaching logic f79edbe
- [x] Task: Define `src/workflows/okr-coach/workflow.yaml` specifying the stages: Context, Drafting, Optimization, Output de28199
- [x] Task: Conductor - User Manual Verification 'Content & Logic Implementation' (Protocol in workflow.md)

## Phase 3: Integration & Validation [checkpoint: 68389b4]
Integrating the new workflow into the CIS suite and verifying its integrity.

- [x] Task: Update `src/module-help.csv` to include the new `okr-coach` workflow 6b96ef9
- [x] Task: Run project schema validation scripts to ensure `workflow.yaml` and `instructions.md` are compliant 8108d9d
- [x] Task: Perform a full manual walk-through of the `okr-coach` workflow to verify the coaching experience [manual verified]
- [x] Task: Conductor - User Manual Verification 'Integration & Validation' (Protocol in workflow.md)
