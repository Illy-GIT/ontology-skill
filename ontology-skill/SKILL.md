---
name: ontology-skill
description: Use at the start of a new codebase (or when its architecture changes) to interview the user one question at a time and produce ONTOLOGY.md with a labeled area map, matching scaffolding, and a CLAUDE.md rule, aligned to Graphify.
---

# Ontology skill

Run this before production starts on a codebase. It interviews the user about the project, decides the architectural types and relationships, and writes them down so that any agent working in the repo knows where things are and how they connect without searching.

It produces three things, in this order, and only after the user signs off:

1. `ONTOLOGY.md` at the repo root: the spec, opening with a labeled area map the user can read at a glance.
2. Scaffolding: the folders and placeholder files the spec names.
3. A rule in `CLAUDE.md` that makes the spec binding.

The spec is written so that Graphify (the knowledge-graph tool, CLI `graphify`) can ingest it alongside the code. Names in the spec must match names in the code exactly, so the graph and the spec describe the same nodes.

Two readers matter. The detailed tables are for agents. The area map and area names are for the user, who wants to see roughly what lives where and where agents are working without zooming into individual nodes.

## Which mode

- No `ONTOLOGY.md` in the repo: **new run**. Your first question is which the user wants: a **full run** (all ten stages) or **quick mode** (stages 1 to 5, 7 and 10).
- `ONTOLOGY.md` exists: **amendment run**. Read it, ask what is changing, interview only on the change, then update the spec, area map, scaffolding and change log. Do not re-ask settled questions. If any section is marked Deferred, say so and offer to fill it in.

### Quick mode

- Run stages 1 to 5, then 7, then 10. Rules stay in because they record what must never happen.
- Skip stages 6, 8 and 9. In Domain links, Naming and layout, and Build notes, write only `Deferred (quick mode, YYYY-MM-DD)`, using today's date.
- Names and paths are still settled in stage 3.
- Deferred means unknown. Do not fill a deferred section with guesses.

## Interview rules

These are the point of the skill. Follow them exactly.

- **One question per message.** Never stack questions. Wait for the answer.
- **Never guess.** If you are less than confident about anything that would end up in the spec (a type, a name, a direction of a relationship, a folder path, which area a piece belongs to), ask. A 50/50 call is always a question. Do not fill gaps with what is typical for this kind of project.
- **Start from what you already have.** Read the user's prompt, any brief, and any files already in the repo first. Do not ask what has been answered. Do ask about anything those sources leave vague.
- **Offer options.** Where the likely answers can be listed, give two to four concrete options and say which you would pick and why. The user can always answer differently.
- **Go down to the detail.** A vague answer ("some kind of backend") gets a follow-up. Keep going until each piece has a name, a type, a single responsibility, an area and a location.
- **Handle contradictions out loud.** If an answer conflicts with an earlier one, say so and ask which stands.
- **Reflect back briefly.** Before each new question, state in one line what you took from the last answer, so misunderstandings surface early.
- **Write nothing until sign-off.** No files are created during the interview.

## Interview stages

Work through these in order. Each stage is as many questions as it takes.

1. **Project and boundary.** What the system is for, who or what uses it, what is outside it (external systems, third-party APIs, other codebases).
2. **Stack.** Language, framework, runtime, hosting, data storage. Needed for file names and folder conventions in the scaffolding.
3. **Pieces.** Walk the core types below one at a time: does this project have any of these? For each yes, get every instance: name, single responsibility, where it lives in the repo.
4. **Areas.** Group the pieces into a small number of areas (aim for three to eight). Each area gets a short plain-language title the user would say out loud ("Payments", "Login and accounts", "Background jobs") and one line on what lives there. Propose a grouping, then ask the user to confirm or rename each area. Every piece belongs to exactly one area.
5. **Relationships.** For each piece, ask what it talks to and what talks to it. Pin down the verb and the direction for every pair. Ask explicitly about pairs that look like they should connect but were not mentioned.
6. **Domain links.** What real-world things the system handles (Customer, Order, and so on). For each: where it is stored, which piece owns it, which endpoints or jobs touch it.
7. **Rules.** What must never happen (for example, UI never talks to the data store directly), layering, what is allowed to depend on what.
8. **Naming and layout.** Naming conventions for folders, files and identifiers, so the spec and the code use the same words.
9. **How the user wants it built.** Anything about implementation approach that affects structure: build order, what is deferred, what is a placeholder for now.
10. **Read-back and sign-off.** Present the full draft ontology in the conversation, area map first. Show the validation summary (below). List anything still open and resolve each item by asking. Only when the open list is empty, ask for sign-off.

## Vocabulary

Every project uses the same core vocabulary so all the user's codebases read the same way.

### Core types

| Type | Meaning |
|---|---|
| System | The whole application; the root node |
| Service | A separately running or deployable unit |
| Module | A unit of code inside a service with one responsibility |
| Interface | A UI surface: page, screen, CLI command |
| Endpoint | An entry point other code calls: API route, RPC, webhook |
| DataStore | A database, table group, bucket, cache or file store |
| Entity | A domain thing the system handles (Customer, Order) |
| Job | Scheduled or background work |
| Event | A message, queue or topic that pieces publish or consume |
| ExternalSystem | Anything outside the repo that the system depends on |
| Config | Settings, secrets and environment that pieces read |

### Core relationships

Where Graphify already has a name for a relationship, use Graphify's name so the spec and the graph agree: `calls`, `imports`, `inherits`, `uses`, `references`.

Architecture-level relationships this skill adds:

| Verb | Meaning |
|---|---|
| contains | Parent holds child (System contains Service, Service contains Module) |
| depends_on | Cannot work without the other piece |
| exposes | Makes an Endpoint or Interface available |
| reads | Reads from a DataStore or Config |
| writes | Writes to a DataStore |
| owns | Is the single source of truth for an Entity or DataStore |
| publishes | Emits an Event |
| consumes | Reacts to an Event |
| triggers | Starts a Job or another piece |

Every relationship has a direction: `From verb To`.

### Mapping rule

1. Try strictly to map everything the user describes onto a core type and a core relationship.
2. If it fits one, use it. If it could fit two, ask which.
3. Only if it fits none, propose a project-specific type or verb, with a one-line definition, and ask the user to approve it. Approved additions go in the Extensions section of the spec. Never add one silently.

## ONTOLOGY.md template

Write the file with exactly these sections. Write all dates as YYYY-MM-DD. Fill every field, except in sections deferred by quick mode; if a field cannot be filled, that is an open question to ask, not a blank to leave.

````markdown
# Ontology: <project name>

Status: signed off <YYYY-MM-DD> | Version: <n>

## Area map
The at-a-glance view. One titled box per area, the pieces inside it, and only the main connections between areas.

```mermaid
flowchart LR
  subgraph payments["Payments: taking and recording money"]
    mod-billing[Billing]
    job-invoice[Invoice job]
  end
  subgraph accounts["Login and accounts: who the user is"]
    mod-auth[Auth]
  end
  accounts -->|depends_on| payments
```

| Area | What lives here | Folder(s) |
|---|---|---|
| Payments | Taking and recording money | services/api/billing/ |

## Purpose and boundary
What the system is for, who uses it, what is outside it.

## Stack
Language, framework, runtime, hosting, storage.

## Vocabulary
Core types and relationships in use for this project (copied from the skill, unused ones removed).

### Extensions
Project-specific types and verbs, each with definition and the date the user approved it.

## Nodes
One entry per piece.

| ID | Name | Type | Area | Responsibility (one sentence) | Path | Status |
|---|---|---|---|---|---|---|
| svc-api | ApiService | Service | Core API | Serves all HTTP requests | services/api/ | placeholder |

Name is the exact identifier or folder name used in code. Status is placeholder, in progress or built.

## Relationships
| From | Verb | To | Note |
|---|---|---|---|
| svc-api | writes | store-main | Orders and customers only |

## Domain links
| Entity | Stored in | Owned by | Touched by |
|---|---|---|---|
| Order | store-main.orders | mod-orders | ep-create-order, job-invoice |

## Rules
Numbered constraints. What may not depend on what, what must go through what.

## Where to go
Task-to-location index, so an agent goes straight there.

| To work on | Area | Go to | Then follow |
|---|---|---|---|
| Order creation | Orders | mod-orders (services/api/orders/) | ep-create-order, store-main |

## Naming and layout
Conventions for folders, files, identifiers.

## Build notes
Build order, what is deferred, known placeholders.

## Change log
| Date | Change | Approved by |
|---|---|---|
````

Area map guidance:

- Area titles are the user's own words, followed by a few words on what lives there. No jargon the user did not use.
- Show every node inside its area, but draw only area-to-area arrows and the handful of node-level arrows that matter most. The full detail lives in the Relationships table. If the map gets crowded, drop node-level arrows first.
- Keep it in step with the tables. Any change to nodes or areas updates the map in the same edit.

Checks before writing the file:

- Every node has a unique ID, a type from the vocabulary, exactly one area, one responsibility and a path.
- Every relationship points at IDs that exist in the Nodes table.
- Every node appears in at least one relationship. An unconnected node is a question for the user.
- Every Entity has a row in Domain links (not checked while Domain links is deferred).
- Every area in the map has a row in the area table and at least one node.
- No open questions remain.

### Validation summary

Before asking for sign-off, count from the draft itself and show the user:

```
Nodes: <n>
Relationships: <n>
Orphaned nodes: <n> (<IDs>)
Relationships pointing at missing IDs: <n> (<rows>)
Entities without domain links: <n> (<IDs>), or "deferred"
```

Resolve every orphan, missing ID and unlinked entity with the user, then show the summary again.

## Scaffolding

After `ONTOLOGY.md` is written:

- Create every folder named in the Path column.
- In each folder that has no code yet, create one placeholder file appropriate to the stack (for example `README.md`, or the module's entry file) containing only a header comment. No implementation code.
- The header comment names the ontology ID, type, area and responsibility, and uses a `NOTE:` line in the language's comment syntax, because Graphify turns `NOTE:` and `WHY:` comments into graph nodes linked to the code:

```
# NOTE: ontology node mod-orders (Module, area: Orders). Owns Order creation and status. See ONTOLOGY.md.
```

- Use the exact names from the spec for folders and identifiers.
- Do not add a placeholder to a folder that already has code. Ask whether that node's Status is `in progress` or `built`, and list the skipped folders when you finish.
- If the repo already has files, do not overwrite them. Show the user what would conflict and ask.

## CLAUDE.md rule

Append this block to `CLAUDE.md` at the repo root (create the file if it does not exist; if a block with the same heading exists, replace it). The wording is tool-neutral so it can be copied into another assistant's rules file later.

```markdown
## Ontology rule (binding)

`ONTOLOGY.md` is the map of this codebase. It is always enforced.

**Navigation**
1. Before reading or searching code, read `ONTOLOGY.md`. Use its "Where to go" and "Relationships" sections to find the right location.
2. If `graphify-out/` exists, use the graph next: `graphify query "<question>"`, `graphify explain "<name>"`, `graphify path "<A>" "<B>"`. Look nodes up by the names in `ONTOLOGY.md`.
3. Search or read files broadly only when steps 1 and 2 did not answer the question, and say so when that happens, because it means the ontology has a gap.

**Telling the user where you are**
4. When starting work, name the area you are working in using the area titles from the "Area map" (for example: "Working in Payments"). If the work crosses areas, name each one.

**Changes**
5. Do not add, rename, move or remove an architectural piece (anything that would be a row in "Nodes" or "Relationships") or an area until `ONTOLOGY.md` has been changed first.
6. Changing `ONTOLOGY.md` requires the user's approval. Run the ontology skill in amendment mode: ask about the change one question at a time, never guess, then update the spec, the area map and the change log.
7. A section marked Deferred is unknown. If a task depends on it, ask the user; do not assume.
8. Use only the types and relationship verbs in the "Vocabulary" section. New ones need the user's approval and go under Extensions.
9. Names in code must match the Name column exactly.
10. After an approved change, update the placeholder or code to match, set the node's Status, and refresh the graph with `graphify update .` if Graphify is set up.

If the code and `ONTOLOGY.md` ever disagree, stop and tell the user. Do not silently pick one.
```

## Graphify setup

Check whether Graphify is available (`graphify --help`). Commands change between versions, so trust the installed version's help over this file.

- If it is not installed, tell the user and ask before installing. The package name is `graphifyy`, with a double y on purpose; other `graphify*` packages on PyPI are not affiliated, so do not "correct" it. The command is `graphify`. The usual steps are `uv tool install graphifyy==0.9.134` (the version whose command list was checked), then `graphify install --project` in the repo (add `--strict` if the user wants graph use enforced by hooks).
- A graph of an empty scaffold is of little use. Tell the user to build it once real code exists by running `/graphify .` in Claude Code, and offer `graphify hook install` so it rebuilds on commit.
- **Make the graph readable for the user.** Graphify groups nodes into communities and gives each a label, shown in `graph.html`. After a graph is built, compare the communities with the areas in `ONTOLOGY.md` and name each community with the matching area title, using the installed version's labeling command (see `graphify --help`). If a community does not line up with any area, or one area is split across several, tell the user: that is either a naming mismatch to fix or a sign the code has drifted from the ontology.
- Do not promise how labels appear on the graph canvas; check `graph.html` in the installed version. The area map in `ONTOLOGY.md` is the guaranteed at-a-glance view.
- Do not run installs, hooks or builds without the user's yes.

## Finish

Tell the user, briefly: where `ONTOLOGY.md` is, the areas by title, how many nodes and relationships it holds, any sections deferred, what was scaffolded and which folders were skipped, that the rule is in `CLAUDE.md`, any extensions they approved, and the Graphify step that is still theirs to run. Do not recap the interview.
