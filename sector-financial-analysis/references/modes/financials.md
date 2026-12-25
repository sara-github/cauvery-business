# Mode: Financials — Detailed Results Tables

The line-item layer beneath the dashboard: exact figures, in tables, with the caveats attached. Use this
when someone wants the numbers themselves rather than a summary of them.

Read the loaded sector file for **table columns by category** and for the caveats that typically distort
that sector's results. Read `design-system.md` for the table classes.

## Step 1 — Gather

User-supplied data first, then source per `source-hierarchy.md`. For every line, capture where available:

- Current-period value, same-period-prior-year value, and the YoY % or bps change. **Compute the change
  yourself** from the two raw figures — a pre-computed percentage found elsewhere may be stale or based
  on a restated prior period.
- **Any caveat the company itself flagged**: one-off tax credits, MTM swings, consolidated vs standalone
  basis, exceptional items, a change in accounting standard. These go in a `.fnote` under the table.

Mark anything undisclosed "Not disclosed" rather than guessing.

## Step 2 — Pick the table shape

Take the column set for each company's category from the sector file.

If comparing multiple companies **of the same category**, put them in one table with companies as rows —
that's what makes a peer set scannable. If comparing **across categories**, use separate tables per
category. Forcing incompatible metrics into one row set produces columns that are empty for half the
rows and misread for the other half.

## Step 3 — Build

1. Header plus a short section title stating the period and the reporting basis ("as reported",
   "consolidated", "standalone").
2. One `<table>` per category or company group, wrapped in `.tbl-wrap` so wide tables scroll rather than
   breaking the layout. Use `td.num` / `td.tpos` / `td.tneg` for right-aligned, direction-coloured
   figures.
3. **A `.fnote` block under each table** wherever a one-off item, basis change, or
   consolidated/standalone distinction exists. This is mandatory, and it is the element most often
   skipped — a clean-looking table that hides a one-off tax credit misleads precisely the reader who
   trusts it most.
4. Optionally a multi-year trend table (prior years plus CAGR) where the data can be sourced. Skip it
   rather than reconstructing history you can't verify.

## The cash flow & ratios section

Answers one question: **is the reported profit turning into cash?** Build it when asked for by name — on
its own, without the results tables — or when the sector file calls for a cash or working-capital table.

1. **Cash flow table** — operating cash flow, capex, free cash flow, and PAT alongside for comparison,
   over as many periods as can be sourced. State the free cash flow definition used; companies differ on
   whether lease payments and interest are deducted.
2. **Cash conversion** — operating cash flow ÷ PAT, computed from the rows above. Where PAT is negative
   the ratio is meaningless: write "n/a" and let the two raw figures speak.
3. **Working-capital days** — receivable, inventory and payable days, and the net cycle. State whether
   each is on revenue or cost of goods, and on closing or average balances; peers are comparable only on
   the same basis.
4. **Ratios** — returns and leverage, taken from the sector file's metric list.
5. **One line on the cause** wherever profit and cash diverge — receivables, inventory, capex or a
   one-off — if the filing shows it. If it does not, say the cause is not disclosed.

**Match the periods.** Many companies publish cash flow only half-yearly or annually. Never set a
half-year cash figure against a single quarter's profit, and never derive a missing quarter by dividing;
label the period on every column.

**Not every sector has a meaningful version of this.** For lenders and insurers, operating cash flow
moves with deposits, loans and premiums rather than with earnings quality. Say so, and use the capital
and funding measures in the sector file instead.

## Scope behaviour

**Single company** — one table for the period plus, where sourceable, its own multi-year trend.
**Pair / sweep** — companies as rows within a category table.
**Cross-sector** — universal metrics only, with a `Sector` column and "n/a — not comparable for this
sector" wherever a metric doesn't apply; sector-specific line items stay in their own tables.

## Deliver

Follow `output-conventions.md`. If someone only wants two or three figures conversationally, answer
inline — this mode is for when they want the full table.

## The table must tie

**A financial table that does not reconcile is wrong — do not publish it and do not adjust the
arithmetic to hide it.** Before the table ships, check every relationship it implies:

- Revenue − operating expenses (+ other income, if the EBITDA definition includes it) = **EBITDA**
- EBITDA − finance cost − depreciation = **profit before tax**
- PBT × (1 − effective tax rate) = **PAT**
- PAT ÷ diluted shares = **EPS**
- Each margin = its numerator ÷ revenue
- Each YoY and QoQ % = the two figures either side of it

State the EBITDA definition being used, since "including other income" and "excluding" give different
numbers and both appear in practice. Rounding may leave a trailing-decimal difference; **a whole-number
gap is a sourcing error, not rounding.**

### Never back-solve a line

If a line item cannot be sourced, it is **"Not disclosed"**. Do not derive it from the lines around it so
the column adds up.

This is the most easily missed form of fabrication, because the output looks *more* correct than an
honest one — the table ties, every cell is populated, nothing is flagged. A reader cannot tell a
depreciation figure read from the filing from one reverse-engineered to make EBITDA reach PBT.

**The tell is suspiciously round numbers.** Real filings give 13.87, not 14.0. A column of clean integers
in a P&L is a signal to re-source, not a sign of a tidy business.

Where a figure genuinely is derived — a margin, a growth rate, cash PAT — that is fine and expected.
**Say which lines are as-reported and which are computed**, so the distinction survives into the output.
