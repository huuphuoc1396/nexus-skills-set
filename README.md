# Nexus AI

> *Where ideas become code.*

Nexus is a **Claude Code skill set** that turns a feature idea into a production-ready PR through 7 specialist nodes: **Clarify → Canvas → Define → Architect → Build → Guard → Launch**.

For multi-feature *product* ideas, an optional **N0 Vision** node decomposes the idea into a list of feature slugs first.

This repo is the source/distribution package. Skills live in [`.claude/skills/`](.claude/skills) and run inside Claude Code.

---

## Quick start

```bash
# 1. From inside any project (Flutter, Next.js, Go, …)
mkdir -p .claude/skills docs/{stories,mockups,specs,plans,progress}

# 2. Copy Nexus skills into your project (until plugin marketplace ships)
cp -r /path/to/nexus-skills-set/.claude/skills/nexus*  .claude/skills/

# 3. Open Claude Code and start
/nexus init my-feature
```

The orchestrator will ask:
1. Tech stack hint? (optional — N4 Architect makes the official call later)
2. Feature description?

Then it auto-runs **N1 Clarify**, stops at Gate 1 for your review, and chains forward on `approve`.

---

## The 7 nodes

| Node | Role | Input | Output |
|---|---|---|---|
| **N0 Nexus Vision** *(optional)* | Product Strategist | fuzzy product idea | `docs/visions/[product]_vision.md` (vision + feature decomposition) |
| **N1 Nexus Clarify** | Business Analyst | feature idea | `docs/stories/[slug]_stories.md` |
| **N2 Nexus Canvas** | UI/UX Designer | approved stories | `docs/mockups/[slug]/*.html` |
| **N3 Nexus Define** | Product Manager | stories + mockups | `docs/specs/[slug]_spec.md` |
| **N4 Nexus Architect** | Tech Lead (dual mode) | vision (vision mode) OR spec (feature mode) | `docs/visions/[product]_stack.md` + initial `CLAUDE.md` (vision mode); `docs/plans/[slug]_plan.md` + diff-and-discussed `CLAUDE.md` updates (feature mode) |
| **N5 Nexus Build** | Senior Developer | plan + CLAUDE.md | code in repo |
| **N6 Nexus Guard** | QA Engineer | code + ACs | tests + coverage report |
| **N7 Nexus Launch** | DevOps Engineer | code + tests | PR description + (optional) CI workflow |

Each node is a standalone skill — you can run any of them directly:

```
/nexus-vision     # N0 (optional) — decompose a product idea into feature slugs
/nexus-clarify    # standalone, no state tracking
/nexus-canvas
/nexus-define
/nexus-architect
/nexus-build
/nexus-guard
/nexus-launch
```

Or use the orchestrator to track state, enforce gates, and chain them:

```
/nexus init [feature]
/nexus status
/nexus approve     # advance past current gate
/nexus revise [feedback]
/nexus run [node]  # re-run a specific node
/nexus abort
```

---

## How orchestration works

State lives in `.nexus/state.json` (auto-created on first `init`). Schema:

```json
{
  "version": 1,
  "activeFeature": "feature-slug",
  "features": {
    "feature-slug": {
      "name": "...",
      "description": "1–3 sentence feature description from init",
      "createdAt": "ISO datetime",
      "updatedAt": "ISO datetime",
      "currentNode": "N1|N2|...|done",
      "gateStatus": "in-progress|pending-review|approved|revising",
      "stack": null,
      "stackHint": null,
      "artifacts": { "stories": "...", "mockups": "...", "spec": "...", "plan": "...", "progress": "...", "claudeMd": "..." },
      "tasks": [
        { "id": "TASK-001", "title": "...", "estimate": "S|M|L", "status": "pending|in-progress|done|blocked", "blocker": null }
      ],
      "bugLoop": { "iteration": 0, "lastBugReport": null },
      "history": [
        { "at": "ISO", "node": "N1", "event": "started|completed|revised|approved|blocked|aborted|bug-loop", "note": "..." }
      ]
    }
  }
}
```

The full schema (with all enums) lives in [`.claude/skills/nexus/SKILL.md`](.claude/skills/nexus/SKILL.md).

A human-readable mirror lives at `docs/progress/[slug]_progress.md`.

**Gates** (5 total) — the orchestrator stops and waits for your reply:

| Gate | After | What you review |
|---|---|---|
| 1 | N1 | Stories, ACs, edge cases, scope |
| 2 | N2 | Wireframe + HTML mockup, UX flow, states |
| 3 | N3 | Feature spec, data model, NFRs, out-of-scope |
| 4 | N4 | Stack decision, task breakdown, estimates |
| Final | N7 | Code, tests, PR description — you merge |

After Gate 4, **N5 → N6 → N7 chain together** — they only stop at Gate Final, or if N6 finds bugs (in which case it loops back to N5).

---

## Stack handling — Hybrid mode

Nexus is **stack-agnostic until N4**. Then N4 Architect picks the stack and generates a tailored `CLAUDE.md` with that stack's conventions.

- **Optional hint at `/nexus init`** — if you already know (`flutter+riverpod`, `nextjs`, `go`, …), Nexus uses it: N2 maps mockup elements to that stack's components, N4 defaults to it.
- **Skip the hint** — N1/N2/N3 stay tech-agnostic. N4 picks based on spec needs and any existing repo conventions.
- **N4 owns the final call.** It generates `CLAUDE.md` from scratch, tailored to the chosen stack — covering layer rules, naming, state mgmt, error handling, forbidden patterns, build commands. From N5 onward, every node reads `CLAUDE.md`.

---

## Repo layout

```
nexus-skills-set/
├── README.md                          (this file)
├── AGENTS.md                          (agent reference / read-write matrix)
├── .claude/
│   └── skills/
│       ├── nexus/SKILL.md             (orchestrator — owns state schema + bug-loop)
│       ├── nexus-vision/SKILL.md      (N0 — optional product decomposer)
│       ├── nexus-clarify/SKILL.md     (N1)
│       ├── nexus-canvas/SKILL.md      (N2)
│       ├── nexus-define/SKILL.md      (N3)
│       ├── nexus-architect/SKILL.md   (N4)
│       ├── nexus-build/SKILL.md       (N5)
│       ├── nexus-guard/SKILL.md       (N6)
│       └── nexus-launch/SKILL.md      (N7)
└── docs/                              (per-feature/product artifacts written here)
    ├── visions/                       (N0 outputs — product vision + feature decomposition)
    ├── stories/
    ├── mockups/
    ├── specs/
    ├── plans/
    └── progress/
```

> Each SKILL.md inlines its artifact template — no separate `templates/` folder. This keeps skills self-contained when you copy them into another project.

---

## Roadmap

- [x] v1.0 — 7 skills + orchestrator + templates
- [x] v1.5 — N0 Vision (optional product decomposer)
- [ ] v1.1 — Plugin marketplace package (`.claude-plugin`)
- [ ] v1.2 — Sub-agent variants for parallel work (e.g., N2 designs many screens in parallel)
- [ ] v1.3 — Stack profile presets (`@nexus stack flutter`, `@nexus stack nextjs`)
- [ ] v1.4 — Slack/Linear integration via MCP for cross-tool gate notifications
- [ ] v1.6 — `/nexus init-from-vision` — batch-init multiple features from a vision in one go

---

## Philosophy

> *7 nodes · 5 human gates · 1 continuous loop*

- AI does the heavy lifting; humans approve at gates.
- Every artifact is a file in the repo — no opaque AI memory.
- Stack decisions are explicit and traced (`.nexus/state.json`).
- Skills are composable: run the full loop, or one node at a time.

---

## Version

```
Nexus v1.0
Tagline:  Where ideas become code.
Created:  2026
```
