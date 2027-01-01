# Bea GXC opening prototype 0.0.2 — test overlay

Based on the uploaded KR snapshot and 0.0.1 overlay. Not runtime tested. All narrative localisation is provisional. Copy overlay/. into the same disposable submod, replacing matching files. **Do not replace your descriptor or external .mod.** New full-file override: `common/scripted_effects/GXC effects (Liangguang).txt`; compare it with your installed baseline before use. Keep a backup. Start a fresh game.

## Changes
- .002 opens a negotiation event. Accept the guarantees: stability +2 percentage points; agrarian trust +10, organisation +5 (stored variables, no ongoing effects yet). 70% success/30% failure. On success transfer up to 2 existing KMT points in Shaoguan, and block ordinary KMT influence additions there for 120 days while not playing the rival faction. NPA gains, direct stock faction-elimination transfers and later post-victory unrest are not blocked. This is not a literal map removal. On failure the guarantees and goodwill remain.
- .003 adds a costly labour-rights pledge rather than just generic moderation (-10 PP, +10 stored labour trust; stock +1 UPC and worker unrest preserved). Enforcement deferred.
- .007 opens three economic discussions: public works (-15 PP and -10 CP army option, or -30 PP municipal), credit (-90 or -45 PP), merchants (-15 PP optional). Political power is an abstract financing/political cost, not literal currency or a persistent debt system. Once industrial stabilisation mission is active, the free implementation decision reduces the industrial timer by 150/240 days (+45 with merchant pact), agriculture by 60 days if active. Active mission checks prevent editing a finished timer. Stock recovery event .201 produces a follow-up when implemented. Recovery reward: +2% stability, stock UPC point in phase 1 if not eliminated, or DSP influence under federal government (plus merchants if agreement).
- Shaoguan contact decision now opens a visible event and logs both decision and successful execution. Stock effect recalculates map and checks victory; refunds PP if state already secured at response. Root cause of old report not proven.
- KR faction colour codes used, UTF-8 BOM localisation.

## Smoke tests
1. Test .002 accept/decline, success/failure; check 30 total points, 5 per region, KMT cannot gain in Shaoguan during ceasefire; NPA can gain, ceasefire expires. Start fresh on rival path and confirm ordinary KMT gains work.
2. .003 retains worker unrest, new pledge shows in ledger.
3. .007 retains Black Monday idea swaps; check all funding options and PP/CP. Complete Initiate Economic Stabilisation, click implement, verify timer deltas and .201 follow-up; no double implementation. Verify no errors if agriculture already recovered.
4. After choosing Federalists but before full Shaoguan control, click contacts, accept event, compare regional points and check game.log for BEA contact entries. Check last-point victory and refund path.
5. Check localisation colours, save/reload, AI/non-opt-in control.

Known limits: no actual recruitable Bea character or agrarian/labour enforcement yet; no real loan balance or repayment; no post-unification content. Numbers provisional. No GitHub edits.
