# Implementation Plan: {{FEATURE_NAME}}

> Slug: `{{SLUG}}` · Spec: `docs/specs/{{SLUG}}_spec.md` · Generated: {{DATE}} · Author: N4 Nexus Architect

## Stack Decision
- **Language/Framework**: {{e.g., Flutter 3.27 + Dart 3.6}}
- **State management**: {{Riverpod 2.5}}
- **Architecture**: {{Clean architecture, 3 layers (domain / data / presentation)}}
- **Persistence**: {{Drift / Hive / Postgres / none}}
- **Network**: {{Dio / fetch / grpc}}
- **Codegen**: {{build_runner, freezed, json_serializable}}
- **Testing**: {{flutter_test, mocktail, integration_test}}
- **Why this stack**: {{1-3 sentences justifying choice from spec needs and repo norms}}

## CLAUDE.md Status
- {{Generated | Updated | No change needed}}
- Sections added/changed: {{...}}

## Task List

### TASK-001 · {{Title}}
- **Layer**: {{domain | data | presentation | test | infra}}
- **Files**:
  - CREATE `lib/features/{{slug}}/domain/entities/{{entity}}.dart`
  - CREATE `lib/features/{{slug}}/domain/repositories/{{repo}}.dart`
- **Estimate**: S
- **Depends on**: —
- **Notes**: {{Technical hint or constraint}}
- **Post-task command**: {{e.g., `dart run build_runner build --delete-conflicting-outputs`}}

### TASK-002 · {{Title}}
- **Layer**: data
- **Files**:
  - CREATE `lib/features/{{slug}}/data/models/{{model}}.dart`
  - CREATE `lib/features/{{slug}}/data/datasources/{{ds}}.dart`
  - CREATE `lib/features/{{slug}}/data/repositories/{{repo_impl}}.dart`
- **Estimate**: M
- **Depends on**: TASK-001
- **Notes**: ...

### TASK-N · Tests scaffold
- **Layer**: test
- **Files**:
  - CREATE `test/features/{{slug}}/domain/entities/{{entity}}_test.dart`
  - CREATE `test/features/{{slug}}/data/repositories/{{repo}}_test.dart`
- **Notes**: N6 Guard fills bodies. Just scaffold here.

## Dependency Graph
```
TASK-001 ──► TASK-002 ──► TASK-003
                    └───► TASK-004
TASK-005 (parallel, no deps)
```

## Risks & Open Items
- R1: {{Risk + mitigation}}

## Estimate Summary
- S tasks: {{n}}
- M tasks: {{n}}
- L tasks: {{n}} ({{must be 0 — break L into S/M}})
- Total estimate: ~{{hours}}h
