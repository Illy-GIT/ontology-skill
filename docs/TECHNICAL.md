<div align="center">

# Technical README

**How ontology-skill works: the interview, the vocabulary, the `ONTOLOGY.md` schema and the Graphify alignment.**

[Back to the main README](../README.md) · [The skill itself](../ontology-skill/SKILL.md)

</div>

---

This page is for people who want to review, adapt or extend the skill. The skill is a single file, `ontology-skill/SKILL.md`, and that file is the source of truth. Where this page and the file disagree, the file is right.

## Contents

1. [Design decisions](#1-design-decisions)
2. [Run modes](#2-run-modes)
3. [The interview](#3-the-interview)
4. [Vocabulary](#4-vocabulary)
5. [`ONTOLOGY.md` schema](#5-ontologymd-schema)
6. [Scaffolding](#6-scaffolding)
7. [The `CLAUDE.md` rule](#7-the-claudemd-rule)
8. [Graphify alignment](#8-graphify-alignment)
9. [Extending the skill](#9-extending-the-skill)
10. [Known limits](#10-known-limits)

## 1. Design decisions

| Decision | Why |
|---|---|
| The spec is written before the code | A spec written afterwards describes what happened. One written first constrains what gets built, and the agent never has to rediscover the structure. |
| The agent asks; it does not infer | A guessed type or relationship looks the same on the page as a decided one. Every later task trusts it. So any call the agent is not confident about becomes a question. |
| One fixed vocabulary across projects | An agent, or a person, moving between codebases reads the same types and verbs each time. |
| Ontology first, enforced | If the agent may build first and document later, the spec drifts and stops being a reliable map. |
| Two readers, two views | Agents read the tables. The person reads the area map. |
| Markdown only, no tooling | Nothing to install, nothing to break, and the whole skill can be read in a few minutes before trusting it. |

## 2. Run modes

```mermaid
flowchart TD
  S[Skill starts] --> Q{ONTOLOGY.md<br/>in repo root?}
  Q -- No --> C{Full or quick?}
  C -- Full --> F[Full run:<br/>all ten stages]
  C -- Quick --> K[Quick mode:<br/>stages 1-5, 7, 10]
  K --> O
  Q -- Yes --> A[Amendment run:<br/>interview on the change only]
  F --> O[Write spec, scaffolding, rule]
  A --> U[Update spec, area map,<br/>scaffolding, change log]
```

Quick mode marks Domain links, Naming and layout, and Build notes as `Deferred`. An amendment run offers to fill them in.

## 3. The interview

### Rules

| Rule | Effect |
|---|---|
| One question per message | Each answer gets a follow-up if it needs one. |
| Never guess | A 50/50 call is always a question. No filling gaps with what is typical. |
| Start from what exists | The prompt, any brief and any repo files are read first. Answered questions are not re-asked. |
| Offer options | Two to four concrete choices with a recommendation. The user can answer differently. |
| Go to the detail | Each piece ends with a name, type, single responsibility, area and path. |
| Surface contradictions | A conflicting answer is pointed out and resolved. |
| Reflect back | One line on what was understood, before the next question. |
| Write nothing until sign-off | No files are created during the interview. |

### Stages

| # | Stage | Produces |
|---|---|---|
| 1 | Project and boundary | Purpose, users, external systems |
| 2 | Stack | Language, framework, runtime, hosting, storage |
| 3 | Pieces | Every node: name, type, responsibility, path |
| 4 | Areas | Three to eight titled groups; each node in exactly one |
| 5 | Relationships | Verb and direction for every connected pair |
| 6 | Domain links | Entity to store, owner, endpoints and jobs |
| 7 | Rules | Forbidden dependencies, layering |
| 8 | Naming and layout | Conventions shared by spec and code |
| 9 | Build approach | Build order, deferrals, placeholders |
| 10 | Read-back and sign-off | Full draft and validation summary shown; open list emptied; approval |

## 4. Vocabulary

### Core types

| Type | Meaning |
|---|---|
| `System` | The whole application; the root node |
| `Service` | A separately running or deployable unit |
| `Module` | A unit of code inside a service with one responsibility |
| `Interface` | A UI surface: page, screen, CLI command |
| `Endpoint` | An entry point other code calls: API route, RPC, webhook |
| `DataStore` | A database, table group, bucket, cache or file store |
| `Entity` | A domain thing the system handles |
| `Job` | Scheduled or background work |
| `Event` | A message, queue or topic |
| `ExternalSystem` | Anything outside the repo the system depends on |
| `Config` | Settings, secrets and environment |

### Relationship verbs

Every relationship is directed: `From verb To`.

| Verb | Source | Meaning |
|---|---|---|
| `calls` | Graphify | Invokes at run time |
| `imports` | Graphify | Imports code from |
| `inherits` | Graphify | Extends a type |
| `uses` | Graphify | Uses without a more specific verb applying |
| `references` | Graphify | Mentions or points to |
| `contains` | This skill | Parent holds child |
| `depends_on` | This skill | Cannot work without |
| `exposes` | This skill | Makes an Endpoint or Interface available |
| `reads` | This skill | Reads from a DataStore or Config |
| `writes` | This skill | Writes to a DataStore |
| `owns` | This skill | Single source of truth for an Entity or DataStore |
| `publishes` | This skill | Emits an Event |
| `consumes` | This skill | Reacts to an Event |
| `triggers` | This skill | Starts a Job or another piece |

### Mapping rule

```mermaid
flowchart TD
  X[Something the user describes] --> M{Fits a core<br/>type or verb?}
  M -- One --> U[Use it]
  M -- Two or more --> K[Ask which]
  M -- None --> P[Propose an extension<br/>with a one-line definition]
  P --> Y{User approves?}
  Y -- Yes --> E[Record under Extensions<br/>with the approval date]
  Y -- No --> K
```

## 5. `ONTOLOGY.md` schema

Sections, in order. Other files refer to sections by name, not number.

| Section | Contents |
|---|---|
| Area map | Mermaid `flowchart` with one titled `subgraph` per area, plus an area table |
| Purpose and boundary | What the system is for and what is outside it |
| Stack | Language, framework, runtime, hosting, storage |
| Vocabulary | Types and verbs in use, with an Extensions subsection |
| Nodes | `ID`, `Name`, `Type`, `Area`, `Responsibility`, `Path`, `Status` |
| Relationships | `From`, `Verb`, `To`, `Note` |
| Domain links | `Entity`, `Stored in`, `Owned by`, `Touched by` |
| Rules | Numbered constraints |
| Where to go | `To work on`, `Area`, `Go to`, `Then follow` |
| Naming and layout | Conventions |
| Build notes | Order, deferrals, placeholders |
| Change log | `Date`, `Change`, `Approved by` |

Field notes:

- `ID` is a short stable handle with a type prefix, for example `mod-orders`, `store-main`, `ep-create-order`.
- `Name` is the exact identifier or folder name used in code.
- `Status` is `placeholder`, `in progress` or `built`.

### Checks before the file is written

The skill instructs the agent to confirm all of these. They are instructions to the agent, not an automated validator.

- Every node has a unique ID, a type from the vocabulary, exactly one area, one responsibility and a path.
- Every relationship refers to IDs that exist in Nodes.
- Every node appears in at least one relationship.
- Every Entity has a row in Domain links.
- Every area in the map has a table row and at least one node.
- No open questions remain.

Before sign-off the agent shows a validation summary: node and relationship counts, orphaned nodes, references to missing IDs and entities without domain links. Dates are written as YYYY-MM-DD.

## 6. Scaffolding

For each row in Nodes, the agent creates the folder in `Path` and, if it has no code yet, one placeholder file suited to the stack. The file holds a header comment and nothing else:

```
# NOTE: ontology node mod-orders (Module, area: Orders). Owns Order creation and status. See ONTOLOGY.md.
```

The `NOTE:` prefix is deliberate; see [Graphify alignment](#8-graphify-alignment). Existing files are never overwritten: the agent lists conflicts and asks.

## 7. The `CLAUDE.md` rule

The skill appends a block headed `## Ontology rule (binding)`. If a block with that heading exists, it is replaced. The block has three parts:

| Part | What it requires |
|---|---|
| Navigation | Read `ONTOLOGY.md` first. Then query the Graphify graph if `graphify-out/` exists. Search broadly only as a last resort, and say so, because that means the ontology has a gap. |
| Telling the user where you are | Name the area being worked in, using the titles from the area map. |
| Changes | No architectural piece or area is added, renamed, moved or removed until `ONTOLOGY.md` is changed first, through an amendment run, with the user's approval. Only vocabulary types and verbs. Code names match the `Name` column. |

If code and spec disagree, the agent stops and reports it.

The exact text is in [`SKILL.md`](../ontology-skill/SKILL.md). The wording avoids Claude-specific terms so it can be copied into another tool's rules file.

## 8. Graphify alignment

The facts about Graphify below come from the [Graphify README](https://github.com/Graphify-Labs/graphify) as read in December 2026. They have not been verified by building a graph as part of this project.

| Point of contact | What the skill does |
|---|---|
| Relationship names | Reuses `calls`, `imports`, `inherits`, `uses` and `references`, so the spec and the graph use the same words for the same edges. |
| Node names | Requires `Name` in the spec to match the identifier in code, so a lookup by ontology name finds the graph node. |
| Rationale comments | Graphify's README says `NOTE:` and `WHY:` comments become nodes linked to code. Placeholder headers use `NOTE:` to tie each file to its ontology ID. |
| Document ingestion | `ONTOLOGY.md` is a Markdown file in the repo, so Graphify's semantic pass over documents picks it up with everything else. |
| Queries | The rule points the agent at `graphify query`, `graphify explain` and `graphify path`. |
| Community labels | After a graph is built, the skill has the agent name Graphify's communities after the ontology's areas (`graphify label`), and report any community that does not line up with an area. |
| Refresh | After an approved change, the rule calls for `graphify update .`. |

A mismatch between Graphify's communities and the ontology's areas is useful: it means either the names differ or the code has drifted from the spec.

The install is pinned to `graphifyy==0.9.134` (double y; other `graphify*` packages are not affiliated). Its command list was checked against `graphify --help`; no graph was built.

The skill does not install Graphify, install hooks or build a graph without the user's agreement, and it defers to `graphify --help` in the installed version because commands change.

## 9. Extending the skill

| To change | Edit in `SKILL.md` |
|---|---|
| The core types or verbs | The Vocabulary tables. Keep the Graphify verbs as they are. |
| What the interview covers | The Interview stages list. Add a stage or extend one. |
| What the spec contains | The `ONTOLOGY.md` template and the checks list below it. Keep them in step. |
| What the agent is held to | The `CLAUDE.md` rule block. |
| Support for another coding tool | Add that tool's rules file alongside `CLAUDE.md` in the rule section. |

When you change what the skill asks or writes, add an entry to [`CHANGELOG.md`](../CHANGELOG.md).

## 10. Known limits

- **No automated validation.** The checks in section 5 are carried out by the agent following instructions. Nothing parses `ONTOLOGY.md`.
- **Enforcement is by instruction.** The `CLAUDE.md` rule is followed by the agent, not enforced by a hook. Graphify's strict mode can add hook-level enforcement of graph use, separately.
- **Tested lightly.** As of 0.1.1 the interview has not been tried across a range of real projects, and the existing-codebase path is untested.
- **Mermaid area maps get crowded.** Past roughly eight areas or a few dozen nodes, the diagram is hard to read. The skill tells the agent to drop node-level arrows first.
- **Graphify community naming.** In 0.9.134, `graphify label` has a configured LLM backend choose the names, and its help shows no option to supply them. Matching communities to area titles may not work through that command.
- **Graphify label display.** How community labels appear on the `graph.html` canvas has not been confirmed. The area map in `ONTOLOGY.md` is the view the skill guarantees.
