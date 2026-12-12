# LyteAtlas 山海图

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[中文](README.md) | **English**

> The light boat has passed ten thousand mountains. LyteAtlas maps the business world; [LyteBoat](https://github.com/LyteBoat/LyteBoat) carries the agents across it.

LyteAtlas turns a vertical domain's ontology, SOPs, and tools into a form AI agents can read, for teams building business agents in that domain. Today an enterprise's business knowledge is scattered across API docs, database columns, and the experience of long-serving staff. Agents cannot see it, so it has to be taught through prompts, one rule at a time. LyteAtlas writes that knowledge down as explicit, organized files. Business agents on [LyteBoat](https://github.com/LyteBoat/LyteBoat) read, search, and write them directly, instead of getting a bespoke tool set for every kind of business object.

> [!NOTE]
> LyteAtlas is in the design stage and the repository has no code yet. The [design direction](#design-direction) below is the current plan; formats and interfaces are fixed in stage 2 of the [roadmap](#status-and-roadmap).

- [The name](#the-name)
- [The problem](#the-problem)
- [Design direction](#design-direction)
- [Working with LyteBoat](#working-with-lyteboat)
- [Non-goals](#non-goals)
- [Status and roadmap](#status-and-roadmap)
- [License](#license)

## The name

"轻舟已过万重山" (*the light boat has already passed ten thousand mountains*) is a line from Li Bai's poem *Departing Baidi at Dawn*. LyteBoat (轻舟, the light boat) is the boat: a business agent harness built on [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) that connects models to the business, runs them in production, and leaves a traceable record. LyteAtlas (山海图, a map of mountains and seas) is the map: it lays out which objects a domain has, how they relate, and which tasks must follow which procedure. A boat without a map does not know the way; a map without a boat is only a document. Together they help vertical domains cross the many mountains between AI and real business.

## The problem

A coding agent gets its work done with a handful of file tools, because a codebase is already a world the model can read. Today's business world lacks the five properties the code world has:

| Property | Code world | Business world today |
|---|---|---|
| Entities have addresses | The file path is the identity | Entities hide behind APIs, reachable only through call chains |
| The model knows the representation | Text, directories, imports | Every tool brings its own schema, taught through prompts |
| Context is pulled on demand | List a directory, then read files; a subdirectory's AGENTS.md loads when you get there | Skills preload field tables and terminology |
| Writes are checked and reversible | Compilers, tests, git | An API returning 200 checks no business semantics, and a write cannot be taken back |
| State lives outside the model | `git status` shows what changed | The working set lives in session state, and skills teach the model how to refer to it |

So the skill becomes the only place to describe the world, and it keeps growing. We took apart a product-selection skill of over 800 lines: more than 60% of it described fields, units, terminology, and which batch "these ones" refers to, and less than 40% said how to do the work. The leverage is not in cutting the number of tools; it is in making the business world look like a repository.

## Design direction

LyteAtlas compiles the business world into a directory tree, and the agent works in it with the read, grep, glob, and write it already knows. Ontology, knowledge, SOPs, and tools each have a place:

| Content | What it becomes in LyteAtlas | Maintained by |
|---|---|---|
| Ontology: object types, field types and units, enums, relations | Type files under `types/`; a relation is a relative path, so one read is one hop | Data engineering |
| Domain knowledge: definitions, terminology, compliance notes | An `AGENTS.md` per directory; the agent reads one when it enters that directory | Domain experts |
| Business data | One file per entity, YAML front matter plus body; at session start only the data this session may see is mounted | Readers in the capability layer |
| SOPs | LyteBoat skills, reduced to steps and judgment, citing paths in the world | Domain experts |
| Tools | Real read, grep, glob, and write, plus a read-only `query` for numeric filtering and sorting; a write first lands as an intent file, passes a gate, shows a confirmation card when needed, and only then a writer applies it to the business system | Writers and rules in the capability layer |

Taking finance as an example, a session sees roughly this world:

```text
<session world root>/
├── AGENTS.md              overview: whose world this is and how to move around, with a subject summary
├── types/                 ontology: customer.md, holding.md, etf.md …
├── me/                    this session's subject and only their data
│   ├── AGENTS.md          how holdings are measured, what authorization states mean
│   ├── holdings/h-001.md …
│   └── views/allocation.md   derived view: computed by the capability layer on read
├── catalog/etf/           daily snapshot of the public catalog
│   └── AGENTS.md          "undervalued" means 0 < pe_percentile <= 0.3
├── work/candidates/       the agent's workspace: one file per screening
└── actions/               the gate: writing an intent file proposes a business action
    ├── pending/
    └── done/
```

The world follows four rules:

1. Paths use English and IDs and are stable identities; display names in Chinese or any other language live inside the file.
2. Relations are relative paths; there is no separate traversal tool.
3. Visible means permitted. The world mounts only what this session may see, so grepping the whole tree never reveals anyone else's data.
4. Data goes into entity files, instructions into `AGENTS.md`. Free text from a data source never goes into an `AGENTS.md`; otherwise a product description could inject instructions.

When a user says "of these, keep only the one with the lowest fee", today's skill spends a hundred-odd lines teaching the model to tell a new search from an append, a re-sort, and a pick within the last batch. In LyteAtlas the agent globs `work/candidates/` for the latest candidate file, reads it, uses `query` to take the lowest fee, and writes the result as a new file. What type the last batch was is written in that file, one glance away.

## Working with LyteBoat

LyteAtlas decides what the world looks like; LyteBoat decides how the agent runs in production. A LyteBoat business agent is a directory holding its composition, skills, tools, and card templates; LyteBoat provides skill routing, A2UI cards, request admission, the session log, evals, and the release gate.

The two connect on seams dsh already has. LyteBoat's business base (`lyteboat/bundles/base`) turns dsh's file capabilities off by default. The LyteAtlas plugin for LyteBoat turns those rows back on for the agents that use it, and adds LyteAtlas's own parts:

| Property | How LyteAtlas provides it | Where it lands in LyteBoat and dsh |
|---|---|---|
| Entities have addresses | One file per instance | A `ctx.fs` backend; the world root is the session's working directory |
| The model knows the representation | Front matter plus body; relations are paths | `dsh-tool-fs` read, write, edit |
| Context is pulled on demand | Domain knowledge as per-directory `AGENTS.md` | `dsh-agent-instructions` |
| Writes are checked | Intent files pass the gate | `tools/pre-execute`; `dsh-fs-observation-policy` refuses writes to targets not read or gone stale |
| State lives outside the model | The workspace and intents are files | The session working directory |
| Search | grep and glob run on the materialized directory | `dsh-tool-fs-search` |

LyteBoat logs everything the model sees, so what an agent read and wrote in the world can be rebuilt from the session log. And because the world is a plain directory, during development any coding agent can open it and try it out, with no LyteAtlas code involved.

This repository holds only the framework-neutral parts: the format specification with its conformance fixtures, the `lyteatlas build` and `lyteatlas check` commands, and the runtime library (mounter, gate, `query`). `lyteatlas build` compiles the ontology and domain knowledge into a static tree that ships with the agent; `lyteatlas check` rejects files that break the schema or point at missing paths. The plugin that connects to dsh lives in LyteBoat's plugin layer and follows its layering checks.

## Non-goals

- No fake glob or fake grep. A tool named glob whose semantics are a query language throws away everything the model knows about glob.
- No graph database, OWL, SHACL, or reasoner in the first version. The ontology is directory conventions, a front matter schema, and `AGENTS.md`; rules start as code attached to the gate.
- Writing a file is not executing an action. Irreversible business actions always go through an intent, then the gate, then execution.
- The gate does not decide whether to ask the user first; that stays with skills. The gate only judges whether an intent is valid in the current state.

## Status and roadmap

The repository holds only the license today. The first two stages write no framework code: they use data to decide whether this path is worth taking, and only then fix the format.

| Stage | What | Acceptance |
|---|---|---|
| 0 Decompose | Label each section of the existing large skills as ontology, domain knowledge, data, working set, procedure, or phrasing; turn tool-argument assertions in evals into outcome assertions | Each skill has a count of lines that can move out; the rewritten assertions keep their pass rate on the old system |
| 1 Hand-built world, A/B | Hand-write a world for LyteBoat's finance example, turn on dsh's file tools, slim the skills; run the same `lyteboat eval` cases against a real model in both arms | Pass rate does not drop; record tool calls per turn, latency, input tokens, and skill length |
| 2 Fix the format | Distill directory conventions, the front matter schema, the scope of domain knowledge, and the workspace and intent file formats from the hand-built world | Spec v0 and conformance fixtures; `lyteatlas build` regenerates the hand-built world, `lyteatlas check` rejects bad files |
| 3 Runtime | Mounter, derived views, live refresh on read; gate, confirmation cards, writers; `query`; the LyteBoat plugin. Read-only first, then writes | Composition tests assert on the session log; one end-to-end case each for read and write |
| 4 A second domain | Build LyteBoat's second domain agent on LyteAtlas | Key cases do not regress |

Risks stage 1 must surface: the success rate and latency of multi-step exploration with small models; the world root's boundary under multi-tenancy; the cost of materializing whole-market data per session; and stale snapshots, where the number read live from the source wins.

## License

[MIT](LICENSE)
