## What
{{1-2 sentences: feature added / bug fixed}}

## Why
{{Business reason — link to spec: `docs/specs/{{SLUG}}_spec.md`}}

## How
- {{Key approach #1}}
- {{Key approach #2}}
- {{Notable trade-off or decision}}

## Files Changed
- `{{path}}` — {{what + why}}
- `{{path}}` — {{what + why}}

## Testing
- [ ] Unit tests pass: `{{test command}}`
- [ ] Static analysis clean: `{{analyzer command}}`
- [ ] Codegen ran: `{{codegen command}}` (if applicable)
- [ ] Manual smoke test:
  1. {{step}}
  2. {{step}}
  3. {{expected outcome}}

## Spec Coverage
| FR | Status | Test |
|---|---|---|
| FR-1 | ✅ | `{{test_file}}` |
| FR-2 | ✅ | `{{test_file}}` |

## Confidence: {{High | Medium | Low}}
{{If not High: explain what's missing or could go wrong}}

## Out of Scope (intentional)
- {{Item from spec section 9}}

## Screenshots / Demo
- Mockups: `docs/mockups/{{SLUG}}/`
- {{Optional: actual screenshots}}

## Risks & Rollback
- Risk: {{...}}
- Rollback: {{revert this PR | describe rollback steps if migrations involved}}
