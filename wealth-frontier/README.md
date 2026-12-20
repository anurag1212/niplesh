# The Wealth Frontier

Prototype static site, ready to deploy on Vercel Hobby (no build step — deploy the folder as-is).

**Concept:** For each age, the highest documented net worth anyone had reached *by* that age.
Toggle: self-made only vs include inherited. Log scale, age scrubber, "play a life" animation.

## Definitions (v1)
- Net worth (assets estimate), not cumulative earnings/salary. Nominal USD.
- Peak-by-age frontier: record stands until beaten, so the line never falls.
- Self-made = Forbes self-made score ≥ 6.
- Modern documented era only; ages 0–17 shown as an unverified zone rather than faked.
- Fraud / revoked fortunes excluded (e.g. Holmes, SBF, Kylie Jenner billionaire claim).

## Key insight already visible
Inheritance dominates only young (~100× at 18: Clemente Del Vecchio ~$4B vs ~$40M self-made anchor).
By age 27 Zuckerberg's frontier passes every heir, so the toggle stops mattering after that.
Self-made frontier: Mercor trio $2.2B at 22 → Zuckerberg alone through his 20s–40s → Musk $300B at 50, trillionaire peak at 54 (2026).

## Before launch — data work
1. Verify every anchor against primary Forbes/Bloomberg snapshots; add a source link per anchor.
2. Fill ages 19–21 and 43–49 (frontier between snapshots is currently stepped, not exact).
3. Research pre-18 frontier properly (child stars, athletes, creators) or keep the honest shaded zone.
4. Decide: inflation-adjusted toggle (changes Gates/Rockefeller-era comparisons) and historical scope
   (pre-1987 fortunes: Rockefeller, Ford, Vanderbilt — huge in real terms, weak documentation).
5. Musk peak figure: trackers disagree wildly in Dec 2026 (Forbes ~$965B on Dec 18 vs reported ~$1.45T peak).
   Pick one methodology and label it.

## Deploy
Lives in the `niplesh` monorepo; Vercel project `wealth-frontier` with root
directory `wealth-frontier/`. Push to `main` auto-deploys. No env vars, no
build command. Live: https://wealth-frontier-roan.vercel.app
