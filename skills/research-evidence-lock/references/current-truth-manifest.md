# Current Truth Manifest Reference

## Required Columns

`current_truth_manifest.csv` should include:

- `claim_id`
- `claim_text_short`
- `project_component`
- `source_data_path`
- `preprocessing_script`
- `analysis_script`
- `result_table_path`
- `figure_path`
- `manuscript_path`
- `manuscript_location`
- `current_value`
- `stale_values_checked`
- `validation_framework`
- `status`
- `reason`
- `next_action`

## Report Structure

Use this `report.md` structure:

1. Scope and non-modification boundary.
2. Project rules loaded.
3. Current evidence chain summary.
4. High-risk conflicts found.
5. Numeric consistency scan.
6. Stale or incompatible artifacts.
7. Missing evidence or unresolved ambiguity.
8. Recommended lock decisions.
9. Files written.

## Status Vocabulary

- `current`: verified as part of the final chain.
- `superseded`: old but intentionally retained.
- `stale-risk`: ambiguous or potentially conflicting.
- `orphan`: no downstream use found.
- `missing`: cited but not found.
- `blocked`: cannot verify without user input or unavailable source.
