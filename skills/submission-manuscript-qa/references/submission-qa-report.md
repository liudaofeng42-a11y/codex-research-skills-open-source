# Submission QA Report Reference

## Report Structure

1. Scope and files checked.
2. File-role mapping.
3. Manuscript structure QA.
4. Citation and reference QA.
5. Figure and table QA.
6. Render and visual QA.
7. Font, equation, and special-character QA.
8. Submission-system readiness.
9. Edits made, if any.
10. Blockers and required user confirmations.

## File-Role Table

Include columns:

- `role`
- `path`
- `exists`
- `opened_or_parsed`
- `rendered`
- `status`
- `notes`

## Final Status Values

- `ready_for_user_review`: no blocking QA issue found, but user must still approve.
- `not_ready`: specific issues must be fixed.
- `blocked`: required input, login, source file, or user confirmation is missing.
- `submitted`: use only if the user explicitly confirmed final submission and it was completed.
