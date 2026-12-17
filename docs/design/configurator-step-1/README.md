# Configurator design, step 1 (handoff)

Design for step 1 of the createawebsite.ca configurator: the Start screen and the nine question screens, at 1280 px
(desktop) and 390 px (phone). It was designed by Angelique with Claude in Claude Design, outside this repo, on
17 Dec 2026. It is a visual and behavioural reference to rebuild in the real stack, not code to paste in.

**Status: step 1 only, and not yet signed off as the phase 1 result.** Step 2 (the preview workspace) and step 3 (the
order screens with price and full deliverables) are not designed yet. The customer-site directions (brief §13 phase 1,
items 1–5) are a separate pass and are not here. Read `docs/DECISIONS.md` (entry of 17 Dec 2026) for where this
differs from the brief.

## What is here

| Path | What it is |
|---|---|
| `*.dc.html` | The 20 Claude Design canvas boards: `Main.dc.html` is Start at 1280, `Start-390.dc.html` Start at 390, then `Q1`…`Q9` each at `-1280` and `-390`. They need the Claude Design runtime (`support.js`), so open them in the Claude Design artifact, not a browser. |
| `static-previews/*.html` | The same screens as plain HTML. They open in any browser, but nothing is interactive. Fonts come from the machine, so they can differ from the final. |
| `../../screens/configurator-step-1/*.png` | Screenshots of every screen at 1280 and 390, taken from the static previews. |

## Screens and behaviour

Start, then nine questions, one per screen, "Question N of 9" with a progress bar. Back and Continue on every screen.
Every question screen has the helper mascot with a short lead line and the question, and a live preview of the
customer's example website beside it (desktop) or above it (phone), with a Desktop / Phone toggle.

| Screen | What the visitor does |
|---|---|
| Start | Reads "Let's get your business online", sees three facts (5 pages, 5 minutes to the design, 10 days to build and deliver), presses Start. The example site ends after its hero here. |
| Q1 business type | Types a business type or taps a suggestion chip; the chip fills the field. |
| Q2 business name | Types the name; it appears in the preview header. |
| Q3 services | Adds services, up to 6 ("Add another service"). All services share one service-page template with different content. |
| Q4 contact details | Phone, email, address, hours. Each is optional. |
| Q5 social links | Optional links. |
| Q6 colour palette | Steps through 8 sample palettes with a Next control; the preview recolours; picks one. |
| Q7 style | Picks one of three styles (Crisp, Warm, Bold: fonts and corners), then can override with any of 12 heading fonts and 8 body fonts (Google Fonts). Picking a style again resets the fonts. |
| Q8 logo | "Yes, I have one" or "No, create one for me" (auto-generated). Nothing is uploaded here. |
| Q9 language | English, Français or both. The last button is "See my preview" and links to `#` for now. |

The site has five pages: Home, Services, one Service page (a single template reused per service), About and Contact.
Services is the main landing page.

Hover and keyboard focus show a short tooltip on the three Start facts and on the Desktop / Phone toggle. The mascot
bobs and blinks. Both stop under `prefers-reduced-motion`.

## Design tokens

These are for the configurator's own pages. Customer previews keep their own tokens from `packages/site-kit` (the
sample "Tremblay Plumbing" site uses a navy and amber of its own).

| Token | Value |
|---|---|
| Accent (emerald) | `#0B9E71`, dark emerald text `#046A4B` |
| Emerald tints | `#E5F7F0`, `#D5F2E6`, `#EAF8F2`, `#BFE6D6`, `#A9E5CE`, `#C6EBDC`; lighter circle `#35C494` |
| Ink (buttons, text) | `#14161A`, pill-shaped buttons |
| Warm neutrals | `#F7F2EC`, `#F6F1EA`, border `#D9D1C5` |
| Mascot | pink `#D12E78` / `#FF5FA8` / `#FF86BE` in the earlier version; now green `#1F8A3A` / `#4DBE4F` / `#86DB67`, tufts `#2F9E44`, belly `#DDF7B8`, yellow sprout `#FFD23F` / `#FFB400`, on a `#FFF1C9` circle |
| Logo mark | two leaves (`#046A4B`, `#0B9E71`) with white circuit veins; ink stem with roots ending in nodes `#14161A`, `#F2478C`, `#FFD23F` |
| Heading font | Bricolage Grotesque (600 to 800) |
| Wordmark font | Sora Bold, "Create a" in ink and "Website" in `#0B9E71` |
| Body font | Geist (400 to 600) |
| Q1 suggestion chips | `#FFDCEA`, `#FFF0C2`, `#D5F2E6`, `#E6E0FA` |

Accessibility targets from the design brief: AA contrast, body text at least 16 px, visible keyboard focus, tap targets
of at least 44 px on the phone, room for French text about 30% longer.

## Not verified

- Animation, tooltips, the Q1 chip fill, "Add another service", the radio cards, the font chips and the Desktop /
  Phone toggle were checked on static renders and by Playwright hover, not in the live Claude Design runtime.
- Contrast was designed to AA but no ratios are listed; the 8 sample palettes in Q6 have not been checked against the
  brief's AA rule for text-on-colour pairings.
- The mascot, the logo mark and the wordmark are first drafts. Angelique may still change them.
