# Sanity checks — Fund Economics Tool


## Validate invested capital vs fund size

Confirm invested capital is fund size minus management fees minus fund expenses plus recycled capital — not equal to fund size. Show me each component (committed, fees, expenses, recycled) and the resulting invested number on both the Outputs summary table and the per-side breakdown.

## Validate LP vs GP net metrics diverge correctly

When `GP commit counts toward invested` is on (default), LP Net MOIC should be below Total Net MOIC (LP shoulders all fees → smaller LP invested → smaller LP proceeds). GP Net MOIC including earned carry should be much higher. Confirm the split looks right and explain the per-side chain.

## Validate called ≤ committed when in integer mode

If `Fractional companies` is off (integer mode), each stage's investment count floors, deployed capital shrinks, and called capital back-solves to the smaller deployment. Confirm called < committed, quantify the slack, and explain which stage(s) contributed most to the loss.

## Validate net vs gross metric distinction

Confirm Net MOIC is below Gross MOIC. Net = distributions / called; Gross = proceeds / invested. If Net ≥ Gross, something is wrong — probably fees or carry zeroed out. Trace through the waterfall (proceeds → less recycled → less carry → distributions) to find the break.

## Validate power-law return tiers

Confirm the model uses a return tier distribution (e.g. writeoffs / small / medium / large) rather than a single average multiple. Venture returns are power-law, so averaging hides the variance that drives net returns. If someone has collapsed to one tier with the mean multiple, the model understates dispersion.

## Validate scenarios vary only the large tier

The Scenarios tab only changes the large-exit tier's multiple and its share of investments (writeoff auto-plugs the gap). Confirm no other inputs are implicitly shifting between columns. If I want to sensitize fees or fund size, do it on the Fund Structure / Expenses tab — the Scenarios tab won't show those.

## Validate Monte Carlo assumptions

Only review Monte Carlo assumptions if that feature and its methodology are currently visible in my account. Use the displayed assumptions as the source of truth and do not claim an unreleased simulation method.

## Validate waterfall structure

By default this tool models simple carry: profit × carryPct per side, GP rate = 0%, with no preferred return and no GP catchup. In the web tool, "Advanced waterfall" in Settings adds a preferred return (as an IRR or a multiple), GP catchup and tiered carry. Check which one is on, and confirm it matches what my LPA requires. With a full, GP-only catchup (100% catchup, GP takes 100% during catchup) the GP's total carry should equal the simple split; only the order of payment changes.
