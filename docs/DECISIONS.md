# Decisions — createawebsite.ca

Kept by Claude Code. One entry per choice the brief left open, plus every `TODO(angelique)`. Newest first.

The open decisions and the inputs each phase needs are in `docs/configurator-brief.md` §3 and §14; keep those tables
and this log in step.

The previous project's log (the quote-first lander, 7–17 Sept 2026) is in git history at commit `3dcc7f6`, in
`docs/DECISIONS.md`.

## 2026-12-17 — configurator step 1 designed; the tool has its own brand, not "Menu du jour"

Angelique designed step 1 of the configurator (Start plus nine questions, at 390 px and 1280 px) in Claude Design. It is
in `docs/design/configurator-step-1/`, with screenshots in `docs/screens/configurator-step-1/`. Steps 2 and 3 (preview
workspace; order screens with price and full deliverables) are still to come, so phase 1 is not done: she has not picked
a customer-site direction, and this log records no choice for it yet.

**What she decided (24 Nov to 17 Dec 2026).**

- **The configurator is its own brand.** It does not use the Monkeys at Work "Menu du jour" sub-brand and has nothing to
  do with Monkeys at Work, but a mascot works. This replaces item 6 of the phase 1 text in the brief (§13) and the
  "createawebsite.ca's own brand" bullet in §1 for the configurator screens.
- **Colours.** No blue, and no orange (too close to Monkeys at Work). Emerald is the accent (`#0B9E71`).
- **Mascot.** A fluffy character, not a chat bubble, now green; 3D shading on the mascot only. No raised-thumb hands.
- **Logo.** A sprout drawn with circuit lines, with the wordmark "Create a Website" in a better font (Sora Bold).
- **Offer as shown on the screens.** A five-page website (Home, Services, one reusable Service page, About, Contact),
  Services as the main landing page; several services count as one template with different content; English, French
  or both; design ready in about 5 minutes; "10 days" to build and deliver; an auto-generated logo; social media
  links; the price shown at the end with the full deliverables.
- **Fonts.** The style step offers a range of Google Fonts (12 for headings, 8 for body text) on top of the three
  styles, so it is not always only three options.
- **Look and feel.** Clean and trustworthy like an AI chatbot screen, very visual, little to read, click-click-click,
  for small-budget business owners.

**What the screens assume that she has not confirmed** (`TODO(angelique)`):

- The services cap of 6 and that all services share one service-page template.
- Social links are optional.
- The Start screen says "10 days" and "about 5 minutes"; the brief says 10 business days from the day content is
  complete. Which wording goes on the site?
- Q6 shows 8 sample palettes that have not been checked against the AA rule for text-on-colour pairings.
- The mascot, logo mark and wordmark are first drafts and may change.

**What it affects.** Phase 2 builds the kit from the chosen customer-site frames, not from these screens; these screens
set the intake flow, the preview chrome and the configurator's own look for phase 3. The "Menu du jour" restore in §1
now applies to the MAW public pages only if she says so.

## 2026-12-10 — design is phase 1; every later phase moves down one

Angelique decided that design comes first as its own phase, because the section kit is built from the chosen design.
The old phase 1a (design round) becomes phase 1, and every later phase moves down one number and one date slot. The
MVP launch moves from the week of 8 Feb to the week of 15 Feb 2027.

**Old to new.** Entries below this one use the old numbers; read them through this table.

| Old | New | Target |
|---|---|---|
| 0. Spec | 0. Spec (done, merged 10 Dec 2026) | — |
| 1a. Design round | 1. Design | 14 Dec 2026 |
| 1. Foundation and section kit | 2. Foundation and section kit | 4 Jan 2027 |
| 1b. Elementor library | 2b. Elementor library | After phase 3 |
| 2. Intake, preview, swaps | 3. Intake, preview, swaps | 15 Jan 2027 |
| 3. Orders, admin panel and referrals | 4. Orders, admin panel and referrals | 22 Jan 2027 |
| 4. Content and handoff | 5. Content and handoff | 29 Jan 2027 |
| 5. Public site | 6. Public site | 5 Feb 2027 |
| 6. Test builds and MVP launch | 7. Test builds and MVP launch | 12 Feb 2027 |
| 7. Online deposit (after the MVP) | 8. Online deposit (after the MVP) | To be set |

**What changed.** The brief, `CLAUDE.md` and `README.md` use the new numbers everywhere a phase is named: the phase
table, the design section (now "Phase 1: design"), "Order matters", every "Blocks" and "Needed by" column, the
first-customers plan, the repository layout, the rules, and the inputs table. The MVP launch target in §0 is the week of
15 Feb 2027. Nothing else in the spec changed.

**The open question moves with its phase.** "Does phase 3 keep its 15 Jan 2027 target now that referrals are in it?"
is now "Does phase 4 keep its 22 Jan 2027 target now that referrals are in it?" (`TODO(angelique)`, §13 and §14).

## 2026-12-09 — finding the first customers, a launch price, and referrals

Angelique decided (recorded 10 Dec 2026):

- **No single trade.** The offer is marketed to every industry.
- **A launch ad test:** $500 in total, in Canada and the USA, in English and French, running until the budget is spent.
  Angelique runs this plan herself, alongside the build.
- **25% off for the first 20 customers:** $1,372.50 before tax in place of $1,830. The three test customers are among
  the 20.
- **Referrals, built in phase 3** with orders and the admin panel. Referrers earn 20% of the sale price, stacking with
  the launch discount, owed once the referred customer's site is delivered and paid in full. Anyone can register
  through a public sign-up form and must verify their email; a code works only after verification. Each referrer gets
  a code and a link, and the code is saved on the order when a customer arrives through the link. Referrers sign in by
  email link, with no password, and see only their own referrals and what they are owed, enforced by row-level
  security. Customers still get no accounts or logins. The admin panel gets a referrals view (who referred which order,
  the amount owed, mark as paid); the money is sent by hand until online payment exists (phase 7). The privacy page and
  consent text also cover referrer sign-ups.
- **One data file.** The discount rate, the number of discounted orders and the referral rate live in `offer.ts` with
  the price.

### What changed in the brief

- **§0:** the launch price and referrals in "What this is"; "not a customer account system" now says that customers
  never sign in to createawebsite.ca, and only the team and referrers do.
- **§2:** a launch price row and a referrals row in the offer table; the deposit row gives $686.25 at the launch price;
  the balance row says the team marks it received; `offer.ts` holds the three new numbers; the MVP list gains the launch
  price and referrals; payouts by hand until phase 7; "no customer accounts" notes that referrers sign in.
- **§3:** decision 4 names the launch price; decision 9 adds the referral terms to the launch blockers; new items I
  (finding the first customers), J (launch price) and K (referrals); items C, F and G cover referrer sign-in,
  verification and retention. Item A is closed: `main` is the default branch (checked 10 Dec 2026).
- **§6:** the referral code kept with the intake answers; the summary shows the launch price; a step 8 for delivery
  and the balance; a new `paid_in_full` state; edge cases for the last launch place and for invalid codes.
- **§7:** `referrers` and `referrals` tables, the referrer policies, the price and code fixed on the order;
  `submit-order` applies the launch price and keeps verified codes; new `referrer-signup` and `referrals` functions;
  `admin-order-action` marks the balance received and referrals paid.
- **§9** is now "Admin panel and referrals": §9.1 is the admin panel, which gains the balance-received action and the
  referrals view; §9.2 is new and specifies referrals.
- **§11:** a referrer rule; the privacy rule covers referrer sign-ups; `offer.ts` holds the discount and referral
  rates; "do not build customer accounts" notes that a referrer's sign-in is not one; phase 3's review covers referrer
  access.
- **§12:** the launch price on the home page, a link to the referrer sign-up, ad tags only after consent.
- **§13:** referrals join the modules; phase 3 is "Orders, admin panel and referrals", with its scope, checks and a
  `TODO(angelique)` on its target; phases 5 and 6 name the launch price; "Finding the first customers" replaces the
  "Outside the build" note.
- **§14:** the item A row is gone; new rows and additions for phases 3, 4 and 5.
- **§15:** checks for the launch price and referrals; "nobody outside the allowlist" now names signed-in referrers.

### Choices the brief made as a result

- **A `paid_in_full` order state after `delivered`**, set when the team marks the balance received. A referral is owed
  only once the site is delivered and paid in full, and until now nothing recorded the balance.
- **A separate `referrals` table** holding only what a referrer may see. Row-level security works on rows, not columns,
  so a referrer policy on `orders` would expose the customer's name and email. Referrers get no policy on orders,
  content, files or events.
- **The referrer page reads through a `referrals` function that queries as the signed-in referrer**, so row-level
  security, not the function's code, limits the result, and the browser still reaches Supabase only through edge
  functions (§4).
- **Being signed in proves nothing.** Anyone can create a referrer account, so admin policies check the allowlist,
  never just a session.
- **The code is issued when the email is verified**, so no unverified code exists to be used.
- **The referral code is kept in `sessionStorage`** with the intake answers. It survives a reload but not a new visit,
  sets no cookie and needs no consent. The latest referrer link followed counts. The MVP has no field for typing a code.
- **Referrers never see a customer's name, business or contact details**, only each referral's date, stage and amount.
  Sharing a customer's details with a third party would need its own consent under Law 25.
- **No bank details on the site.** The team arranges payment with each referrer directly.
- **The price, discount and referral code are fixed on the order when it is submitted**, so a later change to
  `offer.ts` changes no existing order.
- **The launch price counts orders**, since `offer.ts` holds the number of discounted orders. Proposed: an order takes
  a place when it is submitted and gives it back if it is cancelled. `submit-order` decides whether a place remains; if
  the last one goes while a customer is on the summary, they see the full price and confirm again. Phase 3 decides how
  the site stops showing the launch price once the places are taken.
- **The deposit at the launch price** is $686.25, 50% of $1,372.50 (the 50% is still proposed).

### New `TODO(angelique)`

- Whether phase 3 keeps its 15 Jan 2027 target now that referrals are in it (§13). Blocks phase 3.
- How the referral's 20% is counted: the brief reads it as 20% of the price before tax, after the launch discount
  ($274.50 at the launch price, $366 at full price), add-ons left out; and proposes that a referrer earns nothing on
  their own order (same email as the customer) (§9.2). Blocks phase 3.
- The referral terms shown at sign-up, and privacy and consent wording that covers referrer sign-ups (§9.2, §11).
  Blocks phase 5.

Also open, without a marker: item F (retention) now includes how long referrer records are kept. Blocks phase 3.

## 2026-11-24 (night) — a design round before the kit

Angelique agreed to settle the design before building the kit. Phase 1a runs in a design tool outside the repo: Claude
Design, after a Figma attempt built a website template instead of the tool. The configurator tool comes first, on its
own; style directions for customer sites (three, two palettes each) are a separate pass.
Phase 1 starts only once she has picked a direction. Why: the kit has dozens of variants and each gets an Elementor
twin, so changing the look after phase 1 or 1b costs double. Spec in the brief, §13 "Phase 1a".

## 2026-11-24 (evening) — visual system first; contact details; tax by location; licences

- **Visual system first.** Angelique wants a system that works visually before anything else: phases 1 and 2 (kit,
  intake, preview, swaps) on staging, with no backend. Orders and admin, content and AI, the Elementor library, the
  public site and payments become modules built afterwards, one at a time; their dates are reset once she has seen it.
  Phase 1b moves after phase 2 accordingly, and staging shows every variant whether or not its Elementor twin exists
  yet; the twin-gating rule applies to the live preview from launch.
- **Business name and contact details in the intake.** Phone, email, address or service area and opening hours, each
  optional, go into the spec (`contact`) and appear in the preview's header, contact section and footer.
- **Tax follows the purchaser's location**, under Monkeys at Work's registration numbers. "Build this" asks for country
  and province or state; prices are shown before tax. This replaces the open question about customers outside Canada.
  Phase 7's Stripe Checkout can calculate tax by location.
- **Under consideration: the first year of Elementor Pro, and of WPML for second-language sites, included** in the
  price. Renewals after that are open.

## 2026-11-24 (later) — decisions 1, 2 and 5: any business, Elementor, a paid second language

Angelique answered the three decisions that blocked phase 1:

- **Decision 1: any legal business, anywhere**, not one industry. The kit is generic: placeholder copy reads for any
  business and takes the customer's business name and type (`businessType` in the spec, in their own words). The team
  checks each order before invoicing the deposit and cancels any it will not build. What counts as illegal (proposed:
  in Canada or where the customer operates) goes in the terms of sale. Not decided: whether GST/QST applies to
  customers outside Canada (MAW's accountant), and prices stay in CAD for everyone (proposed).
- **Decision 2: customer sites are WordPress with Elementor, so customers can edit them.** This brings the cost the
  plan named: two matching libraries. The HTML kit still drives the preview; each section variant gets an Elementor
  template with the same id, presets become Elementor global fonts and palettes Elementor global colours, all exported
  into `packages/site-kit/elementor/`. A new **phase 1b** builds that library alongside phase 2, on a staging WordPress
  with Elementor Pro (item H). Rule: no variant is offered in the preview until its Elementor twin matches it in
  screenshots, so a customer is never shown something the team cannot build. Proposed: Elementor Pro on Hello
  Elementor, hosted by Monkeys at Work; the licence, and who owns it after handover, are open.
- **Decision 5: one language included, the second a paid add-on with a paid multilingual plugin.** Proposed: WPML,
  which works with Elementor. The MVP offers English and French customer sites; other languages are open.
- **Decision 6 follows:** customers edit their own content, so the care plan is hosting, updates, backups and security,
  not the route for edits. Price and whether it is required are still open.
- The build brief now names the Elementor template for each section and the global settings for the preset and
  palette. Phase 6's test builds are done in Elementor and handed over with an account that can edit the site; the
  WordPress role and handover guide are open.

## 2026-11-24 — Angelique's answers, and a fresh start

Angelique reviewed the first draft of the brief and ruled:

- **Start fresh.** The repository's old contents are removed: the lander kit, the quote engine, the site check, the
  workflows, the decision log and the screenshots. Nothing is carried as code. The brief's §1 lists the rules and the
  hosting lessons that carry over, and the "Menu du jour" brand assets are restored from commit `3dcc7f6` in phase 1.
  This also settles decision 3 (there is no old home page) and drops the site-check item.
- **Price: $1,830 CAD** before tax, not $2,000. The deposit stays at a proposed 50% ($915).
- **Angelique is the code owner, as `MAWAdmin`.** Claude sessions open pull requests from the same account, and GitHub
  does not let a pull request's author approve it, so `main` requires no approval: Angelique reviews each pull request
  and merges it herself as admin. `.github/CODEOWNERS` names `MAWAdmin`.
- **`main` is created** at `3dcc7f6`, so the fresh start goes in as a reviewable pull request. Making it the default
  branch is Angelique's step in GitHub: this session's GitHub access cannot change repository settings.
- **Colour palettes, not single colours.** Fixed five-colour palettes, browsed the way coolors.co shows them. Each
  palette maps its colours to the kit's roles and is checked for AA contrast at build time.
- **Stripe is the last phase, after the MVP.** In the MVP, "Build this" submits the order; Monkeys at Work invoices
  the deposit, and the team marks it received in the admin panel, which sends the customer their private link. Phase 7
  moves the deposit to Stripe Checkout.
- **An admin panel is in.** It replaces the plan's "no admin panel" rule and the draft's ClickUp-status webhook. The
  team moves orders through their states there; ClickUp keeps one task per order as the team's to-do.
- **AI drafting as proposed:** `claude-opus-5-5`, structured outputs, server-side refusal fallbacks, no invented facts.
- **Tax under the Monkeys at Work umbrella:** MAW's GST/QST registration numbers on every invoice.
- **`wphandyman.ca`:** the draft's note that it did not support choosing home trades was wrong and is withdrawn.
  Decision 1 keeps the plan's reasoning.

### Choices the brief made as a result

- **The private order link is sent only once the deposit is paid**, so uploads and AI drafting (which costs money per
  call) are never open to an unpaid order. Before that the customer gets an order-received email saying the invoice is
  on its way.
- **An unpaid order is cancelled and its personal data deleted after 14 days** (proposed, item F).
- **Admin sign-in is Supabase Auth with emailed sign-in links**, limited to an allowlist of Monkeys at Work addresses
  and enforced by row-level security on the server. No passwords.
- **The admin panel lives at `/admin/` on the same site**, `noindex`, in vanilla TS, bilingual, outside the Lighthouse
  budget but inside WCAG 2.1 AA.
- **Every order change is recorded** in `order_events`, naming who made it.
- **Customer files stay in private storage** and are downloaded from the admin panel, not copied into ClickUp or email.
- **Phase 1 now includes the foundation**: workspace, CI, deploy and staging workflows, and the restored brand, as well
  as the kit. It keeps its 14 Dec target, which makes it the tightest phase.

### Still open

(Superseded in part by the entry above.) Decisions 1, 2, 5 and 6 are proposed; decision 4 is confirmed for the price
only. Items A (no `main` branch), B
(Supabase project), C (email provider), D (which invoicing tool), E (ClickUp list), F (retention) and G (admin
allowlist) are open. See the brief §3 and §14.

## 2026-11-24 — direction change: a fixed-price configurator

Angelique's build plan of 24 Nov 2026 ("createawebsite.ca — Claude Code build plan", in Claude Docs) set the product:
a done-for-you website at a fixed price, sold from a short intake and an assembled preview, built by the team from a
brief and delivered in 10 business days, with the site saying plainly that it is template-based. Seven phases, one
pull request each.

Choices the brief made where the plan was silent, still standing after the answers above:

- **Home is always one of the pages.** The customer picks the rest, from Services, About and Contact, up to the limit.
- **Placeholder images are labelled blocks**, not stock photos.
- **Preset fonts must be licensed for customer sites** (OFL or similar) and self-hosted.
- **The order token** is 32 random bytes, stored only as a hash, and carried in the URL fragment so it never reaches
  server logs.
- **A new Supabase project** for createawebsite, with its migrations and functions in this repo (proposed, item B).
- **Upload limits:** JPEG, PNG, WebP; SVG and PDF for logos only; 10 MB per file; 40 files per order. SVGs are never
  rendered on our pages.
- **No Stripe.js, when Stripe arrives in phase 7.** Checkout is a redirect to a URL our function returns, so there is
  still no third-party script before consent.
