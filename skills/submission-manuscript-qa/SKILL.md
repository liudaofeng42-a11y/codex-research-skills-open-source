---
name: submission-manuscript-qa
description: Use when preparing a manuscript, appendix, cover letter, highlights, DOCX, TeX, PDF, references, figures, or submission files for journal submission or resubmission.
---

# Submission Manuscript QA

## Overview

Use this skill for final manuscript readiness checks before journal submission, resubmission, or system upload. It is a QA workflow, not a broad rewrite workflow: preserve scientific claims, author order, data values, figure numbers, and document structure unless the user explicitly asks for edits.

## Required Rules

- Do not overwrite original manuscripts or source files. Write timestamped or clearly named copies.
- Do not invent references, funding statements, data availability, ethics statements, authors, reviewers, or declarations.
- Do not change final submission status or click final submit on a journal system unless the user explicitly confirms.
- Check the generated PDF visually before calling a document submission-ready.
- Keep LST, Baidu heat-map, and ML interpretation wording within project boundaries.
- When fixing text, make minimal local changes and record them.

## Workflow

1. Inventory submission files:
   - manuscript or main document;
   - title page or author information;
   - cover letter;
   - highlights;
   - appendix or supplementary material;
   - figures, tables, and source data if separate.
2. Check document structure:
   - title, abstract, keywords, sections, figure/table numbering;
   - author order and corresponding author;
   - declarations, funding, CRediT, data availability, conflicts, ethics.
3. Check citations and references:
   - sequential numbering or target journal style;
   - first-appearance order;
   - missing, duplicated, unreferenced, or skipped entries;
   - DOI, title, journal, year, volume, issue, and pages when verification is required.
4. Check figure/table integration:
   - every in-text callout has a figure/table;
   - every figure/table has a caption;
   - labels and captions match current values;
   - no placeholder images or stale figure numbers.
5. Render the document:
   - DOCX: use LibreOffice or Word automation if available, then render PDF pages to PNG when possible;
   - TeX: compile with the available TeX engine, then render pages;
   - PDF-only: render directly to page images.
6. Perform visual QA:
   - no blank pages unless intentional;
   - no clipped tables, figures, legends, equations, or references;
   - no obvious mojibake or missing special characters;
   - fonts and math render correctly;
   - final pages, appendix transitions, and reference pages are intact.
7. Write `submission_qa_report.md` and, if edits were made, `change_log.md`.

## Citation QA

Use local parsing first. Browse or Crossref only when the user asks for true metadata verification or when uncertainty matters.

| Check | Required Action |
| --- | --- |
| Sequential citations | Expand ranges such as `[3-5]` and verify all cited numbers exist. |
| Duplicate references | Compare DOI, title, and normalized author-year strings. |
| Missing metadata | Report incomplete items; do not fabricate. |
| Added references | Insert naturally near supporting claims and then renumber. |
| Existing verified list | If unchanged, compare against the verified baseline instead of re-querying every DOI. |

## Render QA

For Word files, prefer:

1. Copy to an ASCII temporary path if non-ASCII paths break tools.
2. Export DOCX to PDF with LibreOffice or Word automation.
3. Render PDF to PNG pages with Poppler if available.
4. Inspect a contact sheet and key pages.
5. Record page count and checked page ranges.

For LaTeX files, compile twice when references or figures are involved. Treat missing figures, undefined references, overfull boxes affecting layout, or figures floating after references as QA failures.

## Submission Stop Points

Stop and ask the user before:

- entering passwords, captcha, or two-factor authentication;
- filling missing declarations not present in files;
- inventing suggested reviewers;
- changing author order or corresponding author;
- clicking final approve, submit, or confirm submission;
- replacing a source figure with a screenshot when the original source is missing.

## Outputs

Always produce:

- `submission_qa_report.md`;
- a list of checked files and their roles;
- a render status with page count;
- citation/reference status;
- figure/table status;
- unresolved blockers;
- exact path to any edited copy.

Use `references/submission-qa-report.md` for the report template.

## Common Mistakes

- Declaring a DOCX ready after XML checks without rendering the PDF.
- Fixing reference numbers but not checking the reference pages visually.
- Uploading cover letter, highlights, title page, or appendix under the wrong file type.
- Treating a journal-generated PDF as correct without page-by-page review.
- Making broad prose edits during a narrow submission QA task.
