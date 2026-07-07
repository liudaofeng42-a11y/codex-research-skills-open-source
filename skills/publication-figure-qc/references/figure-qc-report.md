# Figure QC Report Reference

## `figure_manifest.csv` Columns

- `figure_id`
- `panel`
- `claim`
- `source_data_path`
- `script_path`
- `output_png`
- `output_pdf`
- `output_svg`
- `dpi`
- `font_embedding`
- `color_qc`
- `grayscale_qc`
- `text_consistency_qc`
- `visual_preview_qc`
- `status`
- `notes`

## `report.md` Structure

1. Scope and target figure.
2. Claim and panel roles.
3. Source data trace.
4. Export files written.
5. Visual QC findings.
6. Text and numeric consistency scan.
7. Accessibility and grayscale review.
8. Remaining limitations.
9. Submission-readiness decision.

## Submission-Readiness Values

- `ready_for_human_visual_review`: figure is coherent and traceable but still needs human approval.
- `submission_ready`: final only if source data, visual QC, and manuscript consistency are all verified.
- `not_submission_ready`: major visual, source, or consistency issue remains.
- `blocked`: required source data or manuscript context is missing.
