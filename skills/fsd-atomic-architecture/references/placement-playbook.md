# Placement Playbook

Extended guidance for deciding where a piece of code lives. Read this when the
quick decision procedure in `SKILL.md` doesn't settle it cleanly.

## Table of contents

1. The boundary, restated
2. Master mapping table (component → home)
3. Tier rules inside `shared/ui` (atom vs molecule vs organism)
4. Hard cases and how to resolve them
5. Non-component code (hooks, types, stores, utils, styles)
6. Quick self-audit questions

---

## 1. The boundary, restated

Two zones, split by a single line:

- **Domain-blind zone** = `shared/`. Code here could be lifted into a totally
  unrelated product without edits. It never names a business concept.
- **Domain-aware zone** = `entities → features → widgets → pages → app`. Code
  here knows what a `User`, `Order`, or `Checkout` *is*.

If you can't decide which zone something is in, ask: *"If I deleted every
business concept from this project, would this code still make sense
unchanged?"* Yes → `shared`. No → an FSD layer.

---

## 2. Master mapping table

| Thing | Home | Why |
|---|---|---|
| `Button`, `Input`, `Icon`, `Spinner`, `Checkbox` | `shared/ui` (atom) | Indivisible, domain-blind controls. |
| `FormField`, `SearchField`, `Card`, `Avatar` (generic, image-in/text-in) | `shared/ui` (molecule) | Fixed combo of atoms, still domain-blind. |
| `Modal`, `Drawer`, `Tabs`, `Accordion`, `DataTable`, `Toast` | `shared/ui` (organism) | Big dumb composites configured purely by props. |
| `formatDate`, `clsx` wrapper, `useDebounce`, `useMediaQuery` | `shared/lib` | Generic helpers/hooks, no domain. |
| base `axios`/`fetch` client, request interceptors | `shared/api` | Transport, not a specific endpoint. |
| `ROUTES`, `API_BASE_URL`, theme tokens, env config | `shared/config` / `shared/consts` | App-wide constants/config. |
| `User` type + `userStore` + `getUser()` + `<UserCard>` | `entities/user` | A business noun: its model, api, default UI. |
| `Product` type + `<ProductCard>` (display only) | `entities/product` | The noun's data and canonical visual. |
| `LoginForm` (calls auth, sets session) | `features/auth` (or `features/login`) | A value-creating user action. |
| `AddToCartButton` (mutates cart) | `features/add-to-cart` | An action, not just a styled button. |
| `ToggleFavorite`, `EditProfileForm`, `SubmitReview` | `features/<action>` | Each is a discrete business verb. |
| Site `Header` (logo + nav + logged-in user) | `widgets/header` | Self-contained block combining entities + features. |
| `CommentSection` (list + add-comment) | `widgets/comment-section` | Stitches an entity (comment) and a feature (add). |
| `ProductCard` *with* an add-to-cart button | `widgets/product-card` | Entity display + a feature = a widget. |
| `HomePage`, `CheckoutPage`, `ProfilePage` | `pages/<page>` | Route-level composition. |
| `<QueryClientProvider>`, router setup, global CSS | `app` | App-wide wiring. |

---

## 3. Tier rules inside `shared/ui`

Once you know something belongs in `shared/ui`, pick the tier by composition,
not by importance:

- **atom** — cannot be meaningfully broken into smaller UI pieces. One control,
  one job. `Button`, `Input`, `Label`, `Icon`, `Text`, `Spinner`.
- **molecule** — a *small, fixed* grouping of atoms that is reused as one unit
  and has a single clear purpose. `FormField` = `Label` + `Input` + error
  `Text`. `SearchField` = `Input` + `Button`. If it's just "two atoms that
  happened to land next to each other on this screen," it's not a molecule —
  it's layout that belongs in whatever slice renders it.
- **organism** — a larger self-contained composite that is still 100%
  presentational: `Modal`, `DataTable`, `Tabs`, `Drawer`. The instant it needs
  to know about a domain concept, it leaves `shared/ui` and becomes a widget.

When unsure between molecule and organism, default to the **lower** tier
(molecule). Promote to organism only when the thing clearly composes multiple
molecules and stands alone.

The tier folders are an *internal* organization of the `ui` segment. The rest of
the app imports from `@/shared/ui` and never depends on whether something sits in
`atoms/` vs `organisms/` — so moving a component between tiers is a free,
non-breaking refactor.

---

## 4. Hard cases

**"It's a button, but it's domain-specific" (e.g. `BuyButton`).**
Split it. The *dumb* `Button` (styling, sizes, loading state) is a `shared/ui`
atom. The *action* (what happens on click — calling the purchase API) is a
`feature`. `BuyButton` = `features/buy` composing `shared/ui`'s `Button`. Never
put the purchase logic in `shared/ui`.

**A `ProductCard`: entity or widget?**
- Pure display of product fields, configured by props, no actions →
  `entities/product` (its `ui` segment). This is the entity's canonical look.
- Adds a buy button / favorite toggle / anything interactive that creates value
  → `widgets/product-card`, composing the entity's card + the feature(s).
Rule of thumb: an entity's UI shows the noun; the moment a verb is attached, it
graduates to a widget.

**A layout (e.g. `DashboardLayout` with sidebar + header slots).**
- A *dumb* layout shell that only arranges `children`/slots and knows no domain
  → `shared/ui` (organism) or, if app-global, `app`.
- A layout that renders the real `Header` widget and app navigation →
  `widgets` or `pages` (it's composing business blocks).

**A hook that calls the API for a specific entity (`useUser`).**
Domain-aware → `entities/user/model`. Only *generic* hooks (`useDebounce`) are
`shared/lib`.

**A form.** Forms are usually features (they perform an action). The *inputs*
are `shared/ui` atoms/molecules; the form that validates and submits to a
business endpoint is a `feature`.

**Something used by exactly one feature and never reused.**
It is not a design-system component. Keep it inside that feature's `ui` segment.
`shared/ui` is for things that are *both* domain-blind *and* genuinely reused.
Premature promotion to `shared/ui` is a common smell.

**Two features need the same sub-component.**
Don't cross-import between features (same-layer imports are forbidden). If the
shared piece is domain-blind → push it down to `shared/ui`. If it's
domain-aware → push it down to `entities`. If neither fits, the two features may
actually be one, or the shared piece is really a widget composing them.

---

## 5. Non-component code

- **Types / interfaces** — live with the slice they describe. `Product` type →
  `entities/product/model`. A generic `Nullable<T>` → `shared/lib` (or
  `shared/types` if you keep one).
- **Stores / state** — domain state goes in the relevant slice's `model`
  (`entities/cart/model`, `features/auth/model`). Global app store wiring goes in
  `app`. There is no state in `shared/ui` beyond local component state.
- **API request functions** — endpoint-specific calls go in the owning slice's
  `api` segment (`entities/user/api/getUser.ts`). The base client/transport is
  `shared/api`.
- **Utilities** — domain-blind → `shared/lib`. If a "utility" needs to import an
  entity, it isn't a utility; it's slice logic.
- **Styles / tokens** — design tokens, theme, reset, global CSS → `shared/config`
  (or `app` for truly global stylesheets). Component styles live next to their
  component.

---

## 6. Quick self-audit

Before committing a file's location, confirm:

- [ ] Does this import only from layers strictly below it? (No upward, no
      sideways.)
- [ ] If it's in `shared`, does it name zero business concepts?
- [ ] If it's an `entity`, does it describe a noun without bundling a user
      action?
- [ ] If it's a `feature`, does it represent one clear value-creating action?
- [ ] If it's a `widget`, is it a reused composite block (not a whole page, not a
      single atom)?
- [ ] Is it exposed only through the slice's public `index.ts`?

Any "no" means reconsider the placement.
