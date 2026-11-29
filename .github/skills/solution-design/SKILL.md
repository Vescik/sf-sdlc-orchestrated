---
name: solution-design
description: Design a change - analyse the requirement, propose options, wait for the human choice, then write the design files in the work item. Use for a new design, or when a change adds an object or integration, touches a package-owned definition, or changes the meaning of an acceptance criterion. Not for implementing.
argument-hint: "itemId=<ID>, or a written requirement"
---

# Solution design

Design answers what and why before code. Input: an ADO work item or a written requirement.

## 1. Context

- ADO item: read `ado-context.md`. If it is missing, use
  [fetch-ado-item](../fetch-ado-item/SKILL.md) and continue: Read mode for options only, Save mode
  before you write design files. The ticket's acceptance criteria drive the design. Do not fetch
  the ticket again if this run already did, unless you now need to save it.
- Written requirement: label it human-provided. Do not create `ado-context.md`.
- Feature or Epic: ask for the child item to design.
- Before you write files, be on the work item's branch ([git-workflow](../git-workflow/SKILL.md)).
  Options alone need no branch.

## 2. Options, then wait

First read the matching domain skills (Domain skills in `.github/copilot-instructions.md`), so the
options fit how the process works. Then read `docs/package-concept.md`,
`docs/package-constraints.md`, and the related source in `force-app/`. Present two or three
options (one if there is no real choice, and say why):
approach, components, risks including package impact, and facts still to confirm. Recommend one.
Ask at most three business questions. Stop for the choice.

If the request already names the approach, continue. If the human says "whatever you think", take
the recommendation and mark it `[unconfirmed]`.

A request for part of an existing design names ACs (`AC-4`, or "the new ACs"). Then the options
cover only those ACs, and the rest of the design stays as it is.

## 3. Confirm facts

If the chosen option affects another area, read its domain skill too. Apply the Design section of
each matching skill, and write the design so that its Design check passes, when it has them.
List the questions the chosen option depends on. Read only what answers them: `force-app/` first,
the org only for what it does not show. Mark an open one `[UNVERIFIED]`. If the option cannot
work, report why and revise. Never switch silently.

## 4. Write

Four files in `work-items/<id>-<slug>/`. Each starts with a title and this header:

```markdown
- Work item ID: <ID>
- Design files: [Overview](overview.md) [Components](components.md) [Flows](flows.md) [AC coverage](ac-coverage.md)
```

| File | Content |
|---|---|
| `overview.md` | In order: `Status:` (draft, accepted, superseded); proposed solution (at most 8 bullets); open questions with owners; scope; options and decisions; package impact; verification and rollback; requirement baseline; evidence and limits |
| `components.md` | One component table, per [design-details](references/design-details.md) |
| `flows.md` | Interactions, errors, transaction and async boundaries. One sentence if none |
| `ac-coverage.md` | The coverage table below |

```markdown
| Criterion | Planned behavior / components | Planned verification | Unresolved gap | Status |
|---|---|---|---|---|
```

- Every source AC has at least one row, in source order, without rewriting its meaning. Without
  formal ACs, call them human-provided.
- **AC IDs.** A new design labels the rows `AC-1`, `AC-2`, in source order. An ID never changes
  and is never reused: an AC added to the source later takes the next free ID (`AC-5`) at its
  place in source order, and an AC removed from the source keeps its row with status
  `Removed from source`.
- Status: `Covered` (solution and verification named), `Explicit no-change` (with reason),
  `Removed from source` (with the date of the `ado-context.md` refresh), `Open`.
- Package impact names each touched `KimbleOne__` component with its evidence, or says "no package
  impact". No change to a package-owned definition rests on an assumption.
- Requirement baseline for ADO work: path to `ado-context.md`, source link, retrieval time.
- State each fact once. Keep it short.

**Changing part of a design.** Change only the rows of the ACs in the request, and the parts of
`flows.md` and `overview.md` they need. Leave every other row as it is. A component that an AC
outside the request also uses: ask before you change it. If the design was `accepted`, set
`Status: draft` and add a `decisions.md` entry: which ACs changed, why, and what it affects. A
human accepts the design again.

Commit the design with [git-workflow](../git-workflow/SKILL.md).

## 5. Report

The solution in three to five bullets, open questions, links to the files, and what was not
verified. A design is accepted when a human sets `Status: accepted` or asks for its
implementation.
