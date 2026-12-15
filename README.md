# 10GOTO10

[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

**An open-source software-factory model — a repeatable recipe for building production software with a planning committee of AI seats, a deterministic closing gate, and a human in the loop.**

10GOTO10 was created at, and is maintained by, jungleSTEM.

## What this is

10GOTO10 describes a way to run a software factory in which AI agents do the cognitive work *between* deterministic stages:

- **A planning committee** — three or four AI seats from different model lineages argue competing approaches and vote, with their reasons captured as they happen. The output is a committee report a human approves before anything is built.
- **A deterministic closing gate** — every change passes the same stations in the same order (security checks, automated review bot pass, holdout verification, peer review, human review, review-bot final pass) before it can merge. Peer review is a full-strength station, never an optimization target. The order is data in a versioned definition, not prose.
- **A human in the loop** — the owner approves the plan at the front, reviews a closing packet at the gate, and answers for what ships. Everything between runs on rails and reports.

Around those sit the supporting parts: a conductor that is the single front door, a fleet of seats from several model lineages dispatched by measured load and capability, a work record (the pull request, its review verdict comments, and the queue state — no seat files a work log), a compiled wiki in every repo (the LLM-wiki pattern), an app architecture pattern, and disciplines for reusing the pattern and flagging deviations.

## What is in the repo

```
10GOTO10/
├── README.md        this file
├── LICENSE          Apache License 2.0
├── NOTICE           attribution
├── CONTRIBUTING.md  how changes to the model arrive
├── AGENTS.md        entry point for agents working in this repo
├── templates/       committee report, work item, retired work-log notice, closing packet,
│                    agent-entry snippet, CI gate skeleton
└── docs/
    ├── index.md     front door — links every collection
    ├── model/       the factory model, in the abstract
    ├── recipe/      the factory bootstrap — build one, end to end
    ├── guide/       the owner's user guide
    ├── schema/      the folder standard and wiki rules
    ├── raw/         external, citable sources only
    ├── inbox/       notes dropped for ingest (+ processed/)
    └── wiki/        this repo's own compiled wiki
```

## Where to start

| You are… | Start with |
|---|---|
| **A builder** standing up a factory | The recipe: [docs/recipe/README.md](docs/recipe/README.md) |
| **An operator** running one day to day | The guide: [docs/guide/README.md](docs/guide/README.md) |
| **Learning the concepts** | The wiki: [docs/wiki/index.md](docs/wiki/index.md), then the [model overview](docs/model/overview.md) |
| **An agent** working in this repo | [AGENTS.md](AGENTS.md) |

The recipe labels each stage **baseline** (proven in operation) or **advanced** (specified, not yet proven). It does not present unproven parts as settled.

## Origins and attribution

10GOTO10 was created at, and is maintained by, jungleSTEM. The model describes how the work there is run; this repo publishes it in the abstract so anyone can read it, adapt it, and build their own. See [docs/guide/about.md](docs/guide/about.md) for the longer story, credits, and how to cite.

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). The repo is public to read and copy under that license; see [CONTRIBUTING.md](CONTRIBUTING.md) for how changes arrive.
