<div align="center">

# 🧭 Agent Team Starter

**Validate app ideas with a team of AI agents, before you write a line of code.**
**Let two coding assistants share one workspace without stepping on each other.**

![Claude Code](https://img.shields.io/badge/built%20for-Claude%20Code-d97757)
![Specialists](https://img.shields.io/badge/specialist%20agents-8-blue)
![Licence](https://img.shields.io/badge/licence-MIT-green)
![Cost](https://img.shields.io/badge/research%20cost-free%20sources%20only-brightgreen)

</div>

<p align="center"><img src="docs/how-it-works.png" alt="How Agent Team Starter works: planning, research, challenge, verdict, build" width="900"></p>

---

## ✨ What you get

| Part | What it does | Where |
|---|---|---|
| 🔬 **Idea-validation team** | Eight specialist subagents check an idea is *unique* and *useful* before you build | `.claude/agents/`, `templates/`, `CLAUDE.md` |
| 🤝 **Shared workspace kit** | Rules, a work log and handovers so two assistants (e.g. Claude Code and Codex) stay in step | `shared-workspace/` |

Use either part alone, or both.

## 🚦 The phase gate

Agents never research an idea until you say so.

```mermaid
flowchart LR
    A[📝 Planning<br/>brief only] -->|you approve| B[🔎 Research<br/>specialists run]
    B --> C[⚔️ Challenge round<br/>lead checks sources]
    C --> D[📋 Verdict<br/>GO / PIVOT / STOP]
    D -->|you pick one| E[🛠️ Build]
```

The **uniqueness auditor** and **usefulness validator** hold a veto: a STOP, or a score under 6, is reported plainly.

## 👥 The team

| Agent | Job |
|---|---|
| `market-researcher` | Store landscape, competitors, gaps |
| `review-miner` | Real pain points from reviews and forums |
| `uniqueness-auditor` | Hard prior-art check, moat, GO/PIVOT/STOP |
| `usefulness-validator` | Is the problem real, frequent and painful? |
| `monetisation-analyst` | Pricing, store fees, break-even |
| `store-compliance-reviewer` | App Store, Google Play, privacy and children's rules |
| `technical-feasibility-architect` | Stack, effort, running cost, risks |
| `aso-launch-strategist` | Keywords, listing, free launch plan |

## 🚀 Quick start

1. Copy `.claude/`, `templates/` and `CLAUDE.md` into your project.
2. Edit `CLAUDE.md`: list your existing products and set your country. Defaults lean UK (store fees, VAT, privacy law), so change them if you are elsewhere.
3. Ask Claude Code for an idea. It writes `ideas/<slug>.md` and **stops**.
4. Say **"approved for research"**. Reports land in `research/<slug>/`.
5. Read `research/<slug>/VERDICT.md`.

```text
your-project/
├── CLAUDE.md
├── .claude/agents/        # the eight specialists
├── templates/             # idea brief + scorecard
├── ideas/                 # one brief per idea
└── research/<slug>/       # specialist reports + VERDICT.md
```

## 🛡️ House rules baked into every agent

- 🔗 **Evidence or it didn't happen:** every claim has a URL, a date and a confidence label.
- 💸 **Free sources only:** no logins, spending or contacting anyone.
- 🕵️ **Privacy:** your name and unreleased details stay out of web searches.
- 🤷 **"Not found" beats a guess.**

## 🤝 Shared workspace kit

Copy `shared-workspace/` somewhere both assistants can read (for example `~/Work/shared`), then point each assistant's global instructions at it. Core ideas:

- One **WORK-LOG** with statuses: `VERIFIED`, `DONE, NOT VERIFIED`, `REPORTED`, `OPEN`.
- **Handovers** named `YYYY-MM-DD-from-to.md`; never edit the other assistant's.
- **No secrets** in the shared folder, ever.

Full rules: [`shared-workspace/README.md`](shared-workspace/README.md).

## ⚠️ Limits

Agent output is only as good as its sources. Compliance and tax notes are **not legal advice**. Free web search is often thin, so always read each report's "What I could not verify" section.

## 🤲 Contributing

Ideas, fixes and extra specialists are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## 📄 Licence

MIT. See [`LICENSE`](LICENSE).
