# Domain skill template

The structure of a skill that explains one business area, such as invoicing or time tracking.
To create or update one, follow
[create-domain-skill](../.github/skills/create-domain-skill/SKILL.md).

- **Required:** the header, When this applies, How it works, and Where to look.
- **Optional:** every other section. Delete the ones you have nothing for. Never leave a
  placeholder or an empty section.
- **Rule sections** (Design, Design check, Implementation, Review): add one only for concrete
  rules that people confirmed. Most business areas need none.
  [user-access](../.github/skills/user-access/SKILL.md) is an example that needs them.
- A reader must be able to pass or fail each Design check and Review item from the files alone
  ("components.md has a row for X"), not by judgement ("the design is good"). The loops repeat
  until these items pass, so a vague item never settles.

````markdown
---
name: <area>
description: How <area> works in our Kantata SX org - <main topics>. Use for questions, solution ideas, design, implementation, or review involving <everyday business terms> or <main object API names>.
---

# <Area>

- Status: draft
- Owner: <role or team>
- Last confirmed: <date and role, or never>

## When this applies

<The questions and changes this skill is for. Same text as the trigger in the Domain skills table.>

Not for: <a nearby topic, and the skill that covers it, if there is one>

## Terms

| We say | API name | Meaning | Source |
|---|---|---|---|

## How it works

1. <Who or what starts it> -> <what happens> -> <result>. Source: <source>

<Statuses, exceptions, and manual steps, each with its source. Say what is metadata and what is
data.>

## Business rules

- <Rule>. Why: <reason>. Source: <source>

## Where to look

- `<Type:FullName>`: <its role in the process, not a copy of its logic>. Source: <source>

## Watch out

- <What breaks, and when>. Source: <source>

## Connected areas

- <Area or skill name>: <what passes between the two areas>. Source: <source>

## Unknown

- [UNVERIFIED] <question>. Owner: <role or team>

## Design

<What the designer must decide, and the file and rows where it goes.>

## Design check

Checked in the design files. A failed item is `blocking`.

1. <A rule the design files must pass.>

## Implementation

<Rules for building in this area. They must also work when there is no design. Data that a human
creates after deploy is a manual step in the report, and a `manual:` entry in
`acceptance-trace.md` if that file is used. It is never a stop.>

## Review

- <A rule the implementation must pass, and whether a failure is `blocking`.>
````
