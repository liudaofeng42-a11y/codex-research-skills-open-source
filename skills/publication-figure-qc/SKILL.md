---
name: publication-figure-qc
description: Use when creating, revising, auditing, or packaging journal-style scientific figures, maps, SHAP/XAI plots, multi-panel figures, source data, or figure exports.
---

# Publication Figure QC

## Overview

Use this skill to turn analysis plots into publication-oriented figure packages and to catch figure-text-source drift before manuscript submission or reviewer response. It complements domain plotting skills by enforcing export, source-data, visual, and manuscript consistency checks.

## Required Rules

- Use white-background journal style unless the user specifies a journal template.
- Save final figures as PNG at 600 dpi and PDF. Prefer SVG too for vector-heavy figures.
- Set `matplotlib.rcParams["pdf.fonttype"] = 42` and `matplotlib.rcParams["ps.fonttype"] = 42` for Matplotlib outputs.
- Save source data for every final figure panel when practical.
- Do not use rainbow colormaps.
- Do not let plot titles duplicate manuscript captions or figure numbers.
- Treat map labels, legends, annotations, and callouts as evidence-bearing text; scan them for stale values.
- Label thresholds and response nodes as empirical response intervals, not universal standards.
- Keep SHAP, PDP, ALE, and ML figures association-based, not causal.

## Workflow

1. Load project rules and any target journal or figure instruction.
2. Identify the figure claim: main message, manuscript section, panel roles, required variables, and exact source table.
3. Create or inspect figure source data:
   - one CSV per panel, or one table with `panel` and `variable` fields;
   - include denominator, sample size, model version, and units where relevant;
   - record stale values intentionally checked.
4. Generate figure outputs:
   - `.png` at 600 dpi;
   - `.pdf`;
   - `.svg` if vector output is useful;
   - optional grayscale PNG and contact sheet.
5. Run visual QC:
   - nonblank image check;
   - label overlap and clipping check by rendered preview;
   - panel label order check;
   - legend readability and marker redundancy check;
   - grayscale contrast check;
   - colorblind-safe palette check when possible.
6. Run text QC:
   - scan figure text, source tables, captions, manuscript text, and report for old values;
   - scan causal and overclaiming terms;
   - confirm figure numbers and panel labels do not conflict.
7. Write a figure manifest and `report.md`.

## Figure Package Layout

Use this output structure when creating a new figure package:

```text
figures/
  figure_name.png
  figure_name_600dpi.png
  figure_name.pdf
  figure_name.svg
  figure_name_grayscale.png
source_data/
  figure_name_panel_a.csv
  figure_name_panel_b.csv
reports/
  figure_name_qc_report.md
  figure_manifest.csv
```

## QC Checklist

| Check | Pass Condition |
| --- | --- |
| Export completeness | Required PNG/PDF exist and file sizes are nontrivial. |
| Source data | Every analytical panel can be traced to CSV/table rows. |
| Visual legibility | No overlapping labels, clipped legends, or unreadable ticks in rendered preview. |
| Text consistency | Figure labels, captions, result text, and conclusion use the same current numbers. |
| Accessibility | Colors remain interpretable in grayscale or with marker/line redundancy. |
| Journal style | Minimal decoration, clear hierarchy, no oversized titles inside panels. |
| Reproducibility | Script path, data path, run time, model/version, and key parameters are recorded. |

## Escalation Rules

- If a figure passes programmatic checks but looks visually weak, state that it is not submission-ready.
- If a map lacks proper boundary data, use a defensible simplified locator only if the report states the limitation.
- If source data cannot be found, do not redraw from manuscript screenshots.
- If a panel claim cannot be traced to a result table, mark the figure as blocked.

## Common Mistakes

- Passing tests without opening the figure preview.
- Keeping old titles embedded inside source figure files, causing figure-number conflicts.
- Exporting a pretty plot without source data.
- Treating color palettes as decoration instead of data encoding.
- Reusing old figure folders without checking whether source tables are current.

Use `references/figure-qc-report.md` for the required manifest and report fields.
