---
name: fsd-atomic-architecture
description: Architecture guidance for frontend projects that combine Feature-Sliced Design (FSD) layers with a trimmed-down Atomic Design vocabulary. Use this whenever working on a frontend codebase — scaffolding a new project, deciding where a component / hook / store / type / file should live, naming folders or layers, building or organizing a shared UI kit, reviewing or refactoring folder structure, or answering "which layer does this belong in" questions. Trigger this for anything involving FSD, Atomic Design, atoms / molecules / organisms, shared/ui, or the entities / features / widgets / pages layers — and also for general "how should I organize this React/Vue/Svelte/frontend code" questions, even when the user does not name FSD or Atomic explicitly but is clearly placing or structuring frontend code.
---

# FSD + Atomic Architecture

A hybrid frontend architecture. Two methodologies, one clean boundary between them.

## The one idea

There is exactly one question that decides where any piece of code goes:

> **Does this thing know anything about the business / domain?**

- **No** (it's a dumb, reusable presentation primitive that knows nothing about `User`, `Order`, `Cart`…) → it's **design-system vocabulary** → it lives in `shared/ui` as an **atom / molecule / organism**.
- **Yes** (it understands a domain concept, an action, a page) → it's an **FSD citizen** → it lives in `entities`, `features`, `widgets`, or `pages`, placed by *how much* business responsibility it carries.

Everything else in this skill is detail in service of that boundary.

## Who owns what

**Atomic Design owns only the dumb design-system vocabulary**, and all of it lives inside `shared/ui`:

- **atoms** — single, indivisible controls: `Button`, `Input`, `Icon`, `Text`, `Spinner`, `Badge`.
- **molecules** — a small, fixed combination of atoms that forms one reusable unit: `FormField` (label + input + error), `SearchField` (input + button), `Card`.
- **organisms** — larger **but still domain-blind** composites: `Modal`, `DataTable`, `Drawer`, `Tabs`, `Accordion`.

**FSD owns everything with business meaning**, via its layers (top = most responsibility / composition, bottom = least):

```
app        providers, router, global styles, store wiring, app entry
pages      route-level compositions   ← REPLACES Atomic's templates + pages
widgets    large self-contained blocks that stitch features + entities together
features   user actions that deliver business value (login, add-to-cart, edit-profile)
entities   business nouns (User, Product, Order): model + api + default UI
──────────────────  business meaning lives ABOVE this line  ──────────────────
shared/ui  Atomic atoms / molecules / organisms (dumb, reusable, domain-blind)
shared/*   api client, lib, config, consts (non-UI shared infrastructure)
```

**Atomic's `templates` and `pages` levels are dropped entirely.** FSD's `pages` layer does that job, and it does it with real business composition instead of layout-only shells.

## The critical reframing: "organism" ≠ "page section"

This is the mistake everyone makes, so internalize it now.

In classic Atomic Design an "organism" is often a *business* section of a page — a site header that knows the logged-in user, a product grid that fetches products. **In this model that is wrong.** Here:

- An **organism** is a *dumb presentational composite* — a `Modal` or `DataTable` that takes everything via props and could be copy-pasted into any unrelated project. It goes in `shared/ui`.
- A **business-aware block** — the real site `Header` that reads auth state, the `ProductGrid` that knows about the `Product` entity — is an **FSD widget** (composed from features + entities), never a `shared/ui` organism.

Litmus test: if it imports from `entities`, `features`, `widgets`, or `pages`, it is **not** allowed in `shared/ui` (the import rule below makes this physically impossible — that impossibility is the signal).

## Where does this go? — decision procedure

Ask these in order and stop at the first **yes**:

1. **Pure UI, zero business knowledge?** Configured only through props, imports nothing domain-specific, reusable in any project → **`shared/ui`**, then pick the tier:
   - indivisible control → **atom**
   - small combination of atoms forming one reusable unit → **molecule**
   - bigger dumb composite → **organism**
2. **Non-UI shared infrastructure?** API client, formatters, generic hooks, constants, config — no domain attached → **`shared/{api,lib,config,consts}`**.
3. **Describes a business noun?** A thing the business names (User, Product, Order): its data model, its API requests, its default visual representation → **`entities/<noun>`**.
4. **Implements a business verb?** A user action that creates value (login, add-to-cart, toggle-favorite) → **`features/<action>`**.
5. **A large self-contained block combining several features/entities into one use case?** (header, comment section, product card with buy button, sidebar) → **`widgets/<block>`**.
6. **A full route / page composition?** → **`pages/<page>`**.
7. **App-wide wiring?** Providers, router, global styles, store setup → **`app`**.

For a worked table of dozens of real components mapped to their home, plus the tricky edge cases (where does a domain-specific button go? a layout? a hook that calls the API?), read **`references/placement-playbook.md`**.

## The import rule (non-negotiable)

A module may import **only from layers strictly below it**. Never sideways (same layer), never upward.

```
app → pages → widgets → features → entities → shared    (imports flow this way →)
```

So `pages` may use `widgets`, `features`, `entities`, `shared`; `features` may use `entities`, `shared`; `shared` may import nothing from above (which is *why* a business-aware component cannot live in `shared/ui`). Inside `shared/ui`, organisms may use molecules may use atoms — composition flows downward there too.

When two same-layer slices need to share, do **not** cross-import. Either lift the shared part down to a lower layer (`entities` or `shared`), or compose both up in a higher layer (a `widget`).

## Public API (slice boundaries)

Every slice exposes a single `index.ts` (its public API) and consumers import only from there — never reach into a slice's internals.

```ts
// features/add-to-cart/index.ts
export { AddToCartButton } from "./ui/AddToCartButton";
export { useAddToCart } from "./model/useAddToCart";
```

`shared` is the exception: give each **segment** its own public API (`shared/ui/index.ts`, `shared/api/index.ts`) rather than one giant `shared/index.ts`. The atoms/molecules/organisms split is an *internal* detail of `shared/ui` — consumers just `import { Button } from "@/shared/ui"`.

## Folder structure (orientation)

```
src/
├── app/                  providers, router, global styles
├── pages/<page>/         { ui, model } + index.ts        (was Atomic templates+pages)
├── widgets/<block>/      { ui, model } + index.ts
├── features/<action>/    { ui, model, api } + index.ts
├── entities/<noun>/      { ui, model, api } + index.ts
└── shared/
    ├── ui/               atoms/  molecules/  organisms/  + index.ts   (Atomic lives here)
    ├── api/              base client, endpoints
    ├── lib/              helpers, generic hooks
    └── config/  consts/  env, constants
```

Segments (`ui`, `model`, `api`, `lib`, `config`) group code by *technical purpose*. Don't scaffold all of them up front — start with `ui` + `model`, add `api`/`lib` when a real need appears. Full annotated tree, naming conventions, path aliases, scaffolding a new project, migrating an existing one, and tooling (the `steiger` linter, ESLint boundary rules) are in **`references/structure-and-setup.md`**.

## Common mistakes (smells to catch in review)

- **Business-aware component in `shared/ui`** — e.g. a `UserAvatar` importing the `User` entity, or a `LoginForm` calling the auth API. It belongs in `entities`/`features`. (The import rule forbids it; if you find yourself wanting to break the rule, the component is misplaced.)
- **Treating an Atomic organism as a page section with logic.** Organisms are dumb. Business sections are FSD `widgets`.
- **Recreating Atomic `templates`/`pages`.** Don't. `pages` owns composition.
- **Same-layer cross-imports** (one feature importing another). Lift down or compose up.
- **Dumping one-off components in `shared/ui`.** If it isn't both *reused* and *domain-blind*, it isn't a design-system component — it belongs in the slice that uses it.
- **Over-segmenting early.** Empty `api`/`lib`/`config` folders everywhere is noise. Add segments on demand.

## How to apply this skill

- **Scaffolding / "set up the structure"** → read `references/structure-and-setup.md`, generate the tree, wire path aliases, suggest the linter.
- **"Where does X go?" / placing a file** → run the decision procedure above; for anything non-obvious, consult `references/placement-playbook.md`.
- **Reviewing / refactoring existing code** → walk the smells list and the import rule; flag every upward or sideways import and every business-aware thing sitting in `shared/ui`.
- **Writing new code** → place it first (decision procedure), then expose it through the slice's public API, then import it only from below.
