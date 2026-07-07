---
name: research-evidence-lock
description: Use when a research project may contain stale or conflicting evidence across data, code, CSV/GPKG outputs, figures, tables, manuscript text, appendices, or reviewer revisions.
---

# Research Evidence Lock

## Overview

Use this skill to establish the current truth of a research project before new analysis, manuscript revision, figure replacement, or submission. The goal is to prevent old model runs, stale GPKGs, superseded figures, and outdated manuscript numbers from being reused as final evidence.

## Required Rules

- Treat this as an audit-first workflow. Do not modify data, code, figures, or manuscripts during the evidence-lock pass unless the user explicitly asks for fixes.
- Preserve original files. If inspection requires copying a file because of path or encoding issues, copy it into an audit folder and mark it read-only in the report.
- Use `EPSG:32650` for any area, length, density, or coverage checks.
- Keep `LST` wording as a proxy for surface thermal-environment pressure.
- Keep Baidu heat-map wording as relative human activity intensity.
- Keep machine-learning interpretation association-based, not causal.
- Flag conflicting results instead of choosing by intuition.

## Workflow

1. Create an audit output folder under the project, for example `audit/evidence_lock_YYYYMMDD_HHMMSS/`.
2. Read project rules first: `AGENTS.md`, relevant skill files, and any latest audit report named `*audit*`, `*consistency*`, `*manifest*`, or `*current*`.
3. Build a file inventory for likely evidence:
   - source data: `.gpkg`, `.shp`, `.tif`, `.csv`, `.pkl`;
   - scripts: `.py`, `.ipynb`, `.gee`, `.js`;
   - figures: `.png`, `.pdf`, `.svg`, `.tif`;
   - manuscripts: `.docx`, `.tex`, `.pdf`, `.md`;
   - reports: `.md`, `.txt`, `.json`, `.yaml`.
4. Identify the current chain for each claim: source data -> preprocessing script -> model or analysis script -> result table -> figure -> manuscript sentence.
5. Compare current results against manuscript text and figure labels. Search both current and known-stale numeric values.
6. Mark every artifact as one of:
   - `current`: used by the latest evidence chain;
   - `superseded`: valid old run, not current;
   - `stale-risk`: ambiguous, old, or incompatible with current chain;
   - `orphan`: no downstream use found;
   - `missing`: cited by text or manifest but absent.
7. Write a `current_truth_manifest.csv` and `report.md`.

## High-Risk Checks

Prioritize these checks before any manuscript or figure edit:

| Risk | What to Check |
| --- | --- |
| Old numeric nodes | Search old thresholds, intervals, CV metrics, and figure labels in Word/PDF/TeX. |
| Mixed validation frameworks | Confirm tables do not compare nested CV, spatial CV, independent CV, or corrected values from different folds as if they were one experiment. |
| Incompatible GPKGs | Evaluate whether candidate IDs, grid IDs, CRS, and coverage dictionaries match the final code chain. |
| Derived fields | Confirm variables such as `demand_eff`, `cooling_supply_norm`, or normalized indices are generated from raw fields and documented. |
| BaiduHeat scale effects | Confirm whether `BaiduHeat_mean` or density-normalized variants are current. |
| Figure-text drift | Compare figure annotations, captions, conclusion bullets, and result section values. |
| Causal wording drift | Search for causal language around SHAP, ML, LST, and vitality. |

## Outputs

Always produce:

- `file_inventory.csv`: path, extension, size, modified time, evidence category.
- `current_truth_manifest.csv`: claim, current artifact, source table, figure, manuscript location, status.
- `stale_artifacts.csv`: stale-risk and superseded files with reason.
- `numeric_consistency_scan.csv`: searched term, expected value, found locations.
- `report.md`: concise findings, blockers, current evidence chain, and recommended next actions.

Use `references/current-truth-manifest.md` for the required report structure.

## Common Mistakes

- Do not assume the newest timestamp is the current result. Later exploratory files can be superseded.
- Do not treat an old GPKG as compatible merely because it has the right row count.
- Do not update manuscript text until the result source and figure source are verified.
- Do not merge validation metrics from different CV frameworks.
- Do not call thresholds universal planning standards; label them empirical response intervals.
