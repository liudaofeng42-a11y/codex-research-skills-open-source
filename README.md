# Codex Research Skills

Reusable Codex skills for research workflows where analysis artifacts, publication figures, and submission manuscripts must stay traceable and submission-ready.

## Included Skills

| Skill | Use Case |
| --- | --- |
| `research-evidence-lock` | Audit current evidence chains across data, code, CSV/GPKG outputs, figures, tables, and manuscript text. |
| `publication-figure-qc` | Create or audit journal-style figures with source data, export checks, visual QC, and figure-text consistency. |
| `submission-manuscript-qa` | Run final QA on manuscripts, references, figures, fonts, layout, rendered PDFs, and submission files. |

These skills are intentionally project-aware but data-free. They do not include datasets, manuscripts, credentials, account automation, or journal-submission private material.

## Install

Copy the skill folders into your local Codex skills directory.

Windows PowerShell:

```powershell
Copy-Item -Recurse .\skills\* "$env:USERPROFILE\.agents\skills\"
```

Unix-like shell:

```bash
cp -R skills/* ~/.agents/skills/
```

Restart Codex or start a new thread after installation so the skills are rediscovered.

## Validate

If you have the Codex skill creator validation script available, validate each skill:

```bash
python path/to/quick_validate.py skills/research-evidence-lock
python path/to/quick_validate.py skills/publication-figure-qc
python path/to/quick_validate.py skills/submission-manuscript-qa
```

## Design Principles

- Preserve original research data and manuscripts.
- Prefer audit reports and manifests before edits.
- Keep machine-learning interpretation association-based unless the research design supports causal inference.
- Require source data and rendered visual checks for publication figures.
- Require PDF rendering checks before manuscript submission readiness claims.

## License

MIT License. See `LICENSE`.
