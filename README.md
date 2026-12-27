<div align="center">

# ontology-skill

**A Claude Code skill that interviews you before you write any code, then writes the map your coding agent works from.**

![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-d97757)
![Version 0.1.1](https://img.shields.io/badge/version-0.1.1-blue)
![Works with Graphify](https://img.shields.io/badge/works%20with-Graphify-2ea44f)
![MIT license](https://img.shields.io/badge/license-MIT-lightgrey)

[Install](#install) · [Use](#use) · [What you get](#what-you-get) · [Technical README](docs/TECHNICAL.md) · [Security](SECURITY.md)

</div>

---

## Why

A coding agent starts most tasks by searching the repo to work out where things are and how they connect. This skill settles that before the first line of code exists. It asks you about the project, one question at a time, and writes the answers down as a spec the agent must follow.

```mermaid
flowchart LR
  A[You describe<br/>the project] --> B[The skill<br/>interviews you]
  B --> C[You sign off]
  C --> D[ONTOLOGY.md]
  C --> E[Folders and<br/>placeholders]
  C --> F[Rule in<br/>CLAUDE.md]
  D --> G[Agent knows<br/>where to go]
  E --> G
  F --> G
```

## What you get

| Output | What it is |
|---|---|
| `ONTOLOGY.md` | Every piece of the architecture, every relationship between them, the rules, and a "where to go" index. It opens with an area map: a diagram of titled patches such as "Payments" or "Login and accounts", so you can see what lives where. |
| Scaffolding | The folders and placeholder files the spec names. No implementation code. |
| A rule in `CLAUDE.md` | The agent reads the ontology before it searches. Nothing architectural gets added until the ontology is changed first, with your approval. |

## Install

Copy the `ontology-skill` folder into your Claude Code skills folder.

```bash
git clone https://github.com/Illy-GIT/ontology-skill.git
mkdir -p ~/.claude/skills
cp -r ontology-skill/ontology-skill ~/.claude/skills/
```

To install it for one project only, copy the folder into that project's `.claude/skills/` instead.

## Use

Open Claude Code in a new or empty repo and run:

```
/ontology-skill
```

Tell it what you are building, then pick a full run or quick mode. Quick mode skips domain links, naming and build notes, which you can fill in later. A full run is a long interview: it asks one question per message, offers options with a recommendation, and asks again when an answer is vague. It writes nothing until you sign off on the full draft.

Run it again in the same repo when the architecture changes. It finds the existing `ONTOLOGY.md` and asks only about the change.

## How it behaves

- **It never guesses.** If it is unsure about a name, a type or which way a relationship points, it asks.
- **It uses one vocabulary everywhere.** Eleven core types (Service, Module, DataStore and so on) and a fixed list of relationship verbs, so all your codebases read the same way. A new type is added only when nothing fits and you approve it.
- **It groups pieces into areas.** Three to eight, titled in your own words. The agent names the area it is working in when it starts a task.
- **The ontology leads the code.** If the two disagree, the agent stops and tells you.

## Graphify

[Graphify](https://github.com/Graphify-Labs/graphify) turns a codebase into a knowledge graph an agent can query. This skill is written to sit beside it: the ontology reuses Graphify's relationship names where they exist and keeps names identical between spec and code. Graphify is optional. The skill asks before installing or running it. Its PyPI package is `graphifyy` (double y); the command is `graphify`.

## What this skill touches

It is one Markdown file with no executable code. On your machine, Claude reads the repo you run it in, writes `ONTOLOGY.md`, creates the folders you agreed, and appends a block to `CLAUDE.md`. The full list is in [SECURITY.md](SECURITY.md). Read `ontology-skill/SKILL.md` before installing; it is short.

## Status and limits

- **Version 0.1.1, early release.** The interview has not yet been tried across a range of real projects. Expect rough edges and [open an issue](https://github.com/Illy-GIT/ontology-skill/issues) when you find one.
- **Built for new codebases.** On an existing codebase it reads what is there first, but that path is untested.
- **Written for Claude Code.** The `CLAUDE.md` rule is plain enough to copy into another tool's rules file, but only Claude Code is supported.
- **Graphify details come from its README as of December 2026.** Commands change between versions, so the skill tells the agent to trust the installed version's `--help`.

## More

- [Technical README](docs/TECHNICAL.md): the interview stages, the vocabulary, the `ONTOLOGY.md` schema, the rule text and how the Graphify alignment works.
- [CHANGELOG.md](CHANGELOG.md): what changed in each version.
- [SECURITY.md](SECURITY.md): how to report a problem, and what the skill does on your machine.

## License

[MIT](LICENSE). Use it, change it, share it; keep the license notice.

## Layout

```
ontology-skill/
  SKILL.md         the skill
docs/
  TECHNICAL.md     technical README
README.md
SECURITY.md
CHANGELOG.md
LICENSE
```
