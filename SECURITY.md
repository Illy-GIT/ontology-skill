# Security

Report a security problem privately. Do not open a public issue for it.

Use **Security → Report a vulnerability** on this repository. Include what you found, how to reproduce it, and what it could let someone do.

## What this skill does on your machine

The skill is one Markdown file of instructions, `ontology-skill/SKILL.md`. It contains no executable code and has no dependencies. When Claude Code follows it, Claude:

| Action | Where | When |
|---|---|---|
| Reads your prompt and files already in the repo | The repo you run it in | At the start of the interview |
| Writes `ONTOLOGY.md` | Repo root | After you sign off |
| Creates folders and placeholder files | Paths you agreed in the interview | After you sign off |
| Appends a rule block to `CLAUDE.md` | Repo root | After you sign off |
| Runs `graphify --help` | Your shell | To check whether Graphify is installed |

The skill tells Claude to ask before installing Graphify, installing hooks, or building a graph, and to ask before overwriting an existing file.

## What to check before you install any skill

A skill is a set of instructions an AI agent will follow, so a changed skill can change what the agent does. Before installing this one, or an update to it:

- Read `ontology-skill/SKILL.md` in full. It is short.
- Install from a tagged release or a specific commit, not from an unknown fork.
- Compare against the previous version when you update. `CHANGELOG.md` lists what changed.

## Using the output safely

`ONTOLOGY.md` and a Graphify graph describe where everything in a codebase lives, including the parts that handle logins, payments and personal data. Treat them like source code: keep them private if the code is private.
