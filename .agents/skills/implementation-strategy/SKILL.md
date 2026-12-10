---
name: implementation-strategy
description: Choose scope, compatibility requirements, and approach before changing runtime behavior, public APIs, or configuration.
---

# Implementation strategy

Read the request, project instructions, and relevant implementation and tests.
Before editing, briefly state in the working notes or conversation:

- The required behavior and any material unresolved question.
- Existing supported behavior or interfaces that must remain compatible.
- The existing implementation to reuse and the smallest coherent change.
- Tests needed to demonstrate the behavior and preserve compatibility.

Resolve material behavior or scope ambiguities with the user. Routine changes
need no separate strategy document or approval step. Follow existing project
patterns; introduce compatibility handling only when an actual supported
interface requires it. Revisit the approach if the requested behavior or
compatibility requirements change during implementation.

Output: a concise approach, followed by the authorized implementation.
