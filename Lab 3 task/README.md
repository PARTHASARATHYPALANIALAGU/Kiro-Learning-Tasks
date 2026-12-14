# Lab 3 — TasKiro Steering & Spec-Driven Migration Plan

This lab introduces **Kiro Steering** and **Spec-Driven Development (SDD)** to plan the migration of the static **TasKiro** prototype into a multi-user full-stack web application.

## Structure

```text
Lab 3 task/
├── .kiro/
│   ├── steering/
│   │   ├── product.md        # Product overview, core features, UX goals
│   │   ├── structure.md      # Target project organization & conventions
│   │   └── tech.md           # Tech stack & runtime constraints
│   └── specs/
│       └── taskiro-fullstack-migration/
│           ├── .config.kiro  # Spec configuration
│           ├── requirements.md # User stories & EARS acceptance criteria
│           ├── design.md     # Architecture, API, schema & component design
│           └── tasks.md      # Incremental implementation checklist
└── index.html                # Baseline single-file TasKiro prototype
```

## Key Concepts Practiced

- Defining persistent workspace context with `.kiro/steering/`
- Authoring formal requirements (`requirements.md`) with acceptance criteria for auth, data isolation, tasks, and projects
- Translating requirements into a technical architecture (`design.md`) and actionable task list (`tasks.md`) prior to implementation (completed in Lab 4)

