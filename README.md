# fsd-atomic-architecture

A **skill** that provides architecture guidance for frontend projects
combining **Feature-Sliced Design (FSD)** with a trimmed-down **Atomic Design**
vocabulary. It helps decide where any piece of frontend code should live, how to
name layers and folders, how to scaffold a new project, and how to review or
refactor an existing one.

## The core idea

There is exactly one question that decides where any piece of code goes:

> **Does this thing know anything about the business / domain?**

- **No** — a dumb, reusable presentation primitive that knows nothing about
  `User`, `Order`, `Cart`… → it's **design-system vocabulary** and lives in
  `shared/ui` as an **atom / molecule / organism**.
- **Yes** — it understands a domain concept, an action, or a page → it's an
  **FSD citizen** and lives in `entities`, `features`, `widgets`, or `pages`.

The whole skill is detail in service of that boundary.

## How the two methodologies divide responsibility

| Methodology | Owns | Lives in |
|-------------|------|----------|
| **Atomic Design** | only the dumb, domain-blind design-system vocabulary (atoms / molecules / organisms) | `shared/ui` |
| **FSD** | everything with business meaning, via layers | `app`, `pages`, `widgets`, `features`, `entities` |

Atomic's `templates` and `pages` levels are **dropped entirely** — FSD's `pages`
layer does that job with real business composition. A key reframing the skill
hammers home: an Atomic **organism** here is a *dumb* composite (`Modal`,
`DataTable`), **not** a business-aware page section — those are FSD **widgets**.

## The layers (most → least responsibility)

```
app        providers, router, global styles, store wiring, app entry
pages      route-level compositions
widgets    large self-contained blocks stitching features + entities together
features   user actions that deliver business value (login, add-to-cart)
entities   business nouns (User, Product, Order): model + api + default UI
────────────────  business meaning lives ABOVE this line  ────────────────
shared/ui  Atomic atoms / molecules / organisms (dumb, reusable, domain-blind)
shared/*   api client, lib, config, consts (non-UI shared infrastructure)
```

**The import rule (non-negotiable):** a module may import only from layers
strictly *below* it — never sideways, never upward. This is what makes it
physically impossible for a business-aware component to live in `shared/ui`.

## Contents

```
fsd-atomic-architecture/
├── SKILL.md                              # entry point: the boundary, decision
│                                         #   procedure, import rule, smells
└── references/
    ├── placement-playbook.md             # deep "where does X go?" guidance:
    │                                      #   master mapping table, tier rules,
    │                                      #   hard cases, non-component code
    └── structure-and-setup.md            # annotated tree, naming + public-API
                                          #   conventions, scaffolding, migration,
                                          #   tooling (steiger, ESLint boundaries)
```

- **`SKILL.md`** — the always-loaded core. Contains the one idea, who-owns-what,
  the ordered decision procedure for placing code, the import rule, public-API
  conventions, the orientation folder structure, and a list of common smells to
  catch in review.
- **`references/placement-playbook.md`** — read when the quick decision
  procedure doesn't settle a case cleanly. Master component→home mapping table,
  atom/molecule/organism tier rules, hard cases, and placement of non-component
  code (hooks, types, stores, utils, styles).
- **`references/structure-and-setup.md`** — read when scaffolding or migrating.
  Full annotated `src/` tree, segments reference, path aliases, naming
  conventions, step-by-step new-project scaffolding, migration guidance, and
  tooling to enforce the boundaries.

## When this skill triggers

It activates for anything involving frontend code organization — FSD,
Atomic Design, atoms/molecules/organisms, `shared/ui`, the
entities/features/widgets/pages layers, "which layer does this belong in?"
questions, building a shared UI kit, reviewing folder structure, or general
"how should I organize this React/Vue/Svelte code?" questions even when FSD or
Atomic isn't named explicitly.

## How it's applied

- **Scaffolding** → use `structure-and-setup.md` to generate the tree, wire path
  aliases, and suggest the linter.
- **"Where does X go?"** → run the decision procedure in `SKILL.md`; consult the
  playbook for anything non-obvious.
- **Reviewing / refactoring** → walk the smells list and import rule; flag every
  upward/sideways import and every business-aware thing sitting in `shared/ui`.
- **Writing new code** → place it (decision procedure), expose it through the
  slice's public API (`index.ts`), then import it only from below.
