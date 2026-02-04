# OKR Coach Workflow

A specialized facilitation workflow that guides users through the process of setting high-quality Objectives and Key Results (OKRs) aligned with business strategy.

## Overview

The OKR Coach acts as a professional consultant, helping employees move from vague aspirations to structured, measurable, and ambitious goals. It follows standard OKR methodologies while ensuring alignment with organizational strategy.

## Workflow Phases

1.  **Context Setting**: Captures current quarter, role responsibilities, and company strategy as a reference frame.
2.  **Interactive Drafting**: Guides the user through defining qualitative Objectives and quantitative Key Results.
3.  **Optimization & Alignment**:
    -   **Vertical Alignment**: Checks if OKRs support the stated strategy.
    -   **Quality Check**: Validates KR quality using SMART criteria.
    -   **Ambition Level**: Evaluates if the goals are Roofshots (safe) or Moonshots (ambitious).
    -   **Execution Planning**: Identifies resources needed and potential obstacles.
4.  **Final Output**: Generates a structured OKR report.

## Usage

Start the workflow using the CIS CLI:

```bash
workflow okr-coach
```

## Configuration

This workflow uses:
- `workflow.yaml`: Phase definitions and transitions.
- `instructions.md`: Facilitation prompts and coaching logic.
- `okr-methods.csv`: Criteria for quality and alignment checks.
- `template.md`: Format for the final output report.
