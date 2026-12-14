# Reporting Automation with Python

**Organisation:** UBS Business Solutions
**Role:** Business Data Analyst
**Period:** Jul 2022 – Aug 2024
**Location:** Hyderabad, India
**Stack:** Python · Pandas · NumPy · SQL · Advanced Excel · Power BI · Reporting Automation · Workflow Automation · Data Cleaning · Data Transformation · Data Validation · ETL

---

## Case Study Snapshot

**Outcome headline:** Codifying the reporting cycle in SQL + Python cut turnaround 20% while holding documentation accuracy at 100%.

**Business question:** Why does every reporting cycle take so long when the data is ready on time — and can we speed it up without risking audit standards?

**Recommendation (adopted):** Automate the repeatable steps (extraction, cleaning, validation, assembly) and move the analyst from producer to reviewer; keep traceability as a design requirement.

**Impact — before / after:**

| Metric | Before | After | Change |
|--------|--------|-------|--------|
| Reporting turnaround time (index) | 100 | 80 | **−20%** |
| Documentation accuracy | 100% | 100% | **Held** |
| Validation | Manual spot-checks | Coded checks + reconciliation every run | — |

## Executive Summary

Recurring reports at UBS Business Solutions were assembled by hand from relational database extracts — the same extract, clean, assemble steps repeated every cycle. This project rebuilt the cycle in code: SQL extraction with joins, CTEs, and window functions; Python (Pandas/NumPy) cleaning, transformation, and validation; and an automated assembly step. **Reporting turnaround improved 20%**, manual processing dropped across every recurring report, and documentation accuracy across business records and case files was maintained at **100%** throughout — speed was not bought with sloppiness.

---

## Business Context

- Recurring monitoring and management reports ran on fixed cycles, each one rebuilt manually from database extracts.
- The manual cycle was slow: analyst hours went to copying and cleaning data rather than analyzing it.
- Manual assembly is error-prone in a specific way — errors are inconsistent, so they're hard to catch and harder to prevent.
- Documentation had to remain audit-ready: business records and case files underpin audit preparation, so any automation had to preserve a **100% documentation accuracy** standard.

## Objectives

1. Automate the **repeatable** steps of the reporting cycle: extraction, cleaning, transformation, validation.
2. Cut reporting turnaround — target: a measurable cycle-time improvement.
3. **Raise** accuracy while doing it: coded validation on every run, not manual spot-checks.
4. Keep documentation audit-ready at 100% accuracy.
5. Shift the analyst's role in the cycle from **producer to reviewer**.

## The Manual Cycle (Before)

```
Database extracts → manual copy into spreadsheets → hand cleaning →
manual assembly → spot-check → report
```

Every cycle repeated every step, including the mistakes-prone ones, and the checks were only as good as the time left before deadline.

## The Automated Cycle (After)

```
SQL extraction (joins, CTEs, window functions)
        →
Python cleaning & transformation (Pandas, NumPy)
        →
Coded validation: quality checks, reconciliation across datasets
        →
Automated assembly → analyst reviews output → report
```

## Technical Deep-Dive

### SQL Extraction

- Complex queries built for each report's exact data needs: **joins** across relational tables, **CTEs** to stage multi-step logic readably, **subqueries** for filtered subsets, **aggregations** for report measures, and **window functions** for running and comparative calculations.
- Extraction written once, run every cycle — the same data, the same way, every time.

### Python Transformation

- **Pandas/NumPy** workflows for cleaning (types, missing values, inconsistent formats), transformation into report-ready structure, and recurring calculations.
- The cleaning rules that used to live in an analyst's head — and vary under deadline pressure — became code: identical on every run.

### Validation Layer

- **Data quality checks** across multiple datasets before assembly: completeness, consistency, reconciliation of totals between sources.
- Inconsistencies flagged **before** publication, while there's time to resolve them — not discovered by a report consumer.

### Documentation Discipline

- Business records and case files maintained at **100% documentation accuracy** while supporting audit preparation — the automation was designed so its outputs remain traceable.

## Key Findings

1. **The bottleneck was assembly, not data.** The data was always available on time; cycle time lived in manual copying and cleaning. Automating assembly — not chasing faster data — produced the turnaround gain.
2. **Automation improved accuracy as a side effect.** Coded validation catches inconsistencies that manual spot-checks miss, especially the boring, repetitive kind that humans skim past.
3. **The analyst's job got better, not smaller.** Time moved from building reports to checking them — reviewing outputs, investigating flagged inconsistencies, and doing analysis the manual cycle never left time for.
4. **Standards survive automation only if designed in.** The 100% documentation accuracy held because traceability was a design requirement, not an afterthought.

## Results & Business Impact

| Metric | Result |
|--------|--------|
| Reporting turnaround time | **−20%** |
| Documentation accuracy (business records & case files) | **100% maintained** |
| Manual processing | Reduced across all recurring reports in the cycle |
| Validation | Automated quality checks and reconciliation on every run |
| Audit preparation | Supported throughout, with traceable outputs |

## Challenges & How They Were Solved

| Challenge | Solution |
|-----------|----------|
| Every cycle rebuilt by hand | Extraction and transformation codified in SQL + Python |
| Inconsistent manual errors | Validation layer runs identically every cycle |
| Speed pressure vs. audit standards | Traceability designed into the automation; accuracy measured, not assumed |
| Stakeholder trust in automated output | Outputs reconciled against the previous manual method before cutover |

## What This Project Demonstrates

- Automation judgment: identifying which steps are truly repeatable and codifying exactly those
- Production SQL fluency: joins, CTEs, subqueries, aggregations, window functions
- Python for data work: Pandas/NumPy cleaning and transformation at reporting scale
- Quality engineering: validation and reconciliation as built-in pipeline stages
- Working to regulated-environment standards: 100% documentation accuracy, audit support

## Tech Stack

| Area | Technologies |
|------|--------------|
| Languages | Python, SQL |
| Libraries | Pandas, NumPy |
| SQL techniques | Joins, CTEs, subqueries, aggregations, window functions |
| Tools | Advanced Excel, Power BI |

## Key KPIs

| KPI | Result |
|-----|--------|
| Reporting turnaround time | −20% |
| Documentation accuracy | 100% maintained |
| Validation | Coded checks + reconciliation on every run |

## Project Structure

```
reporting-automation-python/
├── README.md        ← this case study
└── images/          ← charts and visuals
```

## Visuals

![chart](images/p5_cycle.png)

![chart](images/p5_turnaround.png)

## How to Review This Project

This is a production-work case study from UBS Business Solutions. Internal code and data are not published; the repo documents the before/after cycle, method, and results, with charts in `images/`.

## Limitations

Built for internal UBS reporting systems; the automation pattern (extract → clean → validate → assemble → review) is tool-transferable.
