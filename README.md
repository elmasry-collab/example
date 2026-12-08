# Child Wasting and Stunting: Constructed Data & Derived Variables

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![WHO 2006 Standards](https://img.shields.io/badge/standards-WHO%202006%20LMS-green.svg)](https://www.who.int/tools/child-growth-standards)

This repository contains the data cleaning pipeline, WHO 2006 Child Growth Standard calculations, and derived nutritional indicators used to classify acute (**wasting**) and chronic (**stunting**) malnutrition—as well as concurrent wasting and stunting (**WaSt**)—in children under 1 year of age. It is designed for epidemiologists, data analysts, and public health researchers working with survey and clinical growth datasets.

---

## Table of Contents

- [Repository Structure](#repository-structure)
- [Variable Construction Overview](#variable-construction-overview)
- [Methodological Decisions & Data Cleaning](#methodological-decisions--data-cleaning)
- [WHO Scoring & Categorical Thresholds](#who-scoring--categorical-thresholds)
- [Composite Risk Tier Logic](#composite-risk-tier-logic)
- [Quickstart & Pipeline Execution](#quickstart--pipeline-execution)
- [Documentation & Wiki](#documentation--wiki)
- [Support & Contributing](#support--contributing)

---

## Repository Structure

```text
.
├── README.md                                # Repository overview and usage guide
├── scripts/
│   └── construct_anthropometrics.R          # Main script for Z-scores, flags, and risk tiers
├── data/
│   ├── raw/                                 # Input survey/clinical datasets (gitignored)
│   ├── processed/                           # Derived analysis-ready datasets
│   └── raw_flagged_audit.csv                # Audit log of biologically implausible values (BIVs)
└── assets/                                  # Static plots, heatmaps, and distribution figures
