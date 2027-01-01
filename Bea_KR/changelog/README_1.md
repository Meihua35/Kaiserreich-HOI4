# Bea GXC — opening prototype (0.0.1)

Local experimental overlay for the supplied KR source snapshot. **NOT tested in HOI4** and not a standalone mod. No live GitHub files changed. Narrative localisation is placeholder draft, not final authorial text.

## Installation
Use a disposable copy of the *full playable* KR version matching `kr.zip`. Compare the existing `events/GXC events (Liangguang).txt` SHA-256 with the baseline below before replacing it. Copy the contents of `overlay/` to that copy's root, merging directories. Do not apply to Steam Workshop's live folder or combine with other GXC event overrides without merging the changes. Alternatively, inspect the changed file and five new files in the ZIP and commit them to a separate development branch. Uninstall by restoring the original event file and removing the five BEA files. Start a new game.

Baseline original GXC event SHA-256: 8dbd1821cb41050e4172ca393ae9ae8530bfe17bc09d87d1318f0ed87e386942

## What is included
- Human GXC opt-in after stock event .001. No AI changes intended.
- .002 conditional direct transfer from KMT to UPC in Shaoguan, capped at 2; +2 percentage points stability; agrarian debt flag.
- .003 labour pledge: stock UPC strength effect in Guangzhou; preserves stock workers unrest.
- .007 employment pledge: stock UPC strength effect in Guangzhou, -20 PP (provisional); preserves Black Monday idea swaps.
- .010 conditional willingness to join a cabinet (2 of 3 commitments). .600 stores a pending appointment, no actual recruitable character yet.
- One 25 PP background intervention during the Federalist minigame in Shaoguan, if UPC does not fully control it. Uses stock effect. Pledges displayed as unavailable ledger decisions. No fulfilment or penalties implemented yet.
- All new options disabled for AI by opt-in + weights. Existing options untouched. If declining the story or choosing a different side, the stock outcome remains; the KMT career is deferred. No art added; stock event GFX used.

## Smoke tests
1. Start a fresh 1936 GXC game, accept/decline opt-in after .001; ensure ordinary .002/.003/.007 choices still work.
2. Test .002 with local KMT 2, 1, 0: transfer 2, 1, or option hidden respectively; no negative points or regionalist loss; regional sum remains five and total 30. Check map UI refresh.
3. Confirm .003 still applies workers unrest; .007 swaps both stock ideas. Test each pledge independently, check ledger persists through save/reload.
4. Test .010 Federalist selection with 0, 1, 2, 3 pledges, then victory .600. Pending cabinet flag only with two or more; without it Bea stays outside. No actual appointment yet. Check one-time decision and minigame finish, stock unit and character recruitment, no new decisions after a rival victory.
5. Play AI observer/decline opt-in control, compare event paths. Examine error.log for BEA keys, unknown effects, icon references or category loading. Do not use this prototype as a production build before these checks.

## Next milestone
Recruitable advisor/office plus real promise fulfillment and deadlines, distinct democratic and economic conditions, phase 2 reform tree/focus hooks. Portraits and final localisation separate. The thresholds/costs are provisional design choices, not historical estimates. No historical art or generated portrait assets included.
