# AGENTS.md

Instructions for AI coding agents working in this repository.
Read this file first.

For the human-facing explanation of what this theme customises, see `README.md`.

---

## Project

Shamanicca — WooCommerce checkout child theme, built on **Storefront** (parent).
It handles only the WordPress-native pages the headless React storefront hands
off to: `/checkout`, `/cart`, `/checkout/order-received/`.

The Next.js storefront lives in `maubayuelo/shamanicca-ecommerce-graphQL` and is
**out of scope here**. Nothing in this repo may import from it or edit it.

| | |
|---|---|
| Production | `master.shamanicca.com` (SiteGround) |
| Local | Local by Flywheel — site `mastershamanicca`, domain `master.shamanicca.local` |
| Local theme path | `~/Local Sites/mastershamanicca/app/public/wp-content/themes/storefront-child` |
| Folder name | **must** be `storefront-child` — WordPress identifies themes by folder |

The storefront redirects to checkout with
`master.shamanicca.com/?headless_checkout=1&items=<databaseId>:<qty>:<size>`.
WooCommerce fills its cart from those params. On completion the theme sets a
`shamanicca_order_complete` cookie on `.shamanicca.com` that the React cart reads
to clear itself.

---

## Stack

WordPress 6.x · WooCommerce 11.x · PHP · Storefront parent theme ·
plain CSS (no preprocessor) · WooCommerce Stripe Gateway

**No build step. No node_modules. No compiled assets.** Edit and deploy directly.

---

## Verification — read this carefully

**There are no automated gates in this repo.** No lint, no typecheck, no test
suite. A change that "looks right" is not verified. The minimum bar before
reporting any PHP change as done:

```bash
php -l functions.php     # syntax check — ALWAYS run this
```

A syntax error here white-screens the page that takes payments.

Beyond that, verification is manual and the agent must state plainly which of
these were done and which were not:

1. Load `/checkout`, `/cart` and `/checkout/order-received/` — no PHP notices,
   no new console errors.
2. Check all three at **375 / 768 / 1440 px**. The layout has documented
   responsive quirks (see Known debt).
3. For anything touching checkout behaviour: place a **real test order** with
   Stripe in test mode (card `4242 4242 4242 4242`) and reach the thank-you page.
4. For anything touching analytics: verify in DevTools → Network, filtered on
   `collect`, that the expected event fires — and that it does **not** fire when
   consent is absent.

Never report a change as verified on the strength of one screenshot.

---

## Deployment

Production pulls from git:

```bash
cd wp-content/themes/storefront-child/
git pull origin main
```

Agents do not deploy. Stage the diff and describe it; the human commits, pushes
and pulls on the server.

**Never use the wp-admin theme editor.** It bypasses git, and the next `git pull`
either overwrites the change or conflicts.

---

## File structure

```
storefront-child/
├── functions.php    # all PHP hooks and WooCommerce customisations
├── style.css        # all custom CSS + design tokens in :root
├── splash.php
├── images/
└── README.md
```

`functions.php` is organised in **numbered sections with comment banners**
(`// 0. NOINDEX`, `// 1. ENQUEUE …`). Keep that structure: new code goes in the
section it belongs to, or gets its own numbered banner at the end. The README
carries a table mapping sections to hooks — update it when you add one.

---

## Conventions

- WordPress coding style: `snake_case` functions, tabs or 4 spaces consistent
  with surrounding code, Yoda conditions not required.
- Hooks are registered as anonymous closures passed to `add_action` /
  `add_filter`, matching the existing file.
- Escape all output: `esc_html()`, `esc_attr()`, `esc_url()`, `wp_json_encode()`.
- Never trust `$_GET`, `$_POST` or `$_COOKIE` — sanitize and compare explicitly.
- Environment awareness uses the existing pattern:
  ```php
  $is_debug = defined( 'WP_DEBUG' ) && WP_DEBUG;
  ```
  `WP_DEBUG` is `true` in Local, `false` in production.
- CSS: design tokens live in `:root` at the top of `style.css`. Scope new rules
  to the body classes the theme adds (`shamanicca-checkout`, `shamanicca-cart`,
  `shamanicca-thankyou`).
- Commits follow Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).

---

## Hard rules

Do not, without an explicit instruction saying so:

1. **Edit the parent theme.** Everything goes in this child theme. `storefront/`
   is updated by WooCommerce and any edit there is lost.
2. **Move or restructure the express-pay output buffer** (section 15b). Apple Pay
   and Google Pay render inside a Stripe iframe; moving that DOM node destroys
   the Stripe mount. The buffer captures the HTML at
   `woocommerce_checkout_before_customer_details` and re-emits it at
   `woocommerce_review_order_before_payment`. This is load-bearing.
3. **Remove the `:not(.select2-hidden-accessible)` scoping** on `select` rules.
   It exists because a global `width: 100% !important` broke Select2's hidden
   original and caused horizontal scroll on mobile.
4. **Remove the noindex** (section 0). `master.shamanicca.com` is checkout-only
   and must never be indexed. Both the `X-Robots-Tag` header and the meta tag
   stay.
5. **Touch the `shamanicca_order_complete` cookie logic.** The React cart depends
   on its exact name, domain and timing.
6. **Put Stripe test keys in production, or live keys in Local.** Check which
   `wp-admin` you are in before saving payment settings.
7. **Add a plugin or a dependency.** Propose first, wait.
8. **Commit, push, or deploy.** Stage and describe the diff instead.
9. **Write files during a READ or analysis task** — a report included. Findings
   go in the conversation.
10. **Touch anything under Known debt**, or any unrelated problem you notice.
    Report it and continue with the assigned scope.

---

## Known debt

Documented in `README.md` → "Known technical notes". Report, don't fix:

- **Storefront `col-full` responsive bug**: below ~1063 px Storefront switches
  `.col-full` from `margin: auto` to a fixed `margin-left`. Overridden with
  `margin: auto !important` on header and content.
- **Express pay placement** depends on the output buffer described in hard rule 2.
- **Select2 overflow** fix described in hard rule 3.
- `README.md` names the sibling repo as `shamanicca/web-app-graphql`; the actual
  repo is `maubayuelo/shamanicca-ecommerce-graphQL`.

---

## Analytics context

GA4 is live on the React storefront (`G-JN0HH00GNM`) with Consent Mode v2.
The storefront fires `view_item`, `add_to_cart`, `remove_from_cart` and
`begin_checkout`. **`purchase` belongs to this theme** and is the only GA4 event
that may be fired from here.

Consent crosses the subdomain in a cookie:

```
shamanicca_consent = v1:granted | v1:denied
domain .shamanicca.com, path /
```

Read it with an **exact match**, never a substring:

```php
$granted = ( $_COOKIE['shamanicca_consent'] ?? '' ) === 'v1:granted';
```

A missing, malformed or older-version cookie counts as **denied**. The version
prefix comes from `CONSENT_VERSION` in the storefront's
`src/lib/context/cookieConsent.tsx` — if that number changes, this theme's
expected string must change with it, in the same release.

`item_id` must be the WooCommerce **`databaseId`** (the numeric product ID), the
same value the storefront sends in the `headless_checkout` URL. Never the SKU,
never a WPGraphQL node id. Currency is `USD`.

---

## Working style

- Work in **one phase at a time** and stop at the end of each for review.
- Show the diff before applying anything that spans more than one file.
- When a task is ambiguous, ask one question rather than guessing and producing
  a large diff that has to be thrown away.
- Prefer the smallest change that satisfies the requirement.
- Comment only non-obvious constraints (Stripe iframe, Select2, consent gating,
  WooCommerce hook timing) — not what the code obviously does.
