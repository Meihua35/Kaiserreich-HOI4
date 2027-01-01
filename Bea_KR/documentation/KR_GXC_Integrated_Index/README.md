# KR Liangguang / Federalist China integrated source index

Generated from the user-supplied `kr.zip` (stock source, not the Bea overlay). Private development reference. No scripts modified. This supplements rather than replaces the earlier v0.5 design and 346-event navigation index. Includes later GXC and UPC as dependency reference only; their gameplay remains deferred. Each entry contains original localisation variants, full code definition, exact file/line range and reverse/forward references. `index.json` is machine-readable; `references.jsonl` contains literal GXC_/GXC./UPC_/UPC. references to indexed definitions found in `common`, `events` and `history`.

**Limits:** lexical/structural parser, not HOI4 engine. References may be prerequisites, tests, calls, tooltips or scoped effects, not guaranteed triggers; indirect/custom dynamic dispatch and non-.txt paths may be missed. Localisation uses the final matching English key in sorted snapshot order, not the engine’s actual override ordering. Full event descriptions may reference dynamic scripted localisation and text not resolved here. No runtime verification.

## Coverage

| Country | Type | Definitions |
|---|---|---:|
| GXC | decision | 60 |
| GXC | effect | 205 |
| GXC | event | 655 |
| GXC | focus | 553 |
| GXC | trigger | 50 |
| UPC | decision | 54 |
| UPC | effect | 147 |
| UPC | event | 104 |
| UPC | focus | 120 |
| UPC | trigger | 10 |

Total 1958 definitions; 8720 literal references; 4869 resolved localisation associations (including repeats).

## Files

- [GXC decisions](GXC_decisions.md) — 60
- [GXC effects](GXC_effects.md) — 205
- [GXC events earlygame](GXC_events_earlygame.md) — 143
- [GXC events endgame](GXC_events_endgame.md) — 157
- [GXC events introgame](GXC_events_introgame.md) — 40
- [GXC events lategame](GXC_events_lategame.md) — 152
- [GXC events midgame](GXC_events_midgame.md) — 163
- [GXC focus economy](GXC_focus_economy.md) — 38
- [GXC focus later](GXC_focus_later.md) — 289
- [GXC focus military](GXC_focus_military.md) — 53
- [GXC focus politics](GXC_focus_politics.md) — 173
- [GXC triggers](GXC_triggers.md) — 50
- [UPC decisions](UPC_decisions.md) — 54
- [UPC effects](UPC_effects.md) — 147
- [UPC events chinademocraticleague](UPC_events_chinademocraticleague.md) — 5
- [UPC events digestionevents](UPC_events_digestionevents.md) — 7
- [UPC events enthusiasmmechanic](UPC_events_enthusiasmmechanic.md) — 6
- [UPC events federalelections](UPC_events_federalelections.md) — 73
- [UPC events twindragonevents](UPC_events_twindragonevents.md) — 7
- [UPC events unificationtree](UPC_events_unificationtree.md) — 6
- [UPC focuss](UPC_focuss.md) — 120
- [UPC triggers](UPC_triggers.md) — 10

- [Integration review](Integration_Review.md) — manually reviewed chains, recommended changes, and outstanding tests.

- [Focus, decision and timer crosswalk](Timing_Crosswalk.md) — searchable tables of direct event links, mission clocks, costs, project occupation, and triggers.
- [Shared mechanics and auxiliary sources](Shared_Mechanics.md) — category visibility, balance of power, common Chinese land reform, selected character and national-government dependencies.
