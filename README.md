# sf-sdlc-orchestrated

A thin GitHub Copilot workspace for Salesforce work on top of the Kantata SX (`KimbleOne__`)
managed package. It takes an ADO work item to a design, an implementation, a deploy to `intDev`,
and a draft PR.

It has a handful of skills and agents, two MCP servers, and no scripts or hooks. The guardrails are the instructions
plus the VS Code, MCP, and GitHub configuration below.

## Contents

| Path | Purpose |
|---|---|
| `.github/copilot-instructions.md` | Routing, tools, org access, confirmations |
| `.github/skills/` | `fetch-ado-item`, `solution-design`, `development`, `deployment`, `git-workflow`, `create-domain-skill`, `design-loop` (run only by `design-loop`), `development-loop` (run only by `dev-loop`) |
| `.github/agents/` | `designer`, `developer`, `reviewer`, `git-agent`, `design-loop`, `dev-loop`, each with only its tools |
| `.github/skills/user-access/` | Domain skill: permission sets and Permission records. Domain skills are listed in `copilot-instructions.md`. See [Domain skills](#domain-skills) |
| `.github/instructions/` | Package boundaries, Apex rules, Flow rules |
| `.mcp.json` | `ado` (Azure DevOps) and `github` MCP servers, read by the Copilot harness |
| `.vscode/settings.json` | Skills on, read-only commands auto-approved, everything else asks |
| `work-items/` | One folder per work item. See its README |
| `docs/` | Package concept and constraints, filled by the team, and the domain skill template |
| `force-app/`, `manifest/` | Salesforce DX source |

## Flow

```text
designer   show ticket <ID>, suggest a solution   in chat only: no files, no branch
designer   /fetch-ado-item itemId=<ID>    ADO -> work-items/<id>-<slug>/ado-context.md
designer   /solution-design itemId=<ID>   options -> your choice -> design files
reviewer   review the design of <ID>      findings, no edits
developer  implement <ID>                 tasks.md -> force-app/ -> dry run -> your yes -> deploy
reviewer   review the implementation      findings, no edits
git-agent  push and open a draft PR       draft PR through GitHub MCP
```

Or use `design-loop`. Without a chosen option, it gets the options and stops. With one, it writes
the design in a loop:

```text
design-loop  @design-loop fetch and design work item <ID>         snapshot and options in one
                                                                  designer run -> stop
design-loop  @design-loop design work item <ID> with option <N>      the whole design
             @design-loop design AC-4 of work item <ID> with option <N>   only the named ACs
             designer writes -> structure check -> reviewer applies each domain skill's
             Design check -> fix (max 3 attempts) -> report
you          read the design, set Status: accepted
```

For part of a design, rows of other ACs must stay as they were. A change to an accepted design
sets it back to `Status: draft` with a `decisions.md` entry, and you accept it again. AC IDs never
change: a new AC from ADO takes the next free ID, and a removed one stays as `Removed from source`.

`design-loop` never chooses an option, answers a business question, or accepts the design.
Questions only a human can answer end the loop as `OPEN QUESTIONS`. It logs each step in the chat
and in its report, not in a file.

Let `dev-loop` build and validate what you name in a loop:

```text
dev-loop   @dev-loop implement work item <ID>                       the whole accepted design
           @dev-loop implement AC-2 and AC-3 of work item <ID>      part of it, by AC
           @dev-loop deploy ApexClass:Foo, remove Flow:Bar for <ID> named components and removals
           scope table -> developer builds -> diff check -> dry run with RunSpecifiedTests
           -> fix (max 5 attempts) -> reviewer -> dry run with RunLocalTests
           -> report with the validation job ID
developer  quick deploy of that job ID   your yes -> deploy without rerunning tests
git-agent  push and open a draft PR
```

The loop prints the scope it resolved from your request before it builds, and never widens it. A
part of the design that needs a component outside the scope, or an active Flow to remove, ends as
`NEEDS HUMAN`. Removals are validated in the same dry run through
`manifest/<ID>/destructiveChangesPost.xml`.

`dev-loop` never deploys for real. It runs only dry runs, which change nothing in the org, and
logs each step in the chat and in its report, not in a file. Failing tests outside the scope are
reported as blocked, not fixed.

The Copilot harness has no handoff buttons. Each agent ends with the next line to send, such as
`@developer implement the accepted design of work item <ID>`. You check it and send it.

## Domain skills

A domain skill explains how one business area works in our org, such as invoicing or time tracking.
Agents read the matching ones before they answer, suggest, design, build, or review.

```text
designer   @designer create a domain skill for invoicing. Start from <Flows, objects, documents>
             reads the sources -> writes a draft -> asks up to 10 questions
you        answer with someone who knows the process, and give their role
designer   @designer update the invoicing domain skill with these answers: <answers>
you        @designer the invoicing domain skill is correct, confirmed by <role>
```

A skill stays `Status: draft` until a human says it is correct. Agents use a draft only as a lead.
Do not put client data in a skill. When a change affects how the process works, update the skill in
the same pull request.

## Setup

1. Install VS Code, the GitHub Copilot extension, and the Salesforce CLI (`sf`). Your Azure DevOps
   organization must sign in with Microsoft Entra ID: the remote ADO MCP server needs it.
2. Log in to the dev org with the alias `intDev`:

   ```bash
   sf org login web --alias intDev --instance-url https://test.salesforce.com
   ```

3. Set the ADO organization name in your shell profile, not in a file in this repo, and restart
   VS Code so it sees the variable:

   ```bash
   export ADO_ORG=<organization>
   ```

4. Open the folder in VS Code. In Copilot Chat, start a new chat, pick **Copilot** in the Session
   Target control before the first prompt, and trust the folder when asked.
5. Run **Chat: Open Customizations**, select **MCP Servers**, and start `ado` and `github`. Sign in
   when asked (**Authenticate**): Microsoft Entra ID for `ado`, GitHub for `github`.
6. Pick the `designer` agent and run `/fetch-ado-item itemId=<ID>`.

The agents use the Copilot schema (`target: github-copilot`). It does not support `handoffs` or
`argument-hint`, so the agents have neither. The Local harness and `.vscode/mcp.json` are not
used.

## Guardrails

These hold without any script. Keep them in place.

1. **No production login on developer machines.** `sf org list` shows only `intDev` and other
   sandboxes. An agent cannot deploy to an org the CLI cannot reach.
2. **Approval clicks stay on.** `.vscode/settings.json` auto-approves only read-only `git`, `sf`
   reads, and dry runs against `intDev`. A real deploy, data change, or push always asks. Do not
   turn on `chat.tools.global.autoApprove` and do not add `"sf": true`.
3. **MCP tools are not auto-approved.** Each ADO or GitHub MCP call asks in VS Code. Approve reads;
   read any write before you approve it.
4. **Branch protection on `main`.** In GitHub, add a ruleset for `main`: require a pull request with
   one approval, and block force pushes. Then a PR cannot be merged without a second person, even
   through the MCP server.
5. **Tools per agent.** Only `designer` has ADO tools, and only `wit_work_item`. Only
   `git-agent` has GitHub tools. `reviewer`, `design-loop`, and `dev-loop` have no editor. The default Copilot agent still has all
   tools, so prefer the named agents.
6. **Narrow MCP scope.** Both servers are remote (HTTP), so there is nothing to install or pin.
   ADO loads only the work item tools (`X-MCP-Toolsets: wit`) in read-only mode
   (`X-MCP-Readonly: true`), so no agent can change ADO. GitHub loads only the `context`, `repos`,
   and `pull_requests` toolsets.

## Not in v1

- A loop over the whole delivery (deploy, push, PR without a human). `design-loop` and `dev-loop`
  cover design and development only.
- Test Strategist agent, hooks.
- QA test plans, Feature-level delivery, wiki publication.
