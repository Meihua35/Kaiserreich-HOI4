# Bea GXC opening / provincial prototype 0.0.3

Based on the tested 0.0.2 scripts. Their Git blob hashes (normalising CRLF to LF for the two upstream overrides) match the three-commit `bea-gxc` branch checked on January 1. Copy this package into `Bea_KR/`, then copy `overlay/.` into the disposable local submod. Preserve your external `.mod` and internal descriptor. Start a fresh GXC game; existing saves will not backfill historical expenditure/influence or replay one-time events. No live GitHub edits. All prose is provisional, not final authorial localisation.

## Changes
- Keep opening point transfers, 70/30 truce, PP costs and recovery timers unchanged. Player's reported -175 PP / 17 Federalist points is a balance observation, not a bug to nerf yet.
- Use KR's existing turquoise `§6` (119,204,186) for Wong options, retaining `§f` for Federalists and `§c` for KMT. No font override. All event descriptions rewritten where needed to third-person and aligned with the stock .002/.003/.007/.010/.600 context. Promises in .003/.007 are explicitly proposals rather than cash or legal authority already obtained. Text/terms are provisional.
- Track Wong influence, agrarian organisation/trust, labour trust, credit commitment (45/90 PP-equivalent), total recorded employment PP outlay (60–135 depending on choices), and tenancy pilot index. Credit is NOT literal yuan, an outstanding loan balance, or an implemented repayment mechanism. No additional PP charges for existing funding choices. Influence is a recorded index, not a new cabinet buff yet.
- Replace disabled promise buttons with scripted-localisation status rows in the category description and thematic stock decision icons. Keep implementation decision and contacts. Show negotiated vs failed truce, legislation vs implementation, credit vs observed recovery. No new art.
- After stock victory .600 and the cabinet discussion, Agnes's editorial (40) underlines press independence. No mechanical reward.
- Recognition of associations (41): 15 PP per attempt; recognition grants +15 agrarian trust, +10 organisation, +5 Wong influence, -2% stability, small DSP/enthusiasm gain. Committee delay loses 5 trust and strengthens the gentry. Retry after 60 days; no duplicate successful rewards.
- Stock .224 acceptance records a Peng arrangement and +5 trust if agrarian promise made; rejection reduces trust by 10 and enthusiasm a small amount, without replacing any stock effects. After recognition, a 25 PP renegotiation decision (44) can repair a prior rejection. This does not recruit Peng or disarm the movement.
- Tenancy pilot (42): 25 PP per attempt; requires recognition, existing rent-cap and peasant-association focuses, and an accepted arrangement. Initial enforcement adds 20 implementation, 10 trust, 5 influence, -2% stability and a small enthusiasm increase. Prior rural education adds 10 implementation and 5 organisation. Delay loses 5 trust, strengthens gentry. Broader land reform not yet completed.
- Union guarantees (43): 15 PP per attempt; requires existing Mobilise the Guangzhou Syndicates. Enactment adds 15 labour trust, 5 influence, -2% stability and small DSP/enthusiasm gains. Deferral reduces labour trust. Not full workplace enforcement.
- `.gitattributes` adds `BEA*.txt text eol=lf`; does not alter policy on large upstream override files.

## Test checklist
1. Repeat v0.0.2 opening, both truce outcomes; confirm regional total 30 and unchanged economics/PP. Read tooltip colours and the third-person events.
2. Compare PP costs to recorded employment outlay after each funding choice. Credit 45/90; full programme max 135 PP, min 60. Recovery remains 150–285 days accelerated, agriculture up to 60. Record whether original contacts now work.
3. Win as Federalists. Check Morning Edition and category ledger status rows (scripted loc should resolve). Verify declining Bea or winning as a rival does not unlock these provincial decisions.
4. Recognise associations, first defer then retry; confirm trust, faction popularity, stability and no repeat after passage. Complete stock rent caps and farmers' association focus. Test both .224 options; use renegotiation after rejection and recognition. Compare pilot before/after rural educational effort. No success reward twice.
5. Complete stock syndicates focus; test union bill, delay then retry. Check decisions remain usable during GXC phase 3 and disappear on rival/post-Beijing routes.
6. Check error.log for new keys and scripts, save/reload in a new 0.0.3 game, and report actual runtime behavior. Static checks only; no HOI4 runtime available here.

## Deliberately deferred
Actual adviser/portrait, appointments, debt service and default, full land reform and enforcement, labour movement structure, legislative seat/coalition bargaining, gentry armed resistance, focus durations, foreign affairs and UPC. The pilot uses decisions plus stock focus prerequisites, not a completed focus-tree redesign. No new permanent industrial or mobilisation buffs yet. All values are provisional.
