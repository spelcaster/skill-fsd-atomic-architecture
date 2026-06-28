# Structure & Setup

Annotated folder tree, naming and public-API conventions, how to scaffold a new
project, how to migrate an existing one, and tooling to enforce the rules.

## Table of contents

1. Full annotated tree
2. Segments reference
3. Public API and path aliases
4. Naming conventions
5. Scaffolding a new project
6. Migrating an existing codebase
7. Tooling and enforcement

---

## 1. Full annotated tree

```
src/
├── app/                          # FSD: app-wide wiring (no slices, only segments)
│   ├── providers/                #   QueryClient, Theme, Store, Router providers
│   ├── styles/                   #   global.css, reset, theme tokens applied
│   └── index.tsx                 #   root component / entry composition
│
├── pages/                        # FSD: route-level compositions
│   └── checkout/
│       ├── ui/CheckoutPage.tsx   #   composes widgets + features for the route
│       ├── model/                #   page-local state if any (often empty)
│       └── index.ts              #   public API: export { CheckoutPage }
│
├── widgets/                      # FSD: large self-contained blocks
│   └── header/
│       ├── ui/Header.tsx         #   logo + nav + current-user; composes below
│       ├── model/
│       └── index.ts
│
├── features/                     # FSD: value-creating user actions
│   └── add-to-cart/
│       ├── ui/AddToCartButton.tsx
│       ├── model/useAddToCart.ts
│       ├── api/addToCart.ts
│       └── index.ts
│
├── entities/                     # FSD: business nouns
│   └── product/
│       ├── ui/ProductCard.tsx    #   canonical display of the noun (no actions)
│       ├── model/types.ts        #   Product type, store/schema
│       ├── api/getProduct.ts
│       └── index.ts
│
└── shared/                       # domain-blind foundation (segments, no slices)
    ├── ui/                       # ATOMIC LIVES HERE
    │   ├── atoms/
    │   │   ├── Button/
    │   │   ├── Input/
    │   │   └── Icon/
    │   ├── molecules/
    │   │   ├── FormField/
    │   │   └── SearchField/
    │   ├── organisms/
    │   │   ├── Modal/
    │   │   └── DataTable/
    │   └── index.ts              #   public API for the whole UI kit
    ├── api/
    │   ├── client.ts             #   base axios/fetch instance + interceptors
    │   └── index.ts
    ├── lib/                      #   generic helpers + hooks (useDebounce, formatDate)
    │   └── index.ts
    ├── config/                   #   env, runtime config, theme tokens
    └── consts/                   #   ROUTES, enums, magic values
```

Notes:
- `app` and `shared` have **no slices** — they contain segments directly.
- `pages`, `widgets`, `features`, `entities` are divided into **slices** (domain
  folders), each slice divided into **segments** (`ui`, `model`, `api`, `lib`).
- Inside `shared/ui`, the `atoms` / `molecules` / `organisms` folders are the
  Atomic vocabulary — an internal organization of the `ui` segment.

---

## 2. Segments reference

Standard segment names (group code by *technical purpose*):

- `ui` — components, styles, formatters for display.
- `model` — types, schemas, stores, business logic.
- `api` — request functions and data mappers for this slice.
- `lib` — helper code used by this slice.
- `config` / `consts` — configuration and constants (mostly in `shared`/`app`).

Don't create all segments up front. Start a slice with `ui` + `model`; add `api`
when it first talks to a backend, `lib` when helpers accumulate. Empty segment
folders are noise.

Avoid segment names that describe *essence* instead of *purpose* —
`components/`, `hooks/`, `types/` are poor segment names because they don't help
you find code by what it's for.

---

## 3. Public API and path aliases

**Sliced layers** (`pages`, `widgets`, `features`, `entities`): one `index.ts`
per slice, re-exporting only what's meant to be used elsewhere.

```ts
// entities/product/index.ts
export { ProductCard } from "./ui/ProductCard";
export type { Product } from "./model/types";
export { getProduct } from "./api/getProduct";
```

**Shared layer**: public API **per segment**, not one giant `shared/index.ts`.

```ts
// shared/ui/index.ts
export { Button } from "./atoms/Button";
export { Input } from "./atoms/Input";
export { FormField } from "./molecules/FormField";
export { Modal } from "./organisms/Modal";
```

Consumers import from the boundary only — never reach into internals:

```ts
import { Button, Modal } from "@/shared/ui";        // ✅
import { Button } from "@/shared/ui/atoms/Button";  // ❌ reaching past the public API
import { ProductCard } from "@/entities/product";   // ✅
```

**Path alias.** Configure `@/*` → `src/*` (tsconfig `paths` + bundler resolver)
so imports are absolute and the layer is always visible at a glance.

```jsonc
// tsconfig.json
{ "compilerOptions": { "baseUrl": "./", "paths": { "@/*": ["src/*"] } } }
```

---

## 4. Naming conventions

- **Layers**: fixed lowercase names — `app`, `pages`, `widgets`, `features`,
  `entities`, `shared`. Don't invent new layers; their semantics are
  standardized.
- **Slices**: domain names, descriptive, not generic. `add-to-cart`, `product`,
  `user-profile`. Pick one casing convention (kebab-case is common for
  multi-word slices) and keep it consistent.
- **Segments**: `ui`, `model`, `api`, `lib`, `config`, `consts`.
- **Components**: `PascalCase` files (`ProductCard.tsx`).
- **Atomic tiers**: `atoms` / `molecules` / `organisms` folders inside
  `shared/ui`.

---

## 5. Scaffolding a new project

1. Create the layers you actually need now. Most projects start with `app`,
   `pages`, `entities`, `shared` and grow `features`/`widgets` later.
2. Build `shared/ui` first with the atomic tiers and a UI-kit `index.ts`.
3. Set up `shared/api/client.ts` and the `@/*` path alias.
4. Add `app/providers` and `app/styles`; mount the router in `app`.
5. Add the first `entities` slice when a real business noun appears; add a
   `feature` when the first value-creating action appears.
6. Wire the FSD linter (section 7) early so violations are caught from day one.

Don't pre-build empty slices or every segment. The structure should grow with
the product.

---

## 6. Migrating an existing codebase

Incremental is fine — FSD can be adopted gradually.

1. **Stand up `shared/` first.** Move the obvious domain-blind primitives
   (buttons, inputs, modals, generic hooks, the api client) into
   `shared/ui` (sorted into atoms/molecules/organisms) and `shared/lib`/`api`.
2. **Extract entities.** Find repeated domain nouns (`User`, `Product`) and pull
   their types, stores, requests, and canonical display into `entities/<noun>`.
3. **Extract features.** Find repeated user actions and move each into
   `features/<action>`, leaving the dumb controls they use in `shared/ui`.
4. **Form widgets and pages.** Group business blocks into `widgets`, and make
   each route a `pages` slice that composes them.
5. **Fix import direction last.** Once things are placed, hunt for upward and
   sideways imports and resolve them (lift down or compose up).

Watch for the two highest-value wins during migration: pulling business logic
**out** of would-be `shared/ui` components, and replacing any Atomic
`templates`/`pages` folders with FSD `pages`.

---

## 7. Tooling and enforcement

The architecture is only as good as what's enforced. Recommend these:

- **Steiger** — the official FSD linter. Checks layer/slice rules, flags
  forbidden imports, unused/oversized slices, and other FSD best practices. Add
  it to CI.
- **ESLint import-boundary rules** — `eslint-plugin-boundaries` (or the
  `@feature-sliced` ESLint config) to make the "import only from below" rule a
  hard lint error rather than a convention.
- **Path alias resolver** — ensures `@/shared/ui` style imports resolve and keeps
  layer visibility in every import line.

With the linter in place, the import rule and public-API boundaries stop being
things people have to remember and become things the toolchain guarantees.
