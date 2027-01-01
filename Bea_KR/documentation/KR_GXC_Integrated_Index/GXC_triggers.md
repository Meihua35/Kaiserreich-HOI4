# GXC triggers — 50 definitions

Stock KR snapshot. Full original relevant localisation and script blocks. Links are static references, not a proof of runtime reachability. Scope and branches must be read in the actual code. [Contents](README.md).

| ID | Localised title | Line |
|---|---|---:|
| [GXC_is_phase_1_trigger](#gxc_is_phase_1_trigger) | GXC_is_phase_1_trigger | 6 |
| [GXC_is_phase_2_trigger](#gxc_is_phase_2_trigger) | GXC_is_phase_2_trigger | 20 |
| [GXC_is_phase_3_trigger](#gxc_is_phase_3_trigger) | GXC_is_phase_3_trigger | 34 |
| [GXC_is_phase_4_trigger](#gxc_is_phase_4_trigger) | GXC_is_phase_4_trigger | 47 |
| [GXC_is_phase_5_trigger](#gxc_is_phase_5_trigger) | GXC_is_phase_5_trigger | 59 |
| [GXC_has_dem_rkmt_government](#gxc_has_dem_rkmt_government) | GXC_has_dem_rkmt_government | 69 |
| [GXC_has_auth_rkmt_government](#gxc_has_auth_rkmt_government) | GXC_has_auth_rkmt_government | 77 |
| [GXC_has_lkmt_government](#gxc_has_lkmt_government) | GXC_has_lkmt_government | 86 |
| [GXC_has_regionalist_government](#gxc_has_regionalist_government) | GXC_has_regionalist_government | 96 |
| [GXC_introgame_KMT_state_partial_dominance_trigger](#gxc_introgame_kmt_state_partial_dominance_trigger) | GXC_introgame_KMT_state_partial_dominance_trigger | 104 |
| [GXC_introgame_KMT_state_total_control_trigger](#gxc_introgame_kmt_state_total_control_trigger) | GXC_introgame_KMT_state_total_control_trigger | 114 |
| [GXC_introgame_UPC_state_partial_dominance_trigger](#gxc_introgame_upc_state_partial_dominance_trigger) | GXC_introgame_UPC_state_partial_dominance_trigger | 125 |
| [GXC_introgame_UPC_state_total_control_trigger](#gxc_introgame_upc_state_total_control_trigger) | GXC_introgame_UPC_state_total_control_trigger | 135 |
| [GXC_introgame_NPA_state_partial_dominance_trigger](#gxc_introgame_npa_state_partial_dominance_trigger) | GXC_introgame_NPA_state_partial_dominance_trigger | 146 |
| [GXC_introgame_NPA_state_total_control_trigger](#gxc_introgame_npa_state_total_control_trigger) | GXC_introgame_NPA_state_total_control_trigger | 156 |
| [GXC_EDC_level_one_trigger](#gxc_edc_level_one_trigger) | GXC_EDC_level_one_trigger | 170 |
| [GXC_EDC_level_two_trigger](#gxc_edc_level_two_trigger) | GXC_EDC_level_two_trigger | 175 |
| [GXC_NGD_level_one_trigger](#gxc_ngd_level_one_trigger) | GXC_NGD_level_one_trigger | 181 |
| [GXC_NGD_level_two_trigger](#gxc_ngd_level_two_trigger) | GXC_NGD_level_two_trigger | 186 |
| [GXC_NGX_level_one_trigger](#gxc_ngx_level_one_trigger) | GXC_NGX_level_one_trigger | 192 |
| [GXC_NGX_level_two_trigger](#gxc_ngx_level_two_trigger) | GXC_NGX_level_two_trigger | 194 |
| [GXC_RCF_level_one_trigger](#gxc_rcf_level_one_trigger) | GXC_RCF_level_one_trigger | 197 |
| [GXC_RCF_level_two_trigger](#gxc_rcf_level_two_trigger) | GXC_RCF_level_two_trigger | 202 |
| [GXC_WHC_level_one_trigger](#gxc_whc_level_one_trigger) | GXC_WHC_level_one_trigger | 208 |
| [GXC_WHC_level_two_trigger](#gxc_whc_level_two_trigger) | GXC_WHC_level_two_trigger | 210 |
| [GXC_DSP_level_one_trigger](#gxc_dsp_level_one_trigger) | GXC_DSP_level_one_trigger | 213 |
| [GXC_DSP_level_two_trigger](#gxc_dsp_level_two_trigger) | GXC_DSP_level_two_trigger | 215 |
| [GXC_PIP_level_one_trigger](#gxc_pip_level_one_trigger) | GXC_PIP_level_one_trigger | 218 |
| [GXC_PIP_level_two_trigger](#gxc_pip_level_two_trigger) | GXC_PIP_level_two_trigger | 220 |
| [GXC_GIM_level_one_trigger](#gxc_gim_level_one_trigger) | GXC_GIM_level_one_trigger | 223 |
| [GXC_GIM_level_two_trigger](#gxc_gim_level_two_trigger) | GXC_GIM_level_two_trigger | 225 |
| [GXC_YUE_level_one_trigger](#gxc_yue_level_one_trigger) | GXC_YUE_level_one_trigger | 228 |
| [GXC_YUE_level_two_trigger](#gxc_yue_level_two_trigger) | GXC_YUE_level_two_trigger | 230 |
| [GXC_SAF_level_one_trigger](#gxc_saf_level_one_trigger) | GXC_SAF_level_one_trigger | 233 |
| [GXC_SAF_level_two_trigger](#gxc_saf_level_two_trigger) | GXC_SAF_level_two_trigger | 235 |
| [GXC_YGF_level_one_trigger](#gxc_ygf_level_one_trigger) | GXC_YGF_level_one_trigger | 238 |
| [GXC_YGF_level_two_trigger](#gxc_ygf_level_two_trigger) | GXC_YGF_level_two_trigger | 240 |
| [GXC_popularity_join_fengtian_trigger](#gxc_popularity_join_fengtian_trigger) | GXC_popularity_join_fengtian_trigger | 243 |
| [GXC_popularity_join_zhili_trigger](#gxc_popularity_join_zhili_trigger) | GXC_popularity_join_zhili_trigger | 245 |
| [GXC_zeal_level_one_trigger](#gxc_zeal_level_one_trigger) | GXC_zeal_level_one_trigger | 249 |
| [GXC_zeal_level_two_trigger](#gxc_zeal_level_two_trigger) | GXC_zeal_level_two_trigger | 253 |
| [GXC_zeal_level_four_trigger](#gxc_zeal_level_four_trigger) | GXC_zeal_level_four_trigger | 259 |
| [GXC_zeal_level_five_trigger](#gxc_zeal_level_five_trigger) | GXC_zeal_level_five_trigger | 263 |
| [GXC_zeal_level_six_trigger](#gxc_zeal_level_six_trigger) | GXC_zeal_level_six_trigger | 267 |
| [GXC_ai_factor_prioritize_military_focuses_trigger](#gxc_ai_factor_prioritize_military_focuses_trigger) | GXC_ai_factor_prioritize_military_focuses_trigger | 272 |
| [GXC_ai_factor_prioritize_economic_focuses_trigger](#gxc_ai_factor_prioritize_economic_focuses_trigger) | GXC_ai_factor_prioritize_economic_focuses_trigger | 277 |
| [GXC_ai_factor_prioritize_helping_LKMT_coup_trigger](#gxc_ai_factor_prioritize_helping_lkmt_coup_trigger) | GXC_ai_factor_prioritize_helping_LKMT_coup_trigger | 282 |
| [GXC_ai_factor_prioritize_helping_Zhili_pressure_trigger](#gxc_ai_factor_prioritize_helping_zhili_pressure_trigger) | GXC_ai_factor_prioritize_helping_Zhili_pressure_trigger | 293 |
| [GXC_ai_factor_prioritize_helping_Fengtian_pressure_trigger](#gxc_ai_factor_prioritize_helping_fengtian_pressure_trigger) | GXC_ai_factor_prioritize_helping_Fengtian_pressure_trigger | 310 |
| [GXC_ai_factor_prioritize_forming_a_government_focus_trigger](#gxc_ai_factor_prioritize_forming_a_government_focus_trigger) | GXC_ai_factor_prioritize_forming_a_government_focus_trigger | 323 |

---

<a id="gxc_is_phase_1_trigger"></a>
## GXC_is_phase_1_trigger — `GXC_is_phase_1_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:6–18`

**Incoming references (68)**

- external · `events/SZC events (Sichuan).txt:3799` — `limit = { GXC_is_phase_1_trigger = yes }`
- external · `events/SZC events (Sichuan).txt:3812` — `limit = { GXC_is_phase_1_trigger = yes }`
- [GXC.introgame.050](GXC_events_introgame.md#gxcintrogame050) · `events/GXC events (Liangguang).txt:656` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.051](GXC_events_introgame.md#gxcintrogame051) · `events/GXC events (Liangguang).txt:700` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.055](GXC_events_introgame.md#gxcintrogame055) · `events/GXC events (Liangguang).txt:742` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.056](GXC_events_introgame.md#gxcintrogame056) · `events/GXC events (Liangguang).txt:807` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.060](GXC_events_introgame.md#gxcintrogame060) · `events/GXC events (Liangguang).txt:836` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.061](GXC_events_introgame.md#gxcintrogame061) · `events/GXC events (Liangguang).txt:881` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.062](GXC_events_introgame.md#gxcintrogame062) · `events/GXC events (Liangguang).txt:912` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.065](GXC_events_introgame.md#gxcintrogame065) · `events/GXC events (Liangguang).txt:942` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.066](GXC_events_introgame.md#gxcintrogame066) · `events/GXC events (Liangguang).txt:981` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.067](GXC_events_introgame.md#gxcintrogame067) · `events/GXC events (Liangguang).txt:1012` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.070](GXC_events_introgame.md#gxcintrogame070) · `events/GXC events (Liangguang).txt:1042` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.071](GXC_events_introgame.md#gxcintrogame071) · `events/GXC events (Liangguang).txt:1071` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.075](GXC_events_introgame.md#gxcintrogame075) · `events/GXC events (Liangguang).txt:1101` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.076](GXC_events_introgame.md#gxcintrogame076) · `events/GXC events (Liangguang).txt:1127` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.077](GXC_events_introgame.md#gxcintrogame077) · `events/GXC events (Liangguang).txt:1153` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.080](GXC_events_introgame.md#gxcintrogame080) · `events/GXC events (Liangguang).txt:1186` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.150](GXC_events_introgame.md#gxcintrogame150) · `events/GXC events (Liangguang).txt:1260` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1328` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1437` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162) · `events/GXC events (Liangguang).txt:1568` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.163](GXC_events_introgame.md#gxcintrogame163) · `events/GXC events (Liangguang).txt:1658` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1790` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.165](GXC_events_introgame.md#gxcintrogame165) · `events/GXC events (Liangguang).txt:1899` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.166](GXC_events_introgame.md#gxcintrogame166) · `events/GXC events (Liangguang).txt:2030` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.167](GXC_events_introgame.md#gxcintrogame167) · `events/GXC events (Liangguang).txt:2120` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.200](GXC_events_introgame.md#gxcintrogame200) · `events/GXC events (Liangguang).txt:2211` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.210](GXC_events_introgame.md#gxcintrogame210) · `events/GXC events (Liangguang).txt:2287` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.220](GXC_events_introgame.md#gxcintrogame220) · `events/GXC events (Liangguang).txt:2327` — `GXC_is_phase_1_trigger = yes`
- [GXC.introgame.400](GXC_events_introgame.md#gxcintrogame400) · `events/GXC events (Liangguang).txt:2348` — `GXC_is_phase_1_trigger = yes`
- [GXC_introgame_KMT_add_state_strength_effect](GXC_effects.md#gxc_introgame_kmt_add_state_strength_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:377` — `limit = { GXC = { GXC_is_phase_1_trigger = yes } }`
- [GXC_introgame_UPC_add_state_strength_effect](GXC_effects.md#gxc_introgame_upc_add_state_strength_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:415` — `limit = { GXC = { GXC_is_phase_1_trigger = yes } }`
- [GXC_introgame_NPA_add_state_strength_effect](GXC_effects.md#gxc_introgame_npa_add_state_strength_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:453` — `limit = { GXC = { GXC_is_phase_1_trigger = yes } }`
- external · `common/ai_strategy_plans/GXC_strategy_plan.txt:87` — `GXC_is_phase_1_trigger = yes`
- Remaining 33 in `references.jsonl`.

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_is_phase_1_trigger = { #Introgame - Game Start until Sorted into KMT/UPC/NPA
	custom_trigger_tooltip = {
		tooltip = GXC_is_phase_1_tt
		GXC = {
			NOT = {
				has_country_flag = GXC_phase_2_begins_flag
				has_country_flag = GXC_phase_3_begins_flag
				has_country_flag = GXC_phase_4_begins_flag
				has_country_flag = GXC_phase_5_begins_flag
			}
		}
	}
}
```


---

<a id="gxc_is_phase_2_trigger"></a>
## GXC_is_phase_2_trigger — `GXC_is_phase_2_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:20–32`

**Incoming references (63)**

- [GXC.earlygame.224](GXC_events_earlygame.md#gxcearlygame224) · `events/GXC events (Liangguang).txt:5296` — `GXC_is_phase_2_trigger = yes`
- [GXC.earlygame.291](GXC_events_earlygame.md#gxcearlygame291) · `events/GXC events (Liangguang).txt:5932` — `GXC_is_phase_2_trigger = yes`
- [GXC.earlygame.402](GXC_events_earlygame.md#gxcearlygame402) · `events/GXC events (Liangguang).txt:6533` — `GXC_is_phase_2_trigger = yes`
- [GXC.earlygame.403](GXC_events_earlygame.md#gxcearlygame403) · `events/GXC events (Liangguang).txt:6575` — `GXC_is_phase_2_trigger = yes`
- [GXC.earlygame.403](GXC_events_earlygame.md#gxcearlygame403) · `events/GXC events (Liangguang).txt:6596` — `GXC_is_phase_2_trigger = yes`
- [GXC.earlygame.404](GXC_events_earlygame.md#gxcearlygame404) · `events/GXC events (Liangguang).txt:6629` — `GXC_is_phase_2_trigger = yes`
- [GXC.earlygame.405](GXC_events_earlygame.md#gxcearlygame405) · `events/GXC events (Liangguang).txt:6671` — `GXC_is_phase_2_trigger = yes`
- [GXC.earlygame.465](GXC_events_earlygame.md#gxcearlygame465) · `events/GXC events (Liangguang).txt:7338` — `GXC_is_phase_2_trigger = yes`
- [GXC.earlygame.466](GXC_events_earlygame.md#gxcearlygame466) · `events/GXC events (Liangguang).txt:7371` — `GXC_is_phase_2_trigger = yes`
- [GXC.earlygame.467](GXC_events_earlygame.md#gxcearlygame467) · `events/GXC events (Liangguang).txt:7404` — `GXC_is_phase_2_trigger = yes`
- [GXC.earlygame.468](GXC_events_earlygame.md#gxcearlygame468) · `events/GXC events (Liangguang).txt:7439` — `GXC_is_phase_2_trigger = yes`
- [GXC.earlygame.900](GXC_events_earlygame.md#gxcearlygame900) · `events/GXC events (Liangguang).txt:9093` — `GXC_is_phase_2_trigger = yes`
- [GXC.earlygame.901](GXC_events_earlygame.md#gxcearlygame901) · `events/GXC events (Liangguang).txt:9140` — `GXC_is_phase_2_trigger = yes`
- [GXC.earlygame.902](GXC_events_earlygame.md#gxcearlygame902) · `events/GXC events (Liangguang).txt:9219` — `GXC_is_phase_2_trigger = yes`
- [GXC.earlygame.903](GXC_events_earlygame.md#gxcearlygame903) · `events/GXC events (Liangguang).txt:9316` — `GXC_is_phase_2_trigger = yes`
- [GXC.earlygame.904](GXC_events_earlygame.md#gxcearlygame904) · `events/GXC events (Liangguang).txt:9414` — `GXC_is_phase_2_trigger = yes`
- [GXC.earlygame.905](GXC_events_earlygame.md#gxcearlygame905) · `events/GXC events (Liangguang).txt:9468` — `GXC_is_phase_2_trigger = yes`
- [GXC.earlygame.906](GXC_events_earlygame.md#gxcearlygame906) · `events/GXC events (Liangguang).txt:9521` — `GXC_is_phase_2_trigger = yes`
- [GXC.earlygame.907](GXC_events_earlygame.md#gxcearlygame907) · `events/GXC events (Liangguang).txt:9574` — `GXC_is_phase_2_trigger = yes`
- [GXC.earlygame.908](GXC_events_earlygame.md#gxcearlygame908) · `events/GXC events (Liangguang).txt:9637` — `GXC_is_phase_2_trigger = yes`
- [GXC.earlygame.909](GXC_events_earlygame.md#gxcearlygame909) · `events/GXC events (Liangguang).txt:9700` — `GXC_is_phase_2_trigger = yes`
- [GXC.midgame.640](GXC_events_midgame.md#gxcmidgame640) · `events/GXC events (Liangguang).txt:15363` — `GXC_is_phase_2_trigger = yes`
- [GXC.midgame.641](GXC_events_midgame.md#gxcmidgame641) · `events/GXC events (Liangguang).txt:15398` — `GXC_is_phase_2_trigger = yes`
- [GXC.midgame.642](GXC_events_midgame.md#gxcmidgame642) · `events/GXC events (Liangguang).txt:15437` — `GXC_is_phase_2_trigger = yes`
- [GXC.midgame.643](GXC_events_midgame.md#gxcmidgame643) · `events/GXC events (Liangguang).txt:15474` — `GXC_is_phase_2_trigger = yes`
- [GXC.midgame.644](GXC_events_midgame.md#gxcmidgame644) · `events/GXC events (Liangguang).txt:15516` — `GXC_is_phase_2_trigger = yes`
- [GXC.midgame.645](GXC_events_midgame.md#gxcmidgame645) · `events/GXC events (Liangguang).txt:15553` — `GXC_is_phase_2_trigger = yes`
- [GXC.midgame.646](GXC_events_midgame.md#gxcmidgame646) · `events/GXC events (Liangguang).txt:15591` — `GXC_is_phase_2_trigger = yes`
- [GXC.midgame.647](GXC_events_midgame.md#gxcmidgame647) · `events/GXC events (Liangguang).txt:15630` — `GXC_is_phase_2_trigger = yes`
- [GXC.midgame.648](GXC_events_midgame.md#gxcmidgame648) · `events/GXC events (Liangguang).txt:15671` — `GXC_is_phase_2_trigger = yes`
- [GXC.midgame.649](GXC_events_midgame.md#gxcmidgame649) · `events/GXC events (Liangguang).txt:15709` — `GXC_is_phase_2_trigger = yes`
- [GXC.midgame.650](GXC_events_midgame.md#gxcmidgame650) · `events/GXC events (Liangguang).txt:15751` — `GXC_is_phase_2_trigger = yes`
- [GXC.midgame.651](GXC_events_midgame.md#gxcmidgame651) · `events/GXC events (Liangguang).txt:15803` — `GXC_is_phase_2_trigger = yes`
- [GXC.midgame.830](GXC_events_midgame.md#gxcmidgame830) · `events/GXC events (Liangguang).txt:16277` — `GXC_is_phase_2_trigger = yes`
- [GXC.midgame.831](GXC_events_midgame.md#gxcmidgame831) · `events/GXC events (Liangguang).txt:16314` — `GXC_is_phase_2_trigger = yes`
- Remaining 28 in `references.jsonl`.

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_is_phase_2_trigger = { #Early game - KMT/UPC/NPA Takeover Until They Form Rival Government
	custom_trigger_tooltip = {
		tooltip = GXC_is_phase_2_tt
		GXC = {
			has_country_flag = GXC_phase_2_begins_flag
			NOT = {
				has_country_flag = GXC_phase_3_begins_flag
				has_country_flag = GXC_phase_4_begins_flag
				has_country_flag = GXC_phase_5_begins_flag
			}
		}
	}
}
```


---

<a id="gxc_is_phase_3_trigger"></a>
## GXC_is_phase_3_trigger — `GXC_is_phase_3_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:34–45`

**Incoming references (95)**

- [GXC.earlygame.251](GXC_events_earlygame.md#gxcearlygame251) · `events/GXC events (Liangguang).txt:5576` — `GXC_is_phase_3_trigger = yes`
- [GXC.earlygame.291](GXC_events_earlygame.md#gxcearlygame291) · `events/GXC events (Liangguang).txt:5933` — `GXC_is_phase_3_trigger = yes`
- [GXC.earlygame.900](GXC_events_earlygame.md#gxcearlygame900) · `events/GXC events (Liangguang).txt:9094` — `GXC_is_phase_3_trigger = yes`
- [GXC.earlygame.901](GXC_events_earlygame.md#gxcearlygame901) · `events/GXC events (Liangguang).txt:9141` — `GXC_is_phase_3_trigger = yes`
- [GXC.earlygame.902](GXC_events_earlygame.md#gxcearlygame902) · `events/GXC events (Liangguang).txt:9220` — `GXC_is_phase_3_trigger = yes`
- [GXC.earlygame.903](GXC_events_earlygame.md#gxcearlygame903) · `events/GXC events (Liangguang).txt:9317` — `GXC_is_phase_3_trigger = yes`
- [GXC.earlygame.904](GXC_events_earlygame.md#gxcearlygame904) · `events/GXC events (Liangguang).txt:9415` — `GXC_is_phase_3_trigger = yes`
- [GXC.earlygame.905](GXC_events_earlygame.md#gxcearlygame905) · `events/GXC events (Liangguang).txt:9469` — `GXC_is_phase_3_trigger = yes`
- [GXC.earlygame.906](GXC_events_earlygame.md#gxcearlygame906) · `events/GXC events (Liangguang).txt:9522` — `GXC_is_phase_3_trigger = yes`
- [GXC.earlygame.907](GXC_events_earlygame.md#gxcearlygame907) · `events/GXC events (Liangguang).txt:9575` — `GXC_is_phase_3_trigger = yes`
- [GXC.earlygame.908](GXC_events_earlygame.md#gxcearlygame908) · `events/GXC events (Liangguang).txt:9638` — `GXC_is_phase_3_trigger = yes`
- [GXC.earlygame.909](GXC_events_earlygame.md#gxcearlygame909) · `events/GXC events (Liangguang).txt:9701` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.460](GXC_events_midgame.md#gxcmidgame460) · `events/GXC events (Liangguang).txt:10723` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.461](GXC_events_midgame.md#gxcmidgame461) · `events/GXC events (Liangguang).txt:10755` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.4610](GXC_events_midgame.md#gxcmidgame4610) · `events/GXC events (Liangguang).txt:10776` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.462](GXC_events_midgame.md#gxcmidgame462) · `events/GXC events (Liangguang).txt:10808` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.463](GXC_events_midgame.md#gxcmidgame463) · `events/GXC events (Liangguang).txt:10842` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.464](GXC_events_midgame.md#gxcmidgame464) · `events/GXC events (Liangguang).txt:10873` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.465](GXC_events_midgame.md#gxcmidgame465) · `events/GXC events (Liangguang).txt:10907` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.466](GXC_events_midgame.md#gxcmidgame466) · `events/GXC events (Liangguang).txt:10941` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.467](GXC_events_midgame.md#gxcmidgame467) · `events/GXC events (Liangguang).txt:10973` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.468](GXC_events_midgame.md#gxcmidgame468) · `events/GXC events (Liangguang).txt:11009` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.469](GXC_events_midgame.md#gxcmidgame469) · `events/GXC events (Liangguang).txt:11041` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.470](GXC_events_midgame.md#gxcmidgame470) · `events/GXC events (Liangguang).txt:11077` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.471](GXC_events_midgame.md#gxcmidgame471) · `events/GXC events (Liangguang).txt:11112` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.472](GXC_events_midgame.md#gxcmidgame472) · `events/GXC events (Liangguang).txt:11147` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.473](GXC_events_midgame.md#gxcmidgame473) · `events/GXC events (Liangguang).txt:11182` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.474](GXC_events_midgame.md#gxcmidgame474) · `events/GXC events (Liangguang).txt:11217` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.475](GXC_events_midgame.md#gxcmidgame475) · `events/GXC events (Liangguang).txt:11252` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.570](GXC_events_midgame.md#gxcmidgame570) · `events/GXC events (Liangguang).txt:13846` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.571](GXC_events_midgame.md#gxcmidgame571) · `events/GXC events (Liangguang).txt:13912` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.572](GXC_events_midgame.md#gxcmidgame572) · `events/GXC events (Liangguang).txt:13957` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.573](GXC_events_midgame.md#gxcmidgame573) · `events/GXC events (Liangguang).txt:14005` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.574](GXC_events_midgame.md#gxcmidgame574) · `events/GXC events (Liangguang).txt:14053` — `GXC_is_phase_3_trigger = yes`
- [GXC.midgame.575](GXC_events_midgame.md#gxcmidgame575) · `events/GXC events (Liangguang).txt:14095` — `GXC_is_phase_3_trigger = yes`
- Remaining 60 in `references.jsonl`.

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_is_phase_3_trigger = { #Midgame - Rival Government Until Beijing
	custom_trigger_tooltip = {
		tooltip = GXC_is_phase_3_tt
		GXC = {
			has_country_flag = GXC_phase_3_begins_flag
			NOT = {
				has_country_flag = GXC_phase_4_begins_flag
				has_country_flag = GXC_phase_5_begins_flag
			}
		}
	}
}
```


---

<a id="gxc_is_phase_4_trigger"></a>
## GXC_is_phase_4_trigger — `GXC_is_phase_4_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:47–57`

**Incoming references (46)**

- [GXC.lategame.560](GXC_events_lategame.md#gxclategame560) · `events/GXC events (Liangguang).txt:19874` — `GXC_is_phase_4_trigger = yes`
- [GXC.lategame.561](GXC_events_lategame.md#gxclategame561) · `events/GXC events (Liangguang).txt:19904` — `GXC_is_phase_4_trigger = yes`
- [GXC.lategame.562](GXC_events_lategame.md#gxclategame562) · `events/GXC events (Liangguang).txt:19935` — `GXC_is_phase_4_trigger = yes`
- [GXC.lategame.563](GXC_events_lategame.md#gxclategame563) · `events/GXC events (Liangguang).txt:19966` — `GXC_is_phase_4_trigger = yes`
- [GXC.lategame.564](GXC_events_lategame.md#gxclategame564) · `events/GXC events (Liangguang).txt:20007` — `GXC_is_phase_4_trigger = yes`
- [GXC.lategame.565](GXC_events_lategame.md#gxclategame565) · `events/GXC events (Liangguang).txt:20039` — `GXC_is_phase_4_trigger = yes`
- [GXC.lategame.566](GXC_events_lategame.md#gxclategame566) · `events/GXC events (Liangguang).txt:20070` — `GXC_is_phase_4_trigger = yes`
- [GXC.lategame.567](GXC_events_lategame.md#gxclategame567) · `events/GXC events (Liangguang).txt:20106` — `GXC_is_phase_4_trigger = yes`
- [GXC.lategame.690](GXC_events_lategame.md#gxclategame690) · `events/GXC events (Liangguang).txt:21769` — `GXC_is_phase_4_trigger = yes`
- [GXC.lategame.691](GXC_events_lategame.md#gxclategame691) · `events/GXC events (Liangguang).txt:21806` — `GXC_is_phase_4_trigger = yes`
- [GXC_EDC_mechanic_effect](GXC_effects.md#gxc_edc_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:876` — `GXC_is_phase_4_trigger = yes`
- [GXC_NGD_mechanic_effect](GXC_effects.md#gxc_ngd_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:939` — `GXC_is_phase_4_trigger = yes`
- [GXC_NGX_mechanic_effect](GXC_effects.md#gxc_ngx_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1002` — `GXC_is_phase_4_trigger = yes`
- [GXC_WHC_mechanic_effect](GXC_effects.md#gxc_whc_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1065` — `GXC_is_phase_4_trigger = yes`
- [GXC_RCF_mechanic_effect](GXC_effects.md#gxc_rcf_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1128` — `GXC_is_phase_4_trigger = yes`
- [GXC_DSP_mechanic_effect](GXC_effects.md#gxc_dsp_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1350` — `GXC_is_phase_4_trigger = yes`
- [GXC_PIP_mechanic_effect](GXC_effects.md#gxc_pip_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1413` — `GXC_is_phase_4_trigger = yes`
- [GXC_CMC_mechanic_effect](GXC_effects.md#gxc_cmc_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1488` — `GXC_is_phase_4_trigger = yes`
- [GXC_GIM_mechanic_effect](GXC_effects.md#gxc_gim_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1630` — `GXC_is_phase_4_trigger = yes`
- [GXC_YUE_mechanic_effect](GXC_effects.md#gxc_yue_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1695` — `GXC_is_phase_4_trigger = yes`
- [GXC_SAF_mechanic_effect](GXC_effects.md#gxc_saf_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1820` — `GXC_is_phase_4_trigger = yes`
- [GXC_YGF_mechanic_effect](GXC_effects.md#gxc_ygf_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1902` — `GXC_is_phase_4_trigger = yes`
- [GXC_PSC_mechanic_effect](GXC_effects.md#gxc_psc_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:2025` — `GXC_is_phase_4_trigger = yes`
- external · `common/on_actions/on_actions_China.txt:974` — `GXC_is_phase_4_trigger = yes`
- external · `common/on_actions/on_actions_Federalist_China.txt:30` — `GXC_is_phase_4_trigger = yes`
- external · `common/on_actions/on_actions_Liangguang.txt:70` — `NOT = { GXC_is_phase_4_trigger = yes }`
- external · `common/on_actions/on_actions_Liangguang.txt:170` — `GXC_is_phase_4_trigger = yes`
- external · `common/decisions/01 China decisions.txt:1647` — `GXC_is_phase_4_trigger = yes`
- [GXC_agricultural_stabilisation_mission_timer](GXC_decisions.md#gxc_agricultural_stabilisation_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:2746` — `GXC_is_phase_4_trigger = yes`
- [GXC_industrial_stabilisation_mission_timer](GXC_decisions.md#gxc_industrial_stabilisation_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:2780` — `GXC_is_phase_4_trigger = yes`
- [UPC_the_road_to_unification](UPC_focuss.md#upc_the_road_to_unification) · `common/national_focus/UPC focus (Federalist China).txt:25` — `GXC_is_phase_4_trigger = yes`
- [GXC_liangguangs_destiny](GXC_focus_politics.md#gxc_liangguangs_destiny) · `common/national_focus/GXC focus (Liangguang).txt:5001` — `GXC_is_phase_4_trigger = no`
- [GXC_return_of_the_moscow_committee](GXC_focus_politics.md#gxc_return_of_the_moscow_committee) · `common/national_focus/GXC focus (Liangguang).txt:5845` — `GXC_is_phase_4_trigger = yes`
- [GXC_under_the_leftist_thumb](GXC_focus_politics.md#gxc_under_the_leftist_thumb) · `common/national_focus/GXC focus (Liangguang).txt:6245` — `GXC_is_phase_4_trigger = yes`
- [GXC_a_red_liangguang](GXC_focus_politics.md#gxc_a_red_liangguang) · `common/national_focus/GXC focus (Liangguang).txt:6850` — `GXC_is_phase_4_trigger = yes`
- Remaining 11 in `references.jsonl`.

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_is_phase_4_trigger = { #Late Game - Beijing Until National Unification
	custom_trigger_tooltip = {
		tooltip = GXC_is_phase_4_tt
		GXC = {
			has_country_flag = GXC_phase_4_begins_flag
			NOT = {
				has_country_flag = GXC_phase_5_begins_flag
			}
		}
	}
}
```


---

<a id="gxc_is_phase_5_trigger"></a>
## GXC_is_phase_5_trigger — `GXC_is_phase_5_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:59–66`

**Incoming references (53)**

- [GXC_EDC_mechanic_effect](GXC_effects.md#gxc_edc_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:877` — `GXC_is_phase_5_trigger = yes`
- [GXC_NGD_mechanic_effect](GXC_effects.md#gxc_ngd_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:940` — `GXC_is_phase_5_trigger = yes`
- [GXC_NGX_mechanic_effect](GXC_effects.md#gxc_ngx_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1003` — `GXC_is_phase_5_trigger = yes`
- [GXC_WHC_mechanic_effect](GXC_effects.md#gxc_whc_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1066` — `GXC_is_phase_5_trigger = yes`
- [GXC_RCF_mechanic_effect](GXC_effects.md#gxc_rcf_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1129` — `GXC_is_phase_5_trigger = yes`
- [GXC_DSP_mechanic_effect](GXC_effects.md#gxc_dsp_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1351` — `GXC_is_phase_5_trigger = yes`
- [GXC_PIP_mechanic_effect](GXC_effects.md#gxc_pip_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1414` — `GXC_is_phase_5_trigger = yes`
- [GXC_CMC_mechanic_effect](GXC_effects.md#gxc_cmc_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1489` — `GXC_is_phase_5_trigger = yes`
- [GXC_GIM_mechanic_effect](GXC_effects.md#gxc_gim_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1631` — `GXC_is_phase_5_trigger = yes`
- [GXC_YUE_mechanic_effect](GXC_effects.md#gxc_yue_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1696` — `GXC_is_phase_5_trigger = yes`
- [GXC_SAF_mechanic_effect](GXC_effects.md#gxc_saf_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1821` — `GXC_is_phase_5_trigger = yes`
- [GXC_YGF_mechanic_effect](GXC_effects.md#gxc_ygf_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1903` — `GXC_is_phase_5_trigger = yes`
- [GXC_PSC_mechanic_effect](GXC_effects.md#gxc_psc_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:2026` — `GXC_is_phase_5_trigger = yes`
- external · `common/on_actions/on_actions_China.txt:975` — `GXC_is_phase_5_trigger = yes`
- external · `common/on_actions/on_actions_Federalist_China.txt:31` — `GXC_is_phase_5_trigger = yes`
- external · `common/decisions/01 China decisions.txt:1648` — `GXC_is_phase_5_trigger = yes`
- [UPC_the_road_to_unification](UPC_focuss.md#upc_the_road_to_unification) · `common/national_focus/UPC focus (Federalist China).txt:26` — `GXC_is_phase_5_trigger = yes`
- [UPC_calls_for_a_constitutional_convention](UPC_focuss.md#upc_calls_for_a_constitutional_convention) · `common/national_focus/UPC focus (Federalist China).txt:2161` — `GXC_is_phase_5_trigger = yes`
- [GXC_liangguangs_destiny](GXC_focus_politics.md#gxc_liangguangs_destiny) · `common/national_focus/GXC focus (Liangguang).txt:5002` — `GXC_is_phase_5_trigger = no`
- [GXC_return_of_the_moscow_committee](GXC_focus_politics.md#gxc_return_of_the_moscow_committee) · `common/national_focus/GXC focus (Liangguang).txt:5846` — `GXC_is_phase_5_trigger = yes`
- [GXC_under_the_leftist_thumb](GXC_focus_politics.md#gxc_under_the_leftist_thumb) · `common/national_focus/GXC focus (Liangguang).txt:6246` — `GXC_is_phase_5_trigger = yes`
- [GXC_a_red_liangguang](GXC_focus_politics.md#gxc_a_red_liangguang) · `common/national_focus/GXC focus (Liangguang).txt:6851` — `GXC_is_phase_5_trigger = yes`
- [GXC_the_south_submits](GXC_focus_politics.md#gxc_the_south_submits) · `common/national_focus/GXC focus (Liangguang).txt:7217` — `GXC_is_phase_5_trigger = yes`
- [GXC_the_south_submits](GXC_focus_politics.md#gxc_the_south_submits) · `common/national_focus/GXC focus (Liangguang).txt:7229` — `GXC_is_phase_5_trigger = yes`
- [GXC_fallout_of_the_baise_uprising](GXC_focus_politics.md#gxc_fallout_of_the_baise_uprising) · `common/national_focus/GXC focus (Liangguang).txt:8485` — `GXC_is_phase_5_trigger = yes`
- [GXC_taking_on_the_chinese_socialist_mantle](GXC_focus_politics.md#gxc_taking_on_the_chinese_socialist_mantle) · `common/national_focus/GXC focus (Liangguang).txt:9168` — `GXC_is_phase_5_trigger = yes`
- [GXC_the_third_party_prevails](GXC_focus_politics.md#gxc_the_third_party_prevails) · `common/national_focus/GXC focus (Liangguang).txt:9420` — `GXC_is_phase_5_trigger = yes`
- [GXC_awaken_the_peoples_consciousness](GXC_focus_politics.md#gxc_awaken_the_peoples_consciousness) · `common/national_focus/GXC focus (Liangguang).txt:9994` — `GXC_is_phase_5_trigger = yes`
- [GXC_sunset_of_the_white_sun](GXC_focus_politics.md#gxc_sunset_of_the_white_sun) · `common/national_focus/GXC focus (Liangguang).txt:10452` — `GXC_is_phase_5_trigger = yes`
- [GXC_reorganising_the_dsp](GXC_focus_later.md#gxc_reorganising_the_dsp) · `common/national_focus/GXC focus (Liangguang).txt:11798` — `GXC_is_phase_5_trigger = yes`
- [GXC_chen_jiongming_legacy](GXC_focus_later.md#gxc_chen_jiongming_legacy) · `common/national_focus/GXC focus (Liangguang).txt:12345` — `GXC_is_phase_5_trigger = yes`
- [GXC_ratify_the_constitution](GXC_focus_later.md#gxc_ratify_the_constitution) · `common/national_focus/GXC focus (Liangguang).txt:12831` — `GXC_is_phase_5_trigger = yes`
- [GXC_unity_on_our_terms](GXC_focus_later.md#gxc_unity_on_our_terms) · `common/national_focus/GXC focus (Liangguang).txt:14047` — `GXC_is_phase_5_trigger = yes`
- [GXC_unity_on_our_terms](GXC_focus_later.md#gxc_unity_on_our_terms) · `common/national_focus/GXC focus (Liangguang).txt:14065` — `GXC_is_phase_5_trigger = yes`
- [GXC_ascension_of_the_young_marshal](GXC_focus_later.md#gxc_ascension_of_the_young_marshal) · `common/national_focus/GXC focus (Liangguang).txt:14855` — `GXC_is_phase_5_trigger = yes`
- Remaining 18 in `references.jsonl`.

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_is_phase_5_trigger = { #Endgame Game - National Unification until Epilogue
	custom_trigger_tooltip = {
		tooltip = GXC_is_phase_5_tt
		GXC = {
			has_country_flag = GXC_phase_5_begins_flag
		}
	}
}
```


---

<a id="gxc_has_dem_rkmt_government"></a>
## GXC_has_dem_rkmt_government — `GXC_has_dem_rkmt_government`

`common/scripted_triggers/GXC triggers (Liangguang).txt:69–76`

**Incoming references (1)**

- [GXC_the_tutelage_softens](GXC_focus_later.md#gxc_the_tutelage_softens) · `common/national_focus/GXC focus (Liangguang).txt:19737` — `GXC_has_dem_rkmt_government = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_has_dem_rkmt_government = {
	var:country_leader = {
		OR = {
			has_character_flag = GXC_RCF_character_flag
			has_character_flag = GXC_WHC_character_flag
		}
	}
}
```


---

<a id="gxc_has_auth_rkmt_government"></a>
## GXC_has_auth_rkmt_government — `GXC_has_auth_rkmt_government`

`common/scripted_triggers/GXC triggers (Liangguang).txt:77–85`

**Incoming references (3)**

- [GXC_the_might_of_the_revolution](GXC_focus_later.md#gxc_the_might_of_the_revolution) · `common/national_focus/GXC focus (Liangguang).txt:20689` — `GXC_has_auth_rkmt_government = yes`
- [GXC_fate_of_counter_revolutionaries](GXC_focus_later.md#gxc_fate_of_counter_revolutionaries) · `common/national_focus/GXC focus (Liangguang).txt:21935` — `GXC_has_auth_rkmt_government = yes`
- [GXC_remnants_of_the_shattered_opposition](GXC_focus_later.md#gxc_remnants_of_the_shattered_opposition) · `common/national_focus/GXC focus (Liangguang).txt:21966` — `GXC_has_auth_rkmt_government = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_has_auth_rkmt_government = {
	var:country_leader = {
		OR = {
			has_character_flag = GXC_EDC_character_flag
			has_character_flag = GXC_NGX_character_flag
			has_character_flag = GXC_NGD_character_flag
		}
	}
}
```


---

<a id="gxc_has_lkmt_government"></a>
## GXC_has_lkmt_government — `GXC_has_lkmt_government`

`common/scripted_triggers/GXC triggers (Liangguang).txt:86–94`

**Incoming references (4)**

- [GXC_taking_on_the_chinese_socialist_mantle](GXC_focus_politics.md#gxc_taking_on_the_chinese_socialist_mantle) · `common/national_focus/GXC focus (Liangguang).txt:9169` — `GXC_has_lkmt_government = yes`
- [GXC_the_third_party_prevails](GXC_focus_politics.md#gxc_the_third_party_prevails) · `common/national_focus/GXC focus (Liangguang).txt:9421` — `GXC_has_lkmt_government = yes`
- [GXC_awaken_the_peoples_consciousness](GXC_focus_politics.md#gxc_awaken_the_peoples_consciousness) · `common/national_focus/GXC focus (Liangguang).txt:9995` — `GXC_has_lkmt_government = yes`
- [GXC_sunset_of_the_white_sun](GXC_focus_politics.md#gxc_sunset_of_the_white_sun) · `common/national_focus/GXC focus (Liangguang).txt:10453` — `GXC_has_lkmt_government = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_has_lkmt_government = {
	var:country_leader = {
		OR = {
			has_character_flag = GXC_PPP_character_flag
			has_character_flag = GXC_GPA_character_flag
			has_character_flag = GXC_GFA_character_flag
		}
	}
}
```


---

<a id="gxc_has_regionalist_government"></a>
## GXC_has_regionalist_government — `GXC_has_regionalist_government`

`common/scripted_triggers/GXC triggers (Liangguang).txt:96–101`

**Incoming references (45)**

- [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) · `events/GXC events (Liangguang).txt:2603` — `trigger = { GXC_has_regionalist_government = yes }`
- [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) · `events/GXC events (Liangguang).txt:2616` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) · `events/GXC events (Liangguang).txt:2659` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) · `events/GXC events (Liangguang).txt:2705` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.012](GXC_events_earlygame.md#gxcearlygame012) · `events/GXC events (Liangguang).txt:2766` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.012](GXC_events_earlygame.md#gxcearlygame012) · `events/GXC events (Liangguang).txt:2798` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.021](GXC_events_earlygame.md#gxcearlygame021) · `events/GXC events (Liangguang).txt:2863` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.021](GXC_events_earlygame.md#gxcearlygame021) · `events/GXC events (Liangguang).txt:2887` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.021](GXC_events_earlygame.md#gxcearlygame021) · `events/GXC events (Liangguang).txt:2910` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.041](GXC_events_earlygame.md#gxcearlygame041) · `events/GXC events (Liangguang).txt:3198` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.041](GXC_events_earlygame.md#gxcearlygame041) · `events/GXC events (Liangguang).txt:3230` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.041](GXC_events_earlygame.md#gxcearlygame041) · `events/GXC events (Liangguang).txt:3265` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.042](GXC_events_earlygame.md#gxcearlygame042) · `events/GXC events (Liangguang).txt:3339` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.042](GXC_events_earlygame.md#gxcearlygame042) · `events/GXC events (Liangguang).txt:3382` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.043](GXC_events_earlygame.md#gxcearlygame043) · `events/GXC events (Liangguang).txt:3434` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.043](GXC_events_earlygame.md#gxcearlygame043) · `events/GXC events (Liangguang).txt:3465` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.043](GXC_events_earlygame.md#gxcearlygame043) · `events/GXC events (Liangguang).txt:3499` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.044](GXC_events_earlygame.md#gxcearlygame044) · `events/GXC events (Liangguang).txt:3558` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.044](GXC_events_earlygame.md#gxcearlygame044) · `events/GXC events (Liangguang).txt:3600` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.044](GXC_events_earlygame.md#gxcearlygame044) · `events/GXC events (Liangguang).txt:3645` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.121](GXC_events_earlygame.md#gxcearlygame121) · `events/GXC events (Liangguang).txt:4588` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.121](GXC_events_earlygame.md#gxcearlygame121) · `events/GXC events (Liangguang).txt:4612` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.122](GXC_events_earlygame.md#gxcearlygame122) · `events/GXC events (Liangguang).txt:4640` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.122](GXC_events_earlygame.md#gxcearlygame122) · `events/GXC events (Liangguang).txt:4655` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.200](GXC_events_earlygame.md#gxcearlygame200) · `events/GXC events (Liangguang).txt:4696` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.200](GXC_events_earlygame.md#gxcearlygame200) · `events/GXC events (Liangguang).txt:4733` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.201](GXC_events_earlygame.md#gxcearlygame201) · `events/GXC events (Liangguang).txt:4786` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.201](GXC_events_earlygame.md#gxcearlygame201) · `events/GXC events (Liangguang).txt:4814` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.202](GXC_events_earlygame.md#gxcearlygame202) · `events/GXC events (Liangguang).txt:4866` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.202](GXC_events_earlygame.md#gxcearlygame202) · `events/GXC events (Liangguang).txt:4907` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.203](GXC_events_earlygame.md#gxcearlygame203) · `events/GXC events (Liangguang).txt:4947` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.203](GXC_events_earlygame.md#gxcearlygame203) · `events/GXC events (Liangguang).txt:4980` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.221](GXC_events_earlygame.md#gxcearlygame221) · `events/GXC events (Liangguang).txt:5047` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.221](GXC_events_earlygame.md#gxcearlygame221) · `events/GXC events (Liangguang).txt:5092` — `GXC_has_regionalist_government = yes`
- [GXC.earlygame.222](GXC_events_earlygame.md#gxcearlygame222) · `events/GXC events (Liangguang).txt:5134` — `GXC_has_regionalist_government = yes`
- Remaining 10 in `references.jsonl`.

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_has_regionalist_government = {
	OR = {
		china_is_aligned_with_beiyang = yes
		has_country_leader = { character = GXC_lu_yuguang }
	}
}
```


---

<a id="gxc_introgame_kmt_state_partial_dominance_trigger"></a>
## GXC_introgame_KMT_state_partial_dominance_trigger — `GXC_introgame_KMT_state_partial_dominance_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:104–113`

**Incoming references (3)**

- [GXC_update_map_gui_effect](GXC_effects.md#gxc_update_map_gui_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:760` — `GXC_introgame_KMT_state_partial_dominance_trigger = yes`
- external · `common/decisions/SZC decisions (Sichuan).txt:424` — `592 = { GXC_introgame_KMT_state_partial_dominance_trigger = yes }`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:181` — `GXC_introgame_KMT_state_partial_dominance_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_introgame_KMT_state_partial_dominance_trigger = {
	#THIS MUST BE IN STATE SCOPE
	custom_override_tooltip = {
		tooltip = {
			localization_key = GXC_introgame_faction_state_partial_dominance_trigger_tt
			FACTION = GXC_faction_kuomintang
		}
		check_variable = { THIS.GXC_introgame_local_KMT_strength_var > 2 }
	}
}
```


---

<a id="gxc_introgame_kmt_state_total_control_trigger"></a>
## GXC_introgame_KMT_state_total_control_trigger — `GXC_introgame_KMT_state_total_control_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:114–123`

**Incoming references (83)**

- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1284` — `592 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1297` — `592 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1306` — `592 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1319` — `592 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1335` — `592 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1360` — `592 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1378` — `800 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1379` — `591 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1396` — `800 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1397` — `591 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1408` — `800 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1409` — `591 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1426` — `800 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1427` — `591 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1445` — `800 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1446` — `591 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1452` — `800 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1453` — `591 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1495` — `800 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1496` — `591 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162) · `events/GXC events (Liangguang).txt:1524` — `592 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162) · `events/GXC events (Liangguang).txt:1537` — `592 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162) · `events/GXC events (Liangguang).txt:1546` — `592 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162) · `events/GXC events (Liangguang).txt:1559` — `592 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162) · `events/GXC events (Liangguang).txt:1575` — `592 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162) · `events/GXC events (Liangguang).txt:1598` — `592 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1746` — `594 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1759` — `594 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1768` — `594 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1781` — `594 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1797` — `594 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1822` — `594 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.165](GXC_events_introgame.md#gxcintrogame165) · `events/GXC events (Liangguang).txt:1840` — `1054 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.165](GXC_events_introgame.md#gxcintrogame165) · `events/GXC events (Liangguang).txt:1841` — `599 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- [GXC.introgame.165](GXC_events_introgame.md#gxcintrogame165) · `events/GXC events (Liangguang).txt:1858` — `1054 = { GXC_introgame_KMT_state_total_control_trigger = yes }`
- Remaining 48 in `references.jsonl`.

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_introgame_KMT_state_total_control_trigger = {
	#THIS MUST BE IN STATE SCOPE
	custom_override_tooltip = {
		tooltip = {
			localization_key = GXC_introgame_faction_state_total_control_trigger_tt
			FACTION = GXC_faction_kuomintang
		}
		check_variable = { THIS.GXC_introgame_local_KMT_strength_var > 4 }
	}
}
```


---

<a id="gxc_introgame_upc_state_partial_dominance_trigger"></a>
## GXC_introgame_UPC_state_partial_dominance_trigger — `GXC_introgame_UPC_state_partial_dominance_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:125–134`

**Incoming references (2)**

- [GXC_update_map_gui_effect](GXC_effects.md#gxc_update_map_gui_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:754` — `GXC_introgame_UPC_state_partial_dominance_trigger = yes`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:194` — `GXC_introgame_UPC_state_partial_dominance_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_introgame_UPC_state_partial_dominance_trigger = {
	#THIS MUST BE IN STATE SCOPE
	custom_override_tooltip = {
		tooltip = {
			localization_key = GXC_introgame_faction_state_partial_dominance_trigger_tt
			FACTION = GXC_faction_federalists
		}
		check_variable = { THIS.GXC_introgame_local_UPC_strength_var > 2 }
	}
}
```


---

<a id="gxc_introgame_upc_state_total_control_trigger"></a>
## GXC_introgame_UPC_state_total_control_trigger — `GXC_introgame_UPC_state_total_control_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:135–144`

**Incoming references (83)**

- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1290` — `592 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1298` — `592 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1312` — `592 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1320` — `592 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1347` — `592 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1361` — `592 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1387` — `800 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1388` — `591 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1398` — `800 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1399` — `591 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1417` — `800 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1418` — `591 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1428` — `800 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1429` — `591 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1470` — `800 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1471` — `591 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1477` — `800 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1478` — `591 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1497` — `800 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1498` — `591 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162) · `events/GXC events (Liangguang).txt:1530` — `592 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162) · `events/GXC events (Liangguang).txt:1538` — `592 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162) · `events/GXC events (Liangguang).txt:1552` — `592 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162) · `events/GXC events (Liangguang).txt:1560` — `592 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162) · `events/GXC events (Liangguang).txt:1586` — `592 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162) · `events/GXC events (Liangguang).txt:1599` — `592 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1752` — `594 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1760` — `594 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1774` — `594 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1782` — `594 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1809` — `594 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1823` — `594 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.165](GXC_events_introgame.md#gxcintrogame165) · `events/GXC events (Liangguang).txt:1849` — `1054 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.165](GXC_events_introgame.md#gxcintrogame165) · `events/GXC events (Liangguang).txt:1850` — `599 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- [GXC.introgame.165](GXC_events_introgame.md#gxcintrogame165) · `events/GXC events (Liangguang).txt:1860` — `1054 = { GXC_introgame_UPC_state_total_control_trigger = yes }`
- Remaining 48 in `references.jsonl`.

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_introgame_UPC_state_total_control_trigger = {
	#THIS MUST BE IN STATE SCOPE
	custom_override_tooltip = {
		tooltip = {
			localization_key = GXC_introgame_faction_state_total_control_trigger_tt
			FACTION = GXC_faction_federalists
		}
		check_variable = { THIS.GXC_introgame_local_UPC_strength_var > 4 }
	}
}
```


---

<a id="gxc_introgame_npa_state_partial_dominance_trigger"></a>
## GXC_introgame_NPA_state_partial_dominance_trigger — `GXC_introgame_NPA_state_partial_dominance_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:146–155`

**Incoming references (2)**

- [GXC_update_map_gui_effect](GXC_effects.md#gxc_update_map_gui_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:748` — `GXC_introgame_NPA_state_partial_dominance_trigger = yes`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:207` — `GXC_introgame_NPA_state_partial_dominance_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_introgame_NPA_state_partial_dominance_trigger = {
	#THIS MUST BE IN STATE SCOPE
	custom_override_tooltip = {
		tooltip = {
			localization_key = GXC_introgame_faction_state_partial_dominance_trigger_tt
			FACTION = GXC_faction_regionalists
		}
		check_variable = { THIS.GXC_introgame_local_NPA_strength_var > 2 }
	}
}
```


---

<a id="gxc_introgame_npa_state_total_control_trigger"></a>
## GXC_introgame_NPA_state_total_control_trigger — `GXC_introgame_NPA_state_total_control_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:156–165`

**Incoming references (35)**

- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1504` — `800 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1505` — `591 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC.introgame.165](GXC_events_introgame.md#gxcintrogame165) · `events/GXC events (Liangguang).txt:1966` — `1054 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC.introgame.165](GXC_events_introgame.md#gxcintrogame165) · `events/GXC events (Liangguang).txt:1967` — `599 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_introgame_NPA_add_state_strength_effect](GXC_effects.md#gxc_introgame_npa_add_state_strength_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:455` — `limit = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_update_map_gui_effect](GXC_effects.md#gxc_update_map_gui_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:730` — `GXC_introgame_NPA_state_total_control_trigger = yes`
- [GXC_introminigame_secure_state_external_NPA_decision](GXC_decisions.md#gxc_introminigame_secure_state_external_npa_decision) · `common/decisions/GXC decisions (Liangguang).txt:27` — `FROM = { GXC_introgame_NPA_state_total_control_trigger = no }`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:208` — `GXC_introgame_NPA_state_total_control_trigger = no`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:244` — `592 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:245` — `800 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:246` — `591 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:267` — `800 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:268` — `591 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:282` — `592 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:295` — `GXC_introgame_NPA_state_total_control_trigger = yes`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:305` — `GXC_introgame_NPA_state_total_control_trigger = yes`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:351` — `800 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:352` — `591 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:380` — `594 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:381` — `1054 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:382` — `599 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:403` — `1054 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:404` — `599 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:418` — `594 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:431` — `GXC_introgame_NPA_state_total_control_trigger = yes`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:441` — `GXC_introgame_NPA_state_total_control_trigger = yes`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:487` — `1054 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:488` — `599 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_introminigame_NPA_make_their_move_mission](GXC_decisions.md#gxc_introminigame_npa_make_their_move_mission) · `common/decisions/GXC decisions (Liangguang).txt:713` — `592 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_introminigame_NPA_make_their_move_mission](GXC_decisions.md#gxc_introminigame_npa_make_their_move_mission) · `common/decisions/GXC decisions (Liangguang).txt:720` — `800 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_introminigame_NPA_make_their_move_mission](GXC_decisions.md#gxc_introminigame_npa_make_their_move_mission) · `common/decisions/GXC decisions (Liangguang).txt:728` — `591 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_introminigame_NPA_make_their_move_mission](GXC_decisions.md#gxc_introminigame_npa_make_their_move_mission) · `common/decisions/GXC decisions (Liangguang).txt:736` — `594 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_introminigame_NPA_make_their_move_mission](GXC_decisions.md#gxc_introminigame_npa_make_their_move_mission) · `common/decisions/GXC decisions (Liangguang).txt:744` — `599 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_introminigame_NPA_make_their_move_mission](GXC_decisions.md#gxc_introminigame_npa_make_their_move_mission) · `common/decisions/GXC decisions (Liangguang).txt:751` — `1054 = { GXC_introgame_NPA_state_total_control_trigger = yes }`
- [GXC_introminigame_secure_state_decision](GXC_decisions.md#gxc_introminigame_secure_state_decision) · `common/decisions/GXC decisions (Liangguang).txt:771` — `FROM = { GXC_introgame_NPA_state_total_control_trigger = no }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_introgame_NPA_state_total_control_trigger = {
	#THIS MUST BE IN STATE SCOPE
	custom_override_tooltip = {
		tooltip = {
			localization_key = GXC_introgame_faction_state_total_control_trigger_tt
			FACTION = GXC_faction_regionalists
		}
		check_variable = { THIS.GXC_introgame_local_NPA_strength_var > 4 }
	}
}
```


---

<a id="gxc_edc_level_one_trigger"></a>
## GXC_EDC_level_one_trigger — `GXC_EDC_level_one_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:170–173`

**Incoming references (1)**

- [GXC_EDC_mechanic_effect](GXC_effects.md#gxc_edc_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:883` — `GXC_EDC_level_one_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_EDC_level_one_trigger = {
	GXC_hu_hanmin = { is_country_leader = yes }
	authoritarian_democrat > 0.35
}
```


---

<a id="gxc_edc_level_two_trigger"></a>
## GXC_EDC_level_two_trigger — `GXC_EDC_level_two_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:175–178`

**Incoming references (1)**

- [GXC_EDC_mechanic_effect](GXC_effects.md#gxc_edc_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:890` — `GXC_EDC_level_two_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_EDC_level_two_trigger = {
	GXC_hu_hanmin = { is_country_leader = yes }
	authoritarian_democrat > 0.50
}
```


---

<a id="gxc_ngd_level_one_trigger"></a>
## GXC_NGD_level_one_trigger — `GXC_NGD_level_one_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:181–184`

**Incoming references (1)**

- [GXC_NGD_mechanic_effect](GXC_effects.md#gxc_ngd_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:946` — `GXC_NGD_level_one_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_NGD_level_one_trigger = {
	GXC_lin_sen = { is_country_leader = yes } #Needed due to content sharing auth dem pop
	authoritarian_democrat > 0.15
}
```


---

<a id="gxc_ngd_level_two_trigger"></a>
## GXC_NGD_level_two_trigger — `GXC_NGD_level_two_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:186–189`

**Incoming references (1)**

- [GXC_NGD_mechanic_effect](GXC_effects.md#gxc_ngd_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:953` — `GXC_NGD_level_two_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_NGD_level_two_trigger = {
	GXC_lin_sen = { is_country_leader = yes } #Needed due to content sharing auth dem pop
	authoritarian_democrat > 0.35
}
```


---

<a id="gxc_ngx_level_one_trigger"></a>
## GXC_NGX_level_one_trigger — `GXC_NGX_level_one_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:192–192`

**Incoming references (1)**

- [GXC_NGX_mechanic_effect](GXC_effects.md#gxc_ngx_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1009` — `GXC_NGX_level_one_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_NGX_level_one_trigger = { paternal_autocrat > 0.35 }
```


---

<a id="gxc_ngx_level_two_trigger"></a>
## GXC_NGX_level_two_trigger — `GXC_NGX_level_two_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:194–194`

**Incoming references (1)**

- [GXC_NGX_mechanic_effect](GXC_effects.md#gxc_ngx_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1016` — `GXC_NGX_level_two_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_NGX_level_two_trigger = { paternal_autocrat > 0.50 }
```


---

<a id="gxc_rcf_level_one_trigger"></a>
## GXC_RCF_level_one_trigger — `GXC_RCF_level_one_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:197–200`

**Incoming references (1)**

- [GXC_RCF_mechanic_effect](GXC_effects.md#gxc_rcf_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1135` — `GXC_RCF_level_one_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_RCF_level_one_trigger = {
	has_character = CHI_sun_fo
	social_liberal > 0.15
}
```


---

<a id="gxc_rcf_level_two_trigger"></a>
## GXC_RCF_level_two_trigger — `GXC_RCF_level_two_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:202–205`

**Incoming references (1)**

- [GXC_RCF_mechanic_effect](GXC_effects.md#gxc_rcf_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1142` — `GXC_RCF_level_two_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_RCF_level_two_trigger = {
	has_character = CHI_sun_fo
	social_liberal > 0.35
}
```


---

<a id="gxc_whc_level_one_trigger"></a>
## GXC_WHC_level_one_trigger — `GXC_WHC_level_one_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:208–208`

**Incoming references (1)**

- [GXC_WHC_mechanic_effect](GXC_effects.md#gxc_whc_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1072` — `GXC_WHC_level_one_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_WHC_level_one_trigger = { social_conservative > 0.15 }
```


---

<a id="gxc_whc_level_two_trigger"></a>
## GXC_WHC_level_two_trigger — `GXC_WHC_level_two_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:210–210`

**Incoming references (1)**

- [GXC_WHC_mechanic_effect](GXC_effects.md#gxc_whc_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1079` — `GXC_WHC_level_two_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_WHC_level_two_trigger = { social_conservative > 0.35 }
```


---

<a id="gxc_dsp_level_one_trigger"></a>
## GXC_DSP_level_one_trigger — `GXC_DSP_level_one_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:213–213`

**Incoming references (1)**

- [GXC_DSP_mechanic_effect](GXC_effects.md#gxc_dsp_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1357` — `GXC_DSP_level_one_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_DSP_level_one_trigger = { social_democrat > 0.25 }
```


---

<a id="gxc_dsp_level_two_trigger"></a>
## GXC_DSP_level_two_trigger — `GXC_DSP_level_two_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:215–215`

**Incoming references (1)**

- [GXC_DSP_mechanic_effect](GXC_effects.md#gxc_dsp_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1364` — `GXC_DSP_level_two_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_DSP_level_two_trigger = { social_democrat > 0.35 }
```


---

<a id="gxc_pip_level_one_trigger"></a>
## GXC_PIP_level_one_trigger — `GXC_PIP_level_one_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:218–218`

**Incoming references (1)**

- [GXC_PIP_mechanic_effect](GXC_effects.md#gxc_pip_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1420` — `GXC_PIP_level_one_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_PIP_level_one_trigger = { social_liberal > 0.25 }
```


---

<a id="gxc_pip_level_two_trigger"></a>
## GXC_PIP_level_two_trigger — `GXC_PIP_level_two_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:220–220`

**Incoming references (1)**

- [GXC_PIP_mechanic_effect](GXC_effects.md#gxc_pip_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1433` — `GXC_PIP_level_two_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_PIP_level_two_trigger = { social_liberal > 0.35 }
```


---

<a id="gxc_gim_level_one_trigger"></a>
## GXC_GIM_level_one_trigger — `GXC_GIM_level_one_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:223–223`

**Incoming references (1)**

- [GXC_GIM_mechanic_effect](GXC_effects.md#gxc_gim_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1637` — `GXC_GIM_level_one_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_GIM_level_one_trigger = { social_conservative > 0.15 }
```


---

<a id="gxc_gim_level_two_trigger"></a>
## GXC_GIM_level_two_trigger — `GXC_GIM_level_two_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:225–225`

**Incoming references (1)**

- [GXC_GIM_mechanic_effect](GXC_effects.md#gxc_gim_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1645` — `GXC_GIM_level_two_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_GIM_level_two_trigger = { social_conservative > 0.35 }
```


---

<a id="gxc_yue_level_one_trigger"></a>
## GXC_YUE_level_one_trigger — `GXC_YUE_level_one_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:228–228`

**Incoming references (1)**

- [GXC_YUE_mechanic_effect](GXC_effects.md#gxc_yue_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1702` — `GXC_YUE_level_one_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_YUE_level_one_trigger = { authoritarian_democrat > 0.25 }
```


---

<a id="gxc_yue_level_two_trigger"></a>
## GXC_YUE_level_two_trigger — `GXC_YUE_level_two_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:230–230`

**Incoming references (1)**

- [GXC_YUE_mechanic_effect](GXC_effects.md#gxc_yue_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1710` — `GXC_YUE_level_two_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_YUE_level_two_trigger = { authoritarian_democrat > 0.35 }
```


---

<a id="gxc_saf_level_one_trigger"></a>
## GXC_SAF_level_one_trigger — `GXC_SAF_level_one_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:233–233`

**Incoming references (2)**

- [GXC_SAF_mechanic_effect](GXC_effects.md#gxc_saf_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1829` — `GXC_SAF_level_one_trigger = yes`
- [GXC_SAF_mechanic_effect](GXC_effects.md#gxc_saf_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1845` — `GXC_SAF_level_one_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_SAF_level_one_trigger = { paternal_autocrat > 0.25 }
```


---

<a id="gxc_saf_level_two_trigger"></a>
## GXC_SAF_level_two_trigger — `GXC_SAF_level_two_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:235–235`

**Incoming references (2)**

- [GXC_SAF_mechanic_effect](GXC_effects.md#gxc_saf_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1836` — `GXC_SAF_level_two_trigger = yes`
- [GXC_SAF_mechanic_effect](GXC_effects.md#gxc_saf_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1852` — `GXC_SAF_level_two_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_SAF_level_two_trigger = { paternal_autocrat > 0.35 }
```


---

<a id="gxc_ygf_level_one_trigger"></a>
## GXC_YGF_level_one_trigger — `GXC_YGF_level_one_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:238–238`

**Incoming references (1)**

- [GXC_YGF_mechanic_effect](GXC_effects.md#gxc_ygf_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1909` — `GXC_YGF_level_one_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_YGF_level_one_trigger = { authoritarian_democrat > 0.15 }
```


---

<a id="gxc_ygf_level_two_trigger"></a>
## GXC_YGF_level_two_trigger — `GXC_YGF_level_two_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:240–240`

**Incoming references (1)**

- [GXC_YGF_mechanic_effect](GXC_effects.md#gxc_ygf_mechanic_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1916` — `GXC_YGF_level_two_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_YGF_level_two_trigger = { authoritarian_democrat > 0.35 }
```


---

<a id="gxc_popularity_join_fengtian_trigger"></a>
## GXC_popularity_join_fengtian_trigger — `GXC_popularity_join_fengtian_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:243–243`

**Incoming references (1)**

- [GXC_pressure_liangguang_into_alignment](GXC_decisions.md#gxc_pressure_liangguang_into_alignment) · `common/decisions/GXC decisions (Liangguang).txt:2163` — `GXC_popularity_join_fengtian_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_popularity_join_fengtian_trigger = { social_conservative > 0.25 }
```


---

<a id="gxc_popularity_join_zhili_trigger"></a>
## GXC_popularity_join_zhili_trigger — `GXC_popularity_join_zhili_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:245–245`

**Incoming references (1)**

- [GXC_pressure_liangguang_into_alignment](GXC_decisions.md#gxc_pressure_liangguang_into_alignment) · `common/decisions/GXC decisions (Liangguang).txt:2166` — `GXC_popularity_join_zhili_trigger = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_popularity_join_zhili_trigger = { paternal_autocrat > 0.25 }
```


---

<a id="gxc_zeal_level_one_trigger"></a>
## GXC_zeal_level_one_trigger — `GXC_zeal_level_one_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:249–251`

**Incoming references (0)**


**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_zeal_level_one_trigger = {
	check_variable = { global.RKT_revolutionary_zeal_var < 0.05 }
}
```


---

<a id="gxc_zeal_level_two_trigger"></a>
## GXC_zeal_level_two_trigger — `GXC_zeal_level_two_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:253–255`

**Incoming references (0)**


**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_zeal_level_two_trigger = {
	check_variable = { global.RKT_revolutionary_zeal_var < 0.25 }
}
```


---

<a id="gxc_zeal_level_four_trigger"></a>
## GXC_zeal_level_four_trigger — `GXC_zeal_level_four_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:259–261`

**Incoming references (0)**


**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_zeal_level_four_trigger = {
	check_variable = { global.RKT_revolutionary_zeal_var > 0.50 }
}
```


---

<a id="gxc_zeal_level_five_trigger"></a>
## GXC_zeal_level_five_trigger — `GXC_zeal_level_five_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:263–265`

**Incoming references (0)**


**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_zeal_level_five_trigger = {
	check_variable = { global.RKT_revolutionary_zeal_var > 0.75 }
}
```


---

<a id="gxc_zeal_level_six_trigger"></a>
## GXC_zeal_level_six_trigger — `GXC_zeal_level_six_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:267–269`

**Incoming references (0)**


**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_zeal_level_six_trigger = {
	check_variable = { global.RKT_revolutionary_zeal_var > 0.95 }
}
```


---

<a id="gxc_ai_factor_prioritize_military_focuses_trigger"></a>
## GXC_ai_factor_prioritize_military_focuses_trigger — `GXC_ai_factor_prioritize_military_focuses_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:272–275`

**Incoming references (60)**

- [GXC_lessons_of_the_german_advisory_mission](GXC_focus_military.md#gxc_lessons_of_the_german_advisory_mission) · `common/national_focus/GXC focus (Liangguang).txt:74` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_consolidate_the_regional_auxiliaries](GXC_focus_military.md#gxc_consolidate_the_regional_auxiliaries) · `common/national_focus/GXC focus (Liangguang).txt:109` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_insistence_upon_the_stiff_arm](GXC_focus_military.md#gxc_insistence_upon_the_stiff_arm) · `common/national_focus/GXC focus (Liangguang).txt:171` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_blockhouse_tactics](GXC_focus_military.md#gxc_blockhouse_tactics) · `common/national_focus/GXC focus (Liangguang).txt:218` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_never_another_guangzhou](GXC_focus_military.md#gxc_never_another_guangzhou) · `common/national_focus/GXC focus (Liangguang).txt:264` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_from_flanders_fields_to_guangxis_mountains](GXC_focus_military.md#gxc_from_flanders_fields_to_guangxis_mountains) · `common/national_focus/GXC focus (Liangguang).txt:287` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_adopt_battlefield_radios](GXC_focus_military.md#gxc_adopt_battlefield_radios) · `common/national_focus/GXC focus (Liangguang).txt:331` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_integrate_provincial_security_forces](GXC_focus_military.md#gxc_integrate_provincial_security_forces) · `common/national_focus/GXC focus (Liangguang).txt:385` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_tighten_the_noose_on_militarism](GXC_focus_military.md#gxc_tighten_the_noose_on_militarism) · `common/national_focus/GXC focus (Liangguang).txt:443` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_integrate_the_baojia](GXC_focus_military.md#gxc_integrate_the_baojia) · `common/national_focus/GXC focus (Liangguang).txt:492` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_the_necessary_sin](GXC_focus_military.md#gxc_the_necessary_sin) · `common/national_focus/GXC focus (Liangguang).txt:573` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_primacy_of_the_southern_piedmont](GXC_focus_military.md#gxc_primacy_of_the_southern_piedmont) · `common/national_focus/GXC focus (Liangguang).txt:618` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_embrace_the_guangxi_style](GXC_focus_military.md#gxc_embrace_the_guangxi_style) · `common/national_focus/GXC focus (Liangguang).txt:668` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_literati_and_officer_corps_are_one](GXC_focus_military.md#gxc_literati_and_officer_corps_are_one) · `common/national_focus/GXC focus (Liangguang).txt:744` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_age_of_scientific_warfare](GXC_focus_military.md#gxc_age_of_scientific_warfare) · `common/national_focus/GXC focus (Liangguang).txt:786` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_merge_army_and_militia](GXC_focus_military.md#gxc_merge_army_and_militia) · `common/national_focus/GXC focus (Liangguang).txt:828` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_militia_cadre_academy](GXC_focus_military.md#gxc_militia_cadre_academy) · `common/national_focus/GXC focus (Liangguang).txt:878` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_threefold_self_reliance_policy](GXC_focus_military.md#gxc_threefold_self_reliance_policy) · `common/national_focus/GXC focus (Liangguang).txt:937` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_unify_the_volunteer_and_conscription_system](GXC_focus_military.md#gxc_unify_the_volunteer_and_conscription_system) · `common/national_focus/GXC focus (Liangguang).txt:980` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_encapsulating_the_warrior_society](GXC_focus_military.md#gxc_encapsulating_the_warrior_society) · `common/national_focus/GXC focus (Liangguang).txt:1006` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_from_a_budding_flower_may_ferocity_grow](GXC_focus_military.md#gxc_from_a_budding_flower_may_ferocity_grow) · `common/national_focus/GXC focus (Liangguang).txt:1101` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_chinas_sparta](GXC_focus_military.md#gxc_chinas_sparta) · `common/national_focus/GXC focus (Liangguang).txt:1137` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_building_the_eliteheer](GXC_focus_military.md#gxc_building_the_eliteheer) · `common/national_focus/GXC focus (Liangguang).txt:1206` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_song_and_dance_of_the_military_confucius](GXC_focus_military.md#gxc_song_and_dance_of_the_military_confucius) · `common/national_focus/GXC focus (Liangguang).txt:1254` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_victory_secured_through_reconnaissance](GXC_focus_military.md#gxc_victory_secured_through_reconnaissance) · `common/national_focus/GXC focus (Liangguang).txt:1312` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_modern_engineering_corps](GXC_focus_military.md#gxc_modern_engineering_corps) · `common/national_focus/GXC focus (Liangguang).txt:1344` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_form_mobile_detachments](GXC_focus_military.md#gxc_form_mobile_detachments) · `common/national_focus/GXC focus (Liangguang).txt:1383` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_fight_without_thought_of_retreat](GXC_focus_military.md#gxc_fight_without_thought_of_retreat) · `common/national_focus/GXC focus (Liangguang).txt:1468` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_thorough_logistical_chain](GXC_focus_military.md#gxc_thorough_logistical_chain) · `common/national_focus/GXC focus (Liangguang).txt:1500` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_guangdongs_troughs_guangxis_peaks](GXC_focus_military.md#gxc_guangdongs_troughs_guangxis_peaks) · `common/national_focus/GXC focus (Liangguang).txt:1540` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_local_officer_initiative](GXC_focus_military.md#gxc_local_officer_initiative) · `common/national_focus/GXC focus (Liangguang).txt:1573` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_victory_through_combined_arms](GXC_focus_military.md#gxc_victory_through_combined_arms) · `common/national_focus/GXC focus (Liangguang).txt:1611` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_legacy_of_whampoa](GXC_focus_military.md#gxc_legacy_of_whampoa) · `common/national_focus/GXC focus (Liangguang).txt:1675` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_will_wins_wars](GXC_focus_military.md#gxc_will_wins_wars) · `common/national_focus/GXC focus (Liangguang).txt:1736` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- [GXC_exalt_the_martyrs](GXC_focus_military.md#gxc_exalt_the_martyrs) · `common/national_focus/GXC focus (Liangguang).txt:1781` — `GXC_ai_factor_prioritize_military_focuses_trigger = yes`
- Remaining 25 in `references.jsonl`.

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_ai_factor_prioritize_military_focuses_trigger = {
	has_war = yes
	#Consider adding additional checks but usually AI will be better off stacking military bonuses unless otherwise stated
}
```


---

<a id="gxc_ai_factor_prioritize_economic_focuses_trigger"></a>
## GXC_ai_factor_prioritize_economic_focuses_trigger — `GXC_ai_factor_prioritize_economic_focuses_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:277–280`

**Incoming references (102)**

- external · `common/national_focus/YUN focus (Yunnan).txt:77` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:131` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:165` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:223` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:273` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:307` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:351` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:389` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:457` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:517` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:570` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:638` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:704` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:746` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:804` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:872` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:912` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:973` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:1003` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:1054` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:1149` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:1204` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:1245` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:1288` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:1337` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:1392` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:1487` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:1562` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:1638` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:1697` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:1740` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:1787` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:1826` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:1881` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- external · `common/national_focus/YUN focus (Yunnan).txt:1960` — `GXC_ai_factor_prioritize_economic_focuses_trigger = yes`
- Remaining 67 in `references.jsonl`.

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_ai_factor_prioritize_economic_focuses_trigger = {
	has_war = no
	date < 1939.01.01 #Try to teach AI to prioritize econ when at peace before 1939 to maximize economic builduip.
}
```


---

<a id="gxc_ai_factor_prioritize_helping_lkmt_coup_trigger"></a>
## GXC_ai_factor_prioritize_helping_LKMT_coup_trigger — `GXC_ai_factor_prioritize_helping_LKMT_coup_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:282–291`

**Incoming references (12)**

- [GXC_execute_leftist_coup_decision](GXC_decisions.md#gxc_execute_leftist_coup_decision) · `common/decisions/GXC decisions (Liangguang).txt:1407` — `GXC_ai_factor_prioritize_helping_LKMT_coup_trigger = yes`
- [GXC_disseminate_leftist_agitprop](GXC_decisions.md#gxc_disseminate_leftist_agitprop) · `common/decisions/GXC decisions (Liangguang).txt:1445` — `GXC_ai_factor_prioritize_helping_LKMT_coup_trigger = yes`
- [GXC_spread_nationalist_message](GXC_decisions.md#gxc_spread_nationalist_message) · `common/decisions/GXC decisions (Liangguang).txt:1487` — `GXC_ai_factor_prioritize_helping_LKMT_coup_trigger = no`
- [GXC_undermine_chen_jitang](GXC_decisions.md#gxc_undermine_chen_jitang) · `common/decisions/GXC decisions (Liangguang).txt:1528` — `GXC_ai_factor_prioritize_helping_LKMT_coup_trigger = yes`
- [GXC_sideline_chen_mingshu](GXC_decisions.md#gxc_sideline_chen_mingshu) · `common/decisions/GXC decisions (Liangguang).txt:1572` — `GXC_ai_factor_prioritize_helping_LKMT_coup_trigger = no`
- [GXC_call_for_unity_with_nanjing](GXC_decisions.md#gxc_call_for_unity_with_nanjing) · `common/decisions/GXC decisions (Liangguang).txt:1612` — `GXC_ai_factor_prioritize_helping_LKMT_coup_trigger = yes`
- [GXC_crack_down_on_subversives](GXC_decisions.md#gxc_crack_down_on_subversives) · `common/decisions/GXC decisions (Liangguang).txt:1656` — `GXC_ai_factor_prioritize_helping_LKMT_coup_trigger = no`
- [GXC_destabilise_chen_jitangs_grip](GXC_decisions.md#gxc_destabilise_chen_jitangs_grip) · `common/decisions/GXC decisions (Liangguang).txt:1779` — `GXC_ai_factor_prioritize_helping_LKMT_coup_trigger = yes`
- [GXC_suppress_socialist_insurgents](GXC_decisions.md#gxc_suppress_socialist_insurgents) · `common/decisions/GXC decisions (Liangguang).txt:1826` — `GXC_ai_factor_prioritize_helping_LKMT_coup_trigger = no`
- [GXC_kuomintang_united_front](GXC_focus_politics.md#gxc_kuomintang_united_front) · `common/national_focus/GXC focus (Liangguang).txt:5662` — `GXC_ai_factor_prioritize_helping_LKMT_coup_trigger = yes`
- [GXC_rally_the_mass_movement](GXC_focus_politics.md#gxc_rally_the_mass_movement) · `common/national_focus/GXC focus (Liangguang).txt:5715` — `GXC_ai_factor_prioritize_helping_LKMT_coup_trigger = yes`
- [GXC_ai_factor_prioritize_forming_a_government_focus_trigger](GXC_triggers.md#gxc_ai_factor_prioritize_forming_a_government_focus_trigger) · `common/scripted_triggers/GXC triggers (Liangguang).txt:327` — `GXC_ai_factor_prioritize_helping_LKMT_coup_trigger = yes`

**Outgoing indexed references:** [GXC_is_phase_2_trigger](GXC_triggers.md#gxc_is_phase_2_trigger)

**Original script (complete definition)**

```text
GXC_ai_factor_prioritize_helping_LKMT_coup_trigger = {
	GXC_is_phase_2_trigger = yes
	has_country_leader = { character = GXC_chen_jitang }
	GXC = {
		#CHI going aggressive signals to GXC AI to help coup ASAP.
		has_country_flag = GXC_LKMT_aggressive_AI_strategy_flag
		country_exists = CHI
		NOT = { has_war_with = LKT }
	}
}
```


---

<a id="gxc_ai_factor_prioritize_helping_zhili_pressure_trigger"></a>
## GXC_ai_factor_prioritize_helping_Zhili_pressure_trigger — `GXC_ai_factor_prioritize_helping_Zhili_pressure_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:293–308`

**Incoming references (8)**

- [GXC_reaffirm_interprovincial_hegemony](GXC_decisions.md#gxc_reaffirm_interprovincial_hegemony) · `common/decisions/GXC decisions (Liangguang).txt:1889` — `GXC_ai_factor_prioritize_helping_Zhili_pressure_trigger = no`
- [GXC_attract_foreign_support](GXC_decisions.md#gxc_attract_foreign_support) · `common/decisions/GXC decisions (Liangguang).txt:1945` — `GXC_ai_factor_prioritize_helping_Zhili_pressure_trigger = yes`
- [GXC_allure_of_money_and_flattery](GXC_decisions.md#gxc_allure_of_money_and_flattery) · `common/decisions/GXC decisions (Liangguang).txt:2286` — `GXC_ai_factor_prioritize_helping_Zhili_pressure_trigger = yes`
- [GXC_bribing_the_disaffected](GXC_decisions.md#gxc_bribing_the_disaffected) · `common/decisions/GXC decisions (Liangguang).txt:2357` — `GXC_ai_factor_prioritize_helping_Zhili_pressure_trigger = yes`
- [GXC_issue_threats_to_liangguang](GXC_decisions.md#gxc_issue_threats_to_liangguang) · `common/decisions/GXC decisions (Liangguang).txt:2425` — `GXC_ai_factor_prioritize_helping_Zhili_pressure_trigger = yes`
- [GXC_accommodate_local_warlords](GXC_decisions.md#gxc_accommodate_local_warlords) · `common/decisions/GXC decisions (Liangguang).txt:2490` — `GXC_ai_factor_prioritize_helping_Zhili_pressure_trigger = yes`
- [GXC_send_out_peace_feelers](GXC_decisions.md#gxc_send_out_peace_feelers) · `common/decisions/GXC decisions (Liangguang).txt:2555` — `GXC_ai_factor_prioritize_helping_Zhili_pressure_trigger = yes`
- [GXC_ai_factor_prioritize_forming_a_government_focus_trigger](GXC_triggers.md#gxc_ai_factor_prioritize_forming_a_government_focus_trigger) · `common/scripted_triggers/GXC triggers (Liangguang).txt:328` — `GXC_ai_factor_prioritize_helping_Zhili_pressure_trigger = yes`

**Outgoing indexed references:** [GXC_is_phase_2_trigger](GXC_triggers.md#gxc_is_phase_2_trigger)

**Original script (complete definition)**

```text
GXC_ai_factor_prioritize_helping_Zhili_pressure_trigger = {
	GXC_is_phase_2_trigger = yes
	has_country_leader = { character = GXC_lu_yuguang }
	GXC = {
		#Zhili going aggressive signals to GXC AI to help pressure ASAP.
		has_country_flag = GXC_Zhili_aggressive_AI_strategy_flag
		OR = {
			country_exists = NZH
			country_exists = SZH
		}
		NOT = {
			has_war_with = NZH
			has_war_with = SZH
		}
	}
}
```


---

<a id="gxc_ai_factor_prioritize_helping_fengtian_pressure_trigger"></a>
## GXC_ai_factor_prioritize_helping_Fengtian_pressure_trigger — `GXC_ai_factor_prioritize_helping_Fengtian_pressure_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:310–321`

**Incoming references (8)**

- [GXC_reaffirm_interprovincial_hegemony](GXC_decisions.md#gxc_reaffirm_interprovincial_hegemony) · `common/decisions/GXC decisions (Liangguang).txt:1890` — `GXC_ai_factor_prioritize_helping_Fengtian_pressure_trigger = no`
- [GXC_harmony_with_the_business_class](GXC_decisions.md#gxc_harmony_with_the_business_class) · `common/decisions/GXC decisions (Liangguang).txt:1995` — `GXC_ai_factor_prioritize_helping_Fengtian_pressure_trigger = yes`
- [GXC_allure_of_money_and_flattery](GXC_decisions.md#gxc_allure_of_money_and_flattery) · `common/decisions/GXC decisions (Liangguang).txt:2291` — `GXC_ai_factor_prioritize_helping_Fengtian_pressure_trigger = yes`
- [GXC_bribing_the_disaffected](GXC_decisions.md#gxc_bribing_the_disaffected) · `common/decisions/GXC decisions (Liangguang).txt:2362` — `GXC_ai_factor_prioritize_helping_Fengtian_pressure_trigger = yes`
- [GXC_issue_threats_to_liangguang](GXC_decisions.md#gxc_issue_threats_to_liangguang) · `common/decisions/GXC decisions (Liangguang).txt:2430` — `GXC_ai_factor_prioritize_helping_Fengtian_pressure_trigger = yes`
- [GXC_accommodate_local_warlords](GXC_decisions.md#gxc_accommodate_local_warlords) · `common/decisions/GXC decisions (Liangguang).txt:2495` — `GXC_ai_factor_prioritize_helping_Fengtian_pressure_trigger = yes`
- [GXC_send_out_peace_feelers](GXC_decisions.md#gxc_send_out_peace_feelers) · `common/decisions/GXC decisions (Liangguang).txt:2560` — `GXC_ai_factor_prioritize_helping_Fengtian_pressure_trigger = yes`
- [GXC_ai_factor_prioritize_forming_a_government_focus_trigger](GXC_triggers.md#gxc_ai_factor_prioritize_forming_a_government_focus_trigger) · `common/scripted_triggers/GXC triggers (Liangguang).txt:329` — `GXC_ai_factor_prioritize_helping_Fengtian_pressure_trigger = yes`

**Outgoing indexed references:** [GXC_is_phase_2_trigger](GXC_triggers.md#gxc_is_phase_2_trigger)

**Original script (complete definition)**

```text
GXC_ai_factor_prioritize_helping_Fengtian_pressure_trigger = {
	GXC_is_phase_2_trigger = yes
	has_country_leader = { character = GXC_lu_yuguang }
	GXC = {
		#Fengtian going aggressive signals to GXC AI to help pressure ASAP.
		has_country_flag = GXC_Fengtian_aggressive_AI_strategy_flag
		country_exists = AGJ
		NOT = {
			has_war_with = AGJ
		}
	}
}
```


---

<a id="gxc_ai_factor_prioritize_forming_a_government_focus_trigger"></a>
## GXC_ai_factor_prioritize_forming_a_government_focus_trigger — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger`

`common/scripted_triggers/GXC triggers (Liangguang).txt:323–331`

**Incoming references (24)**

- [GXC_spread_nationalist_message](GXC_decisions.md#gxc_spread_nationalist_message) · `common/decisions/GXC decisions (Liangguang).txt:1486` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_sideline_chen_mingshu](GXC_decisions.md#gxc_sideline_chen_mingshu) · `common/decisions/GXC decisions (Liangguang).txt:1571` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_crack_down_on_subversives](GXC_decisions.md#gxc_crack_down_on_subversives) · `common/decisions/GXC decisions (Liangguang).txt:1655` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_suppress_socialist_insurgents](GXC_decisions.md#gxc_suppress_socialist_insurgents) · `common/decisions/GXC decisions (Liangguang).txt:1825` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_reaffirm_interprovincial_hegemony](GXC_decisions.md#gxc_reaffirm_interprovincial_hegemony) · `common/decisions/GXC decisions (Liangguang).txt:1888` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_heirs_of_lu_rongting](GXC_focus_politics.md#gxc_heirs_of_lu_rongting) · `common/national_focus/GXC focus (Liangguang).txt:4552` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_putting_down_the_spectre_of_1927](GXC_focus_politics.md#gxc_putting_down_the_spectre_of_1927) · `common/national_focus/GXC focus (Liangguang).txt:4598` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_approaching_the_yue_clique](GXC_focus_politics.md#gxc_approaching_the_yue_clique) · `common/national_focus/GXC focus (Liangguang).txt:4647` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_legacy_of_the_cohong](GXC_focus_politics.md#gxc_legacy_of_the_cohong) · `common/national_focus/GXC focus (Liangguang).txt:4688` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_blending_confucianism_and_progress](GXC_focus_politics.md#gxc_blending_confucianism_and_progress) · `common/national_focus/GXC focus (Liangguang).txt:4781` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_liangguangs_destiny](GXC_focus_politics.md#gxc_liangguangs_destiny) · `common/national_focus/GXC focus (Liangguang).txt:4963` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_the_second_return_to_canton](GXC_focus_politics.md#gxc_the_second_return_to_canton) · `common/national_focus/GXC focus (Liangguang).txt:5078` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_rein_in_expenditures](GXC_focus_politics.md#gxc_rein_in_expenditures) · `common/national_focus/GXC focus (Liangguang).txt:5100` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_building_a_new_federalist_coalition](GXC_focus_politics.md#gxc_building_a_new_federalist_coalition) · `common/national_focus/GXC focus (Liangguang).txt:5128` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_canton_shows_the_way](GXC_focus_politics.md#gxc_canton_shows_the_way) · `common/national_focus/GXC focus (Liangguang).txt:5194` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_a_new_federalist_conference](GXC_focus_politics.md#gxc_a_new_federalist_conference) · `common/national_focus/GXC focus (Liangguang).txt:5281` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_managing_guangxis_reconstruction](GXC_focus_politics.md#gxc_managing_guangxis_reconstruction) · `common/national_focus/GXC focus (Liangguang).txt:5321` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_cradle_of_the_national_revolution](GXC_focus_politics.md#gxc_cradle_of_the_national_revolution) · `common/national_focus/GXC focus (Liangguang).txt:5486` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_intensify_propaganda_efforts](GXC_focus_politics.md#gxc_intensify_propaganda_efforts) · `common/national_focus/GXC focus (Liangguang).txt:5508` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_consolidate_the_revolutionary_junta](GXC_focus_politics.md#gxc_consolidate_the_revolutionary_junta) · `common/national_focus/GXC focus (Liangguang).txt:5542` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_revitalise_primary_school_education](GXC_focus_politics.md#gxc_revitalise_primary_school_education) · `common/national_focus/GXC focus (Liangguang).txt:5592` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_expand_social_services](GXC_focus_politics.md#gxc_expand_social_services) · `common/national_focus/GXC focus (Liangguang).txt:5618` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_subdue_the_gentry](GXC_focus_politics.md#gxc_subdue_the_gentry) · `common/national_focus/GXC focus (Liangguang).txt:5770` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`
- [GXC_return_of_the_moscow_committee](GXC_focus_politics.md#gxc_return_of_the_moscow_committee) · `common/national_focus/GXC focus (Liangguang).txt:5820` — `GXC_ai_factor_prioritize_forming_a_government_focus_trigger = yes`

**Outgoing indexed references:** [GXC_ai_factor_prioritize_helping_Fengtian_pressure_trigger](GXC_triggers.md#gxc_ai_factor_prioritize_helping_fengtian_pressure_trigger), [GXC_ai_factor_prioritize_helping_LKMT_coup_trigger](GXC_triggers.md#gxc_ai_factor_prioritize_helping_lkmt_coup_trigger), [GXC_ai_factor_prioritize_helping_Zhili_pressure_trigger](GXC_triggers.md#gxc_ai_factor_prioritize_helping_zhili_pressure_trigger), [GXC_is_phase_3_trigger](GXC_triggers.md#gxc_is_phase_3_trigger)

**Original script (complete definition)**

```text
GXC_ai_factor_prioritize_forming_a_government_focus_trigger = {
	NOT = {
		#I was considering giving the 3 different AIs different degrees of aggressiveness pursuing forming a government, but I decided that it would be better to instead have them all equally aggressive in forming one and have the requirements be harder for the Feds and NPA.
		GXC_is_phase_3_trigger = yes
		GXC_ai_factor_prioritize_helping_LKMT_coup_trigger = yes
		GXC_ai_factor_prioritize_helping_Zhili_pressure_trigger = yes
		GXC_ai_factor_prioritize_helping_Fengtian_pressure_trigger = yes
	}
}
```

