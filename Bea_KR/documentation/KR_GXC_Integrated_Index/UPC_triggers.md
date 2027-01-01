# UPC triggers — 10 definitions

Stock KR snapshot. Full original relevant localisation and script blocks. Links are static references, not a proof of runtime reachability. Scope and branches must be read in the actual code. [Contents](README.md).

| ID | Localised title | Line |
|---|---|---:|
| [UPC_is_potential_UPC_tag_trigger](#upc_is_potential_upc_tag_trigger) | UPC_is_potential_UPC_tag_trigger | 5 |
| [UPC_incumbent_is_GRA_trigger](#upc_incumbent_is_gra_trigger) | UPC_incumbent_is_GRA_trigger | 14 |
| [UPC_incumbent_is_CDL_trigger](#upc_incumbent_is_cdl_trigger) | UPC_incumbent_is_CDL_trigger | 36 |
| [UPC_has_governing_majority_trigger](#upc_has_governing_majority_trigger) | UPC_has_governing_majority_trigger | 53 |
| [UPC_romantic_idealism_trigger](#upc_romantic_idealism_trigger) | UPC_romantic_idealism_trigger | 69 |
| [UPC_growing_idealism_trigger](#upc_growing_idealism_trigger) | UPC_growing_idealism_trigger | 75 |
| [UPC_emerging_idealism_trigger](#upc_emerging_idealism_trigger) | UPC_emerging_idealism_trigger | 81 |
| [UPC_emerging_realism_trigger](#upc_emerging_realism_trigger) | UPC_emerging_realism_trigger | 87 |
| [UPC_developing_realism_trigger](#upc_developing_realism_trigger) | UPC_developing_realism_trigger | 93 |
| [UPC_bitter_realism_trigger](#upc_bitter_realism_trigger) | UPC_bitter_realism_trigger | 99 |

---

<a id="upc_is_potential_upc_tag_trigger"></a>
## UPC_is_potential_UPC_tag_trigger — `UPC_is_potential_UPC_tag_trigger`

`common/scripted_triggers/UPC triggers (Federalist China).txt:5–12`

**Incoming references (14)**

- [UPC_elections_swap_sides_decision](UPC_decisions.md#upc_elections_swap_sides_decision) · `common/decisions/UPC decisions (Federalist China).txt:438` — `UPC_is_potential_UPC_tag_trigger = yes`
- [UPC_expand_our_ground_game_decision](UPC_decisions.md#upc_expand_our_ground_game_decision) · `common/decisions/UPC decisions (Federalist China).txt:467` — `UPC_is_potential_UPC_tag_trigger = yes`
- [UPC_leverage_presidential_powers_decision](UPC_decisions.md#upc_leverage_presidential_powers_decision) · `common/decisions/UPC decisions (Federalist China).txt:490` — `UPC_is_potential_UPC_tag_trigger = yes`
- [UPC_lean_on_our_military_ties_decision](UPC_decisions.md#upc_lean_on_our_military_ties_decision) · `common/decisions/UPC decisions (Federalist China).txt:530` — `UPC_is_potential_UPC_tag_trigger = yes`
- [UPC_form_a_government_decision](UPC_decisions.md#upc_form_a_government_decision) · `common/decisions/UPC decisions (Federalist China).txt:704` — `UPC_is_potential_UPC_tag_trigger = yes`
- [UPC_coalition_with_the_KMT_decision](UPC_decisions.md#upc_coalition_with_the_kmt_decision) · `common/decisions/UPC decisions (Federalist China).txt:962` — `UPC_is_potential_UPC_tag_trigger = yes`
- [UPC_coalition_with_the_CDL_decision](UPC_decisions.md#upc_coalition_with_the_cdl_decision) · `common/decisions/UPC decisions (Federalist China).txt:989` — `UPC_is_potential_UPC_tag_trigger = yes`
- [UPC_coalition_with_the_GRA_decision](UPC_decisions.md#upc_coalition_with_the_gra_decision) · `common/decisions/UPC decisions (Federalist China).txt:1016` — `UPC_is_potential_UPC_tag_trigger = yes`
- [UPC_coalition_with_the_REP_decision](UPC_decisions.md#upc_coalition_with_the_rep_decision) · `common/decisions/UPC decisions (Federalist China).txt:1043` — `UPC_is_potential_UPC_tag_trigger = yes`
- [UPC_coalition_with_the_DCP_decision](UPC_decisions.md#upc_coalition_with_the_dcp_decision) · `common/decisions/UPC decisions (Federalist China).txt:1069` — `UPC_is_potential_UPC_tag_trigger = yes`
- [UPC_coalition_with_the_STA_decision](UPC_decisions.md#upc_coalition_with_the_sta_decision) · `common/decisions/UPC decisions (Federalist China).txt:1095` — `UPC_is_potential_UPC_tag_trigger = yes`
- [UPC_coalition_with_the_REG_decision](UPC_decisions.md#upc_coalition_with_the_reg_decision) · `common/decisions/UPC decisions (Federalist China).txt:1121` — `UPC_is_potential_UPC_tag_trigger = yes`
- [UPC_coalition_with_the_YCP_decision](UPC_decisions.md#upc_coalition_with_the_ycp_decision) · `common/decisions/UPC decisions (Federalist China).txt:1148` — `UPC_is_potential_UPC_tag_trigger = yes`
- external · `common/decisions/categories/01 Federalist China decision_cats.txt:5` — `allowed = { UPC_is_potential_UPC_tag_trigger = yes }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_is_potential_UPC_tag_trigger = {
	OR = {
		tag = GXC
		tag = HNN
		tag = SZC
		tag = YUN
	}
}
```


---

<a id="upc_incumbent_is_gra_trigger"></a>
## UPC_incumbent_is_GRA_trigger — `UPC_incumbent_is_GRA_trigger`

`common/scripted_triggers/UPC triggers (Federalist China).txt:14–34`

**Incoming references (23)**

- [UPC.federalelections.000](UPC_events_federalelections.md#upcfederalelections000) · `events/UPC events (Federalist China).txt:1207` — `limit = { UPC_incumbent_is_GRA_trigger = yes }`
- [UPC.federalelections.000](UPC_events_federalelections.md#upcfederalelections000) · `events/UPC events (Federalist China).txt:1217` — `limit = { UPC_incumbent_is_GRA_trigger = yes }`
- [UPC.federalelections.601](UPC_events_federalelections.md#upcfederalelections601) · `events/UPC events (Federalist China).txt:4982` — `limit = { UPC_incumbent_is_GRA_trigger = yes }`
- [GXC.lategame.640](GXC_events_lategame.md#gxclategame640) · `events/GXC events (Liangguang).txt:21230` — `UPC_incumbent_is_GRA_trigger = yes`
- [GXC.lategame.730](GXC_events_lategame.md#gxclategame730) · `events/GXC events (Liangguang).txt:21959` — `UPC_incumbent_is_GRA_trigger = yes`
- [GXC.lategame.731](GXC_events_lategame.md#gxclategame731) · `events/GXC events (Liangguang).txt:21990` — `UPC_incumbent_is_GRA_trigger = yes`
- [UPC_RUL_small_effect](UPC_effects.md#upc_rul_small_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:1470` — `limit = { UPC_incumbent_is_GRA_trigger = yes }`
- [UPC_RUL_medium_effect](UPC_effects.md#upc_rul_medium_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:1480` — `limit = { UPC_incumbent_is_GRA_trigger = yes }`
- [UPC_RUL_large_effect](UPC_effects.md#upc_rul_large_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:1490` — `limit = { UPC_incumbent_is_GRA_trigger = yes }`
- [UPC_RUL_mega_effect](UPC_effects.md#upc_rul_mega_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:1500` — `limit = { UPC_incumbent_is_GRA_trigger = yes }`
- [UPC_OPP_small_effect](UPC_effects.md#upc_opp_small_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:1510` — `limit = { UPC_incumbent_is_GRA_trigger = no }`
- [UPC_OPP_medium_effect](UPC_effects.md#upc_opp_medium_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:1520` — `limit = { UPC_incumbent_is_GRA_trigger = no }`
- [UPC_OPP_large_effect](UPC_effects.md#upc_opp_large_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:1530` — `limit = { UPC_incumbent_is_GRA_trigger = no }`
- [UPC_OPP_mega_effect](UPC_effects.md#upc_opp_mega_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:1540` — `limit = { UPC_incumbent_is_GRA_trigger = no }`
- [UPC_add_aligned_votes_effect](UPC_effects.md#upc_add_aligned_votes_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:1694` — `limit = { UPC_incumbent_is_GRA_trigger = yes }`
- [UPC_sub_aligned_votes_effect](UPC_effects.md#upc_sub_aligned_votes_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:1706` — `limit = { UPC_incumbent_is_GRA_trigger = yes }`
- [UPC_coalition_with_the_GRA_decision](UPC_decisions.md#upc_coalition_with_the_gra_decision) · `common/decisions/UPC decisions (Federalist China).txt:1022` — `UPC_incumbent_is_GRA_trigger = yes`
- [UPC_warlord_supports_GRA_decision](UPC_decisions.md#upc_warlord_supports_gra_decision) · `common/decisions/UPC decisions (Federalist China).txt:2089` — `UPC_incumbent_is_GRA_trigger = yes`
- external · `common/scripted_localisation/01 - Federalist_China_scripted_localisation.txt:936` — `UPC_incumbent_is_GRA_trigger = yes`
- external · `common/scripted_localisation/01 - Federalist_China_scripted_localisation.txt:952` — `UPC_incumbent_is_GRA_trigger = yes`
- [UPC_has_governing_majority_trigger](UPC_triggers.md#upc_has_governing_majority_trigger) · `common/scripted_triggers/UPC triggers (Federalist China).txt:58` — `UPC_incumbent_is_GRA_trigger = yes`
- external · `common/bop/UPC.txt:136` — `UPC_incumbent_is_GRA_trigger = yes`
- external · `common/bop/UPC.txt:265` — `UPC_incumbent_is_GRA_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_incumbent_is_GRA_trigger = {
	custom_trigger_tooltip = {
		tooltip = UPC_incumbent_is_GRA_trigger_tt
		OR = {
			#GXC Leaders
			has_country_leader = { character = GXC_chen_jiongming }
			has_country_leader = { character = GXC_chen_qiyou }

			#HNN Leaders
			has_country_leader = { character = HNN_zhao_hengti }

			#YUN Leaders
			has_country_leader = { character = YUN_tang_jiyao }
			has_country_leader = { character = YUN_tang_xiaoying }

			#SZC Leaders
			has_country_leader = { character = SZC_dan_maoxin }
			has_country_leader = { character = SZC_liu_wenhui }
		}
	}
}
```


---

<a id="upc_incumbent_is_cdl_trigger"></a>
## UPC_incumbent_is_CDL_trigger — `UPC_incumbent_is_CDL_trigger`

`common/scripted_triggers/UPC triggers (Federalist China).txt:36–51`

**Incoming references (11)**

- [GXC.lategame.640](GXC_events_lategame.md#gxclategame640) · `events/GXC events (Liangguang).txt:21244` — `UPC_incumbent_is_CDL_trigger = yes`
- [GXC.lategame.720](GXC_events_lategame.md#gxclategame720) · `events/GXC events (Liangguang).txt:21884` — `UPC_incumbent_is_CDL_trigger = yes`
- [GXC.lategame.721](GXC_events_lategame.md#gxclategame721) · `events/GXC events (Liangguang).txt:21924` — `UPC_incumbent_is_CDL_trigger = yes`
- [GXC.endgame.304](GXC_events_endgame.md#gxcendgame304) · `events/GXC events (Liangguang).txt:25564` — `limit = { UPC_incumbent_is_CDL_trigger = yes }`
- [UPC_leverage_presidential_powers_decision](UPC_decisions.md#upc_leverage_presidential_powers_decision) · `common/decisions/UPC decisions (Federalist China).txt:515` — `UPC_incumbent_is_CDL_trigger = yes`
- [UPC_lean_on_our_military_ties_decision](UPC_decisions.md#upc_lean_on_our_military_ties_decision) · `common/decisions/UPC decisions (Federalist China).txt:560` — `UPC_incumbent_is_CDL_trigger = yes`
- [UPC_coalition_with_the_CDL_decision](UPC_decisions.md#upc_coalition_with_the_cdl_decision) · `common/decisions/UPC decisions (Federalist China).txt:995` — `UPC_incumbent_is_CDL_trigger = yes`
- [UPC_warlord_supports_CDL_decision](UPC_decisions.md#upc_warlord_supports_cdl_decision) · `common/decisions/UPC decisions (Federalist China).txt:2125` — `UPC_incumbent_is_CDL_trigger = yes`
- external · `common/scripted_localisation/01 - Federalist_China_scripted_localisation.txt:942` — `UPC_incumbent_is_CDL_trigger = yes`
- external · `common/scripted_localisation/01 - Federalist_China_scripted_localisation.txt:958` — `UPC_incumbent_is_CDL_trigger = yes`
- [UPC_has_governing_majority_trigger](UPC_triggers.md#upc_has_governing_majority_trigger) · `common/scripted_triggers/UPC triggers (Federalist China).txt:62` — `UPC_incumbent_is_CDL_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_incumbent_is_CDL_trigger = {
	custom_trigger_tooltip = {
		tooltip = UPC_incumbent_is_CDL_trigger_tt
		OR = {
			#GXC Leaders
			has_country_leader = { character = GXC_zhang_junmai }

			#YUN Leaders
			has_country_leader = { character = YUN_luo_longji }
			has_country_leader = { character = YUN_cun_shusheng }

			#SZC Leaders
			has_country_leader = { character = SZC_zhang_lan }
		}
	}
}
```


---

<a id="upc_has_governing_majority_trigger"></a>
## UPC_has_governing_majority_trigger — `UPC_has_governing_majority_trigger`

`common/scripted_triggers/UPC triggers (Federalist China).txt:53–67`

**Incoming references (3)**

- [UPC_form_a_government_decision](UPC_decisions.md#upc_form_a_government_decision) · `common/decisions/UPC decisions (Federalist China).txt:711` — `UPC_has_governing_majority_trigger = yes`
- [UPC_annual_coalition_expectations_timer](UPC_decisions.md#upc_annual_coalition_expectations_timer) · `common/decisions/UPC decisions (Federalist China).txt:941` — `limit = { NOT = { UPC_has_governing_majority_trigger = yes } }`
- external · `common/scripted_localisation/01 - Federalist_China_scripted_localisation.txt:968` — `UPC_has_governing_majority_trigger = yes`

**Outgoing indexed references:** [UPC_incumbent_is_CDL_trigger](UPC_triggers.md#upc_incumbent_is_cdl_trigger), [UPC_incumbent_is_GRA_trigger](UPC_triggers.md#upc_incumbent_is_gra_trigger)

**Original script (complete definition)**

```text
UPC_has_governing_majority_trigger = {
	custom_trigger_tooltip = {
		tooltip = UPC_governing_situation_majority_key
		OR = {
			AND = {
				UPC_incumbent_is_GRA_trigger = yes
				check_variable = { global.UPC_GRA_needed_votes_for_majority_var < 1 }
			}
			AND = {
				UPC_incumbent_is_CDL_trigger = yes
				check_variable = { global.UPC_CDL_needed_votes_for_majority_var < 1 }
			}
		}
	}
}
```


---

<a id="upc_romantic_idealism_trigger"></a>
## UPC_romantic_idealism_trigger — `UPC_romantic_idealism_trigger`

`common/scripted_triggers/UPC triggers (Federalist China).txt:69–74`

**Incoming references (0)**


**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_romantic_idealism_trigger = {
	is_power_balance_in_range = {
		id = UPC_power_balance
		range = UPC_bop_romantic_idealism
	}
}
```


---

<a id="upc_growing_idealism_trigger"></a>
## UPC_growing_idealism_trigger — `UPC_growing_idealism_trigger`

`common/scripted_triggers/UPC triggers (Federalist China).txt:75–80`

**Incoming references (0)**


**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_growing_idealism_trigger = {
	is_power_balance_in_range = {
		id = UPC_power_balance
		range > UPC_bop_growing_idealism
	}
}
```


---

<a id="upc_emerging_idealism_trigger"></a>
## UPC_emerging_idealism_trigger — `UPC_emerging_idealism_trigger`

`common/scripted_triggers/UPC triggers (Federalist China).txt:81–86`

**Incoming references (3)**

- [GXC.endgame.504](GXC_events_endgame.md#gxcendgame504) · `events/GXC events (Liangguang).txt:26492` — `UPC_emerging_idealism_trigger = yes`
- [GXC.endgame.504](GXC_events_endgame.md#gxcendgame504) · `events/GXC events (Liangguang).txt:26542` — `UPC_emerging_idealism_trigger = yes`
- [GXC.endgame.510](GXC_events_endgame.md#gxcendgame510) · `events/GXC events (Liangguang).txt:26595` — `UPC_emerging_idealism_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_emerging_idealism_trigger = {
	is_power_balance_in_range = {
		id = UPC_power_balance
		range > UPC_bop_emerging_idealism
	}
}
```


---

<a id="upc_emerging_realism_trigger"></a>
## UPC_emerging_realism_trigger — `UPC_emerging_realism_trigger`

`common/scripted_triggers/UPC triggers (Federalist China).txt:87–92`

**Incoming references (2)**

- [GXC.endgame.504](GXC_events_endgame.md#gxcendgame504) · `events/GXC events (Liangguang).txt:26495` — `UPC_emerging_realism_trigger = yes`
- [GXC.endgame.504](GXC_events_endgame.md#gxcendgame504) · `events/GXC events (Liangguang).txt:26545` — `UPC_emerging_realism_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_emerging_realism_trigger = {
	is_power_balance_in_range = {
		id = UPC_power_balance
		range < UPC_bop_emerging_realism
	}
}
```


---

<a id="upc_developing_realism_trigger"></a>
## UPC_developing_realism_trigger — `UPC_developing_realism_trigger`

`common/scripted_triggers/UPC triggers (Federalist China).txt:93–98`

**Incoming references (0)**


**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_developing_realism_trigger = {
	is_power_balance_in_range = {
		id = UPC_power_balance
		range < UPC_bop_developing_realism
	}
}
```


---

<a id="upc_bitter_realism_trigger"></a>
## UPC_bitter_realism_trigger — `UPC_bitter_realism_trigger`

`common/scripted_triggers/UPC triggers (Federalist China).txt:99–104`

**Incoming references (0)**


**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_bitter_realism_trigger = {
	is_power_balance_in_range = {
		id = UPC_power_balance
		range = UPC_bop_bitter_realism
	}
}
```

