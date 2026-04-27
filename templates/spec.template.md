# Feature Spec: {{FEATURE_NAME}}

> Slug: `{{SLUG}}` · Version: 1.0 · Status: Draft · Author: N3 Nexus Define · {{DATE}}
> Stories: `docs/stories/{{SLUG}}_stories.md`
> Mockups: `docs/mockups/{{SLUG}}/`

## 1. Overview
{{2-4 sentences: what this feature does, who it's for, why it matters now}}

## 2. Goals
- G1: {{Outcome metric — e.g., "User completes signup in <60s"}}
- G2: ...

## 3. User Stories (reference)
- US-1, US-2, US-3 — see source file.

## 4. Functional Requirements
- FR-1: System SHALL {{behavior}}
- FR-2: When {{trigger}}, the system SHALL {{behavior}}. (covers AC1.1 from US-1)
- FR-3: ...

## 5. Non-functional Requirements
- NFR-1 Performance: {{e.g., screen TTI < 800ms p95}}
- NFR-2 Accessibility: {{e.g., WCAG AA contrast, screen reader labels}}
- NFR-3 Security: {{e.g., PII encrypted at rest, no PII in logs}}
- NFR-4 i18n: {{supported locales, RTL?}}
- NFR-5 Observability: {{events to track, errors to log}}
- NFR-6 Offline: {{behavior when network is absent}}

## 6. Data Model
| Entity | Fields | Validation | Notes |
|---|---|---|---|
| {{Entity}} | id (uuid), {{field}} ({{type}}) | {{rules}} | created_at, updated_at |

Relationships:
- {{A}} 1—* {{B}} ({{cascade rules}})

## 7. API Contracts (if applicable)
### POST /api/v1/{{resource}}
Request:
```json
{ "field": "..." }
```
Response 200:
```json
{ "id": "...", "field": "..." }
```
Errors: 400 invalid_input, 401 unauthorized, 409 conflict.

## 8. UI Reference
| Screen | File | States covered |
|---|---|---|
| {{Screen}} | `docs/mockups/{{SLUG}}/{{screen}}_default.html` | default, empty, error |

## 9. Out of Scope (this iteration)
- {{Item explicitly deferred — and why}}

## 10. Open Questions
- Q1: {{needs answer before N4 starts}}

## 11. Glossary
- **{{Term}}** — {{definition}}
