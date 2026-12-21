---
name: Feature request
about: Suggest an improvement or new capability
title: "feat: "
labels: enhancement
assignees: ""
---

## Summary

Provide a one or two sentence overview of the feature you are requesting.

## Problem

What problem does this feature solve? Who would benefit from it, and what is the current pain point or limitation?

## Proposed Solution / Fix

Describe the behavior, user experience, or implementation you would like. Be as specific as possible.

## Scope (if any)

Does this change affect a specific part of the codebase only? Is it a small addition, a new module, or a larger architectural change? Note any known boundaries or constraints.

## Affected Files / Areas to Change

List the files, modules, or components that are likely to be involved. Leave blank if you are unsure.

```
e.g.
src/tools/myTool.ts       — new tool module
src/tools/index.ts        — register the new tool
test/tool-schemas.test.ts — add schema test
```

## Acceptance Criteria

Define what "done" looks like. Each item should be verifiable.

- [ ] 
- [ ] 
- [ ] 

## Labels

The issue labeler workflow reads the YAML block below and applies the labels automatically.
Edit the list to match this issue — add or remove entries as needed.
Available: `enhancement`, `bug`, `documentation`, `good first issue`, `help wanted`, `question`, `infrastructure`

> Single label → keep one entry. Multiple labels → add more `- label-name` lines.

```yaml
labels:
  - enhancement
```

## Tests

Describe what tests should be added or updated to cover this feature. Check off each item once done.

- [ ] Unit test for the new logic / module
- [ ] Schema validation test (if a new tool is added)
- [ ] Edge-case test for invalid or boundary inputs
- [ ] Integration test covering the full flow (if applicable)
- [ ] Existing tests still pass (`pnpm test`)
- [ ] TypeScript check passes (`pnpm typecheck`)

## Alternatives Considered

Describe any alternative approaches or workarounds you considered and why you prefer the proposed solution.

## Additional Context

Add examples, mockups, related issues, or implementation notes if useful.
