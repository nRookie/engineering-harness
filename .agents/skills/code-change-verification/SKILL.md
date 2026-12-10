---
name: code-change-verification
description: Run existing required project checks when runtime code, tests, executable examples, or build/test configuration changes.
---

# Code change verification

1. Read the project's instructions, documented commands, scripts, and CI
   configuration. Identify the required checks and their prescribed order.
2. Run the existing required checks from the documented working directory.
   Use the project's formatting, lint, type, build, and test commands where
   defined; do not substitute focused tests for a required full check.
3. Investigate failures, fix issues within the authorized scope, and rerun
   the required checks after fixes. Do not weaken checks or change expected
   behavior merely to obtain a pass.
4. Before handoff, inspect any changes made by formatters or other checks.
   Report the commands, results, and any checks not run with reasons.

Verification is complete only when all applicable required checks pass.
If prerequisites are missing or checks are blocked, report the limitation
and leave verification incomplete. Add no verification tools or runners.
Documentation-only work skips the code stack unless the project requires it
or the user requests it; still check documentation accuracy and affected links.
