# Current state — PVF Order Planner

Updated: 2026-11-20

## 2026-12-23: Brighton pickup skips closed Sundays

- `CLOSED_SUNDAYS` in `docs/app.js` lists Sundays with no market: Dec 27, 2026 and
  Mar 28, 2027. The planner had shown Dec 27 while the store started at Jan 3.
- The dates are not read from GrazeCart. A new closure goes in GrazeCart schedule 18,
  the delivery map and here, all three together.

## 2026-11-20: route links and starter shopping lists

The embedded and standalone planner accept `?zone=buffalo` or
`?zone=rochester`, with `#zone=` as a fallback. An explicit valid route wins
over a saved choice. `?preset=starter` opens the two first-order lists.
They use the same inventory, weights, prices and item controls as the monthly
plan. A list pauses when an ingredient is unavailable, a price or weight is
missing, the daily feed is stale, or the estimate falls below its threshold.
No new products or fulfillment settings. Phone checks cover both markets,
returning visitors, the cutoff shown next to checkout, and paused lists.

## brighton-pickup branch (unpushed)

- Local branch `brighton-pickup`, NOT pushed, NOT on main. Adds a third Step 1 option,
  "Brighton pickup, Sundays" (order by Saturday 11:59 PM, no minimum, no fee).
- `nextBrightonPickup(now)` in `docs/app.js`: next Sunday, deadline the Saturday before
  at 11:59 PM; after that cutoff (including any time on Sunday) it returns the following Sunday.
- For brighton: delivery fine print, the $100/$200 meter and status line, the results
  header/sub-line and the how-to steps use pickup wording. Meal math and sizing are unchanged.
- Zone is not read from the URL or embed.js; only the saved localStorage zone, now validated
  (unknown value falls back to Rochester).
- Test added in `tests/planner-math.test.mjs`. Run: `node --test tests/planner-math.test.mjs`.
- Still needs Brian's OK before push (customer-facing).

## 2026-11-17: prices were null for a week; scraper fixed

- From the 11-11 scrape on, every `price` in `inventory.json` was null: GrazeCart moved
  the price into `<meta itemprop="price" content="...">`, so the text read came back
  empty. `parse_products` now reads the `content` attribute first and takes `/lb` from
  the offers block (commit 20c5420, Brian's yes).
- Verified: manual scrape run 44191902530 published 49 products, 0 null prices
  (pork chops 14.75/lb, half hog deposit 100 each); health check run 44192143585
  passed and closed issue #5.
- Lesson: the health check DID fail from 11-11 and opened issue #5, but nobody reads
  GitHub issues. The failure surfaced only when the Tuesday Draft crashed on 11-17.

## 2026-11-10: Rochester January 2027 is Sat Jan 9

- `DATE_EXCEPTIONS` in `docs/app.js` gained `"rochester:2027-1": 2` (order by Thu
  Jan 7). Brian chose Jan 9 over Jan 2, which falls on New Year weekend.
- The same change went into the delivery map. GrazeCart schedule 15 now has
  Jan 9, Feb 6 and Mar 6, 2027.
- Checked with Node: the rule returns Dec 5, Jan 9, Feb 6, Mar 6 for Rochester
  and Nov 14, Dec 19, Jan 16, Feb 20 for Buffalo, matching the store.
- The planner still computes dates by rule and does not read GrazeCart. Any
  future one-off date needs an exception here and in the delivery map.

## Status: LIVE + LINKED IN NAV (2026-07-06)

Order Planner is in the main site navigation (position 3: Shop Now, About
Us, Order Planner, Pickup Locations, ...) — added via My Site → Menu Editor
→ Main Menu, "Order Planner" custom page checkbox → Add to Menu (auto-saves;
no explicit Save button; drag-reorder resisted synthetic drags but position
3 is fine). Verified on live storefront. Launch remaining: July delivery
email section, Brighton QR card.

## Status: built, tested locally, deploying

- Scraper works against the live store: 50 unique products across 7
  categories, sold-out detection verified (lamb all out, shoulder steaks,
  turkey ground/thighs). Dedupe handles items listed in two categories
  (freezer bundles appear under both freezer-bundles and pork).
- App tested in local preview: default family build, small sub-$100 build,
  swap (recomputes qty to cover same servings), remove, mobile viewport,
  zone switching. Delivery dates verified against the live site banner
  (Rochester Jul 11 / deadline Jul 9; Buffalo Jul 18 / deadline Jul 16).
- Prices refreshed 2026-07-06 vs the May design snapshot (several changed —
  whole bird now $7.50/lb @ 4 lb avg).

## Decisions this session

- Variety rule: about one distinct cut per 2.5 meals per group, so small
  households get the farm's default picks instead of one of everything.
- Kids count as 0.6 adult servings.
- Freezer bundles, hog deposit, and Farm Supporter Program are excluded
  from meal math (`group: "other"`).

## Post-launch tweaks (2026-07-06, same day)

- Live recalculation: after the first "Build my order," every input change
  rebuilds the list immediately (button becomes "Rebuild my order").
  Rebuilds intentionally reset manual swaps/removes.
- Total card now carries the month framing + per-plate line: "One delivery
  covers about N dinners, M breakfasts and L lunches of leftovers... about
  $X.XX a plate" (meat cost / all meat servings incl. leftovers; eggs and
  stock excluded from plate math).
- Copy pass: "with our meat" on both meal steppers (fish/beef nights
  excluded by wording), plainer section header.

- Dinners question reframed after Brian's test: it now asks for dinners
  built around farm meat, not all home cooking ("Pasta night and leftovers
  night don't need us"), default 3/week. Brian's $731 test build was correct
  math but assumed farm meat at every home dinner.
- Deploy note: `git push` must be run from PowerShell on Brian's machine
  (Bash tool can't run credential helpers).

## One-click cart fill — VERIFIED end-to-end (2026-07-06)

- `addAllToCart()` in app.js: same-origin only. Per plan line: fetch
  `/store/product/<slug>`, lift the `theme.add-product-button` component's
  `wire:snapshot`, POST `/livewire/update` with qty stacked `addToCart(id)`
  calls + CSRF from `#csrfToken`. One POST per product carries full qty
  (verified: 2 stacked calls -> cart line (2)).
- Verified live on parkviewfamilyfarm.com with Brian's signed-in session:
  button filled cart and redirected to /cart. Signed-out flow verified too
  (friendly message; GrazeCart customer sessions expire aggressively).
- `embed.js`: two-line paste for a GrazeCart custom page
  (`<div id="pvf-order-planner"></div>` + script tag) pulls markup/styles/
  logic from GitHub Pages; site header unaffected; planner looks native.
- On github.io the button stays hidden (link-list fallback).
- Fragility note: this rides GrazeCart's internal Livewire mechanism —
  a platform update could break the button; fallback is the link list.
- **PAGE IS LIVE (2026-07-06): https://parkviewfamilyfarm.com/order-planner**
  (GrazeCart admin page id 7, HTML widget with the two-line embed snippet).
  UNLINKED — not in site nav yet, pending Brian's click-through sign-off.
  Launch next: nav link, July delivery email, QR card at Brighton booth.

## Brand inheritance + card cleanup (2026-07-06, after Brian's review)

- Embedded page inherits GrazeCart theme tokens (`--action-color`,
  `--text-color` from theme-variables.css) so a site rebrand carries over
  automatically; github.io keeps its own fallbacks (cream bg standalone
  only, white when embedded).
- Per-line qty stepper (Brian request): − / + on every order line, live
  totals/covers/per-plate recalc; minus floors at 1, remove stays explicit.
- Add-a-line-item (Brian request): dashed "+ Add more <group>" per section
  (in-stock products not already in plan, 1x + stepper from there) and a
  bottom "+ Add something we didn't include" catch-all for skipped groups.
  Full edit loop on results: swap / − + / remove / add.
- How-to card on-site = one button + one deadline sentence; manual steps
  and "Open the store" are github.io-only. Gotcha fixed: our display rules
  beat the `hidden` attribute until `[hidden]{display:none!important}`.
- github.io assets cache for 10 min (Pages max-age=600) — after a deploy,
  the embedded page can serve stale CSS/JS briefly; it self-heals.

## Health monitoring (2026-07-06)

- `scraper/health_check.py` probes the LIVE system outside-in twice daily
  (10:47 + 22:47 UTC via `.github/workflows/health.yml`): github.io assets,
  inventory freshness (<30h) + sanity, embed present on /order-planner,
  nav link present, GrazeCart cart-mechanism platform markers (Livewire v3
  snapshot markup, /livewire/update, csrfToken, addToCart surface —
  sessionless probe; the signed-in component itself isn't visible logged out).
- Failure → opens/updates a GitHub issue labeled `health` on this repo
  (Brian gets the notification email) + the run fails (second email channel).
  Recovery → auto-closes the issue. No secrets, no external services.
- Side benefit: the daily scrape commit keeps the repo active, so GitHub's
  60-day auto-disable of scheduled workflows never triggers.

## Math audit (2026-08-01, Codex, read-only)

> Historical audit record. All five implementation defects below were fixed
> locally on 2026-08-02; see the verification section that follows.

- Audited the live GitHub Pages calculation code against the live inventory
  snapshot scraped 2026-08-01 11:35:58Z. Exhaustively checked every allowed
  household size, dinner count, protein-weight combination, and leftovers
  setting. No planner code, live site, cart, or GrazeCart setting was changed.
- **High priority:** dinner targets are split by protein and each protein is
  rounded up independently by `fillGroup()`. The default household requests
  12.99 dinners/month but receives 15 by the planner's own serving assumptions
  (48 servings versus a 41.568 target). A one-adult, one-dinner/week plan can
  reach 13 dinners against a 4.33-dinner target (3.00x) when spread across
  chicken, pork, and turkey. Across the tested range meat never underfilled;
  overfill is the systematic risk.
- **High priority:** the "Plan bigger cuts so leftovers cover lunches" toggle
  currently changes no chicken, pork, or turkey rotation. The on/off rotations
  are identical because the leftover penalty only ties later cuts and the
  stable sort preserves the original order. It only changes displayed leftover
  and per-plate math.
- **Medium priority:** the month summary pools fractional servings across
  proteins while each protein section floors separately. In the default plan,
  sections claim 5 chicken + 5 pork + 3 turkey dinners, but the month summary
  claims 15 dinners from the same 48 servings.
- **Medium priority edge case:** after manual removals, if remaining meat is
  less than one family meal, `renderMonthSummary()` has positive servings but
  no whole meal part and can render "covers about undefined".
- **Low priority:** egg dozens use `Math.round(weekly * 4.33)`, so 1 dozen/week
  produces 4 dozen (7.6% below 4.33) while meat always rounds upward. Visible
  line-item rounding can also differ from the displayed subtotal by up to two
  cents in the tested input range.
- Passed checks: 4.33 weeks/month and 0.6 adult-equivalent per child are applied
  consistently; serving/package multiplication, swaps, price-by-average-weight,
  subtotal arithmetic, $100/$200 comparisons, and 2026 Rochester/Buffalo date
  rules are mechanically correct. Serving yields and the 0.6 child factor remain
  business assumptions requiring Brian's judgment, not independently sourced
  facts.

## Math fixes (2026-08-02, Codex, published)

- Replaced independent per-protein target rounding with a whole-month family-meal
  allocation, followed by package-aware filling. The default now supplies 42
  dinner servings against a 41.568-serving target: 13 family dinners instead of
  15. The default total is $515.20, including 5 dozen eggs.
- The variety budget is now global (about one distinct cut per 2.5 requested
  meals). Small varied plans no longer force one package from every selected
  protein, and single-cut plans choose the practical package size with the least
  overage.
- The leftovers toggle now changes the automatic rotation: off uses portion cuts
  when available; on may select whole birds, roasts, turkey breasts, or
  spatchcock chickens. Those larger cuts remain available through swap/add even
  when automatic leftovers are off.
- Month totals now add the same whole family-meal counts shown in each protein
  section. Sub-meal manual plans show a useful explanation instead of
  `undefined`. Egg dozens round up to cover 4.33 weeks, and the subtotal now sums
  the same rounded line prices shown to customers.
- Added nine repeatable planner-math tests. An exhaustive run across every
  allowed household size, meal count, nonzero protein-frequency combination,
  and leftovers setting found no dinner or breakfast underfill and no visible
  price mismatch. Worst dinner coverage was 1.386x target, caused by indivisible
  two-serving packages, versus 3.002x before the fix. All 2026 route-date rules
  still pass.
- Browser smoke testing passed for the default order, leftovers off, and a tiny
  one-adult plan. The page produced no browser warnings or errors.
- Brian explicitly approved publishing the fixes on 2026-08-02. They were pushed
  to `main`, which publishes the GitHub Pages planner used by the live embed.

## Open items

- Linked from parkviewfamilyfarm.com, but not yet announced to customers.
  Ideas: link in the monthly delivery email or add a QR card at market.
- Serving/leftover numbers in `META` are informed estimates. Brian should
  gut-check bacon (4 servings/lb) and the turkey rotation.
- December 2026 Rochester date: rule says Dec 5 (matches the override
  added 2026-07-04). GrazeCart January override maintenance still manual.
- Consider a shareable link that encodes the plan (query params) so
  customers can send their list to a spouse.


## 2026-12-07: starter orders swap sold-out items

Both starter orders read "unavailable" because eggs sold out. Each starter item can now list alternates; sold-out eggs swap to ground pork (2 packs in the first order, 3 in the larger), and the card lists what is actually in it. Tests now read a frozen stock snapshot, `tests/fixtures/inventory.json` (docs/inventory.json from 2026-11-30, commit 249cab3), so they no longer fail whenever something sells out. 11/11 pass. Note: GitHub runs the "daily ~6:17 AM" scrape hours late (1:45 PM ET on Dec 5 and 6); starter orders hide themselves when stock data is over 30 hours old.
