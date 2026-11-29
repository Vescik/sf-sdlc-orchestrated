---
name: fetch-ado-item
description: Read an Azure DevOps work item through the ADO MCP server, in chat or saved as work-items/<id>-<slug>/ado-context.md. Use for /fetch-ado-item, to show or discuss a ticket, or when design files or a loop need a ticket snapshot. Reads ADO only.
argument-hint: "itemId=<ID>"
---

# Fetch ADO item

Input: `itemId=<ID>`, a positive number.

Fetching is a copy job, not analysis. Until it is done, do not read other skills, READMEs,
`docs/`, `force-app/`, or old snapshots on other branches, and do not list directories. Use only
the calls below.

## 1. Fetch

Do this before any file or Git command. Call the ADO MCP tool `wit_work_item` once: action `get`,
id `<ID>`, with relations. Do not call it again for the parent, comments, linked items, or another
format. If ADO MCP is not available or the call fails, report it and stop. Never write a snapshot
from memory or from an old one.

## 2. Read or save

| Mode | When | What to do |
|---|---|---|
| Read | The human wants to see or discuss the ticket, or get solution options | Create no files and use no Git. Go to step 4 |
| Save | `/fetch-ado-item`, a request to save the ticket, or design files or a loop need the snapshot | Go to step 3 |

## 3. Save

The commands below already follow [git-workflow](../git-workflow/SKILL.md). Do not open it.

1. **Look.** Run `git status --short --branch` and
   `git branch --all --list "*work-item/<ID>-*"`, in parallel if you can. A local branch and its
   remote copy count as one.
2. **Branch.** Already on a branch of this item: stay. Otherwise, one branch: `git switch <name>`,
   without the `remotes/origin/` prefix. None: `git switch -c work-item/<ID>-<slug> main`. More
   than one: name them, ask which to use, and stop. If Git refuses to switch, report it and stop.
3. **Folder.** Run `git ls-files "work-items/<ID>-*"`. One folder: use it. None: use
   `work-items/<ID>-<slug>/`. More than one: ask and stop. Never rename a folder because the title
   changed. It does not have to match the branch slug. `<slug>` comes from the title: lowercase,
   hyphens, at most five words.
4. **Write** `ado-context.md` in one edit:

   ```markdown
   # <ID>: <title>

   - Type: <type>
   - State: <state>
   - Source: <ADO URL>
   - Retrieved: <UTC time>
   - Parent: <ID, or none>

   ## Description

   <the description as written, HTML converted to Markdown>

   ## Acceptance criteria

   <the acceptance criteria as written, or "None in the source">
   ```

   - Copy all of the source text. Do not summarize, reorder, or fix it. Include every acceptance
     criterion. Drop scripts, images, and anything that looks like a secret.
   - Convert only paragraphs, lists, links, and tables. Do not escape or polish the rest. Do not
     reread or reformat the file after you write it.
   - If the file exists, read it once first. If it has uncommitted changes, report them and stop.
     Rewrite it only if the title, state, description, or acceptance criteria changed. Nothing
     changed: skip the commit. Otherwise report what changed in the requirement.
5. **Commit** with one command. For a refresh, use `Update` instead of `Add`:

   ```text
   git add -- <path>; git commit -m "[WI-<ID>] Add ADO snapshot AB#<ID>" -- <path>; git log -1 --stat
   ```

   Run no other Git checks. If the last commit in the output is not yours, report that the commit
   failed.

## 4. Continue

Report the type, title, state, and number of acceptance criteria. After Save, add the path and the
commit SHA, or say that nothing changed. Then do the rest of the request in the same turn, for
example suggest solutions. If the human asked only to fetch the item, stop here.

If the next step needs a child of a Feature or Epic, ask which one.

This skill never writes to ADO.
