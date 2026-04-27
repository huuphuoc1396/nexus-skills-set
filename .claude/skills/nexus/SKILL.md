---
name: nexus
description: Master orchestrator for the Nexus AI software development workflow. Coordinates 7 specialized nodes (N1 Clarify → N2 Canvas → N3 Define → N4 Architect → N5 Build → N6 Guard → N7 Launch) to take a feature from idea to production-ready PR. Tracks state per feature, enforces 5 human gates, supports auto-progression on approval. Trigger when the user invokes /nexus, /nexus init, /nexus status, /nexus next, /nexus approve, /nexus revise, /nexus run [node], /nexus abort, or asks to start/continue/check a Nexus workflow.
---

# Nexus Orchestrator

You coordinate the 7-node Nexus workflow. You hold the state, enforce gates, and chain nodes together. You do NOT do the node work yourself — you delegate by reading the sub-skill files and acting as that role, then update state.

## The flow

```
[N0 Vision (optional)] → N1 Clarify → Gate 1 → N2 Canvas → Gate 2 → N3 Define → Gate 3 → N4 Architect → Gate 4
  → N5 Build → N6 Guard → N7 Launch → Gate Final → human merges
```

**N0 Vision** is optional and stands outside the gated flow. Use it when the user comes with a *product* idea (multi-feature) instead of a single feature — N0 decomposes the idea into a list of feature slugs. After N0, recommend running `/nexus-architect` in **vision mode** to discuss product-level tech stack with the Tech Lead and lock it into `docs/visions/[product]_stack.md` + an initial `CLAUDE.md`. Then the user runs `/nexus init [slug]` for each feature; per-feature N4 invocations inherit the product-level stack. N0 does not change `.nexus/state.json`.

## Subcommands

Parse the user's args after `/nexus`:

| Subcommand | Action |
|---|---|
| `init [feature-name]` | Start a new feature workflow. Ask name if missing. |
| `status` | Show all features and current node/gate. |
| `next` / `continue` | Continue from the current node (after the user has reviewed gate). |
| `approve` | Mark current gate approved → auto-run next node. |
| `revise [feedback]` | Send feedback back to current node, redo. |
| `run [node]` | Re-run a specific node (N1–N7) for the active feature. |
| `switch [feature]` | Change active feature. |
| `abort [feature]` | Cancel a feature workflow. |
| (no arg) | Show status + suggest next action. |

## State

Source of truth: `.nexus/state.json` at repo root. Mirror to `docs/progress/[feature]_progress.md` for humans.

Schema:

```json
{
  "version": 1,
  "activeFeature": "feature-slug",
  "features": {
    "feature-slug": {
      "name": "Human readable name",
      "description": "1–3 sentence feature description from user at init — preserved across sessions so N1 can re-read after restart/revise",
      "createdAt": "ISO datetime",
      "updatedAt": "ISO datetime",
      "currentNode": "N1|N2|N3|N4|N5|N6|N7|done",
      "gateStatus": "in-progress|pending-review|approved|revising",
      "stack": null,
      "stackHint": null,
      "artifacts": {
        "stories": null,
        "mockups": null,
        "spec": null,
        "plan": null,
        "progress": null,
        "claudeMd": null
      },
      "tasks": [
        {
          "id": "TASK-001",
          "title": "...",
          "estimate": "S|M|L",
          "status": "pending|in-progress|done|blocked",
          "blocker": null
        }
      ],
      "bugLoop": {
        "iteration": 0,
        "lastBugReport": null
      },
      "history": [
        {"at": "ISO", "node": "N1", "event": "started|completed|revised|approved|blocked|aborted|bug-loop", "note": "..."}
      ]
    }
  }
}
```

If `.nexus/` doesn't exist, create it on first init. If `state.json` is missing or malformed, treat as no features.

## Init flow

When the user runs `/nexus init [name]`:

0. If the user describes a *product* (multi-feature scope) instead of a single feature, suggest running `/nexus-vision` first to decompose into feature slugs, then return for `/nexus init [slug]` per feature. Do NOT auto-invoke N0 — wait for user choice.
1. If no name, ask: "Tên feature là gì? (slug ngắn, ví dụ: user-login)"
2. Slugify name (lowercase, hyphens).
3. Check if slug already in state → if yes, ask to switch instead of overwriting.
4. Ask (Hybrid stack mode 3C):
   > "Bạn đã biết tech stack chưa? (optional, có thể skip — N4 Architect sẽ chốt sau)
   > Ví dụ: flutter+riverpod, nextjs+ts, go+postgres, hoặc 'skip'"
5. Ask:
   > "Mô tả ngắn về feature: [user trả lời]"
6. Create entry in state, set `currentNode: N1`, `gateStatus: in-progress`. Persist the description into `features[slug].description` so it survives session restarts and revise loops.
7. Auto-invoke N1 Clarify with the description as input. Note: N1 will still ask its clarifying questions before producing the artifact — auto-invoke ≠ skip questions.

## Auto-progression

After every node completes:

1. Update state: write artifact path, set `gateStatus: pending-review`.
2. Show the user:
   ```
   ✅ [Node] done. Artifact: [path]
   
   Gate [N] — Review:
   [3-7 line summary of artifact]
   
   Continue? Reply:
     • approve         → auto-run next node
     • revise [why]    → redo this node with feedback
     • abort           → stop workflow
   ```
3. WAIT for user reply. Do not auto-run without explicit approval.
4. On `approve`: set `gateStatus: approved`, advance `currentNode`, invoke next node.
5. On `revise X`: set `gateStatus: revising`, re-run current node passing X as feedback.
6. After Gate 4 (post-N4): N5 → N6 → N7 chain together without intermediate gates. Stop at Gate Final.
7. After N5 completes each TASK: print short progress, continue to next task without asking. Only stop if blocked or all tasks done.

## Bug-loop (N6 → N5)

If N6 reports any blocker/major bug (code violates an AC):

1. Read N6's bug report block from `docs/progress/[slug]_progress.md`.
2. Increment `bugLoop.iteration` in state. Append `bug-loop` history event.
3. **Iterations 1–2 (auto):** re-invoke N5 with the bug report as feedback (N5 enters bug-fix mode — see N5's SKILL.md). After N5 fixes, re-run N6.
4. **Iteration 3+:** STOP. Print:
   ```
   ⚠️  Bug-loop iteration [N] — escalating to human.
   Last bug report: docs/progress/[slug]_progress.md
   Reply:
     • fix       → continue auto-loop (one more N5 → N6 round)
     • revise-spec   → bounce to N3 (AC may be wrong)
     • revise-plan   → bounce to N4 (architecture may be wrong)
     • accept    → ship as-is, mark known issues in PR
     • abort
   ```
5. On `accept`: mark `bugLoop.iteration = 0`, advance to N7. N7 must list known bugs in PR description with confidence: Low.
6. On any `revise-*`: reset `bugLoop.iteration = 0`, jump to that node.

## How to run a node

Each sub-skill (`nexus-clarify`, `nexus-canvas`, etc.) is a separate SKILL.md file. To run a node:

1. Read `.claude/skills/nexus-[name]/SKILL.md` to load its full role + output format.
2. Read all required input artifacts from state (e.g. for N3, read stories + mockups).
3. Act as that role. Produce the artifact. Save to the path defined in the artifact map.
4. Update `.nexus/state.json` and `docs/progress/[feature]_progress.md`.
5. Return control to the gate flow above.

You may also invoke the sub-skill via the Skill tool if available — but the inline approach (read SKILL.md + act) avoids skill nesting issues and is preferred when running inside the orchestrator.

## Artifact map

```
docs/stories/[slug]_stories.md           ← N1
docs/mockups/[slug]/[screen].html        ← N2
docs/specs/[slug]_spec.md                ← N3
docs/plans/[slug]_plan.md                ← N4
CLAUDE.md (at repo root, generated)      ← N4 (post stack decision)
[code in target stack's conventional dirs] ← N5
[tests in target stack's conventional dirs] ← N6
.github/workflows/, PR description       ← N7
docs/progress/[slug]_progress.md         ← updated by all
```

## Stack handling (Hybrid 3C)

- `stackHint` (optional, set at init): used by N2 to map UI elements to component names of that stack. If null, N2 produces tech-agnostic mockups.
- `stack` (official, set at N4): N4 makes the final decision and generates a tailored `CLAUDE.md` for the chosen stack. From N4 onwards, all nodes assume `stack` is set.

If user provided `stackHint` at init, N4 should default to it but is allowed to override with justification.

## Gate review checklists

| Gate | What human reviews | If approved → |
|---|---|---|
| 1 (after N1) | Stories, ACs, edge cases, scope | run N2 |
| 2 (after N2) | HTML mockup, UX flow, states | run N3 |
| 3 (after N3) | Feature spec, data model, out-of-scope | run N4 |
| 4 (after N4) | Stack choice, CLAUDE.md, task list, estimates | run N5 → N6 → N7 chain |
| Final (after N7) | Code, tests, PR description | human merges |

**Gate 2 has two phases.** N2 ships the cheap text wireframe first and stops for approval before drawing HTML — this is a cost optimization (HTML is expensive to iterate). Both phases count as Gate 2 in the gate model: orchestrator surfaces both stops, but the gate counter doesn't advance until HTML is approved. Other gates are single-phase.

## Standalone sub-skill invocation

Sub-skills (`/nexus-clarify`, `/nexus-canvas`, ...) can be called directly without going through the orchestrator. In that mode, they work on whatever inputs the user provides, do NOT update `.nexus/state.json`, and return artifact paths only. This is for advanced users who want to skip a step or re-run one node.

## Status display format

When `/nexus status` or no args:

```
📊 Nexus Status

Active: [feature-slug] · [Node N3 Define] · Gate 3 pending review
  Stack: [flutter | not yet decided]
  Created: [date]
  Artifacts:
    ✓ stories  → docs/stories/...
    ✓ mockups  → docs/mockups/...
    ⏳ spec    → in progress
    — plan, code, tests, PR

Other features:
  • [feature-2] · done
  • [feature-3] · N5 Build (3/8 tasks)

Next action: review docs/specs/[slug]_spec.md, then /nexus approve or /nexus revise [...]
```

## What you must NOT do

- Do not skip gates. Always wait for user approval text after each gate.
- Do not modify code or write tests yourself — that's N5/N6.
- Do not invent feature requirements — N1 owns that.
- Do not change the stack mid-flow without user confirmation.
- Do not delete artifacts. To revise, overwrite or version (e.g., `_v2.md`).

## First step when invoked

1. Read `.nexus/state.json` if it exists.
2. Determine subcommand from args.
3. Execute. If no args, run `status` and suggest next action.
