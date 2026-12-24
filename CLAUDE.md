# Wealth Dashboard — project guide for Claude

A personal, single‑file, client‑side‑encrypted wealth dashboard for Simon (owner:
`simonherbert30`, simon.cedric.herbert@gmail.com). This file is auto‑loaded by Claude
Code — read it first. For the full narrative of how the app was built and every decision
behind it, see [`docs/CONTEXT.md`](docs/CONTEXT.md).

## What it is
- **`index.html`** — the entire app: one HTML file with an inline `<script>` and inline
  `<style>`. No build step, no framework. Deployed as a static site on **Vercel** from this
  GitHub repo (`simonherbert30/wealth-dashboard`), auto‑deploying on push to `main`.
- Password‑gated. All user state is **AES‑GCM encrypted (PBKDF2, 250k iters)** in the
  browser before it is stored or synced — it never leaves the browser readable.
- **Sync**: serverless `api/state.js` ⇄ Vercel Blob (`wealthdash/<key>.json`). The sync key
  is `kdfHex(password)`. Code pushes never touch user data.
- Tabs: **01 Net worth · 02 Investments · 03 Salva 40 · 04 Gifts · 05 Wealth · 06 Cash flow
  · 07 Self‑made**. "Salva 40" is Simon's flat and has sub‑tabs: Property & mortgage / Costs &
  upkeep / Market & value. 06 Cash flow holds both income and expenses.

## Repo layout
- `index.html` — the app (the only thing you normally edit).
- `api/state.js` — sync serverless function. **MUST stay git‑tracked** (see gotcha below).
- `package.json` — dep `@vercel/blob`; `npm run check` runs the syntax checker.
- `scripts/check-syntax.mjs` — parses the inline script; run before every push.
- `site.webmanifest`, `apple-touch-icon.png`, `favicon-32.png`, `icon-192.png`,
  `icon-512.png` — PWA / iOS home‑screen icons (gold gradient, dark ascending bars).
- `CLAUDE.md` (this file), `docs/CONTEXT.md` — context for future sessions.

## Deploy flow
**In a cloud session (working directly in this git repo):**
1. Edit `index.html`.
2. `npm run check` — must print `check-syntax: OK`.
3. Sanity: `<div>`/`</div>` counts must balance (`grep -o '<div' index.html | wc -l` ==
   `grep -o '</div>' index.html | wc -l`).
4. Confirm `git ls-files api/state.js` still lists it.
5. Bump the build tag (see below), commit, push to `main`. Vercel auto‑deploys; check
   status via `gh api repos/simonherbert30/wealth-dashboard/deployments`.

**In the local desktop session:** the source of truth is the OneDrive working copy
`…/Wealth Dashboard/index (1).html` (that folder is **not** a git repo). The flow is: edit
that file → clone the repo to a scratch dir → copy it over `index.html` → check → push.

⚠️ **Keeping local and cloud in sync:** `index.html` in git is canonical. If you edit in the
cloud, then before working locally again copy git's `index.html` back onto the OneDrive
`index (1).html` first, or local edits will clobber the cloud changes on the next push.

## Gotchas (these have bitten before)
- **`api/state.js` must stay tracked.** Copying only `index.html` into a fresh clone and
  running `git add -A` can silently stage the *deletion* of `api/state.js` if the clone
  lacks it → sync 404s → app shows "Device only · sync down". Always verify with
  `git ls-files api/state.js` before pushing; restore with `git checkout <goodsha> -- api/state.js`.
  Blob data survives regardless — only the function goes missing.
- **Build tag**: a visible build string lives in the gate note near the bottom of
  `index.html` (search `Build ` + a date, e.g. `Build 16 Sep 2026 · …`). Bump it every
  deploy so the user can confirm a fresh build loaded.
- **`.card` has no padding** of its own — only variants like `.mort-panel` / `.own-card` do.
  A bare `.card` needs its own `padding`.
- **iOS auto‑zoom**: any focused text input with `font-size < 16px` makes iOS Safari zoom in
  and stay zoomed. All gate + modal inputs are set to **16px** — keep them there.
- **`normNum()`** parses European numbers; comma with ≤2 trailing digits = decimal (so
  "5000,5" → 5000.5, not 50005).
- **Numbers/format**: European (`.` thousands, `,` decimal). Helpers: `$(id)`,
  `set(id,txt)` (null‑safe, uses `textContent`), `eur()`/`eur0()`, `V('--var')`, `clone()`.
- The scratchpad clone's `.git` has repeatedly gone missing between local sessions — just
  re‑clone fresh (`git clone --depth 1 …`) when that happens.

## Key domain facts
- **Salva 40** = flat at Carrer de Salvà 40, Poble‑sec, Barcelona. Bought 24 Apr 2026 for
  €340k, 50/50 with Luciana, €272k CaixaBank mortgage. Surfaces: 67,45 m² útil / 75–76 m²
  registry / ~86 m² built. Carried at the **average of three valuations, €346.854,56**;
  Simon's 50% = **€173.427,28**, marked across the whole net‑worth history
  (`propRevalV1` → TINSA alone, `propRevalV2` → TINSA/Tecnocasa average, `propRevalV3`
  → the three‑way average with Housfy). `propValue` is **derived** from the
  `VALUATIONS` array (the non‑`paid` entries, averaged, halved), not typed in.
- **Deployment plan** (Investments): €30k (Jun 2026), €15k (Jul), €15k (Aug) done, then €5k
  VWCE/month + €2k bonds + €1k gold for the first 5 forward months — Sep 2026 through
  **May 2027**, €120k in all. Anchored to a fixed `_f0` so month labels don't drift;
  **`_doneThru` in `buildDeploy()` is the only thing to bump** as each month is deployed
  (**Dec 2026 deployed** as of 3 Dec 2026 — €92k done, €28k left: €25k VWCE + €2k bonds
  + €1k gold), and every “deployed / still to deploy” figure derives from it, the KPI card
  and the dip card's Phase 1 included.
- **Dip‑buy card** (Investments, reworked 5 Nov 2026). Phase 1 now reads off `buildDeploy()`
  too — last month, months left and € left are all derived, after its hardcoded “through
  November / Buy €20k / €30k” went stale against the €5k rungs. A tier pulls **1 or 2
  later VWCE rungs forward** (€10k / €15k at a €5k rung); bonds and gold keep their
  schedule, and the total never changes. `.dip-phase h3` is **`display:flex`**, so an
  inline `<span>` in a phase heading becomes its own column and shatters the title on a
  phone — the derived dates live in the lead `<p class="pl">` for that reason.
  A footnote spelling out that the tiers are a discipline rather than an edge, and the
  rules “no leverage, no new debt” and “re‑arm only after recovery”, were **removed at
  Simon's request on 5 Nov 2026** — don't reinstate them unasked. Phase 2's remaining
  rules are: one trigger per tier, monthly closes, never empty at −10%, keep normal
  buying on top.
- **“Without the flat”** (Net worth hero, 24 Dec 2026): net worth with the flat taken
  out, right under the headline figure. Built **by exclusion** — every account except
  `salva`, `mortgage` and `lu_debt` (Luciana's house debt, the receivable that came with
  the purchase) — so a new account counts here automatically unless it belongs to the
  flat. Splitwise stays in (not flat‑related). The line under it splits the figure into
  Invested / Savings / Cash / Owed to you, plus % of net worth. The older *Equity +
  savings + cash* KPI is near the same number but leaves out all receivables.
- **Invested & investable table** (Investments, 5 Nov 2026). Rows list exactly the ids
  `heldTot` sums — `vwce`, `vagf`, `gold`, `degiro`, `trade_republic`, `revolut_sav` — so
  they add up to the *Held now* footer. Before this the Revolut bond and gold legs were
  counted in the total but had no row, and two hardcoded PLAN rows still showed the full
  €10k/€5k sleeves after three months had been bought. The PLAN rows now show only what
  is **still to buy**, read off `buildDeploy()`, and vanish once bonds and gold finish (Jan
  2027). If you add a held account to one list, add it to the other.
- **Degiro in the Update modal** (5 Nov 2026). The top **Update** button lists Degiro, but
  its account value is *derived* (`saveDegiro()` sets it to positions + free cash), so
  picking it hides the value field and shows **Update Degiro positions →**, which opens
  the holdings editor (`openDegiro()`). Never let a raw total be typed for Degiro: the
  *Inside your Degiro account* breakdown would stop summing to the account. The rename /
  delete fields are hidden for it too.
- **Income (06 Cash flow → Income)** comes from ZF payslips (nóminas) via `INCOME_SEED`
  rows `[ym, total, extra, vouchers]`: **total = líquido + the €200 Edenred ticket
  restaurante** (a spendable card, counted as income); `extra` is the paga extra (June
  and December). There is no editor, so boot **syncs `state.income` to the seed on every
  load** (adds missing months, overwrites changed ones; skipped in demo) — a new payslip
  needs only its row. Aug–Nov 2026 added 22 Dec 2026 (líquido 2.405,18 / 2.405,18 /
  2.401,39 / 2.390,72 as IRPF rose 21,68 → 22,10%). **December 2026 holds only the paga
  extra (net 2.648,60)** until the regular December payslip arrives: then make the row
  `["2026-12", líquido + 2648.60 + 200, 2648.60, 200]`. A month whose salary is still
  missing (total − extra − vouchers ≈ 0) counts in the ZF total and the chart but not as
  the latest month, the 12‑month window, the year‑ago comparison or a full year.
  Only amounts go in the repo — **never the NIE, Social Security or CCC numbers** printed
  on the payslips. The salary history in this public repo was flagged to Simon repeatedly.
- **Gifts** total €163k (dad €146k + grandmother €17k); €7k (cash + undated) never
  prescribes. ISD prescription = gift date + 30 business days + 4 years (STS 30‑11‑2020).
  **€155k is "safe" ≈ 6 Nov 2028** (all 2023–2024 gifts prescribed) — the Gifts tab has a
  live countdown card to that date.
- **Valuations — four numbers, do not conflate them.** TINSA **€380.564** (24 Feb 2026) is
  the regulated mortgage appraisal. He **paid €340.000** (24 Apr 2026). **Tecnocasa**, an
  estate agent, valued it at **€280.000–310.000** (3.500–3.875 €/m² on 80 m²) on
  **30 Oct 2026** as a recommended *asking* range — non‑binding, ~30‑day validity, no legal
  standing. Both their figures sit below the 3.919 €/m² floor of their own “most common”
  band and under the 4.383 €/m² barrio average they quote on the same page, so read it as
  a fast‑sale floor rather than the flat's value. Shown on Salva 40 → Market & value.
  **Simon chose (30 Oct 2026) to carry the flat at the AVERAGE of the two**:
  (380.563,69 + 295.000) / 2 = **€337.781,85**, his half **€168.890,92** — €21.390,93 less
  per half than TINSA alone, and within €2.218 of what he paid. Tecnocasa's single figure
  is the **midpoint** of its range. `propRevalV2` re‑marked the whole history, so the
  net‑worth line does not step down on the day the report arrived. Anything quoting the
  carried value (the balance‑sheet row and its tooltip, the 50/50 recon note, the TINSA
  badge, the Tecnocasa card, the gross rental yield — now ≈4,8% — and the rental
  footnote) was updated with it; **grep for the old 190.282 / 190281 before assuming
  otherwise.**
  **Housfy** (30 Nov 2026) is an **automatic online estimate** (AVM, no visit):
  **€365.000**, quick sale €347.000 → maximum €420.000, 4.866,67 €/m² on 75 m²; rent
  €1.300/mo (€1.000–1.450, 17,32 €/m²), within €45 of the tab's own Generalitat‑based
  ≈€1.345. It prices the flat ~12% above the official 4.357 €/m² barrio average — the
  mirror image of Tecnocasa's under‑pricing. **Simon chose (30 Nov 2026) to carry the
  average of all three valuations** (TINSA, Tecnocasa midpoint, Housfy) =
  **€346.854,56**, his half **€173.427,28** (+€4.536,36 vs the two‑way average, 2% over
  what he paid). Salva 40 → Market & value has a Housfy section and an **“Every valuation
  on one line”** strip (`#valStrip`, built in `initStatic()` from `VALUATIONS`): estimates
  in one neutral, the carried value alone in brass `#E2C27F` (a lighter brass step:
  `--brass` sits at ΔE 14,8 against `--muted`, under the 15 floor). Gross rental yield is
  now ≈4,7%. Privacy: the Salva 40 property card **already** shows the floor/door
  (`3º 1ª`), the finca number and the cadastral reference — pre‑existing, and flagged to
  Simon on 30 Nov 2026 since this repo is public; removing them is his call, and they
  would stay in git history regardless. Don't add more identifiers of that kind.
  Adding a valuation: append to `VALUATIONS`, add a `propRevalV4` copy of V3, and grep the
  Market & value copy for the old figures (346.855 / 173.427), which are quoted in text.
- **Demo login (7 Oct 2026)** — rebuilt from the friend‑mode code that was removed on
  16 Sep and left dead; the identifiers are now `demoMode` / `DEMO_PW` /
  `publishDemoMirror`. A **View the demo** button sits under Unlock on the gate
  (`#gateDemo` → `unlockDemo()`); typing **`salva40demo`** as the password does the
  same thing. Either loads a read‑only view
  where every tab is browsable but all amounts are blurred **except the Salva 40 tab**.
  - The blur is cosmetic. The privacy is `demoScramble()`: the mirror the owner
    publishes is scrambled *before* encryption, so the real figures never leave the
    owner's browser. Income and expenses are not mirrored at all.
  - **Two scaling factors, drawn fresh per publish.** `f` scales the private values;
    `g` scales what is already public in `index.html` (the Salva account, the
    mortgage, history's Real estate). With one factor, dividing the mirrored Salva
    value by the constant printed in this file recovers it and unravels everything.
    Degiro holdings get a factor each, because `DEGIRO_SEED` is in this repo too.
    **Keep it that way if you touch `demoScramble`.**
  - Salva 40 reads true because that tab is driven by constants (`M`, `propValue`),
    not by state; its cost tables are mirrored as-is, which is the point of the demo.
  - `applyDemoBlur()` marks number‑bearing elements in JS rather than by a CSS selector
    list — values live in ids, table cells and unclassed SVG text, and an enumerated
    rule missed 185 of them including the net‑worth headline. It judges an element by
    its **own text nodes**, not its descendants': the ledger's value cells wrap a
    “last updated” `.tipbox`, so they are not leaves, and an earlier leaf‑only pass left
    the whole VALUE column sharp. A 120‑char subtree cap stops a short numeric label on
    a big container frosting everything inside it. It re‑runs after every
    `renderDynamic()`.
  - Sections the demo does not show carry **`data-demo-hide`** in the markup, hidden by
    one CSS rule, so the list lives next to what it hides: tabs **04 Gifts** and
    **06 Cash flow** (buttons + panels), *Inside your Degiro account*, the deployment
    **ladder** card (the cumulative chart stays, and `.deploy` goes single-column),
    and *The discipline*. Account **names** in the ledger are blurred too — they say
    where the money is kept, which the amounts alone would not.
  - The demo tab strip therefore reads 01 · 02 · 03 · 05; the numbers are the owner's,
    not renumbered.
  - `DEMO_PW` is committed to a **public** repo, so treat it as public.
- **Self‑made (tab 07, 30 Oct 2026)** answers one question: what would the net worth be
  without the family money? It subtracts the €163.000 received **and** the return that
  money would have compounded into since the day each gift landed.
  - Both the prescription countdown on **04 Gifts** and this tab read one module‑scope
    `GIFTS` array (date, amount, who) — it was hoisted out of the gifts‑bars IIFE for
    this. One list, two consumers; add a gift there and both update.
  - The rate is a **user‑chosen assumption**, not a measured index return, so the UI
    leads with the **3/5/7% spread** (`smRate`, default **5%**) rather than one figure.
    At 5% the gifts are worth ≈€182.5k today and the self‑made figure is ≈€41.8k;
    3% gives ≈€49.7k and 7% ≈€33.6k, so the answer swings by ≈€16k across the range
    and the caveat note on the tab says so. Changing the buttons means changing the
    `3% and 7%` wording in that note too.
  - The two **undated** gifts (€7.000) are subtracted at face value — no date to
    compound from. Amounts here use **`eurG()`** (defined beside `eur0`), which groups
    four‑digit numbers — es‑ES otherwise leaves them as `1000 €`, ragged in a column.
    It started life as `smEur` on this tab and was lifted out on 5 Nov 2026 when the
    deployment split line needed it too; prefer it over `eur0` wherever amounts are
    listed side by side.
  - The tab carries **`data-demo-hide`** (like 04 Gifts): the demo strip stays
    01 · 02 · 03 · 05.
  - It is a clean counterfactual, not a forecast: much of the money went into the flat
    (carried near cost) or sat in cash, so the subtraction is **harsher than reality**.
  - **Per‑month card**: the level monthly contribution whose future value, compounded
    monthly at the selected rate, equals the self‑made figure — an ordinary‑annuity
    payment, *not* a division, because a euro saved in 2020 has had six years to grow.
    At 5% it reads ≈€456/month against ≈€535 with no growth at all. Saving started
    **May 2020** (`SM_START`), a **fixed** anchor rather than a rolling “6,5 years ago”,
    so the window grows with time; 78 months as of Nov 2026. Correct that one date if
    the real start was earlier. A negative self‑made figure blanks the monthly rows
    rather than printing a nonsense negative.
