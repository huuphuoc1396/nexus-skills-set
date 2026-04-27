# AGENTS

Reference for the 7 Nexus nodes — what each is, when to invoke, what they read and write.

> **Note:** In Nexus, each "agent" is implemented as a Claude Code **skill** in `.claude/skills/`. The skill files are the source of truth. This document is a quick lookup index.

---

## Index

| ID | Name | Role | Skill |
|---|---|---|---|
| Orchestrator | Nexus | Workflow coordinator, state holder, gate enforcer | [nexus](.claude/skills/nexus/SKILL.md) |
| N0 | Nexus Vision *(optional)* | Product Strategist (decomposes idea → features) | [nexus-vision](.claude/skills/nexus-vision/SKILL.md) |
| N1 | Nexus Clarify | Business Analyst | [nexus-clarify](.claude/skills/nexus-clarify/SKILL.md) |
| N2 | Nexus Canvas | UI/UX Designer | [nexus-canvas](.claude/skills/nexus-canvas/SKILL.md) |
| N3 | Nexus Define | Product Manager | [nexus-define](.claude/skills/nexus-define/SKILL.md) |
| N4 | Nexus Architect | Tech Lead (stack authority) | [nexus-architect](.claude/skills/nexus-architect/SKILL.md) |
| N5 | Nexus Build | Senior Developer | [nexus-build](.claude/skills/nexus-build/SKILL.md) |
| N6 | Nexus Guard | QA Engineer | [nexus-guard](.claude/skills/nexus-guard/SKILL.md) |
| N7 | Nexus Launch | DevOps Engineer | [nexus-launch](.claude/skills/nexus-launch/SKILL.md) |

---

## Invocation

Direct (standalone, no state tracking):

```
/nexus-vision      # N0 (optional product-level pre-step)
/nexus-clarify
/nexus-canvas
/nexus-define
/nexus-architect
/nexus-build
/nexus-guard
/nexus-launch
```

Orchestrated (state-tracked, gate-enforced):

```
/nexus init [feature-name]
/nexus status
/nexus approve
/nexus revise [feedback]
/nexus run N3
/nexus switch [other-feature]
/nexus abort
```

---

## Data flow

```
[product idea]                                  ⚐ optional, multi-feature only
  │
  ▼
N0 Vision → docs/visions/[product]_vision.md  (no gate; advisory)
  │
  ▼
N4 (vision mode) → docs/visions/[product]_stack.md + initial CLAUDE.md   ⚐ recommended after N0
  │ product-level stack locked; per-feature N4 will inherit
  ▼
[user picks a feature slug from the decomposition table]
  │
  ▼
[feature idea]
  │
  ▼
N1 Clarify → docs/stories/[slug]_stories.md ─── Gate 1 ───┐
                                                          │
N2 Canvas  ←────────────────────────────────── (approve) ─┘
  │ 2-step: text wireframe → HTML mockup
  ▼
docs/mockups/[slug]/*.html ────────────────── Gate 2 ─────┐
                                                          │
N3 Define ←─────────────────────────────────── (approve) ─┘
  │ synthesizes stories + mockups
  ▼
docs/specs/[slug]_spec.md ──────────────────── Gate 3 ────┐
                                                          │
N4 Architect ←──────────────────────────────── (approve) ─┘
  │ chooses stack, generates CLAUDE.md, breaks down tasks
  ▼
docs/plans/[slug]_plan.md  +  CLAUDE.md ────── Gate 4 ────┐
                                                          │
N5 Build  ←─────────────────────────────────── (approve) ─┘
  │ code, one task at a time, per CLAUDE.md
  ▼
N6 Guard
  │ tests against ACs from N1
  │ if AC not met → bug report → loop back to N5
  ▼
N7 Launch
  │ self-review, PR description, optional CI
  ▼
[Gate Final → human merges + deploys]
```

---

## Read/Write matrix

| Node | Reads | Writes |
|---|---|---|
| N0 Vision *(optional)* | user prompt, optional CLAUDE.md, prior `docs/visions/`, prior features in state | `docs/visions/` |
| N1 Clarify | user prompt, optional CLAUDE.md, optional `docs/visions/[product]_vision.md` for context | `docs/stories/` |
| N2 Canvas | `docs/stories/`, optional stackHint | `docs/mockups/` |
| N3 Define | `docs/stories/`, `docs/mockups/` | `docs/specs/` |
| N4 Architect (vision mode) | `docs/visions/[product]_vision.md`, repo state | `docs/visions/[product]_stack.md`, initial `CLAUDE.md` |
| N4 Architect (feature mode) | `docs/specs/`, `docs/visions/*_stack.md` (inherit), existing `CLAUDE.md`, repo state | `docs/plans/`, `CLAUDE.md` (diff-and-discuss), `.nexus/state.json` (stack) |
| N5 Build | `docs/plans/`, `docs/specs/`, `CLAUDE.md` | code under `lib/`, `src/`, etc. |
| N6 Guard | code, `docs/stories/` (ACs), `CLAUDE.md` | tests, `docs/progress/` (bugs) |
| N7 Launch | code, tests, all artifacts | PR description, optional `.github/workflows/` |
| Orchestrator | `.nexus/state.json`, sub-skill SKILL.md | `.nexus/state.json`, `docs/progress/` |

---

## Hard rules across all agents

1. **No silent stack changes** — only N4 chooses or revises the stack, with explicit user approval.
2. **No skipping gates** — orchestrator must wait for human reply at each gate.
3. **Artifacts are the contract** — agents communicate by writing files, not by holding context across runs.
4. **CLAUDE.md is the law for N5+** — once N4 generates it, all build/test/launch nodes follow it strictly.
5. **N5 doesn't write tests; N6 doesn't write production code** — separation of duties prevents an AI marking its own homework.
6. **N7 doesn't merge or deploy** — humans hold those keys.
7. **Match the user's prose language; keep IDs/code/paths in English** — user-facing narrative (Context, Goals, story bodies, FR/NFR text, Notes, Risks) follows the user's language. IDs (US-1, AC1.1, FR-1, TASK-001), AC keywords (Given/When/Then), file paths, command examples, code, test names, branch/commit messages, and CI config stay in English. Each SKILL.md restates the rule with node-specific scope (mockup copy, test names, etc.).

---

## When to use which mode

**Use the orchestrator (`/nexus`)** when:
- Starting a fresh feature
- You want gate-enforced flow with state tracking
- Multiple features in flight at once
- Onboarding a teammate to the workflow

**Use a node directly (`/nexus-build`, etc.)** when:
- Re-running one step (e.g., revising tests after a bug fix)
- Already have a plan from elsewhere and just want code
- Spike / throwaway work where state tracking is overkill
- Advanced power-user shortcut
