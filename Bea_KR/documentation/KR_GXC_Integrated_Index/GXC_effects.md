# GXC effects — 205 definitions

Stock KR snapshot. Full original relevant localisation and script blocks. Links are static references, not a proof of runtime reachability. Scope and branches must be read in the actual code. [Contents](README.md).

| ID | Localised title | Line |
|---|---|---:|
| [GXC_EDC_recruit_characters_effect](#gxc_edc_recruit_characters_effect) | GXC_EDC_recruit_characters_effect | 25 |
| [GXC_NGD_recruit_characters_effect](#gxc_ngd_recruit_characters_effect) | GXC_NGD_recruit_characters_effect | 33 |
| [GXC_NGX_recruit_characters_effect](#gxc_ngx_recruit_characters_effect) | GXC_NGX_recruit_characters_effect | 42 |
| [GXC_WHC_recruit_characters_effect](#gxc_whc_recruit_characters_effect) | GXC_WHC_recruit_characters_effect | 51 |
| [GXC_RCF_recruit_characters_effect](#gxc_rcf_recruit_characters_effect) | GXC_RCF_recruit_characters_effect | 60 |
| [GXC_PPP_recruit_characters_effect](#gxc_ppp_recruit_characters_effect) | GXC_PPP_recruit_characters_effect | 69 |
| [GXC_GPA_recruit_characters_effect](#gxc_gpa_recruit_characters_effect) | GXC_GPA_recruit_characters_effect | 75 |
| [GXC_GFA_recruit_characters_effect](#gxc_gfa_recruit_characters_effect) | GXC_GFA_recruit_characters_effect | 84 |
| [GXC_SPO_recruit_characters_effect](#gxc_spo_recruit_characters_effect) | GXC_SPO_recruit_characters_effect | 90 |
| [GXC_SPR_recruit_characters_effect](#gxc_spr_recruit_characters_effect) | GXC_SPR_recruit_characters_effect | 96 |
| [GXC_rkmt_recruit_characters_effect](#gxc_rkmt_recruit_characters_effect) | GXC_rkmt_recruit_characters_effect | 100 |
| [GXC_lkmt_recruit_characters_effect](#gxc_lkmt_recruit_characters_effect) | GXC_lkmt_recruit_characters_effect | 108 |
| [GXC_kmt_recruit_characters_effect](#gxc_kmt_recruit_characters_effect) | GXC_kmt_recruit_characters_effect | 116 |
| [GXC_EDC_purge_advisors_effect](#gxc_edc_purge_advisors_effect) | GXC_EDC_purge_advisors_effect | 121 |
| [GXC_NGD_purge_advisors_effect](#gxc_ngd_purge_advisors_effect) | GXC_NGD_purge_advisors_effect | 128 |
| [GXC_NGX_purge_advisors_effect](#gxc_ngx_purge_advisors_effect) | GXC_NGX_purge_advisors_effect | 138 |
| [GXC_WHC_purge_advisors_effect](#gxc_whc_purge_advisors_effect) | GXC_WHC_purge_advisors_effect | 145 |
| [GXC_RCF_purge_advisors_effect](#gxc_rcf_purge_advisors_effect) | GXC_RCF_purge_advisors_effect | 152 |
| [GXC_PPP_purge_advisors_effect](#gxc_ppp_purge_advisors_effect) | GXC_PPP_purge_advisors_effect | 159 |
| [GXC_GPA_purge_advisors_effect](#gxc_gpa_purge_advisors_effect) | GXC_GPA_purge_advisors_effect | 165 |
| [GXC_GFA_purge_advisors_effect](#gxc_gfa_purge_advisors_effect) | GXC_GFA_purge_advisors_effect | 171 |
| [GXC_SPO_purge_advisors_effect](#gxc_spo_purge_advisors_effect) | GXC_SPO_purge_advisors_effect | 177 |
| [GXC_SPR_purge_advisors_effect](#gxc_spr_purge_advisors_effect) | GXC_SPR_purge_advisors_effect | 183 |
| [GXC_rkmt_purge_advisors_effect](#gxc_rkmt_purge_advisors_effect) | GXC_rkmt_purge_advisors_effect | 190 |
| [GXC_lkmt_purge_advisors_effect](#gxc_lkmt_purge_advisors_effect) | GXC_lkmt_purge_advisors_effect | 198 |
| [GXC_kmt_purge_advisors_effect](#gxc_kmt_purge_advisors_effect) | GXC_kmt_purge_advisors_effect | 206 |
| [GXC_introgame_minigame_cleanup_scripted_effect](#gxc_introgame_minigame_cleanup_scripted_effect) | GXC_introgame_minigame_cleanup_scripted_effect | 212 |
| [GXC_introgame_declare_victor_scripted_effect](#gxc_introgame_declare_victor_scripted_effect) | GXC_introgame_declare_victor_scripted_effect | 244 |
| [GXC_introgame_calculate_total_strength_effect](#gxc_introgame_calculate_total_strength_effect) | GXC_introgame_calculate_total_strength_effect | 346 |
| [GXC_introgame_KMT_add_state_strength_effect](#gxc_introgame_kmt_add_state_strength_effect) | GXC_introgame_KMT_add_state_strength_effect | 371 |
| [GXC_introgame_UPC_add_state_strength_effect](#gxc_introgame_upc_add_state_strength_effect) | GXC_introgame_UPC_add_state_strength_effect | 409 |
| [GXC_introgame_NPA_add_state_strength_effect](#gxc_introgame_npa_add_state_strength_effect) | GXC_introgame_NPA_add_state_strength_effect | 447 |
| [GXC_introgame_eliminate_regionalists_scripted_effect](#gxc_introgame_eliminate_regionalists_scripted_effect) | GXC_introgame_eliminate_regionalists_scripted_effect | 485 |
| [GXC_introgame_eliminate_federalists_scripted_effect](#gxc_introgame_eliminate_federalists_scripted_effect) | GXC_introgame_eliminate_federalists_scripted_effect | 514 |
| [GXC_introgame_eliminate_kuomintang_scripted_effect](#gxc_introgame_eliminate_kuomintang_scripted_effect) | GXC_introgame_eliminate_kuomintang_scripted_effect | 543 |
| [GXC_introgame_eliminate_the_weakest_faction_scripted_effect](#gxc_introgame_eliminate_the_weakest_faction_scripted_effect) | GXC_introgame_eliminate_the_weakest_faction_scripted_effect | 572 |
| [GXC_introgame_eliminate_both_non_kuomintang_factions_effect](#gxc_introgame_eliminate_both_non_kuomintang_factions_effect) | GXC_introgame_eliminate_both_non_kuomintang_factions_effect | 636 |
| [GXC_introgame_eliminate_both_non_federalist_factions_effect](#gxc_introgame_eliminate_both_non_federalist_factions_effect) | GXC_introgame_eliminate_both_non_federalist_factions_effect | 650 |
| [GXC_introgame_eliminate_both_non_regionalist_factions_effect](#gxc_introgame_eliminate_both_non_regionalist_factions_effect) | GXC_introgame_eliminate_both_non_regionalist_factions_effect | 664 |
| [GXC_introgame_eliminate_both_weaker_factions_scripted_effect](#gxc_introgame_eliminate_both_weaker_factions_scripted_effect) | GXC_introgame_eliminate_both_weaker_factions_scripted_effect | 678 |
| [GXC_update_map_gui_effect](#gxc_update_map_gui_effect) | GXC_update_map_gui_effect | 724 |
| [GXC_KMT_set_initial_parties](#gxc_kmt_set_initial_parties) | GXC_KMT_set_initial_parties | 776 |
| [GXC_EDC_mechanic_effect](#gxc_edc_mechanic_effect) | GXC_EDC_mechanic_effect | 871 |
| [GXC_EDC_small_effect](#gxc_edc_small_effect) | GXC_EDC_small_effect | 897 |
| [GXC_EDC_medium_effect](#gxc_edc_medium_effect) | GXC_EDC_medium_effect | 904 |
| [GXC_EDC_large_effect](#gxc_edc_large_effect) | GXC_EDC_large_effect | 911 |
| [GXC_EDC_mega_effect](#gxc_edc_mega_effect) | GXC_EDC_mega_effect | 918 |
| [GXC_EDC_giga_effect](#gxc_edc_giga_effect) | GXC_EDC_giga_effect | 925 |
| [GXC_NGD_mechanic_effect](#gxc_ngd_mechanic_effect) | GXC_NGD_mechanic_effect | 934 |
| [GXC_NGD_small_effect](#gxc_ngd_small_effect) | GXC_NGD_small_effect | 960 |
| [GXC_NGD_medium_effect](#gxc_ngd_medium_effect) | GXC_NGD_medium_effect | 967 |
| [GXC_NGD_large_effect](#gxc_ngd_large_effect) | GXC_NGD_large_effect | 974 |
| [GXC_NGD_mega_effect](#gxc_ngd_mega_effect) | GXC_NGD_mega_effect | 981 |
| [GXC_NGD_giga_effect](#gxc_ngd_giga_effect) | GXC_NGD_giga_effect | 988 |
| [GXC_NGX_mechanic_effect](#gxc_ngx_mechanic_effect) | GXC_NGX_mechanic_effect | 997 |
| [GXC_NGX_small_effect](#gxc_ngx_small_effect) | GXC_NGX_small_effect | 1023 |
| [GXC_NGX_medium_effect](#gxc_ngx_medium_effect) | GXC_NGX_medium_effect | 1030 |
| [GXC_NGX_large_effect](#gxc_ngx_large_effect) | GXC_NGX_large_effect | 1037 |
| [GXC_NGX_mega_effect](#gxc_ngx_mega_effect) | GXC_NGX_mega_effect | 1044 |
| [GXC_NGX_giga_effect](#gxc_ngx_giga_effect) | GXC_NGX_giga_effect | 1051 |
| [GXC_WHC_mechanic_effect](#gxc_whc_mechanic_effect) | GXC_WHC_mechanic_effect | 1060 |
| [GXC_WHC_small_effect](#gxc_whc_small_effect) | GXC_WHC_small_effect | 1086 |
| [GXC_WHC_medium_effect](#gxc_whc_medium_effect) | GXC_WHC_medium_effect | 1093 |
| [GXC_WHC_large_effect](#gxc_whc_large_effect) | GXC_WHC_large_effect | 1100 |
| [GXC_WHC_mega_effect](#gxc_whc_mega_effect) | GXC_WHC_mega_effect | 1107 |
| [GXC_WHC_giga_effect](#gxc_whc_giga_effect) | GXC_WHC_giga_effect | 1114 |
| [GXC_RCF_mechanic_effect](#gxc_rcf_mechanic_effect) | GXC_RCF_mechanic_effect | 1123 |
| [GXC_RCF_small_effect](#gxc_rcf_small_effect) | GXC_RCF_small_effect | 1149 |
| [GXC_RCF_medium_effect](#gxc_rcf_medium_effect) | GXC_RCF_medium_effect | 1156 |
| [GXC_RCF_large_effect](#gxc_rcf_large_effect) | GXC_RCF_large_effect | 1163 |
| [GXC_RCF_mega_effect](#gxc_rcf_mega_effect) | GXC_RCF_mega_effect | 1170 |
| [GXC_RCF_giga_effect](#gxc_rcf_giga_effect) | GXC_RCF_giga_effect | 1177 |
| [GXC_PPP_small_effect](#gxc_ppp_small_effect) | GXC_PPP_small_effect | 1185 |
| [GXC_PPP_medium_effect](#gxc_ppp_medium_effect) | GXC_PPP_medium_effect | 1191 |
| [GXC_PPP_large_effect](#gxc_ppp_large_effect) | GXC_PPP_large_effect | 1197 |
| [GXC_PPP_mega_effect](#gxc_ppp_mega_effect) | GXC_PPP_mega_effect | 1203 |
| [GXC_PPP_giga_effect](#gxc_ppp_giga_effect) | GXC_PPP_giga_effect | 1209 |
| [GXC_GPA_small_effect](#gxc_gpa_small_effect) | GXC_GPA_small_effect | 1217 |
| [GXC_GPA_medium_effect](#gxc_gpa_medium_effect) | GXC_GPA_medium_effect | 1223 |
| [GXC_GPA_large_effect](#gxc_gpa_large_effect) | GXC_GPA_large_effect | 1229 |
| [GXC_GPA_mega_effect](#gxc_gpa_mega_effect) | GXC_GPA_mega_effect | 1235 |
| [GXC_GPA_giga_effect](#gxc_gpa_giga_effect) | GXC_GPA_giga_effect | 1241 |
| [GXC_GFA_small_effect](#gxc_gfa_small_effect) | GXC_GFA_small_effect | 1249 |
| [GXC_GFA_medium_effect](#gxc_gfa_medium_effect) | GXC_GFA_medium_effect | 1255 |
| [GXC_GFA_large_effect](#gxc_gfa_large_effect) | GXC_GFA_large_effect | 1261 |
| [GXC_GFA_mega_effect](#gxc_gfa_mega_effect) | GXC_GFA_mega_effect | 1267 |
| [GXC_GFA_giga_effect](#gxc_gfa_giga_effect) | GXC_GFA_giga_effect | 1273 |
| [GXC_SPO_small_effect](#gxc_spo_small_effect) | GXC_SPO_small_effect | 1281 |
| [GXC_SPO_medium_effect](#gxc_spo_medium_effect) | GXC_SPO_medium_effect | 1287 |
| [GXC_SPO_large_effect](#gxc_spo_large_effect) | GXC_SPO_large_effect | 1293 |
| [GXC_SPO_mega_effect](#gxc_spo_mega_effect) | GXC_SPO_mega_effect | 1299 |
| [GXC_SPO_giga_effect](#gxc_spo_giga_effect) | GXC_SPO_giga_effect | 1305 |
| [GXC_SPR_small_effect](#gxc_spr_small_effect) | GXC_SPR_small_effect | 1313 |
| [GXC_SPR_medium_effect](#gxc_spr_medium_effect) | GXC_SPR_medium_effect | 1319 |
| [GXC_SPR_large_effect](#gxc_spr_large_effect) | GXC_SPR_large_effect | 1325 |
| [GXC_SPR_mega_effect](#gxc_spr_mega_effect) | GXC_SPR_mega_effect | 1331 |
| [GXC_SPR_giga_effect](#gxc_spr_giga_effect) | GXC_SPR_giga_effect | 1337 |
| [GXC_DSP_mechanic_effect](#gxc_dsp_mechanic_effect) | GXC_DSP_mechanic_effect | 1345 |
| [GXC_DSP_small_effect](#gxc_dsp_small_effect) | GXC_DSP_small_effect | 1371 |
| [GXC_DSP_medium_effect](#gxc_dsp_medium_effect) | GXC_DSP_medium_effect | 1378 |
| [GXC_DSP_large_effect](#gxc_dsp_large_effect) | GXC_DSP_large_effect | 1385 |
| [GXC_DSP_mega_effect](#gxc_dsp_mega_effect) | GXC_DSP_mega_effect | 1392 |
| [GXC_DSP_giga_effect](#gxc_dsp_giga_effect) | GXC_DSP_giga_effect | 1399 |
| [GXC_PIP_mechanic_effect](#gxc_pip_mechanic_effect) | GXC_PIP_mechanic_effect | 1408 |
| [GXC_PIP_small_effect](#gxc_pip_small_effect) | GXC_PIP_small_effect | 1446 |
| [GXC_PIP_medium_effect](#gxc_pip_medium_effect) | GXC_PIP_medium_effect | 1453 |
| [GXC_PIP_large_effect](#gxc_pip_large_effect) | GXC_PIP_large_effect | 1460 |
| [GXC_PIP_mega_effect](#gxc_pip_mega_effect) | GXC_PIP_mega_effect | 1467 |
| [GXC_PIP_giga_effect](#gxc_pip_giga_effect) | GXC_PIP_giga_effect | 1474 |
| [GXC_CMC_mechanic_effect](#gxc_cmc_mechanic_effect) | GXC_CMC_mechanic_effect | 1483 |
| [GXC_CMC_small_effect](#gxc_cmc_small_effect) | GXC_CMC_small_effect | 1528 |
| [GXC_CMC_medium_effect](#gxc_cmc_medium_effect) | GXC_CMC_medium_effect | 1547 |
| [GXC_CMC_large_effect](#gxc_cmc_large_effect) | GXC_CMC_large_effect | 1566 |
| [GXC_CMC_mega_effect](#gxc_cmc_mega_effect) | GXC_CMC_mega_effect | 1585 |
| [GXC_CMC_giga_effect](#gxc_cmc_giga_effect) | GXC_CMC_giga_effect | 1604 |
| [GXC_GIM_mechanic_effect](#gxc_gim_mechanic_effect) | GXC_GIM_mechanic_effect | 1625 |
| [GXC_GIM_small_effect](#gxc_gim_small_effect) | GXC_GIM_small_effect | 1653 |
| [GXC_GIM_medium_effect](#gxc_gim_medium_effect) | GXC_GIM_medium_effect | 1660 |
| [GXC_GIM_large_effect](#gxc_gim_large_effect) | GXC_GIM_large_effect | 1667 |
| [GXC_GIM_mega_effect](#gxc_gim_mega_effect) | GXC_GIM_mega_effect | 1674 |
| [GXC_GIM_giga_effect](#gxc_gim_giga_effect) | GXC_GIM_giga_effect | 1681 |
| [GXC_YUE_mechanic_effect](#gxc_yue_mechanic_effect) | GXC_YUE_mechanic_effect | 1690 |
| [GXC_YUE_small_effect](#gxc_yue_small_effect) | GXC_YUE_small_effect | 1718 |
| [GXC_YUE_medium_effect](#gxc_yue_medium_effect) | GXC_YUE_medium_effect | 1737 |
| [GXC_YUE_large_effect](#gxc_yue_large_effect) | GXC_YUE_large_effect | 1756 |
| [GXC_YUE_mega_effect](#gxc_yue_mega_effect) | GXC_YUE_mega_effect | 1775 |
| [GXC_YUE_giga_effect](#gxc_yue_giga_effect) | GXC_YUE_giga_effect | 1794 |
| [GXC_SAF_mechanic_effect](#gxc_saf_mechanic_effect) | GXC_SAF_mechanic_effect | 1815 |
| [GXC_SAF_small_effect](#gxc_saf_small_effect) | GXC_SAF_small_effect | 1860 |
| [GXC_SAF_medium_effect](#gxc_saf_medium_effect) | GXC_SAF_medium_effect | 1867 |
| [GXC_SAF_large_effect](#gxc_saf_large_effect) | GXC_SAF_large_effect | 1874 |
| [GXC_SAF_mega_effect](#gxc_saf_mega_effect) | GXC_SAF_mega_effect | 1881 |
| [GXC_SAF_giga_effect](#gxc_saf_giga_effect) | GXC_SAF_giga_effect | 1888 |
| [GXC_YGF_mechanic_effect](#gxc_ygf_mechanic_effect) | GXC_YGF_mechanic_effect | 1897 |
| [GXC_YGF_small_effect](#gxc_ygf_small_effect) | GXC_YGF_small_effect | 1923 |
| [GXC_YGF_medium_effect](#gxc_ygf_medium_effect) | GXC_YGF_medium_effect | 1942 |
| [GXC_YGF_large_effect](#gxc_ygf_large_effect) | GXC_YGF_large_effect | 1961 |
| [GXC_YGF_mega_effect](#gxc_ygf_mega_effect) | GXC_YGF_mega_effect | 1980 |
| [GXC_YGF_giga_effect](#gxc_ygf_giga_effect) | GXC_YGF_giga_effect | 1999 |
| [GXC_PSC_mechanic_effect](#gxc_psc_mechanic_effect) | GXC_PSC_mechanic_effect | 2020 |
| [GXC_PSC_small_effect](#gxc_psc_small_effect) | GXC_PSC_small_effect | 2050 |
| [GXC_PSC_medium_effect](#gxc_psc_medium_effect) | GXC_PSC_medium_effect | 2057 |
| [GXC_PSC_large_effect](#gxc_psc_large_effect) | GXC_PSC_large_effect | 2064 |
| [GXC_PSC_mega_effect](#gxc_psc_mega_effect) | GXC_PSC_mega_effect | 2071 |
| [GXC_PSC_giga_effect](#gxc_psc_giga_effect) | GXC_PSC_giga_effect | 2078 |
| [GXC_KMT_popular_support_effect](#gxc_kmt_popular_support_effect) | GXC_KMT_popular_support_effect | 2092 |
| [GXC_UPC_popular_support_effect](#gxc_upc_popular_support_effect) | GXC_UPC_popular_support_effect | 2128 |
| [GXC_NPA_popular_support_effect](#gxc_npa_popular_support_effect) | GXC_NPA_popular_support_effect | 2164 |
| [GXC_forts_effect](#gxc_forts_effect) | GXC_forts_effect | 2196 |
| [GXC_coastal_forts_effect](#gxc_coastal_forts_effect) | GXC_coastal_forts_effect | 2309 |
| [GXC_increase_militia_cap](#gxc_increase_militia_cap) | GXC_increase_militia_cap | 2410 |
| [GXC_increase_militia_cap_fourfold](#gxc_increase_militia_cap_fourfold) | GXC_increase_militia_cap_fourfold | 2424 |
| [GXC_dockyards_effect](#gxc_dockyards_effect) | GXC_dockyards_effect | 2438 |
| [GXC_air_reform_effect](#gxc_air_reform_effect) | GXC_air_reform_effect | 2496 |
| [GXC_air_defenses_effect](#gxc_air_defenses_effect) | GXC_air_defenses_effect | 2519 |
| [GXC_scorched_earth_effect](#gxc_scorched_earth_effect) | GXC_scorched_earth_effect | 2670 |
| [GXC_LKMT_decide_phase_iv_effect](#gxc_lkmt_decide_phase_iv_effect) | GXC_LKMT_decide_phase_iv_effect | 2717 |
| [GXC_clear_phase2_debuffs](#gxc_clear_phase2_debuffs) | GXC_clear_phase2_debuffs | 2770 |
| [GXC_expand_civil_service_effect](#gxc_expand_civil_service_effect) | GXC_expand_civil_service_effect | 2881 |
| [GXC_light_the_torch_of_the_future_effect](#gxc_light_the_torch_of_the_future_effect) | GXC_light_the_torch_of_the_future_effect | 2958 |
| [GXC_recruit_RF_endgame_generals_effect](#gxc_recruit_rf_endgame_generals_effect) | GXC_recruit_RF_endgame_generals_effect | 2993 |
| [GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect](#gxc_enshrine_the_primacy_of_law_and_order_nanjing_effect) | GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect | 3010 |
| [GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect](#gxc_enshrine_the_primacy_of_law_and_order_guangzhou_effect) | GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect | 3020 |
| [GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect](#gxc_enshrine_the_primacy_of_law_and_order_wuhan_effect) | GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect | 3030 |
| [GXC_enshrine_the_primacy_of_law_and_order_beijing_effect](#gxc_enshrine_the_primacy_of_law_and_order_beijing_effect) | GXC_enshrine_the_primacy_of_law_and_order_beijing_effect | 3040 |
| [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) | GXC_enshrine_the_primacy_of_law_and_order_rights_effect | 3051 |
| [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) | GXC_enshrine_the_primacy_of_law_and_order_PPP_effect | 3169 |
| [GXC_new_guangxi_unbowed_effect](#gxc_new_guangxi_unbowed_effect) | GXC_new_guangxi_unbowed_effect | 3286 |
| [GXC_promise_a_thorough_tutelage_effect](#gxc_promise_a_thorough_tutelage_effect) | GXC_promise_a_thorough_tutelage_effect | 3304 |
| [GXC_empowering_the_national_legislature_beijing_effect](#gxc_empowering_the_national_legislature_beijing_effect) | GXC_empowering_the_national_legislature_beijing_effect | 3316 |
| [GXC_empowering_the_national_legislature_baoding_effect](#gxc_empowering_the_national_legislature_baoding_effect) | GXC_empowering_the_national_legislature_baoding_effect | 3322 |
| [GXC_empowering_the_national_legislature_guanzhong_effect](#gxc_empowering_the_national_legislature_guanzhong_effect) | GXC_empowering_the_national_legislature_guanzhong_effect | 3328 |
| [GXC_empowering_the_national_legislature_taiyuan_effect](#gxc_empowering_the_national_legislature_taiyuan_effect) | GXC_empowering_the_national_legislature_taiyuan_effect | 3334 |
| [GXC_empowering_the_national_legislature_effect](#gxc_empowering_the_national_legislature_effect) | GXC_empowering_the_national_legislature_effect | 3340 |
| [GXC_dismantle_the_yellow_unions_effect](#gxc_dismantle_the_yellow_unions_effect) | GXC_dismantle_the_yellow_unions_effect | 3424 |
| [GXC_political_consultative_conference_effect](#gxc_political_consultative_conference_effect) | GXC_political_consultative_conference_effect | 3463 |
| [GXC_cabinet_takes_the_lead_effect](#gxc_cabinet_takes_the_lead_effect) | GXC_cabinet_takes_the_lead_effect | 3492 |
| [GXC_recruit_gmj_effect](#gxc_recruit_gmj_effect) | GXC_recruit_gmj_effect | 3536 |
| [GXC_recruit_psc_effect](#gxc_recruit_psc_effect) | GXC_recruit_psc_effect | 3557 |
| [GXC_recruit_beiyang_intellectuals_effect](#gxc_recruit_beiyang_intellectuals_effect) | GXC_recruit_beiyang_intellectuals_effect | 3604 |
| [GXC_a_china_safe_for_liberalism_effect](#gxc_a_china_safe_for_liberalism_effect) | GXC_a_china_safe_for_liberalism_effect | 3638 |
| [GXC_vigilance_against_the_eternal_threat_effect](#gxc_vigilance_against_the_eternal_threat_effect) | GXC_vigilance_against_the_eternal_threat_effect | 3685 |
| [GXC_a_coalition_for_tomorrow_effect](#gxc_a_coalition_for_tomorrow_effect) | GXC_a_coalition_for_tomorrow_effect | 3745 |
| [GXC_set_up_socialist_agencies](#gxc_set_up_socialist_agencies) | GXC_set_up_socialist_agencies | 3780 |
| [GXC_national_economic_coordination_effect](#gxc_national_economic_coordination_effect) | GXC_national_economic_coordination_effect | 3820 |
| [GXC_absolute_freedom_in_education_effect](#gxc_absolute_freedom_in_education_effect) | GXC_absolute_freedom_in_education_effect | 3959 |
| [GXC_democratic_literati_effect](#gxc_democratic_literati_effect) | GXC_democratic_literati_effect | 4002 |
| [GXC_disarming_provincial_warlords_nanjing_effect](#gxc_disarming_provincial_warlords_nanjing_effect) | GXC_disarming_provincial_warlords_nanjing_effect | 4043 |
| [GXC_disarming_provincial_warlords_guangzhou_effect](#gxc_disarming_provincial_warlords_guangzhou_effect) | GXC_disarming_provincial_warlords_guangzhou_effect | 4053 |
| [GXC_disarming_provincial_warlords_wuhan_effect](#gxc_disarming_provincial_warlords_wuhan_effect) | GXC_disarming_provincial_warlords_wuhan_effect | 4063 |
| [GXC_disarming_provincial_warlords_beijing_effect](#gxc_disarming_provincial_warlords_beijing_effect) | GXC_disarming_provincial_warlords_beijing_effect | 4073 |
| [GXC_disarming_provincial_warlords_effect](#gxc_disarming_provincial_warlords_effect) | GXC_disarming_provincial_warlords_effect | 4083 |
| [GXC_fulfilling_our_social_promises_effect](#gxc_fulfilling_our_social_promises_effect) | GXC_fulfilling_our_social_promises_effect | 4197 |
| [GXC_promoting_social_justice_kunming_effect](#gxc_promoting_social_justice_kunming_effect) | GXC_promoting_social_justice_kunming_effect | 4249 |
| [GXC_promoting_social_justice_nanning_effect](#gxc_promoting_social_justice_nanning_effect) | GXC_promoting_social_justice_nanning_effect | 4260 |
| [GXC_promoting_social_justice_changsha_effect](#gxc_promoting_social_justice_changsha_effect) | GXC_promoting_social_justice_changsha_effect | 4271 |
| [GXC_promoting_social_justice_wuhan_effect](#gxc_promoting_social_justice_wuhan_effect) | GXC_promoting_social_justice_wuhan_effect | 4282 |
| [GXC_promoting_social_justice_guangzhou_effect](#gxc_promoting_social_justice_guangzhou_effect) | GXC_promoting_social_justice_guangzhou_effect | 4293 |
| [GXC_promoting_social_justice_effect](#gxc_promoting_social_justice_effect) | GXC_promoting_social_justice_effect | 4304 |
| [GXC_purge_the_yue_clique](#gxc_purge_the_yue_clique) | GXC_purge_the_yue_clique | 4415 |
| [GXC_purge_the_anti_yue_plotters](#gxc_purge_the_anti_yue_plotters) | GXC_purge_the_anti_yue_plotters | 4457 |
| [GXC_constructing_a_singular_economic_organ_effect](#gxc_constructing_a_singular_economic_organ_effect) | GXC_constructing_a_singular_economic_organ_effect | 4474 |
| [GXC_new_republic_effect](#gxc_new_republic_effect) | GXC_new_republic_effect | 4589 |
| [GXC_clear_popular_support_effect](#gxc_clear_popular_support_effect) | GXC_clear_popular_support_effect | 4606 |
| [GXC_create_NRA_defectors_template](#gxc_create_nra_defectors_template) | GXC_create_NRA_defectors_template | 4655 |

---

<a id="gxc_edc_recruit_characters_effect"></a>
## GXC_EDC_recruit_characters_effect — `GXC_EDC_recruit_characters_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:25–31`

**Incoming references (1)**

- [GXC_rkmt_recruit_characters_effect](GXC_effects.md#gxc_rkmt_recruit_characters_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:101` — `GXC_EDC_recruit_characters_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_EDC_recruit_characters_effect = {
	GXC_hu_hanmin = { CHN_recruit_character_effect = yes }
	GXC_li_wenfan = { CHN_recruit_character_effect = yes }
	GXC_yu_youren = { CHN_recruit_character_effect = yes }
	GXC_gu_yingfen = { CHN_recruit_character_effect = yes }
	GXC_ma_chaojun = { CHN_recruit_character_effect = yes }
}
```


---

<a id="gxc_ngd_recruit_characters_effect"></a>
## GXC_NGD_recruit_characters_effect — `GXC_NGD_recruit_characters_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:33–40`

**Incoming references (1)**

- [GXC_rkmt_recruit_characters_effect](GXC_effects.md#gxc_rkmt_recruit_characters_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:102` — `GXC_NGD_recruit_characters_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_NGD_recruit_characters_effect = {
	GXC_chen_jitang = { CHN_recruit_character_effect = yes }
	GXC_chen_weizhou = { CHN_recruit_character_effect = yes }
	GXC_huang_guangrui = { CHN_recruit_character_effect = yes }
	GXC_fan_hanjie = { CHN_recruit_character_effect = yes }
	GXC_li_yangjing = { CHN_recruit_character_effect = yes }
	GXC_yu_hanmou = { CHN_recruit_character_effect = yes }
}
```


---

<a id="gxc_ngx_recruit_characters_effect"></a>
## GXC_NGX_recruit_characters_effect — `GXC_NGX_recruit_characters_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:42–49`

**Incoming references (1)**

- [GXC_rkmt_recruit_characters_effect](GXC_effects.md#gxc_rkmt_recruit_characters_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:103` — `GXC_NGX_recruit_characters_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_NGX_recruit_characters_effect = {
	GXC_li_zongren = { CHN_recruit_character_effect = yes }
	GXC_bai_chongxi = { CHN_recruit_character_effect = yes }
	GXC_huang_shaohong = { CHN_recruit_character_effect = yes }
	GXC_huang_xuchu = { CHN_recruit_character_effect = yes }
	GXC_yu_zuobai = { CHN_recruit_character_effect = yes }
	GXC_xia_wei = { CHN_recruit_character_effect = yes }
}
```


---

<a id="gxc_whc_recruit_characters_effect"></a>
## GXC_WHC_recruit_characters_effect — `GXC_WHC_recruit_characters_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:51–58`

**Incoming references (1)**

- [GXC_rkmt_recruit_characters_effect](GXC_effects.md#gxc_rkmt_recruit_characters_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:104` — `GXC_WHC_recruit_characters_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_WHC_recruit_characters_effect = {
	GXC_lin_sen = { CHN_recruit_character_effect = yes }
	GXC_ju_zheng = { CHN_recruit_character_effect = yes }
	GXC_xu_chongzhi = { CHN_recruit_character_effect = yes }
	GXC_li_liejun = { CHN_recruit_character_effect = yes }
	GXC_zou_lu = { CHN_recruit_character_effect = yes }
	GXC_shen_dingyi = { CHN_recruit_character_effect = yes }
}
```


---

<a id="gxc_rcf_recruit_characters_effect"></a>
## GXC_RCF_recruit_characters_effect — `GXC_RCF_recruit_characters_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:60–67`

**Incoming references (1)**

- [GXC_rkmt_recruit_characters_effect](GXC_effects.md#gxc_rkmt_recruit_characters_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:105` — `GXC_RCF_recruit_characters_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_RCF_recruit_characters_effect = {
	CHI = { CHI_sun_fo = { CHN_recruit_character_effect = yes } }
	GXC_liang_hancao = { CHN_recruit_character_effect = yes }
	GXC_huang_hanliang = { CHN_recruit_character_effect = yes }
	GXC_wu_chaoshu = { CHN_recruit_character_effect = yes }
	GXC_li_hanhun = { CHN_recruit_character_effect = yes }
	GXC_chen_ce = { CHN_recruit_character_effect = yes }
}
```


---

<a id="gxc_ppp_recruit_characters_effect"></a>
## GXC_PPP_recruit_characters_effect — `GXC_PPP_recruit_characters_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:69–74`

**Incoming references (4)**

- [GXC.midgame.407](GXC_events_midgame.md#gxcmidgame407) · `events/GXC events (Liangguang).txt:10062` — `GXC_PPP_recruit_characters_effect = yes`
- [GXC.midgame.520](GXC_events_midgame.md#gxcmidgame520) · `events/GXC events (Liangguang).txt:11999` — `GXC_PPP_recruit_characters_effect = yes`
- [GXC_lkmt_recruit_characters_effect](GXC_effects.md#gxc_lkmt_recruit_characters_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:109` — `GXC_PPP_recruit_characters_effect = yes`
- [GXC_a_coalition_for_tomorrow](GXC_focus_later.md#gxc_a_coalition_for_tomorrow) · `common/national_focus/GXC focus (Liangguang).txt:19986` — `GXC_PPP_recruit_characters_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_PPP_recruit_characters_effect = {
	GXC_chen_mingshu = { CHN_recruit_character_effect = yes }
	GXC_jiang_guangnai = { CHN_recruit_character_effect = yes }
	GXC_cai_tingkai = { CHN_recruit_character_effect = yes }
	GXC_dai_ji = { CHN_recruit_character_effect = yes }
}
```


---

<a id="gxc_gpa_recruit_characters_effect"></a>
## GXC_GPA_recruit_characters_effect — `GXC_GPA_recruit_characters_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:75–83`

**Incoming references (1)**

- [GXC_lkmt_recruit_characters_effect](GXC_effects.md#gxc_lkmt_recruit_characters_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:110` — `GXC_GPA_recruit_characters_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_GPA_recruit_characters_effect = {
	GXC_tan_pingshan = { CHN_recruit_character_effect = yes }
	GXC_ye_jianying = { CHN_recruit_character_effect = yes }
	GXC_huang_yong = { CHN_recruit_character_effect = yes }
	GXC_xiang_ying = { CHN_recruit_character_effect = yes }
	GXC_zhou_shidi = { CHN_recruit_character_effect = yes }
	GXC_liu_shixin = { CHN_recruit_character_effect = yes }
	GXC_ye_jizhuang = { CHN_recruit_character_effect = yes }
}
```


---

<a id="gxc_gfa_recruit_characters_effect"></a>
## GXC_GFA_recruit_characters_effect — `GXC_GFA_recruit_characters_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:84–89`

**Incoming references (1)**

- [GXC_lkmt_recruit_characters_effect](GXC_effects.md#gxc_lkmt_recruit_characters_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:111` — `GXC_GFA_recruit_characters_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_GFA_recruit_characters_effect = {
	GXC_peng_pai = { CHN_recruit_character_effect = yes }
	GXC_gu_dacun = { CHN_recruit_character_effect = yes }
	GXC_tan_furen = { CHN_recruit_character_effect = yes }
	GXC_wei_baqun = { CHN_recruit_character_effect = yes }
}
```


---

<a id="gxc_spo_recruit_characters_effect"></a>
## GXC_SPO_recruit_characters_effect — `GXC_SPO_recruit_characters_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:90–95`

**Incoming references (1)**

- [GXC_lkmt_recruit_characters_effect](GXC_effects.md#gxc_lkmt_recruit_characters_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:112` — `GXC_SPO_recruit_characters_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_SPO_recruit_characters_effect = {
	GXC_deng_fa = { CHN_recruit_character_effect = yes }
	GXC_deng_zhongxia = { CHN_recruit_character_effect = yes }
	GXC_yan_hanzhang = { CHN_recruit_character_effect = yes }
	GXC_zeng_sheng = { CHN_recruit_character_effect = yes }
}
```


---

<a id="gxc_spr_recruit_characters_effect"></a>
## GXC_SPR_recruit_characters_effect — `GXC_SPR_recruit_characters_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:96–98`

**Incoming references (1)**

- [GXC_lkmt_recruit_characters_effect](GXC_effects.md#gxc_lkmt_recruit_characters_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:113` — `GXC_SPR_recruit_characters_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_SPR_recruit_characters_effect = {
	GXC_zhang_tailei = { CHN_recruit_character_effect = yes }
}
```


---

<a id="gxc_rkmt_recruit_characters_effect"></a>
## GXC_rkmt_recruit_characters_effect — `GXC_rkmt_recruit_characters_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:100–106`

**Incoming references (1)**

- [GXC_kmt_recruit_characters_effect](GXC_effects.md#gxc_kmt_recruit_characters_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:117` — `GXC_rkmt_recruit_characters_effect = yes`

**Outgoing indexed references:** [GXC_EDC_recruit_characters_effect](GXC_effects.md#gxc_edc_recruit_characters_effect), [GXC_NGD_recruit_characters_effect](GXC_effects.md#gxc_ngd_recruit_characters_effect), [GXC_NGX_recruit_characters_effect](GXC_effects.md#gxc_ngx_recruit_characters_effect), [GXC_RCF_recruit_characters_effect](GXC_effects.md#gxc_rcf_recruit_characters_effect), [GXC_WHC_recruit_characters_effect](GXC_effects.md#gxc_whc_recruit_characters_effect)

**Original script (complete definition)**

```text
GXC_rkmt_recruit_characters_effect = {
	GXC_EDC_recruit_characters_effect = yes
	GXC_NGD_recruit_characters_effect = yes
	GXC_NGX_recruit_characters_effect = yes
	GXC_WHC_recruit_characters_effect = yes
	GXC_RCF_recruit_characters_effect = yes
}
```


---

<a id="gxc_lkmt_recruit_characters_effect"></a>
## GXC_lkmt_recruit_characters_effect — `GXC_lkmt_recruit_characters_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:108–114`

**Incoming references (2)**

- [GXC.midgame.540](GXC_events_midgame.md#gxcmidgame540) · `events/GXC events (Liangguang).txt:12449` — `GXC_lkmt_recruit_characters_effect = yes`
- [GXC_kmt_recruit_characters_effect](GXC_effects.md#gxc_kmt_recruit_characters_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:118` — `GXC_lkmt_recruit_characters_effect = yes`

**Outgoing indexed references:** [GXC_GFA_recruit_characters_effect](GXC_effects.md#gxc_gfa_recruit_characters_effect), [GXC_GPA_recruit_characters_effect](GXC_effects.md#gxc_gpa_recruit_characters_effect), [GXC_PPP_recruit_characters_effect](GXC_effects.md#gxc_ppp_recruit_characters_effect), [GXC_SPO_recruit_characters_effect](GXC_effects.md#gxc_spo_recruit_characters_effect), [GXC_SPR_recruit_characters_effect](GXC_effects.md#gxc_spr_recruit_characters_effect)

**Original script (complete definition)**

```text
GXC_lkmt_recruit_characters_effect = {
	GXC_PPP_recruit_characters_effect = yes
	GXC_GPA_recruit_characters_effect = yes
	GXC_GFA_recruit_characters_effect = yes
	GXC_SPO_recruit_characters_effect = yes
	GXC_SPR_recruit_characters_effect = yes
}
```


---

<a id="gxc_kmt_recruit_characters_effect"></a>
## GXC_kmt_recruit_characters_effect — `GXC_kmt_recruit_characters_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:116–119`

**Incoming references (0)**


**Outgoing indexed references:** [GXC_lkmt_recruit_characters_effect](GXC_effects.md#gxc_lkmt_recruit_characters_effect), [GXC_rkmt_recruit_characters_effect](GXC_effects.md#gxc_rkmt_recruit_characters_effect)

**Original script (complete definition)**

```text
GXC_kmt_recruit_characters_effect = {
	GXC_rkmt_recruit_characters_effect = yes
	GXC_lkmt_recruit_characters_effect = yes
}
```


---

<a id="gxc_edc_purge_advisors_effect"></a>
## GXC_EDC_purge_advisors_effect — `GXC_EDC_purge_advisors_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:121–126`

**Incoming references (2)**

- [GXC.lategame.511](GXC_events_lategame.md#gxclategame511) · `events/GXC events (Liangguang).txt:19228` — `GXC_EDC_purge_advisors_effect = yes`
- [GXC_rkmt_purge_advisors_effect](GXC_effects.md#gxc_rkmt_purge_advisors_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:191` — `GXC_EDC_purge_advisors_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_EDC_purge_advisors_effect = {
	every_character = {
		limit = { has_character_flag = GXC_EDC_character_flag }
		retire = yes
	}
}
```


---

<a id="gxc_ngd_purge_advisors_effect"></a>
## GXC_NGD_purge_advisors_effect — `GXC_NGD_purge_advisors_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:128–136`

**Incoming references (2)**

- [GXC.earlygame.462](GXC_events_earlygame.md#gxcearlygame462) · `events/GXC events (Liangguang).txt:7103` — `GXC_NGD_purge_advisors_effect = yes`
- [GXC_rkmt_purge_advisors_effect](GXC_effects.md#gxc_rkmt_purge_advisors_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:192` — `GXC_NGD_purge_advisors_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_NGD_purge_advisors_effect = {
	every_character = {
		limit = {
			has_character_flag = GXC_NGD_character_flag
			NOT = { is_character = GXC_huang_guangrui }
		}
		retire = yes
	}
}
```


---

<a id="gxc_ngx_purge_advisors_effect"></a>
## GXC_NGX_purge_advisors_effect — `GXC_NGX_purge_advisors_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:138–143`

**Incoming references (11)**

- [GXC.midgame.547](GXC_events_midgame.md#gxcmidgame547) · `events/GXC events (Liangguang).txt:12770` — `GXC_NGX_purge_advisors_effect = yes`
- [GXC.midgame.548](GXC_events_midgame.md#gxcmidgame548) · `events/GXC events (Liangguang).txt:12840` — `GXC_NGX_purge_advisors_effect = yes`
- [GXC.midgame.549](GXC_events_midgame.md#gxcmidgame549) · `events/GXC events (Liangguang).txt:12915` — `GXC_NGX_purge_advisors_effect = yes`
- [GXC.midgame.556](GXC_events_midgame.md#gxcmidgame556) · `events/GXC events (Liangguang).txt:13378` — `GXC_NGX_purge_advisors_effect = yes`
- [GXC.midgame.556](GXC_events_midgame.md#gxcmidgame556) · `events/GXC events (Liangguang).txt:13409` — `GXC_NGX_purge_advisors_effect = yes`
- [GXC.midgame.557](GXC_events_midgame.md#gxcmidgame557) · `events/GXC events (Liangguang).txt:13507` — `GXC_NGX_purge_advisors_effect = yes`
- [GXC.midgame.557](GXC_events_midgame.md#gxcmidgame557) · `events/GXC events (Liangguang).txt:13538` — `GXC_NGX_purge_advisors_effect = yes`
- [GXC.lategame.512](GXC_events_lategame.md#gxclategame512) · `events/GXC events (Liangguang).txt:19266` — `GXC_NGX_purge_advisors_effect = yes`
- [GXC.lategame.513](GXC_events_lategame.md#gxclategame513) · `events/GXC events (Liangguang).txt:19302` — `GXC_NGX_purge_advisors_effect = yes`
- [GXC.lategame.514](GXC_events_lategame.md#gxclategame514) · `events/GXC events (Liangguang).txt:19338` — `GXC_NGX_purge_advisors_effect = yes`
- [GXC_rkmt_purge_advisors_effect](GXC_effects.md#gxc_rkmt_purge_advisors_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:193` — `GXC_NGX_purge_advisors_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_NGX_purge_advisors_effect = {
	every_character = {
		limit = { has_character_flag = GXC_NGX_character_flag }
		retire = yes
	}
}
```


---

<a id="gxc_whc_purge_advisors_effect"></a>
## GXC_WHC_purge_advisors_effect — `GXC_WHC_purge_advisors_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:145–150`

**Incoming references (2)**

- [GXC.lategame.511](GXC_events_lategame.md#gxclategame511) · `events/GXC events (Liangguang).txt:19230` — `GXC_WHC_purge_advisors_effect = yes`
- [GXC_rkmt_purge_advisors_effect](GXC_effects.md#gxc_rkmt_purge_advisors_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:194` — `GXC_WHC_purge_advisors_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_WHC_purge_advisors_effect = {
	every_character = {
		limit = { has_character_flag = GXC_WHC_character_flag }
		retire = yes
	}
}
```


---

<a id="gxc_rcf_purge_advisors_effect"></a>
## GXC_RCF_purge_advisors_effect — `GXC_RCF_purge_advisors_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:152–157`

**Incoming references (9)**

- [GXC.midgame.547](GXC_events_midgame.md#gxcmidgame547) · `events/GXC events (Liangguang).txt:12771` — `GXC_RCF_purge_advisors_effect = yes`
- [GXC.midgame.548](GXC_events_midgame.md#gxcmidgame548) · `events/GXC events (Liangguang).txt:12839` — `GXC_RCF_purge_advisors_effect = yes`
- [GXC.midgame.549](GXC_events_midgame.md#gxcmidgame549) · `events/GXC events (Liangguang).txt:12914` — `GXC_RCF_purge_advisors_effect = yes`
- [GXC.midgame.556](GXC_events_midgame.md#gxcmidgame556) · `events/GXC events (Liangguang).txt:13377` — `GXC_RCF_purge_advisors_effect = yes`
- [GXC.midgame.556](GXC_events_midgame.md#gxcmidgame556) · `events/GXC events (Liangguang).txt:13408` — `GXC_RCF_purge_advisors_effect = yes`
- [GXC.midgame.557](GXC_events_midgame.md#gxcmidgame557) · `events/GXC events (Liangguang).txt:13506` — `GXC_RCF_purge_advisors_effect = yes`
- [GXC.midgame.557](GXC_events_midgame.md#gxcmidgame557) · `events/GXC events (Liangguang).txt:13537` — `GXC_RCF_purge_advisors_effect = yes`
- [GXC.lategame.511](GXC_events_lategame.md#gxclategame511) · `events/GXC events (Liangguang).txt:19229` — `GXC_RCF_purge_advisors_effect = yes`
- [GXC_rkmt_purge_advisors_effect](GXC_effects.md#gxc_rkmt_purge_advisors_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:195` — `GXC_RCF_purge_advisors_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_RCF_purge_advisors_effect = {
	every_character = {
		limit = { has_character_flag = GXC_RCF_character_flag }
		retire = yes
	}
}
```


---

<a id="gxc_ppp_purge_advisors_effect"></a>
## GXC_PPP_purge_advisors_effect — `GXC_PPP_purge_advisors_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:159–164`

**Incoming references (10)**

- [GXC.midgame.407](GXC_events_midgame.md#gxcmidgame407) · `events/GXC events (Liangguang).txt:10025` — `GXC_PPP_purge_advisors_effect = yes`
- [GXC.midgame.407](GXC_events_midgame.md#gxcmidgame407) · `events/GXC events (Liangguang).txt:10034` — `GXC_PPP_purge_advisors_effect = yes`
- [GXC.midgame.408](GXC_events_midgame.md#gxcmidgame408) · `events/GXC events (Liangguang).txt:10120` — `GXC = { GXC_PPP_purge_advisors_effect = yes }`
- [GXC.midgame.548](GXC_events_midgame.md#gxcmidgame548) · `events/GXC events (Liangguang).txt:12837` — `GXC_PPP_purge_advisors_effect = yes`
- [GXC.midgame.549](GXC_events_midgame.md#gxcmidgame549) · `events/GXC events (Liangguang).txt:12912` — `GXC_PPP_purge_advisors_effect = yes`
- [GXC.midgame.556](GXC_events_midgame.md#gxcmidgame556) · `events/GXC events (Liangguang).txt:13375` — `GXC_PPP_purge_advisors_effect = yes`
- [GXC.midgame.556](GXC_events_midgame.md#gxcmidgame556) · `events/GXC events (Liangguang).txt:13406` — `GXC_PPP_purge_advisors_effect = yes`
- [GXC.midgame.557](GXC_events_midgame.md#gxcmidgame557) · `events/GXC events (Liangguang).txt:13504` — `GXC_PPP_purge_advisors_effect = yes`
- [GXC.midgame.557](GXC_events_midgame.md#gxcmidgame557) · `events/GXC events (Liangguang).txt:13535` — `GXC_PPP_purge_advisors_effect = yes`
- [GXC_lkmt_purge_advisors_effect](GXC_effects.md#gxc_lkmt_purge_advisors_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:199` — `GXC_PPP_purge_advisors_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_PPP_purge_advisors_effect = {
	every_character = {
		limit = { has_character_flag = GXC_PPP_character_flag }
		retire = yes
	}
}
```


---

<a id="gxc_gpa_purge_advisors_effect"></a>
## GXC_GPA_purge_advisors_effect — `GXC_GPA_purge_advisors_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:165–170`

**Incoming references (7)**

- [GXC.midgame.549](GXC_events_midgame.md#gxcmidgame549) · `events/GXC events (Liangguang).txt:12913` — `GXC_GPA_purge_advisors_effect = yes`
- [GXC.midgame.550](GXC_events_midgame.md#gxcmidgame550) · `events/GXC events (Liangguang).txt:12986` — `GXC_GPA_purge_advisors_effect = yes`
- [GXC.midgame.556](GXC_events_midgame.md#gxcmidgame556) · `events/GXC events (Liangguang).txt:13331` — `GXC_GPA_purge_advisors_effect = yes`
- [GXC.midgame.556](GXC_events_midgame.md#gxcmidgame556) · `events/GXC events (Liangguang).txt:13407` — `GXC_GPA_purge_advisors_effect = yes`
- [GXC.midgame.557](GXC_events_midgame.md#gxcmidgame557) · `events/GXC events (Liangguang).txt:13460` — `GXC_GPA_purge_advisors_effect = yes`
- [GXC.midgame.557](GXC_events_midgame.md#gxcmidgame557) · `events/GXC events (Liangguang).txt:13536` — `GXC_GPA_purge_advisors_effect = yes`
- [GXC_lkmt_purge_advisors_effect](GXC_effects.md#gxc_lkmt_purge_advisors_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:200` — `GXC_GPA_purge_advisors_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_GPA_purge_advisors_effect = {
	every_character = {
		limit = { has_character_flag = GXC_GPA_character_flag }
		retire = yes
	}
}
```


---

<a id="gxc_gfa_purge_advisors_effect"></a>
## GXC_GFA_purge_advisors_effect — `GXC_GFA_purge_advisors_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:171–176`

**Incoming references (7)**

- [GXC.midgame.548](GXC_events_midgame.md#gxcmidgame548) · `events/GXC events (Liangguang).txt:12838` — `GXC_GFA_purge_advisors_effect = yes`
- [GXC.midgame.550](GXC_events_midgame.md#gxcmidgame550) · `events/GXC events (Liangguang).txt:12985` — `GXC_GFA_purge_advisors_effect = yes`
- [GXC.midgame.556](GXC_events_midgame.md#gxcmidgame556) · `events/GXC events (Liangguang).txt:13330` — `GXC_GFA_purge_advisors_effect = yes`
- [GXC.midgame.556](GXC_events_midgame.md#gxcmidgame556) · `events/GXC events (Liangguang).txt:13376` — `GXC_GFA_purge_advisors_effect = yes`
- [GXC.midgame.557](GXC_events_midgame.md#gxcmidgame557) · `events/GXC events (Liangguang).txt:13459` — `GXC_GFA_purge_advisors_effect = yes`
- [GXC.midgame.557](GXC_events_midgame.md#gxcmidgame557) · `events/GXC events (Liangguang).txt:13505` — `GXC_GFA_purge_advisors_effect = yes`
- [GXC_lkmt_purge_advisors_effect](GXC_effects.md#gxc_lkmt_purge_advisors_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:201` — `GXC_GFA_purge_advisors_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_GFA_purge_advisors_effect = {
	every_character = {
		limit = { has_character_flag = GXC_GFA_character_flag }
		retire = yes
	}
}
```


---

<a id="gxc_spo_purge_advisors_effect"></a>
## GXC_SPO_purge_advisors_effect — `GXC_SPO_purge_advisors_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:177–182`

**Incoming references (1)**

- [GXC_lkmt_purge_advisors_effect](GXC_effects.md#gxc_lkmt_purge_advisors_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:202` — `GXC_SPO_purge_advisors_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_SPO_purge_advisors_effect = {
	every_character = {
		limit = { has_character_flag = GXC_SPO_character_flag }
		retire = yes
	}
}
```


---

<a id="gxc_spr_purge_advisors_effect"></a>
## GXC_SPR_purge_advisors_effect — `GXC_SPR_purge_advisors_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:183–188`

**Incoming references (1)**

- [GXC_lkmt_purge_advisors_effect](GXC_effects.md#gxc_lkmt_purge_advisors_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:203` — `GXC_SPR_purge_advisors_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_SPR_purge_advisors_effect = {
	every_character = {
		limit = { has_character_flag = GXC_SPR_character_flag }
		retire = yes
	}
}
```


---

<a id="gxc_rkmt_purge_advisors_effect"></a>
## GXC_rkmt_purge_advisors_effect — `GXC_rkmt_purge_advisors_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:190–196`

**Incoming references (1)**

- [GXC_kmt_purge_advisors_effect](GXC_effects.md#gxc_kmt_purge_advisors_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:207` — `GXC_rkmt_purge_advisors_effect = yes`

**Outgoing indexed references:** [GXC_EDC_purge_advisors_effect](GXC_effects.md#gxc_edc_purge_advisors_effect), [GXC_NGD_purge_advisors_effect](GXC_effects.md#gxc_ngd_purge_advisors_effect), [GXC_NGX_purge_advisors_effect](GXC_effects.md#gxc_ngx_purge_advisors_effect), [GXC_RCF_purge_advisors_effect](GXC_effects.md#gxc_rcf_purge_advisors_effect), [GXC_WHC_purge_advisors_effect](GXC_effects.md#gxc_whc_purge_advisors_effect)

**Original script (complete definition)**

```text
GXC_rkmt_purge_advisors_effect = {
	GXC_EDC_purge_advisors_effect = yes
	GXC_NGD_purge_advisors_effect = yes
	GXC_NGX_purge_advisors_effect = yes
	GXC_WHC_purge_advisors_effect = yes
	GXC_RCF_purge_advisors_effect = yes
}
```


---

<a id="gxc_lkmt_purge_advisors_effect"></a>
## GXC_lkmt_purge_advisors_effect — `GXC_lkmt_purge_advisors_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:198–204`

**Incoming references (1)**

- [GXC_kmt_purge_advisors_effect](GXC_effects.md#gxc_kmt_purge_advisors_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:208` — `GXC_lkmt_purge_advisors_effect = yes`

**Outgoing indexed references:** [GXC_GFA_purge_advisors_effect](GXC_effects.md#gxc_gfa_purge_advisors_effect), [GXC_GPA_purge_advisors_effect](GXC_effects.md#gxc_gpa_purge_advisors_effect), [GXC_PPP_purge_advisors_effect](GXC_effects.md#gxc_ppp_purge_advisors_effect), [GXC_SPO_purge_advisors_effect](GXC_effects.md#gxc_spo_purge_advisors_effect), [GXC_SPR_purge_advisors_effect](GXC_effects.md#gxc_spr_purge_advisors_effect)

**Original script (complete definition)**

```text
GXC_lkmt_purge_advisors_effect = {
	GXC_PPP_purge_advisors_effect = yes
	GXC_GPA_purge_advisors_effect = yes
	GXC_GFA_purge_advisors_effect = yes
	GXC_SPO_purge_advisors_effect = yes
	GXC_SPR_purge_advisors_effect = yes
}
```


---

<a id="gxc_kmt_purge_advisors_effect"></a>
## GXC_kmt_purge_advisors_effect — `GXC_kmt_purge_advisors_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:206–209`

**Incoming references (0)**


**Outgoing indexed references:** [GXC_lkmt_purge_advisors_effect](GXC_effects.md#gxc_lkmt_purge_advisors_effect), [GXC_rkmt_purge_advisors_effect](GXC_effects.md#gxc_rkmt_purge_advisors_effect)

**Original script (complete definition)**

```text
GXC_kmt_purge_advisors_effect = {
	GXC_rkmt_purge_advisors_effect = yes
	GXC_lkmt_purge_advisors_effect = yes
}
```


---

<a id="gxc_introgame_minigame_cleanup_scripted_effect"></a>
## GXC_introgame_minigame_cleanup_scripted_effect — `GXC_introgame_minigame_cleanup_scripted_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:212–242`

**Incoming references (3)**

- [GXC_introgame_declare_victor_scripted_effect](GXC_effects.md#gxc_introgame_declare_victor_scripted_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:260` — `GXC_introgame_minigame_cleanup_scripted_effect = yes`
- [GXC_introgame_declare_victor_scripted_effect](GXC_effects.md#gxc_introgame_declare_victor_scripted_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:300` — `GXC_introgame_minigame_cleanup_scripted_effect = yes`
- [GXC_introgame_declare_victor_scripted_effect](GXC_effects.md#gxc_introgame_declare_victor_scripted_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:340` — `GXC_introgame_minigame_cleanup_scripted_effect = yes`

**Outgoing indexed references:** [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer), [GXC_introminigame_KMT_make_their_move_mission](GXC_decisions.md#gxc_introminigame_kmt_make_their_move_mission), [GXC_introminigame_NPA_make_their_move_mission](GXC_decisions.md#gxc_introminigame_npa_make_their_move_mission), [GXC_introminigame_UPC_make_their_move_mission](GXC_decisions.md#gxc_introminigame_upc_make_their_move_mission), [GXC_introminigame_secure_state_decision](GXC_decisions.md#gxc_introminigame_secure_state_decision), [GXC_introminigame_secure_state_external_KMT_decision](GXC_decisions.md#gxc_introminigame_secure_state_external_kmt_decision), [GXC_introminigame_secure_state_external_NPA_decision](GXC_decisions.md#gxc_introminigame_secure_state_external_npa_decision), [GXC_introminigame_secure_state_external_UPC_decision](GXC_decisions.md#gxc_introminigame_secure_state_external_upc_decision)

**Original script (complete definition)**

```text
GXC_introgame_minigame_cleanup_scripted_effect = {
	if = {
		limit = { has_active_mission = GXC_frontlines_shift_in_liangguang_mission_timer }
		remove_mission = GXC_frontlines_shift_in_liangguang_mission_timer
	}
	if = {
		limit = { has_active_mission = GXC_introminigame_KMT_make_their_move_mission }
		remove_mission = GXC_introminigame_KMT_make_their_move_mission
	}
	if = {
		limit = { has_active_mission = GXC_introminigame_UPC_make_their_move_mission }
		remove_mission = GXC_introminigame_UPC_make_their_move_mission
	}
	if = {
		limit = { has_active_mission = GXC_introminigame_NPA_make_their_move_mission }
		remove_mission = GXC_introminigame_NPA_make_their_move_mission
	}
	for_each_scope_loop = {
		array = GXC.liangguang_regions_array
		GXC = { remove_targeted_decision = { decision = GXC_introminigame_secure_state_decision target = PREV } }
		for_each_scope_loop = {
			array = GXC.external_backers_array
			remove_targeted_decision = { decision = GXC_introminigame_secure_state_external_NPA_decision target = PREV }
			remove_targeted_decision = { decision = GXC_introminigame_secure_state_external_UPC_decision target = PREV }
			remove_targeted_decision = { decision = GXC_introminigame_secure_state_external_KMT_decision target = PREV }
			clr_country_flag = GXC_supporting_UPC
			clr_country_flag = GXC_supporting_KMT
		}
	}
	clear_array = GXC.external_backers_array
}
```


---

<a id="gxc_introgame_declare_victor_scripted_effect"></a>
## GXC_introgame_declare_victor_scripted_effect — `GXC_introgame_declare_victor_scripted_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:244–344`

**Incoming references (1)**

- [GXC_introgame_calculate_total_strength_effect](GXC_effects.md#gxc_introgame_calculate_total_strength_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:368` — `GXC_introgame_declare_victor_scripted_effect = yes`

**Outgoing indexed references:** [GXC.earlygame.400](GXC_events_earlygame.md#gxcearlygame400), [GXC.earlygame.600](GXC_events_earlygame.md#gxcearlygame600), [GXC.earlygame.800](GXC_events_earlygame.md#gxcearlygame800), [GXC_introgame_minigame_cleanup_scripted_effect](GXC_effects.md#gxc_introgame_minigame_cleanup_scripted_effect)

**Original script (complete definition)**

```text
GXC_introgame_declare_victor_scripted_effect = {
	#REMEMBER EFFECT IS STATE SCOPE SO COUNTRY EFFECTS NEED TO RESCOPE TO GXC.
	if = {
		limit = {
			NOT = { check_variable = { GXC.GXC_introgame_total_KMT_points_var < GXC.GXC_introgame_total_points_var } }
			OR = {
				GXC = { is_ai = no }
				AND = {
					GXC = { is_ai = yes }
					NOT = { has_game_rule = { rule = GXC_path option = GXC_PATH_NPA_AUTDEM } }
					NOT = { has_game_rule = { rule = GXC_path option = GXC_PATH_UPC_AUTDEM } }
				}
			}
		}
		GXC = {
			country_event = { id = GXC.earlygame.400 days = 0 } #The Kuomintang Return to Liangguang
			GXC_introgame_minigame_cleanup_scripted_effect = yes
			delete_units = { division_template = "Paobing Shi" }
			delete_units = { division_template = "Bubing Shi" }
			592 = {
				create_unit = {
					division = "name = \"Guomin Geming Jun Di 11 Shi\"division_template = \"Bubing Shi\" start_experience_factor = 0.2 start_equipment_factor = 1"
					prioritize_location = 1047
					owner = ROOT
				}
			}
			800 = {
				create_unit = {
					division = "name = \"Guoming Geming Jun Di 10 Shi\"division_template = \"Bubing Shi\" start_experience_factor = 0.3 start_equipment_factor = 0.6"
					prioritize_location = 1120
					owner = ROOT
				}
			}
			594 = {
				create_unit = {
					division = "name = \"Guoming Geming Jun Di 7 Jun\"division_template = \"Paobing Shi\" start_experience_factor = 0.3 start_equipment_factor = 0.7"
					prioritize_location = 7137
					owner = ROOT
				}
			}
		}
	}
	else_if = {
		limit = {
			NOT = { check_variable = { GXC.GXC_introgame_total_UPC_points_var < GXC.GXC_introgame_total_points_var } }
			OR = {
				GXC = { is_ai = no }
				AND = {
					GXC = { is_ai = yes }
					NOT = { has_game_rule = { rule = GXC_path option = GXC_PATH_NPA_AUTDEM } }
					NOT = { has_game_rule = { rule = GXC_path option = GXC_PATH_KMT_AUTDEM } }
				}
			}
		}
		GXC = {
			country_event = GXC.earlygame.600 #The Federalists Seize Liangguang
			GXC_introgame_minigame_cleanup_scripted_effect = yes
			delete_units = { division_template = "Paobing Shi" }
			delete_units = { division_template = "Bubing Shi" }
			592 = {
				create_unit = {
					division = "name = \"Jiu Yue Jun Di 1 Jun\"division_template = \"Paobing Shi\" start_experience_factor = 0.2 start_equipment_factor = 1"
					prioritize_location = 1047
					owner = ROOT
				}
			}
			800 = {
				create_unit = {
					division = "name = \"Dongjiang Duli Fen Shi\"division_template = \"Bubing Shi\" start_experience_factor = 0.1 start_equipment_factor = 0.6"
					prioritize_location = 12014
					owner = ROOT
				}
			}
			593 = {
				create_unit = {
					division = "name = \"Jiu Yue Jun Di 2 Jun\"division_template = \"Bubing Shi\" start_experience_factor = 0.2 start_equipment_factor = 0.6"
					prioritize_location = 11941
					owner = ROOT
				}
			}
		}
	}
	else_if = {
		limit = {
			NOT = { check_variable = { GXC.GXC_introgame_total_NPA_points_var < GXC.GXC_introgame_total_points_var } }
			OR = {
				GXC = { is_ai = no }
				AND = {
					GXC = { is_ai = yes }
					NOT = { has_game_rule = { rule = GXC_path option = GXC_PATH_UPC_AUTDEM } }
					NOT = { has_game_rule = { rule = GXC_path option = GXC_PATH_KMT_AUTDEM } }
				}
			}
		}
		GXC = {
			country_event = { id = GXC.earlygame.800 days = 0 } #The Old Order Holds in Liangguang
			GXC_introgame_minigame_cleanup_scripted_effect = yes
		}
	}
	#Otherwise, the game keeps going.
}
```


---

<a id="gxc_introgame_calculate_total_strength_effect"></a>
## GXC_introgame_calculate_total_strength_effect — `GXC_introgame_calculate_total_strength_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:346–369`

**Incoming references (5)**

- [GXC_introgame_KMT_add_state_strength_effect](GXC_effects.md#gxc_introgame_kmt_add_state_strength_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:405` — `GXC_introgame_calculate_total_strength_effect = yes`
- [GXC_introgame_UPC_add_state_strength_effect](GXC_effects.md#gxc_introgame_upc_add_state_strength_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:443` — `GXC_introgame_calculate_total_strength_effect = yes`
- [GXC_introgame_NPA_add_state_strength_effect](GXC_effects.md#gxc_introgame_npa_add_state_strength_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:481` — `GXC_introgame_calculate_total_strength_effect = yes`
- [GXC_introgame_eliminate_the_weakest_faction_scripted_effect](GXC_effects.md#gxc_introgame_eliminate_the_weakest_faction_scripted_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:633` — `GXC_introgame_calculate_total_strength_effect = yes`
- [GXC_introgame_eliminate_both_weaker_factions_scripted_effect](GXC_effects.md#gxc_introgame_eliminate_both_weaker_factions_scripted_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:721` — `GXC_introgame_calculate_total_strength_effect = yes`

**Outgoing indexed references:** [GXC_introgame_declare_victor_scripted_effect](GXC_effects.md#gxc_introgame_declare_victor_scripted_effect), [GXC_update_map_gui_effect](GXC_effects.md#gxc_update_map_gui_effect)

**Original script (complete definition)**

```text
GXC_introgame_calculate_total_strength_effect = {
	#REMEMBER EFFECT IS STATE SCOPE SO COUNTRY EFFECTS NEED TO RESCOPE TO GXC.
	set_variable = { GXC.GXC_introgame_total_KMT_points_var = 0 }
	set_variable = { GXC.GXC_introgame_total_UPC_points_var = 0 }
	set_variable = { GXC.GXC_introgame_total_NPA_points_var = 0 }
	#Calculate KMT strength
	for_each_scope_loop = {
		array = GXC.liangguang_regions_array
		add_to_variable = { GXC.GXC_introgame_total_KMT_points_var = THIS.GXC_introgame_local_KMT_strength_var }
	}
	#Calculate UPC strength
	for_each_scope_loop = {
		array = GXC.liangguang_regions_array
		add_to_variable = { GXC.GXC_introgame_total_UPC_points_var = THIS.GXC_introgame_local_UPC_strength_var }
	}
	#Calculate NPA strength
	for_each_scope_loop = {
		array = GXC.liangguang_regions_array
		add_to_variable = { GXC.GXC_introgame_total_NPA_points_var = THIS.GXC_introgame_local_NPA_strength_var }
	}
	#Now check to see if there is a winner
	GXC_update_map_gui_effect = yes
	GXC_introgame_declare_victor_scripted_effect = yes
}
```


---

<a id="gxc_introgame_kmt_add_state_strength_effect"></a>
## GXC_introgame_KMT_add_state_strength_effect — `GXC_introgame_KMT_add_state_strength_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:371–407`

**Incoming references (53)**

- [GXC.introgame.001](GXC_events_introgame.md#gxcintrogame001) · `events/GXC events (Liangguang).txt:117` — `599 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.002](GXC_events_introgame.md#gxcintrogame002) · `events/GXC events (Liangguang).txt:182` — `800 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.003](GXC_events_introgame.md#gxcintrogame003) · `events/GXC events (Liangguang).txt:210` — `592 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.005](GXC_events_introgame.md#gxcintrogame005) · `events/GXC events (Liangguang).txt:303` — `1054 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.006](GXC_events_introgame.md#gxcintrogame006) · `events/GXC events (Liangguang).txt:326` — `594 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.007](GXC_events_introgame.md#gxcintrogame007) · `events/GXC events (Liangguang).txt:376` — `592 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.009](GXC_events_introgame.md#gxcintrogame009) · `events/GXC events (Liangguang).txt:464` — `594 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.010](GXC_events_introgame.md#gxcintrogame010) · `events/GXC events (Liangguang).txt:613` — `592 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.062](GXC_events_introgame.md#gxcintrogame062) · `events/GXC events (Liangguang).txt:919` — `594 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.062](GXC_events_introgame.md#gxcintrogame062) · `events/GXC events (Liangguang).txt:920` — `1054 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.067](GXC_events_introgame.md#gxcintrogame067) · `events/GXC events (Liangguang).txt:1019` — `599 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.067](GXC_events_introgame.md#gxcintrogame067) · `events/GXC events (Liangguang).txt:1020` — `800 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.071](GXC_events_introgame.md#gxcintrogame071) · `events/GXC events (Liangguang).txt:1078` — `592 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.071](GXC_events_introgame.md#gxcintrogame071) · `events/GXC events (Liangguang).txt:1079` — `800 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.075](GXC_events_introgame.md#gxcintrogame075) · `events/GXC events (Liangguang).txt:1109` — `594 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.075](GXC_events_introgame.md#gxcintrogame075) · `events/GXC events (Liangguang).txt:1112` — `592 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.100](GXC_events_introgame.md#gxcintrogame100) · `events/GXC events (Liangguang).txt:1231` — `592 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.100](GXC_events_introgame.md#gxcintrogame100) · `events/GXC events (Liangguang).txt:1232` — `594 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1339` — `594 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1340` — `599 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1341` — `1054 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1457` — `592 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1458` — `592 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1462` — `592 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162) · `events/GXC events (Liangguang).txt:1579` — `591 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162) · `events/GXC events (Liangguang).txt:1580` — `800 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.163](GXC_events_introgame.md#gxcintrogame163) · `events/GXC events (Liangguang).txt:1671` — `592 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.163](GXC_events_introgame.md#gxcintrogame163) · `events/GXC events (Liangguang).txt:1674` — `591 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.163](GXC_events_introgame.md#gxcintrogame163) · `events/GXC events (Liangguang).txt:1677` — `800 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1801` — `594 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1802` — `599 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1803` — `1054 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.165](GXC_events_introgame.md#gxcintrogame165) · `events/GXC events (Liangguang).txt:1919` — `594 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.165](GXC_events_introgame.md#gxcintrogame165) · `events/GXC events (Liangguang).txt:1920` — `594 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- [GXC.introgame.165](GXC_events_introgame.md#gxcintrogame165) · `events/GXC events (Liangguang).txt:1924` — `594 = { GXC_introgame_KMT_add_state_strength_effect = yes }`
- Remaining 18 in `references.jsonl`.

**Outgoing indexed references:** [GXC_introgame_KMT_state_total_control_trigger](GXC_triggers.md#gxc_introgame_kmt_state_total_control_trigger), [GXC_introgame_calculate_total_strength_effect](GXC_effects.md#gxc_introgame_calculate_total_strength_effect), [GXC_is_phase_1_trigger](GXC_triggers.md#gxc_is_phase_1_trigger)

**Original script (complete definition)**

```text
GXC_introgame_KMT_add_state_strength_effect = {
	#REMEMBER EFFECT IS STATE SCOPE SO COUNTRY EFFECTS NEED TO RESCOPE TO GXC.

	#For ease of coding, we use rock, paper, scissors. KMT beats UPC, UPC beats NPA, NPA beats KMT when all else is equal.

	if = {
		limit = { GXC = { GXC_is_phase_1_trigger = yes } }
		if = {
			limit = { GXC_introgame_KMT_state_total_control_trigger = yes }
			GXC = { add_command_power = 10 } #REMEMBER THIS IS STATE SCOPED, NEED TO SCOPE TO OWNER
		}
		else = {
			custom_effect_tooltip = {
				localization_key = GXC_introgame_faction_add_state_strength_tt
				FACTION = GXC_faction_kuomintang
			}
			add_to_variable = { THIS.GXC_introgame_local_KMT_strength_var = 1 }
			if = {
				limit = { check_variable = { THIS.GXC_introgame_local_NPA_strength_var > THIS.GXC_introgame_local_UPC_strength_var } }
				custom_effect_tooltip = {
					localization_key = GXC_introgame_faction_sub_state_strength_tt
					FACTION = GXC_faction_regionalists
				}
				subtract_from_variable = { THIS.GXC_introgame_local_NPA_strength_var = 1 }
			}
			else = {
				#If UPC strength = NPA strength, KMT will eat from them first.
				custom_effect_tooltip = {
					localization_key = GXC_introgame_faction_sub_state_strength_tt
					FACTION = GXC_faction_federalists
				}
				subtract_from_variable = { THIS.GXC_introgame_local_UPC_strength_var = 1 }
			}
		}
		GXC_introgame_calculate_total_strength_effect = yes
	}
}
```


---

<a id="gxc_introgame_upc_add_state_strength_effect"></a>
## GXC_introgame_UPC_add_state_strength_effect — `GXC_introgame_UPC_add_state_strength_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:409–445`

**Incoming references (53)**

- [GXC.introgame.001](GXC_events_introgame.md#gxcintrogame001) · `events/GXC events (Liangguang).txt:131` — `599 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.002](GXC_events_introgame.md#gxcintrogame002) · `events/GXC events (Liangguang).txt:168` — `800 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.003](GXC_events_introgame.md#gxcintrogame003) · `events/GXC events (Liangguang).txt:223` — `592 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.004](GXC_events_introgame.md#gxcintrogame004) · `events/GXC events (Liangguang).txt:268` — `591 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.006](GXC_events_introgame.md#gxcintrogame006) · `events/GXC events (Liangguang).txt:354` — `594 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.008](GXC_events_introgame.md#gxcintrogame008) · `events/GXC events (Liangguang).txt:435` — `800 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.009](GXC_events_introgame.md#gxcintrogame009) · `events/GXC events (Liangguang).txt:477` — `592 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.010](GXC_events_introgame.md#gxcintrogame010) · `events/GXC events (Liangguang).txt:535` — `592 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.061](GXC_events_introgame.md#gxcintrogame061) · `events/GXC events (Liangguang).txt:888` — `594 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.061](GXC_events_introgame.md#gxcintrogame061) · `events/GXC events (Liangguang).txt:889` — `1054 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.061](GXC_events_introgame.md#gxcintrogame061) · `events/GXC events (Liangguang).txt:890` — `591 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.066](GXC_events_introgame.md#gxcintrogame066) · `events/GXC events (Liangguang).txt:988` — `592 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.066](GXC_events_introgame.md#gxcintrogame066) · `events/GXC events (Liangguang).txt:989` — `599 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.066](GXC_events_introgame.md#gxcintrogame066) · `events/GXC events (Liangguang).txt:990` — `800 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.076](GXC_events_introgame.md#gxcintrogame076) · `events/GXC events (Liangguang).txt:1135` — `594 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.076](GXC_events_introgame.md#gxcintrogame076) · `events/GXC events (Liangguang).txt:1138` — `592 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.100](GXC_events_introgame.md#gxcintrogame100) · `events/GXC events (Liangguang).txt:1245` — `592 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.100](GXC_events_introgame.md#gxcintrogame100) · `events/GXC events (Liangguang).txt:1246` — `594 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1351` — `594 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1352` — `599 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1353` — `1054 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1482` — `592 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1483` — `592 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1487` — `592 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162) · `events/GXC events (Liangguang).txt:1590` — `591 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162) · `events/GXC events (Liangguang).txt:1591` — `800 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.163](GXC_events_introgame.md#gxcintrogame163) · `events/GXC events (Liangguang).txt:1691` — `592 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.163](GXC_events_introgame.md#gxcintrogame163) · `events/GXC events (Liangguang).txt:1694` — `591 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.163](GXC_events_introgame.md#gxcintrogame163) · `events/GXC events (Liangguang).txt:1697` — `800 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1813` — `594 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1814` — `599 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1815` — `1054 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.165](GXC_events_introgame.md#gxcintrogame165) · `events/GXC events (Liangguang).txt:1944` — `594 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.165](GXC_events_introgame.md#gxcintrogame165) · `events/GXC events (Liangguang).txt:1945` — `594 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- [GXC.introgame.165](GXC_events_introgame.md#gxcintrogame165) · `events/GXC events (Liangguang).txt:1949` — `594 = { GXC_introgame_UPC_add_state_strength_effect = yes }`
- Remaining 18 in `references.jsonl`.

**Outgoing indexed references:** [GXC_introgame_UPC_state_total_control_trigger](GXC_triggers.md#gxc_introgame_upc_state_total_control_trigger), [GXC_introgame_calculate_total_strength_effect](GXC_effects.md#gxc_introgame_calculate_total_strength_effect), [GXC_is_phase_1_trigger](GXC_triggers.md#gxc_is_phase_1_trigger)

**Original script (complete definition)**

```text
GXC_introgame_UPC_add_state_strength_effect = {
	#REMEMBER EFFECT IS STATE SCOPE SO COUNTRY EFFECTS NEED TO RESCOPE TO GXC.

	#For ease of coding, we use rock, paper, scissors. KMT beats UPC, UPC beats NPA, NPA beats KMT when all else is equal.

	if = {
		limit = { GXC = { GXC_is_phase_1_trigger = yes } }
		if = {
			limit = { GXC_introgame_UPC_state_total_control_trigger = yes }
			GXC = { add_command_power = 10 } #REMEMBER THIS IS STATE SCOPED, NEED TO SCOPE TO OWNER
		}
		else = {
			custom_effect_tooltip = {
				localization_key = GXC_introgame_faction_add_state_strength_tt
				FACTION = GXC_faction_federalists
			}
			add_to_variable = { THIS.GXC_introgame_local_UPC_strength_var = 1 }
			if = {
				limit = { check_variable = { THIS.GXC_introgame_local_KMT_strength_var > THIS.GXC_introgame_local_NPA_strength_var } }
				custom_effect_tooltip = {
					localization_key = GXC_introgame_faction_sub_state_strength_tt
					FACTION = GXC_faction_kuomintang
				}
				subtract_from_variable = { THIS.GXC_introgame_local_KMT_strength_var = 1 }
			}
			else = {
				#If NPA strength = KMT strength, UPC will eat from them first.
				custom_effect_tooltip = {
					localization_key = GXC_introgame_faction_sub_state_strength_tt
					FACTION = GXC_faction_regionalists
				}
				subtract_from_variable = { THIS.GXC_introgame_local_NPA_strength_var = 1 }
			}
		}
		GXC_introgame_calculate_total_strength_effect = yes
	}
}
```


---

<a id="gxc_introgame_npa_add_state_strength_effect"></a>
## GXC_introgame_NPA_add_state_strength_effect — `GXC_introgame_NPA_add_state_strength_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:447–483`

**Incoming references (49)**

- [GXC.introgame.001](GXC_events_introgame.md#gxcintrogame001) · `events/GXC events (Liangguang).txt:103` — `599 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.002](GXC_events_introgame.md#gxcintrogame002) · `events/GXC events (Liangguang).txt:154` — `800 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.004](GXC_events_introgame.md#gxcintrogame004) · `events/GXC events (Liangguang).txt:255` — `591 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.005](GXC_events_introgame.md#gxcintrogame005) · `events/GXC events (Liangguang).txt:290` — `1054 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.006](GXC_events_introgame.md#gxcintrogame006) · `events/GXC events (Liangguang).txt:340` — `594 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.007](GXC_events_introgame.md#gxcintrogame007) · `events/GXC events (Liangguang).txt:389` — `592 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.008](GXC_events_introgame.md#gxcintrogame008) · `events/GXC events (Liangguang).txt:422` — `800 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.010](GXC_events_introgame.md#gxcintrogame010) · `events/GXC events (Liangguang).txt:574` — `592 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.051](GXC_events_introgame.md#gxcintrogame051) · `events/GXC events (Liangguang).txt:707` — `592 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.056](GXC_events_introgame.md#gxcintrogame056) · `events/GXC events (Liangguang).txt:814` — `800 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.077](GXC_events_introgame.md#gxcintrogame077) · `events/GXC events (Liangguang).txt:1168` — `800 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.077](GXC_events_introgame.md#gxcintrogame077) · `events/GXC events (Liangguang).txt:1171` — `592 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.100](GXC_events_introgame.md#gxcintrogame100) · `events/GXC events (Liangguang).txt:1216` — `592 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.100](GXC_events_introgame.md#gxcintrogame100) · `events/GXC events (Liangguang).txt:1217` — `594 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1366` — `594 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1367` — `599 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) · `events/GXC events (Liangguang).txt:1368` — `1054 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1509` — `592 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1510` — `592 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) · `events/GXC events (Liangguang).txt:1514` — `592 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162) · `events/GXC events (Liangguang).txt:1604` — `591 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162) · `events/GXC events (Liangguang).txt:1605` — `800 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.163](GXC_events_introgame.md#gxcintrogame163) · `events/GXC events (Liangguang).txt:1714` — `592 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.163](GXC_events_introgame.md#gxcintrogame163) · `events/GXC events (Liangguang).txt:1717` — `591 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.163](GXC_events_introgame.md#gxcintrogame163) · `events/GXC events (Liangguang).txt:1720` — `800 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1828` — `594 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1829` — `599 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) · `events/GXC events (Liangguang).txt:1830` — `1054 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.165](GXC_events_introgame.md#gxcintrogame165) · `events/GXC events (Liangguang).txt:1971` — `594 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.165](GXC_events_introgame.md#gxcintrogame165) · `events/GXC events (Liangguang).txt:1972` — `594 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.165](GXC_events_introgame.md#gxcintrogame165) · `events/GXC events (Liangguang).txt:1976` — `594 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.166](GXC_events_introgame.md#gxcintrogame166) · `events/GXC events (Liangguang).txt:2066` — `599 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.166](GXC_events_introgame.md#gxcintrogame166) · `events/GXC events (Liangguang).txt:2067` — `1054 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.167](GXC_events_introgame.md#gxcintrogame167) · `events/GXC events (Liangguang).txt:2176` — `594 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- [GXC.introgame.167](GXC_events_introgame.md#gxcintrogame167) · `events/GXC events (Liangguang).txt:2179` — `599 = { GXC_introgame_NPA_add_state_strength_effect = yes }`
- Remaining 14 in `references.jsonl`.

**Outgoing indexed references:** [GXC_introgame_NPA_state_total_control_trigger](GXC_triggers.md#gxc_introgame_npa_state_total_control_trigger), [GXC_introgame_calculate_total_strength_effect](GXC_effects.md#gxc_introgame_calculate_total_strength_effect), [GXC_is_phase_1_trigger](GXC_triggers.md#gxc_is_phase_1_trigger)

**Original script (complete definition)**

```text
GXC_introgame_NPA_add_state_strength_effect = {
	#REMEMBER EFFECT IS STATE SCOPE SO COUNTRY EFFECTS NEED TO RESCOPE TO GXC.

	#For ease of coding, we use rock, paper, scissors. KMT beats UPC, UPC beats NPA, NPA beats KMT when all else is equal.

	if = {
		limit = { GXC = { GXC_is_phase_1_trigger = yes } }
		if = {
			limit = { GXC_introgame_NPA_state_total_control_trigger = yes }
			GXC = { add_command_power = 10 } #REMEMBER THIS IS STATE SCOPED, NEED TO SCOPE TO OWNER
		}
		else = {
			custom_effect_tooltip = {
				localization_key = GXC_introgame_faction_add_state_strength_tt
				FACTION = GXC_faction_regionalists
			}
			add_to_variable = { THIS.GXC_introgame_local_NPA_strength_var = 1 }
			if = {
				limit = { check_variable = { THIS.GXC_introgame_local_UPC_strength_var > THIS.GXC_introgame_local_KMT_strength_var } }
				custom_effect_tooltip = {
					localization_key = GXC_introgame_faction_sub_state_strength_tt
					FACTION = GXC_faction_federalists
				}
				subtract_from_variable = { THIS.GXC_introgame_local_UPC_strength_var = 1 }
			}
			else = {
				#If KMT strength = UPC strength, NPA will eat from them first.
				custom_effect_tooltip = {
					localization_key = GXC_introgame_faction_sub_state_strength_tt
					FACTION = GXC_faction_kuomintang
				}
				subtract_from_variable = { THIS.GXC_introgame_local_KMT_strength_var = 1 }
			}
		}
		GXC_introgame_calculate_total_strength_effect = yes
	}
}
```


---

<a id="gxc_introgame_eliminate_regionalists_scripted_effect"></a>
## GXC_introgame_eliminate_regionalists_scripted_effect — `GXC_introgame_eliminate_regionalists_scripted_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:485–512`

**Incoming references (3)**

- [GXC_introgame_eliminate_the_weakest_faction_scripted_effect](GXC_effects.md#gxc_introgame_eliminate_the_weakest_faction_scripted_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:596` — `GXC_introgame_eliminate_regionalists_scripted_effect = yes`
- [GXC_introgame_eliminate_the_weakest_faction_scripted_effect](GXC_effects.md#gxc_introgame_eliminate_the_weakest_faction_scripted_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:606` — `GXC_introgame_eliminate_regionalists_scripted_effect = yes`
- [GXC_introgame_eliminate_the_weakest_faction_scripted_effect](GXC_effects.md#gxc_introgame_eliminate_the_weakest_faction_scripted_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:618` — `GXC_introgame_eliminate_regionalists_scripted_effect = yes`

**Outgoing indexed references:** [GXC_introminigame_NPA_make_their_move_mission](GXC_decisions.md#gxc_introminigame_npa_make_their_move_mission), [GXC_introminigame_UPC_make_their_move_mission](GXC_decisions.md#gxc_introminigame_upc_make_their_move_mission)

**Original script (complete definition)**

```text
GXC_introgame_eliminate_regionalists_scripted_effect = {
	custom_effect_tooltip = {
		localization_key = GXC_introgame_eliminate_the_weakest_faction_scripted_effect_tt
		FACTION1 = GXC_faction_regionalists
		FACTION2 = GXC_faction_federalists
	}
	set_country_flag = GXC_introminigame_NPA_eliminated_flag
	if = {
		limit = { has_active_mission = GXC_introminigame_NPA_make_their_move_mission }
		remove_mission = GXC_introminigame_NPA_make_their_move_mission
	}
	for_each_scope_loop = {
		#REMEMBER EFFECT IS STATE SCOPE SO COUNTRY EFFECTS NEED TO RESCOPE TO GXC.
		array = GXC.liangguang_regions_array
		#...Transfer all the NPA strength to UPC.
		add_to_variable = { THIS.GXC_introgame_local_UPC_strength_var = THIS.GXC_introgame_local_NPA_strength_var }
		subtract_from_variable = { THIS.GXC_introgame_local_NPA_strength_var = THIS.GXC_introgame_local_NPA_strength_var }
	}
	if = {
		limit = { has_country_flag = GXC_introminigame_choose_NPA_side_flag }
		clr_country_flag = GXC_introminigame_choose_NPA_side_flag
		set_country_flag = GXC_introminigame_choose_UPC_side_flag
		if = {
			limit = { has_active_mission = GXC_introminigame_UPC_make_their_move_mission }
			remove_mission = GXC_introminigame_UPC_make_their_move_mission
		}
	}
}
```


---

<a id="gxc_introgame_eliminate_federalists_scripted_effect"></a>
## GXC_introgame_eliminate_federalists_scripted_effect — `GXC_introgame_eliminate_federalists_scripted_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:514–541`

**Incoming references (3)**

- [GXC_introgame_eliminate_the_weakest_faction_scripted_effect](GXC_effects.md#gxc_introgame_eliminate_the_weakest_faction_scripted_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:586` — `GXC_introgame_eliminate_federalists_scripted_effect = yes`
- [GXC_introgame_eliminate_the_weakest_faction_scripted_effect](GXC_effects.md#gxc_introgame_eliminate_the_weakest_faction_scripted_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:603` — `GXC_introgame_eliminate_federalists_scripted_effect = yes`
- [GXC_introgame_eliminate_the_weakest_faction_scripted_effect](GXC_effects.md#gxc_introgame_eliminate_the_weakest_faction_scripted_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:626` — `GXC_introgame_eliminate_federalists_scripted_effect = yes`

**Outgoing indexed references:** [GXC_introminigame_KMT_make_their_move_mission](GXC_decisions.md#gxc_introminigame_kmt_make_their_move_mission), [GXC_introminigame_UPC_make_their_move_mission](GXC_decisions.md#gxc_introminigame_upc_make_their_move_mission)

**Original script (complete definition)**

```text
GXC_introgame_eliminate_federalists_scripted_effect = {
	custom_effect_tooltip = {
		localization_key = GXC_introgame_eliminate_the_weakest_faction_scripted_effect_tt
		FACTION1 = GXC_faction_federalists
		FACTION2 = GXC_faction_kuomintang
	}
	set_country_flag = GXC_introminigame_UPC_eliminated_flag
	if = {
		limit = { has_active_mission = GXC_introminigame_UPC_make_their_move_mission }
		remove_mission = GXC_introminigame_UPC_make_their_move_mission
	}
	for_each_scope_loop = {
		#REMEMBER EFFECT IS STATE SCOPE SO COUNTRY EFFECTS NEED TO RESCOPE TO GXC.
		array = GXC.liangguang_regions_array
		#...Transfer all the UPC strength to KMT.
		add_to_variable = { THIS.GXC_introgame_local_KMT_strength_var = THIS.GXC_introgame_local_UPC_strength_var }
		subtract_from_variable = { THIS.GXC_introgame_local_UPC_strength_var = THIS.GXC_introgame_local_UPC_strength_var }
	}
	if = {
		limit = { has_country_flag = GXC_introminigame_choose_UPC_side_flag }
		clr_country_flag = GXC_introminigame_choose_UPC_side_flag
		set_country_flag = GXC_introminigame_choose_KMT_side_flag
		if = {
			limit = { has_active_mission = GXC_introminigame_KMT_make_their_move_mission }
			remove_mission = GXC_introminigame_KMT_make_their_move_mission
		}
	}
}
```


---

<a id="gxc_introgame_eliminate_kuomintang_scripted_effect"></a>
## GXC_introgame_eliminate_kuomintang_scripted_effect — `GXC_introgame_eliminate_kuomintang_scripted_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:543–570`

**Incoming references (3)**

- [GXC_introgame_eliminate_the_weakest_faction_scripted_effect](GXC_effects.md#gxc_introgame_eliminate_the_weakest_faction_scripted_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:583` — `GXC_introgame_eliminate_kuomintang_scripted_effect = yes`
- [GXC_introgame_eliminate_the_weakest_faction_scripted_effect](GXC_effects.md#gxc_introgame_eliminate_the_weakest_faction_scripted_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:593` — `GXC_introgame_eliminate_kuomintang_scripted_effect = yes`
- [GXC_introgame_eliminate_the_weakest_faction_scripted_effect](GXC_effects.md#gxc_introgame_eliminate_the_weakest_faction_scripted_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:630` — `GXC_introgame_eliminate_kuomintang_scripted_effect = yes`

**Outgoing indexed references:** [GXC_introminigame_KMT_make_their_move_mission](GXC_decisions.md#gxc_introminigame_kmt_make_their_move_mission), [GXC_introminigame_NPA_make_their_move_mission](GXC_decisions.md#gxc_introminigame_npa_make_their_move_mission)

**Original script (complete definition)**

```text
GXC_introgame_eliminate_kuomintang_scripted_effect = {
	custom_effect_tooltip = {
		localization_key = GXC_introgame_eliminate_the_weakest_faction_scripted_effect_tt
		FACTION1 = GXC_faction_kuomintang
		FACTION2 = GXC_faction_regionalists
	}
	set_country_flag = GXC_introminigame_KMT_eliminated_flag
	if = {
		limit = { has_active_mission = GXC_introminigame_KMT_make_their_move_mission }
		remove_mission = GXC_introminigame_KMT_make_their_move_mission
	}
	for_each_scope_loop = {
		#REMEMBER EFFECT IS STATE SCOPE SO COUNTRY EFFECTS NEED TO RESCOPE TO GXC.
		array = GXC.liangguang_regions_array
		#...Transfer all the KMT strength to NPA.
		add_to_variable = { THIS.GXC_introgame_local_NPA_strength_var = THIS.GXC_introgame_local_KMT_strength_var }
		subtract_from_variable = { THIS.GXC_introgame_local_KMT_strength_var = THIS.GXC_introgame_local_KMT_strength_var }
	}
	if = {
		limit = { has_country_flag = GXC_introminigame_choose_KMT_side_flag }
		clr_country_flag = GXC_introminigame_choose_KMT_side_flag
		set_country_flag = GXC_introminigame_choose_NPA_side_flag
		if = {
			limit = { has_active_mission = GXC_introminigame_NPA_make_their_move_mission }
			remove_mission = GXC_introminigame_NPA_make_their_move_mission
		}
	}
}
```


---

<a id="gxc_introgame_eliminate_the_weakest_faction_scripted_effect"></a>
## GXC_introgame_eliminate_the_weakest_faction_scripted_effect — `GXC_introgame_eliminate_the_weakest_faction_scripted_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:572–634`

**Incoming references (2)**

- [GXC.introgame.210](GXC_events_introgame.md#gxcintrogame210) · `events/GXC events (Liangguang).txt:2295` — `GXC_introgame_eliminate_the_weakest_faction_scripted_effect = yes`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:509` — `effect_tooltip = { GXC_introgame_eliminate_the_weakest_faction_scripted_effect = yes }`

**Outgoing indexed references:** [GXC_introgame_calculate_total_strength_effect](GXC_effects.md#gxc_introgame_calculate_total_strength_effect), [GXC_introgame_eliminate_federalists_scripted_effect](GXC_effects.md#gxc_introgame_eliminate_federalists_scripted_effect), [GXC_introgame_eliminate_kuomintang_scripted_effect](GXC_effects.md#gxc_introgame_eliminate_kuomintang_scripted_effect), [GXC_introgame_eliminate_regionalists_scripted_effect](GXC_effects.md#gxc_introgame_eliminate_regionalists_scripted_effect)

**Original script (complete definition)**

```text
GXC_introgame_eliminate_the_weakest_faction_scripted_effect = {
	#If you set a game rule, the game is rigged.
	if = {
		limit = {
			is_ai = yes
			NOT = { has_game_rule = { rule = GXC_path option = DEFAULT } }
		}
		if = {
			limit = { has_game_rule = { rule = GXC_path option = GXC_PATH_NPA_AUTDEM } }
			if = {
				limit = { check_variable = { GXC.GXC_introgame_total_KMT_points_var < GXC.GXC_introgame_total_UPC_points_var } }
				GXC_introgame_eliminate_kuomintang_scripted_effect = yes
			}
			else = {
				GXC_introgame_eliminate_federalists_scripted_effect = yes
			}
		}
		else_if = {
			limit = { has_game_rule = { rule = GXC_path option = GXC_PATH_UPC_AUTDEM } }
			if = {
				limit = { check_variable = { GXC.GXC_introgame_total_KMT_points_var < GXC.GXC_introgame_total_NPA_points_var } }
				GXC_introgame_eliminate_kuomintang_scripted_effect = yes
			}
			else = {
				GXC_introgame_eliminate_regionalists_scripted_effect = yes
			}
		}
		else_if = {
			limit = { has_game_rule = { rule = GXC_path option = GXC_PATH_KMT_AUTDEM } }
			if = {
				limit = { check_variable = { GXC.GXC_introgame_total_UPC_points_var < GXC.GXC_introgame_total_NPA_points_var } }
				GXC_introgame_eliminate_federalists_scripted_effect = yes
			}
			else = {
				GXC_introgame_eliminate_regionalists_scripted_effect = yes
			}
		}
	}
	#Okay here are the actual effects
	#For ease of coding, we use rock, paper, scissors. KMT beats UPC, UPC beats NPA, NPA beats KMT when all else is equal.
	else_if = {
		limit = {
			#NPA is weaker than both UPC and KMT, so...
			check_variable = { GXC.GXC_introgame_total_NPA_points_var < GXC.GXC_introgame_total_KMT_points_var }
			NOT = { check_variable = { GXC.GXC_introgame_total_NPA_points_var > GXC.GXC_introgame_total_UPC_points_var } }
		}
		GXC_introgame_eliminate_regionalists_scripted_effect = yes
	}
	else_if = {
		limit = {
			#UPC is weaker than both KMT and NPA, so...
			check_variable = { GXC.GXC_introgame_total_UPC_points_var < GXC.GXC_introgame_total_NPA_points_var }
			NOT = { check_variable = { GXC.GXC_introgame_total_UPC_points_var > GXC.GXC_introgame_total_KMT_points_var } }
		}
		GXC_introgame_eliminate_federalists_scripted_effect = yes
	}
	else = {
		#By default NPA will gain KMT's strength. If my calculations were correct, this will only happen if the KMT is the weakest or everything is tied.
		GXC_introgame_eliminate_kuomintang_scripted_effect = yes
	}
	#Then recalculate total strength.
	GXC_introgame_calculate_total_strength_effect = yes
}
```


---

<a id="gxc_introgame_eliminate_both_non_kuomintang_factions_effect"></a>
## GXC_introgame_eliminate_both_non_kuomintang_factions_effect — `GXC_introgame_eliminate_both_non_kuomintang_factions_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:636–648`

**Incoming references (2)**

- [GXC_introgame_eliminate_both_weaker_factions_scripted_effect](GXC_effects.md#gxc_introgame_eliminate_both_weaker_factions_scripted_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:695` — `GXC_introgame_eliminate_both_non_kuomintang_factions_effect = yes`
- [GXC_introgame_eliminate_both_weaker_factions_scripted_effect](GXC_effects.md#gxc_introgame_eliminate_both_weaker_factions_scripted_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:706` — `GXC_introgame_eliminate_both_non_kuomintang_factions_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_introgame_eliminate_both_non_kuomintang_factions_effect = {
	custom_effect_tooltip = {
		localization_key = GXC_introgame_eliminate_both_weaker_factions_scripted_effect_tt
		FACTION = GXC_faction_kuomintang
	}
	for_each_scope_loop = {
		#REMEMBER EFFECT IS STATE SCOPE SO COUNTRY EFFECTS NEED TO RESCOPE TO GXC.
		array = GXC.liangguang_regions_array
		set_variable = { THIS.GXC_introgame_local_NPA_strength_var = 0 }
		set_variable = { THIS.GXC_introgame_local_UPC_strength_var = 0 }
		set_variable = { THIS.GXC_introgame_local_KMT_strength_var = 5 }
	}
}
```


---

<a id="gxc_introgame_eliminate_both_non_federalist_factions_effect"></a>
## GXC_introgame_eliminate_both_non_federalist_factions_effect — `GXC_introgame_eliminate_both_non_federalist_factions_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:650–662`

**Incoming references (2)**

- [GXC_introgame_eliminate_both_weaker_factions_scripted_effect](GXC_effects.md#gxc_introgame_eliminate_both_weaker_factions_scripted_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:691` — `GXC_introgame_eliminate_both_non_federalist_factions_effect = yes`
- [GXC_introgame_eliminate_both_weaker_factions_scripted_effect](GXC_effects.md#gxc_introgame_eliminate_both_weaker_factions_scripted_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:714` — `GXC_introgame_eliminate_both_non_federalist_factions_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_introgame_eliminate_both_non_federalist_factions_effect = {
	custom_effect_tooltip = {
		localization_key = GXC_introgame_eliminate_both_weaker_factions_scripted_effect_tt
		FACTION = GXC_faction_federalists
	}
	for_each_scope_loop = {
		#REMEMBER EFFECT IS STATE SCOPE SO COUNTRY EFFECTS NEED TO RESCOPE TO GXC.
		array = GXC.liangguang_regions_array
		set_variable = { THIS.GXC_introgame_local_NPA_strength_var = 0 }
		set_variable = { THIS.GXC_introgame_local_UPC_strength_var = 5 }
		set_variable = { THIS.GXC_introgame_local_KMT_strength_var = 0 }
	}
}
```


---

<a id="gxc_introgame_eliminate_both_non_regionalist_factions_effect"></a>
## GXC_introgame_eliminate_both_non_regionalist_factions_effect — `GXC_introgame_eliminate_both_non_regionalist_factions_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:664–676`

**Incoming references (2)**

- [GXC_introgame_eliminate_both_weaker_factions_scripted_effect](GXC_effects.md#gxc_introgame_eliminate_both_weaker_factions_scripted_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:687` — `GXC_introgame_eliminate_both_non_regionalist_factions_effect = yes`
- [GXC_introgame_eliminate_both_weaker_factions_scripted_effect](GXC_effects.md#gxc_introgame_eliminate_both_weaker_factions_scripted_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:718` — `GXC_introgame_eliminate_both_non_regionalist_factions_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_introgame_eliminate_both_non_regionalist_factions_effect = {
	custom_effect_tooltip = {
		localization_key = GXC_introgame_eliminate_both_weaker_factions_scripted_effect_tt
		FACTION = GXC_faction_regionalists
	}
	for_each_scope_loop = {
		#REMEMBER EFFECT IS STATE SCOPE SO COUNTRY EFFECTS NEED TO RESCOPE TO GXC.
		array = GXC.liangguang_regions_array
		set_variable = { THIS.GXC_introgame_local_NPA_strength_var = 5 }
		set_variable = { THIS.GXC_introgame_local_UPC_strength_var = 0 }
		set_variable = { THIS.GXC_introgame_local_KMT_strength_var = 0 }
	}
}
```


---

<a id="gxc_introgame_eliminate_both_weaker_factions_scripted_effect"></a>
## GXC_introgame_eliminate_both_weaker_factions_scripted_effect — `GXC_introgame_eliminate_both_weaker_factions_scripted_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:678–722`

**Incoming references (2)**

- [GXC.introgame.220](GXC_events_introgame.md#gxcintrogame220) · `events/GXC events (Liangguang).txt:2335` — `GXC_introgame_eliminate_both_weaker_factions_scripted_effect = yes`
- [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) · `common/decisions/GXC decisions (Liangguang).txt:514` — `effect_tooltip = { GXC_introgame_eliminate_both_weaker_factions_scripted_effect = yes }`

**Outgoing indexed references:** [GXC_introgame_calculate_total_strength_effect](GXC_effects.md#gxc_introgame_calculate_total_strength_effect), [GXC_introgame_eliminate_both_non_federalist_factions_effect](GXC_effects.md#gxc_introgame_eliminate_both_non_federalist_factions_effect), [GXC_introgame_eliminate_both_non_kuomintang_factions_effect](GXC_effects.md#gxc_introgame_eliminate_both_non_kuomintang_factions_effect), [GXC_introgame_eliminate_both_non_regionalist_factions_effect](GXC_effects.md#gxc_introgame_eliminate_both_non_regionalist_factions_effect)

**Original script (complete definition)**

```text
GXC_introgame_eliminate_both_weaker_factions_scripted_effect = {
	#If you set a game rule, the game is rigged.
	if = {
		limit = {
			is_ai = yes
			NOT = { has_game_rule = { rule = GXC_path option = DEFAULT } }
		}
		if = {
			limit = { has_game_rule = { rule = GXC_path option = GXC_PATH_NPA_AUTDEM } }
			GXC_introgame_eliminate_both_non_regionalist_factions_effect = yes
		}
		else_if = {
			limit = { has_game_rule = { rule = GXC_path option = GXC_PATH_UPC_AUTDEM } }
			GXC_introgame_eliminate_both_non_federalist_factions_effect = yes
		}
		else_if = {
			limit = { has_game_rule = { rule = GXC_path option = GXC_PATH_KMT_AUTDEM } }
			GXC_introgame_eliminate_both_non_kuomintang_factions_effect = yes
		}
	}
	#Okay here are the actual effects
	#For ease of coding, we use rock, paper, scissors. KMT beats UPC, UPC beats NPA, NPA beats KMT when all else is equal.
	else_if = {
		limit = {
			#KMT is stronger than both UPC and NPA, so...
			check_variable = { GXC.GXC_introgame_total_KMT_points_var > GXC.GXC_introgame_total_NPA_points_var }
			NOT = { check_variable = { GXC.GXC_introgame_total_KMT_points_var < GXC.GXC_introgame_total_UPC_points_var } }
		}
		GXC_introgame_eliminate_both_non_kuomintang_factions_effect = yes
	}
	else_if = {
		limit = {
			#UPC is stronger than both KMT and NPA, so...
			check_variable = { GXC.GXC_introgame_total_UPC_points_var > GXC.GXC_introgame_total_KMT_points_var }
			NOT = { check_variable = { GXC.GXC_introgame_total_UPC_points_var < GXC.GXC_introgame_total_NPA_points_var } }
		}
		GXC_introgame_eliminate_both_non_federalist_factions_effect = yes
	}
	else = {
		#By default NPA will win it all
		GXC_introgame_eliminate_both_non_regionalist_factions_effect = yes
	}
	#Then recalculate total strength.
	GXC_introgame_calculate_total_strength_effect = yes
}
```


---

<a id="gxc_update_map_gui_effect"></a>
## GXC_update_map_gui_effect — `GXC_update_map_gui_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:724–768`

**Incoming references (2)**

- [GXC_introgame_calculate_total_strength_effect](GXC_effects.md#gxc_introgame_calculate_total_strength_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:367` — `GXC_update_map_gui_effect = yes`
- external · `common/on_actions/on_actions_China.txt:11` — `GXC_update_map_gui_effect = yes`

**Outgoing indexed references:** [GXC_introgame_KMT_state_partial_dominance_trigger](GXC_triggers.md#gxc_introgame_kmt_state_partial_dominance_trigger), [GXC_introgame_KMT_state_total_control_trigger](GXC_triggers.md#gxc_introgame_kmt_state_total_control_trigger), [GXC_introgame_NPA_state_partial_dominance_trigger](GXC_triggers.md#gxc_introgame_npa_state_partial_dominance_trigger), [GXC_introgame_NPA_state_total_control_trigger](GXC_triggers.md#gxc_introgame_npa_state_total_control_trigger), [GXC_introgame_UPC_state_partial_dominance_trigger](GXC_triggers.md#gxc_introgame_upc_state_partial_dominance_trigger), [GXC_introgame_UPC_state_total_control_trigger](GXC_triggers.md#gxc_introgame_upc_state_total_control_trigger)

**Original script (complete definition)**

```text
GXC_update_map_gui_effect = {
	for_each_scope_loop = {
		array = GXC.liangguang_regions_array

		if = {
			limit = {
				GXC_introgame_NPA_state_total_control_trigger = yes
			}
			set_variable = { THIS.china_liangguang_state_control = 7 }
		}
		else_if = {
			limit = {
				GXC_introgame_UPC_state_total_control_trigger = yes
			}
			set_variable = { THIS.china_liangguang_state_control = 6 }
		}
		else_if = {
			limit = {
				GXC_introgame_KMT_state_total_control_trigger = yes
			}
			set_variable = { THIS.china_liangguang_state_control = 5 }
		}
		else_if = {
			limit = {
				GXC_introgame_NPA_state_partial_dominance_trigger = yes
			}
			set_variable = { THIS.china_liangguang_state_control = 4 }
		}
		else_if = {
			limit = {
				GXC_introgame_UPC_state_partial_dominance_trigger = yes
			}
			set_variable = { THIS.china_liangguang_state_control = 3 }
		}
		else_if = {
			limit = {
				GXC_introgame_KMT_state_partial_dominance_trigger = yes
			}
			set_variable = { THIS.china_liangguang_state_control = 2 }
		}
		else = {
			set_variable = { THIS.china_liangguang_state_control = 1 }
		}
	}
}
```


---

<a id="gxc_kmt_set_initial_parties"></a>
## GXC_KMT_set_initial_parties — `GXC_KMT_set_initial_parties`

`common/scripted_effects/GXC effects (Liangguang).txt:776–868`

**Incoming references (1)**

- [GXC.earlygame.400](GXC_events_earlygame.md#gxcearlygame400) · `events/GXC events (Liangguang).txt:6436` — `GXC_KMT_set_initial_parties = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_KMT_set_initial_parties = {
	set_party_name = {
		ideology = totalist
		long_name = GXC_csp_radical_party_long
		name = GXC_csp_radical_party
	}
	set_party_name = {
		ideology = syndicalist
		long_name = GXC_csp_orthodox_party_long
		name = GXC_csp_orthodox_party
	}
	set_party_name = {
		ideology = radical_socialist
		long_name = GXC_farmers_association_party_long
		name = GXC_farmers_association_party
	}
	set_party_name = {
		ideology = social_democrat
		long_name = GXC_new_fourth_army_party_long
		name = GXC_new_fourth_army_party
	}
	set_party_name = {
		ideology = social_liberal
		long_name = GXC_reconstruction_faction_initial_party_long
		name = GXC_reconstruction_faction_initial_party
	}
	set_party_name = {
		ideology = market_liberal
		long_name = GXC_dangwai_party_long
		name = GXC_dangwai_party
	}
	set_party_name = {
		ideology = social_conservative
		long_name = GXC_western_hills_clique_party_long
		name = GXC_western_hills_clique_party
	}
	set_party_name = {
		ideology = authoritarian_democrat
		long_name = GXC_new_guangdong_clique_party_long
		name = GXC_new_guangdong_clique_party
	}
	set_party_name = {
		ideology = paternal_autocrat
		long_name = GXC_new_guangxi_clique_party_long
		name = GXC_new_guangxi_clique_party
	}
	set_party_name = {
		ideology = national_populist
		long_name = GXC_warlord_remnant_party_long
		name = GXC_warlord_remnant_party
	}

	promote_character = {
		character = GXC_zhang_tailei
		ideology = totalist_subtype
	}
	promote_character = {
		character = GXC_tan_pingshan
		ideology = syndicalist_subtype
	}
	promote_character = {
		character = GXC_peng_pai
		ideology = radical_socialist_subtype
	}
	promote_character = {
		character = GXC_chen_mingshu
		ideology = social_democrat_subtype
	}
	promote_character = {
		character = GXC_liang_hancao
		ideology = social_liberal_subtype
	}
	promote_character = {
		character = GXC_assorted_leaders
		ideology = market_liberal_subtype
	}
	promote_character = {
		character = GXC_assorted_leaders
		ideology = social_conservative_subtype
	}
	promote_character = {
		character = GXC_chen_jitang
		ideology = authoritarian_democrat_subtype
	}
	promote_character = {
		character = GXC_li_zongren
		ideology = paternal_autocrat_subtype
	}
	promote_character = {
		character = GXC_assorted_leaders
		ideology = national_populist_subtype
	}
}
```


---

<a id="gxc_edc_mechanic_effect"></a>
## GXC_EDC_mechanic_effect — `GXC_EDC_mechanic_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:871–895`

**Incoming references (5)**

- [GXC_EDC_small_effect](GXC_effects.md#gxc_edc_small_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:902` — `GXC_EDC_mechanic_effect = yes`
- [GXC_EDC_medium_effect](GXC_effects.md#gxc_edc_medium_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:909` — `GXC_EDC_mechanic_effect = yes`
- [GXC_EDC_large_effect](GXC_effects.md#gxc_edc_large_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:916` — `GXC_EDC_mechanic_effect = yes`
- [GXC_EDC_mega_effect](GXC_effects.md#gxc_edc_mega_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:923` — `GXC_EDC_mechanic_effect = yes`
- [GXC_EDC_giga_effect](GXC_effects.md#gxc_edc_giga_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:930` — `GXC_EDC_mechanic_effect = yes`

**Outgoing indexed references:** [GXC.midgame.460](GXC_events_midgame.md#gxcmidgame460), [GXC.midgame.461](GXC_events_midgame.md#gxcmidgame461), [GXC_EDC_level_one_trigger](GXC_triggers.md#gxc_edc_level_one_trigger), [GXC_EDC_level_two_trigger](GXC_triggers.md#gxc_edc_level_two_trigger), [GXC_is_phase_3_trigger](GXC_triggers.md#gxc_is_phase_3_trigger), [GXC_is_phase_4_trigger](GXC_triggers.md#gxc_is_phase_4_trigger), [GXC_is_phase_5_trigger](GXC_triggers.md#gxc_is_phase_5_trigger)

**Original script (complete definition)**

```text
GXC_EDC_mechanic_effect = {
	if = {
		limit = {
			OR = {
				GXC_is_phase_3_trigger = yes
				GXC_is_phase_4_trigger = yes
				GXC_is_phase_5_trigger = yes
			}
		}
		if = {
			limit = {
				NOT = { has_country_flag = GXC_EDC_event_one_flag }
				GXC_EDC_level_one_trigger = yes
			}
			hidden_effect = { country_event = { id = GXC.midgame.460 days = 3 } }
		}
		else_if = {
			limit = {
				NOT = { has_country_flag = GXC_EDC_event_two_flag }
				GXC_EDC_level_two_trigger = yes
			}
			hidden_effect = { country_event = { id = GXC.midgame.461 days = 3 } }
		}
	}
}
```


---

<a id="gxc_edc_small_effect"></a>
## GXC_EDC_small_effect — `GXC_EDC_small_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:897–903`

**Incoming references (45)**

- external · `events/01 China events.txt:10751` — `GXC_EDC_small_effect = yes`
- [GXC.earlygame.001](GXC_events_earlygame.md#gxcearlygame001) · `events/GXC events (Liangguang).txt:2454` — `GXC_EDC_small_effect = yes`
- [GXC.earlygame.012](GXC_events_earlygame.md#gxcearlygame012) · `events/GXC events (Liangguang).txt:2810` — `GXC_EDC_small_effect = yes`
- [GXC.earlygame.221](GXC_events_earlygame.md#gxcearlygame221) · `events/GXC events (Liangguang).txt:5070` — `GXC_EDC_small_effect = yes`
- [GXC.earlygame.223](GXC_events_earlygame.md#gxcearlygame223) · `events/GXC events (Liangguang).txt:5264` — `GXC_EDC_small_effect = yes`
- [GXC.earlygame.241](GXC_events_earlygame.md#gxcearlygame241) · `events/GXC events (Liangguang).txt:5432` — `GXC_EDC_small_effect = yes`
- [GXC.earlygame.250](GXC_events_earlygame.md#gxcearlygame250) · `events/GXC events (Liangguang).txt:5549` — `GXC_EDC_small_effect = yes`
- [GXC.earlygame.275](GXC_events_earlygame.md#gxcearlygame275) · `events/GXC events (Liangguang).txt:5837` — `GXC_EDC_small_effect = yes`
- [GXC.earlygame.290](GXC_events_earlygame.md#gxcearlygame290) · `events/GXC events (Liangguang).txt:5895` — `GXC_EDC_small_effect = yes`
- [GXC.midgame.401](GXC_events_midgame.md#gxcmidgame401) · `events/GXC events (Liangguang).txt:9877` — `GXC_EDC_small_effect = yes`
- [GXC.midgame.402](GXC_events_midgame.md#gxcmidgame402) · `events/GXC events (Liangguang).txt:9903` — `GXC_EDC_small_effect = yes`
- [GXC.midgame.403](GXC_events_midgame.md#gxcmidgame403) · `events/GXC events (Liangguang).txt:9927` — `GXC_EDC_small_effect = yes`
- [GXC.midgame.404](GXC_events_midgame.md#gxcmidgame404) · `events/GXC events (Liangguang).txt:9952` — `GXC_EDC_small_effect = yes`
- [GXC.midgame.405](GXC_events_midgame.md#gxcmidgame405) · `events/GXC events (Liangguang).txt:9978` — `GXC_EDC_small_effect = yes`
- [GXC.midgame.467](GXC_events_midgame.md#gxcmidgame467) · `events/GXC events (Liangguang).txt:10988` — `GXC_EDC_small_effect = yes`
- [GXC.midgame.500](GXC_events_midgame.md#gxcmidgame500) · `events/GXC events (Liangguang).txt:11362` — `GXC_EDC_small_effect = yes`
- [GXC.midgame.511](GXC_events_midgame.md#gxcmidgame511) · `events/GXC events (Liangguang).txt:11912` — `GXC_EDC_small_effect = yes`
- [GXC.midgame.523](GXC_events_midgame.md#gxcmidgame523) · `events/GXC events (Liangguang).txt:12178` — `GXC_EDC_small_effect = yes`
- [GXC.midgame.530](GXC_events_midgame.md#gxcmidgame530) · `events/GXC events (Liangguang).txt:12325` — `GXC_EDC_small_effect = yes`
- [GXC.lategame.251](GXC_events_lategame.md#gxclategame251) · `events/GXC events (Liangguang).txt:17346` — `GXC_EDC_small_effect = yes`
- [GXC.lategame.252](GXC_events_lategame.md#gxclategame252) · `events/GXC events (Liangguang).txt:17407` — `GXC_EDC_small_effect = yes`
- [GXC.lategame.253](GXC_events_lategame.md#gxclategame253) · `events/GXC events (Liangguang).txt:17446` — `GXC_EDC_small_effect = yes`
- [GXC.lategame.534](GXC_events_lategame.md#gxclategame534) · `events/GXC events (Liangguang).txt:19806` — `GXC_EDC_small_effect = yes`
- [GXC.endgame.103](GXC_events_endgame.md#gxcendgame103) · `events/GXC events (Liangguang).txt:23937` — `GXC_EDC_small_effect = yes`
- [GXC.endgame.103](GXC_events_endgame.md#gxcendgame103) · `events/GXC events (Liangguang).txt:23947` — `GXC_EDC_small_effect = yes`
- [GXC.endgame.107](GXC_events_endgame.md#gxcendgame107) · `events/GXC events (Liangguang).txt:24065` — `GXC_EDC_small_effect = yes`
- [GXC.endgame.111](GXC_events_endgame.md#gxcendgame111) · `events/GXC events (Liangguang).txt:24261` — `GXC_EDC_small_effect = yes`
- [GXC.endgame.123](GXC_events_endgame.md#gxcendgame123) · `events/GXC events (Liangguang).txt:24440` — `GXC_EDC_small_effect = yes`
- [GXC.endgame.124](GXC_events_endgame.md#gxcendgame124) · `events/GXC events (Liangguang).txt:24461` — `GXC_EDC_small_effect = yes`
- [GXC.endgame.140](GXC_events_endgame.md#gxcendgame140) · `events/GXC events (Liangguang).txt:24512` — `GXC_EDC_small_effect = yes`
- [GXC.endgame.142](GXC_events_endgame.md#gxcendgame142) · `events/GXC events (Liangguang).txt:24552` — `GXC_EDC_small_effect = yes`
- external · `common/characters/YUN characters.txt:1177` — `hidden_effect = { GXC_EDC_small_effect = yes }`
- external · `common/characters/YUN characters.txt:1302` — `hidden_effect = { GXC_EDC_small_effect = yes }`
- external · `common/characters/YUN characters.txt:1345` — `hidden_effect = { GXC_EDC_small_effect = yes }`
- external · `common/characters/YUN characters.txt:1389` — `hidden_effect = { GXC_EDC_small_effect = yes }`
- Remaining 10 in `references.jsonl`.

**Outgoing indexed references:** [GXC_EDC_mechanic_effect](GXC_effects.md#gxc_edc_mechanic_effect)

**Original script (complete definition)**

```text
GXC_EDC_small_effect = {
	add_popularity = {
		ideology = authoritarian_democrat
		popularity = constant:party_pop.gain.small
	}
	GXC_EDC_mechanic_effect = yes
}
```


---

<a id="gxc_edc_medium_effect"></a>
## GXC_EDC_medium_effect — `GXC_EDC_medium_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:904–910`

**Incoming references (65)**

- [GXC.earlygame.003](GXC_events_earlygame.md#gxcearlygame003) · `events/GXC events (Liangguang).txt:2564` — `GXC_EDC_medium_effect = yes`
- [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) · `events/GXC events (Liangguang).txt:2725` — `GXC_EDC_medium_effect = yes`
- [GXC.earlygame.042](GXC_events_earlygame.md#gxcearlygame042) · `events/GXC events (Liangguang).txt:3397` — `GXC_EDC_medium_effect = yes`
- [GXC.earlygame.052](GXC_events_earlygame.md#gxcearlygame052) · `events/GXC events (Liangguang).txt:3809` — `GXC_EDC_medium_effect = yes`
- [GXC.earlygame.053](GXC_events_earlygame.md#gxcearlygame053) · `events/GXC events (Liangguang).txt:3870` — `GXC_EDC_medium_effect = yes`
- [GXC.earlygame.054](GXC_events_earlygame.md#gxcearlygame054) · `events/GXC events (Liangguang).txt:3922` — `GXC_EDC_medium_effect = yes`
- [GXC.earlygame.070](GXC_events_earlygame.md#gxcearlygame070) · `events/GXC events (Liangguang).txt:3984` — `GXC_EDC_medium_effect = yes`
- [GXC.earlygame.071](GXC_events_earlygame.md#gxcearlygame071) · `events/GXC events (Liangguang).txt:4093` — `GXC_EDC_medium_effect = yes`
- [GXC.earlygame.073](GXC_events_earlygame.md#gxcearlygame073) · `events/GXC events (Liangguang).txt:4152` — `GXC_EDC_medium_effect = yes`
- [GXC.earlygame.074](GXC_events_earlygame.md#gxcearlygame074) · `events/GXC events (Liangguang).txt:4175` — `GXC_EDC_medium_effect = yes`
- [GXC.earlygame.203](GXC_events_earlygame.md#gxcearlygame203) · `events/GXC events (Liangguang).txt:5002` — `GXC_EDC_medium_effect = yes`
- [GXC.earlygame.222](GXC_events_earlygame.md#gxcearlygame222) · `events/GXC events (Liangguang).txt:5156` — `GXC_EDC_medium_effect = yes`
- [GXC.earlygame.251](GXC_events_earlygame.md#gxcearlygame251) · `events/GXC events (Liangguang).txt:5619` — `GXC_EDC_medium_effect = yes`
- [GXC.earlygame.273](GXC_events_earlygame.md#gxcearlygame273) · `events/GXC events (Liangguang).txt:5776` — `GXC_EDC_medium_effect = yes`
- [GXC.earlygame.292](GXC_events_earlygame.md#gxcearlygame292) · `events/GXC events (Liangguang).txt:5969` — `GXC_EDC_medium_effect = yes`
- [GXC.earlygame.403](GXC_events_earlygame.md#gxcearlygame403) · `events/GXC events (Liangguang).txt:6605` — `GXC_EDC_medium_effect = yes`
- [GXC.earlygame.430](GXC_events_earlygame.md#gxcearlygame430) · `events/GXC events (Liangguang).txt:6729` — `GXC_EDC_medium_effect = yes`
- [GXC.midgame.432](GXC_events_midgame.md#gxcmidgame432) · `events/GXC events (Liangguang).txt:10368` — `GXC_EDC_medium_effect = yes`
- [GXC.midgame.433](GXC_events_midgame.md#gxcmidgame433) · `events/GXC events (Liangguang).txt:10400` — `GXC_EDC_medium_effect = yes`
- [GXC.midgame.434](GXC_events_midgame.md#gxcmidgame434) · `events/GXC events (Liangguang).txt:10447` — `GXC_EDC_medium_effect = yes`
- [GXC.midgame.438](GXC_events_midgame.md#gxcmidgame438) · `events/GXC events (Liangguang).txt:10625` — `GXC_EDC_medium_effect = yes`
- [GXC.midgame.460](GXC_events_midgame.md#gxcmidgame460) · `events/GXC events (Liangguang).txt:10736` — `GXC_EDC_medium_effect = yes`
- [GXC.midgame.4610](GXC_events_midgame.md#gxcmidgame4610) · `events/GXC events (Liangguang).txt:10789` — `GXC_EDC_medium_effect = yes`
- [GXC.midgame.468](GXC_events_midgame.md#gxcmidgame468) · `events/GXC events (Liangguang).txt:11030` — `GXC_EDC_medium_effect = yes`
- [GXC.midgame.469](GXC_events_midgame.md#gxcmidgame469) · `events/GXC events (Liangguang).txt:11062` — `GXC_EDC_medium_effect = yes`
- [GXC.midgame.521](GXC_events_midgame.md#gxcmidgame521) · `events/GXC events (Liangguang).txt:12083` — `GXC_EDC_medium_effect = yes`
- [GXC.midgame.531](GXC_events_midgame.md#gxcmidgame531) · `events/GXC events (Liangguang).txt:12346` — `GXC_EDC_medium_effect = yes`
- [GXC.midgame.532](GXC_events_midgame.md#gxcmidgame532) · `events/GXC events (Liangguang).txt:12384` — `GXC_EDC_medium_effect = yes`
- [GXC.lategame.053](GXC_events_lategame.md#gxclategame053) · `events/GXC events (Liangguang).txt:17198` — `GXC_EDC_medium_effect = yes`
- [GXC.lategame.250](GXC_events_lategame.md#gxclategame250) · `events/GXC events (Liangguang).txt:17301` — `GXC_EDC_medium_effect = yes`
- [GXC.lategame.401](GXC_events_lategame.md#gxclategame401) · `events/GXC events (Liangguang).txt:17514` — `GXC_EDC_medium_effect = yes`
- [GXC.lategame.403](GXC_events_lategame.md#gxclategame403) · `events/GXC events (Liangguang).txt:17569` — `GXC_EDC_medium_effect = yes`
- [GXC.lategame.405](GXC_events_lategame.md#gxclategame405) · `events/GXC events (Liangguang).txt:17633` — `GXC_EDC_medium_effect = yes`
- [GXC.lategame.432](GXC_events_lategame.md#gxclategame432) · `events/GXC events (Liangguang).txt:17719` — `GXC_EDC_medium_effect = yes`
- [GXC.lategame.433](GXC_events_lategame.md#gxclategame433) · `events/GXC events (Liangguang).txt:17738` — `GXC_EDC_medium_effect = yes`
- Remaining 30 in `references.jsonl`.

**Outgoing indexed references:** [GXC_EDC_mechanic_effect](GXC_effects.md#gxc_edc_mechanic_effect)

**Original script (complete definition)**

```text
GXC_EDC_medium_effect = {
	add_popularity = {
		ideology = authoritarian_democrat
		popularity = constant:party_pop.gain.medium
	}
	GXC_EDC_mechanic_effect = yes
}
```


---

<a id="gxc_edc_large_effect"></a>
## GXC_EDC_large_effect — `GXC_EDC_large_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:911–917`

**Incoming references (23)**

- [GXC.earlygame.271](GXC_events_earlygame.md#gxcearlygame271) · `events/GXC events (Liangguang).txt:5718` — `GXC_EDC_large_effect = yes`
- [GXC.midgame.400](GXC_events_midgame.md#gxcmidgame400) · `events/GXC events (Liangguang).txt:9782` — `GXC_EDC_large_effect = yes`
- [GXC.midgame.430](GXC_events_midgame.md#gxcmidgame430) · `events/GXC events (Liangguang).txt:10260` — `GXC_EDC_large_effect = yes`
- [GXC.midgame.431](GXC_events_midgame.md#gxcmidgame431) · `events/GXC events (Liangguang).txt:10311` — `GXC_EDC_large_effect = yes`
- [GXC.midgame.435](GXC_events_midgame.md#gxcmidgame435) · `events/GXC events (Liangguang).txt:10487` — `GXC_EDC_large_effect = yes`
- [GXC.midgame.437](GXC_events_midgame.md#gxcmidgame437) · `events/GXC events (Liangguang).txt:10578` — `GXC_EDC_large_effect = yes`
- [GXC.midgame.439](GXC_events_midgame.md#gxcmidgame439) · `events/GXC events (Liangguang).txt:10666` — `GXC_EDC_large_effect = yes`
- [GXC.midgame.500](GXC_events_midgame.md#gxcmidgame500) · `events/GXC events (Liangguang).txt:11354` — `GXC_EDC_large_effect = yes`
- [GXC.midgame.511](GXC_events_midgame.md#gxcmidgame511) · `events/GXC events (Liangguang).txt:11903` — `GXC_EDC_large_effect = yes`
- [GXC.lategame.400](GXC_events_lategame.md#gxclategame400) · `events/GXC events (Liangguang).txt:17478` — `GXC_EDC_large_effect = yes`
- [GXC.lategame.404](GXC_events_lategame.md#gxclategame404) · `events/GXC events (Liangguang).txt:17599` — `GXC_EDC_large_effect = yes`
- [GXC.lategame.430](GXC_events_lategame.md#gxclategame430) · `events/GXC events (Liangguang).txt:17660` — `GXC_EDC_large_effect = yes`
- [GXC.lategame.431](GXC_events_lategame.md#gxclategame431) · `events/GXC events (Liangguang).txt:17686` — `GXC_EDC_large_effect = yes`
- [GXC.lategame.436](GXC_events_lategame.md#gxclategame436) · `events/GXC events (Liangguang).txt:18021` — `GXC_EDC_large_effect = yes`
- [GXC.lategame.531](GXC_events_lategame.md#gxclategame531) · `events/GXC events (Liangguang).txt:19723` — `GXC_EDC_large_effect = yes`
- [GXC.endgame.006](GXC_events_endgame.md#gxcendgame006) · `events/GXC events (Liangguang).txt:23276` — `GXC_EDC_large_effect = yes`
- [GXC.endgame.022](GXC_events_endgame.md#gxcendgame022) · `events/GXC events (Liangguang).txt:23405` — `GXC_EDC_large_effect = yes`
- [GXC.endgame.026](GXC_events_endgame.md#gxcendgame026) · `events/GXC events (Liangguang).txt:23493` — `GXC_EDC_large_effect = yes`
- [GXC.endgame.103](GXC_events_endgame.md#gxcendgame103) · `events/GXC events (Liangguang).txt:23956` — `GXC_EDC_large_effect = yes`
- [GXC_legacy_of_whampoa](GXC_focus_military.md#gxc_legacy_of_whampoa) · `common/national_focus/GXC focus (Liangguang).txt:1690` — `GXC_EDC_large_effect = yes`
- [GXC_secure_hu_hanmins_return](GXC_focus_politics.md#gxc_secure_hu_hanmins_return) · `common/national_focus/GXC focus (Liangguang).txt:6452` — `GXC_EDC_large_effect = yes`
- [GXC_enacting_pingminhua](GXC_focus_later.md#gxc_enacting_pingminhua) · `common/national_focus/GXC focus (Liangguang).txt:20953` — `GXC_EDC_large_effect = yes`
- [GXC_promise_a_thorough_tutelage](GXC_focus_later.md#gxc_promise_a_thorough_tutelage) · `common/national_focus/GXC focus (Liangguang).txt:21017` — `GXC_EDC_large_effect = yes`

**Outgoing indexed references:** [GXC_EDC_mechanic_effect](GXC_effects.md#gxc_edc_mechanic_effect)

**Original script (complete definition)**

```text
GXC_EDC_large_effect = {
	add_popularity = {
		ideology = authoritarian_democrat
		popularity = constant:party_pop.gain.large
	}
	GXC_EDC_mechanic_effect = yes
}
```


---

<a id="gxc_edc_mega_effect"></a>
## GXC_EDC_mega_effect — `GXC_EDC_mega_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:918–924`

**Incoming references (4)**

- [GXC.midgame.440](GXC_events_midgame.md#gxcmidgame440) · `events/GXC events (Liangguang).txt:10702` — `GXC_EDC_mega_effect = yes`
- [GXC.lategame.441](GXC_events_lategame.md#gxclategame441) · `events/GXC events (Liangguang).txt:18184` — `GXC_EDC_mega_effect = yes`
- [GXC.endgame.004](GXC_events_endgame.md#gxcendgame004) · `events/GXC events (Liangguang).txt:23178` — `GXC_EDC_mega_effect = yes`
- [GXC.endgame.005](GXC_events_endgame.md#gxcendgame005) · `events/GXC events (Liangguang).txt:23241` — `GXC_EDC_mega_effect = yes`

**Outgoing indexed references:** [GXC_EDC_mechanic_effect](GXC_effects.md#gxc_edc_mechanic_effect)

**Original script (complete definition)**

```text
GXC_EDC_mega_effect = {
	add_popularity = {
		ideology = authoritarian_democrat
		popularity = constant:party_pop.gain.mega
	}
	GXC_EDC_mechanic_effect = yes
}
```


---

<a id="gxc_edc_giga_effect"></a>
## GXC_EDC_giga_effect — `GXC_EDC_giga_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:925–931`

**Incoming references (0)**


**Outgoing indexed references:** [GXC_EDC_mechanic_effect](GXC_effects.md#gxc_edc_mechanic_effect)

**Original script (complete definition)**

```text
GXC_EDC_giga_effect = {
	add_popularity = {
		ideology = authoritarian_democrat
		popularity = constant:party_pop.gain.giga
	}
	GXC_EDC_mechanic_effect = yes
}
```


---

<a id="gxc_ngd_mechanic_effect"></a>
## GXC_NGD_mechanic_effect — `GXC_NGD_mechanic_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:934–958`

**Incoming references (5)**

- [GXC_NGD_small_effect](GXC_effects.md#gxc_ngd_small_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:965` — `GXC_NGD_mechanic_effect = yes`
- [GXC_NGD_medium_effect](GXC_effects.md#gxc_ngd_medium_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:972` — `GXC_NGD_mechanic_effect = yes`
- [GXC_NGD_large_effect](GXC_effects.md#gxc_ngd_large_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:979` — `GXC_NGD_mechanic_effect = yes`
- [GXC_NGD_mega_effect](GXC_effects.md#gxc_ngd_mega_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:986` — `GXC_NGD_mechanic_effect = yes`
- [GXC_NGD_giga_effect](GXC_effects.md#gxc_ngd_giga_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:993` — `GXC_NGD_mechanic_effect = yes`

**Outgoing indexed references:** [GXC.midgame.462](GXC_events_midgame.md#gxcmidgame462), [GXC.midgame.463](GXC_events_midgame.md#gxcmidgame463), [GXC_NGD_level_one_trigger](GXC_triggers.md#gxc_ngd_level_one_trigger), [GXC_NGD_level_two_trigger](GXC_triggers.md#gxc_ngd_level_two_trigger), [GXC_is_phase_3_trigger](GXC_triggers.md#gxc_is_phase_3_trigger), [GXC_is_phase_4_trigger](GXC_triggers.md#gxc_is_phase_4_trigger), [GXC_is_phase_5_trigger](GXC_triggers.md#gxc_is_phase_5_trigger)

**Original script (complete definition)**

```text
GXC_NGD_mechanic_effect = {
	if = {
		limit = {
			OR = {
				GXC_is_phase_3_trigger = yes
				GXC_is_phase_4_trigger = yes
				GXC_is_phase_5_trigger = yes
			}
		}
		if = {
			limit = {
				NOT = { has_country_flag = GXC_NGD_event_one_flag }
				GXC_NGD_level_one_trigger = yes
			}
			hidden_effect = { country_event = { id = GXC.midgame.462 days = 3 } }
		}
		else_if = {
			limit = {
				NOT = { has_country_flag = GXC_NGD_event_two_flag }
				GXC_NGD_level_two_trigger = yes
			}
			hidden_effect = { country_event = { id = GXC.midgame.463 days = 3 } }
		}
	}
}
```


---

<a id="gxc_ngd_small_effect"></a>
## GXC_NGD_small_effect — `GXC_NGD_small_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:960–966`

**Incoming references (24)**

- [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) · `events/GXC events (Liangguang).txt:2639` — `GXC_NGD_small_effect = yes`
- [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) · `events/GXC events (Liangguang).txt:2685` — `GXC_NGD_small_effect = yes`
- [GXC.midgame.404](GXC_events_midgame.md#gxcmidgame404) · `events/GXC events (Liangguang).txt:9959` — `GXC_NGD_small_effect = yes`
- [GXC.midgame.405](GXC_events_midgame.md#gxcmidgame405) · `events/GXC events (Liangguang).txt:9986` — `GXC_NGD_small_effect = yes`
- [GXC.midgame.465](GXC_events_midgame.md#gxcmidgame465) · `events/GXC events (Liangguang).txt:10928` — `GXC_NGD_small_effect = yes`
- [GXC.midgame.466](GXC_events_midgame.md#gxcmidgame466) · `events/GXC events (Liangguang).txt:10962` — `GXC_NGD_small_effect = yes`
- [GXC.midgame.467](GXC_events_midgame.md#gxcmidgame467) · `events/GXC events (Liangguang).txt:10997` — `GXC_NGD_small_effect = yes`
- [GXC.midgame.504](GXC_events_midgame.md#gxcmidgame504) · `events/GXC events (Liangguang).txt:11543` — `GXC_NGD_small_effect = yes`
- [GXC.midgame.505](GXC_events_midgame.md#gxcmidgame505) · `events/GXC events (Liangguang).txt:11581` — `GXC_NGD_small_effect = yes`
- [GXC.midgame.591](GXC_events_midgame.md#gxcmidgame591) · `events/GXC events (Liangguang).txt:14537` — `GXC_NGD_small_effect = yes`
- [GXC.midgame.591](GXC_events_midgame.md#gxcmidgame591) · `events/GXC events (Liangguang).txt:14554` — `GXC_NGD_small_effect = yes`
- [GXC.lategame.053](GXC_events_lategame.md#gxclategame053) · `events/GXC events (Liangguang).txt:17215` — `GXC_NGD_small_effect = yes`
- [GXC.lategame.252](GXC_events_lategame.md#gxclategame252) · `events/GXC events (Liangguang).txt:17406` — `GXC_NGD_small_effect = yes`
- [GXC.lategame.253](GXC_events_lategame.md#gxclategame253) · `events/GXC events (Liangguang).txt:17447` — `GXC_NGD_small_effect = yes`
- [GXC.lategame.464](GXC_events_lategame.md#gxclategame464) · `events/GXC events (Liangguang).txt:18658` — `GXC_NGD_small_effect = yes`
- [GXC.lategame.466](GXC_events_lategame.md#gxclategame466) · `events/GXC events (Liangguang).txt:18706` — `GXC_NGD_small_effect = yes`
- [GXC.lategame.502](GXC_events_lategame.md#gxclategame502) · `events/GXC events (Liangguang).txt:18803` — `GXC_NGD_small_effect = yes`
- external · `common/characters/YUN characters.txt:2024` — `hidden_effect = { GXC_NGD_small_effect = yes }`
- external · `common/characters/GXC characters.txt:335` — `hidden_effect = { GXC_NGD_small_effect = yes }`
- external · `common/characters/GXC characters.txt:401` — `hidden_effect = { GXC_NGD_small_effect = yes }`
- external · `common/characters/GXC characters.txt:435` — `hidden_effect = { GXC_NGD_small_effect = yes }`
- external · `common/characters/GXC characters.txt:468` — `hidden_effect = { GXC_NGD_small_effect = yes }`
- [GXC_suppress_socialist_insurgents](GXC_decisions.md#gxc_suppress_socialist_insurgents) · `common/decisions/GXC decisions (Liangguang).txt:1851` — `GXC_NGD_small_effect = yes`
- [GXC_reactionary_dissent](GXC_focus_politics.md#gxc_reactionary_dissent) · `common/national_focus/GXC focus (Liangguang).txt:8274` — `GXC_NGD_small_effect = yes`

**Outgoing indexed references:** [GXC_NGD_mechanic_effect](GXC_effects.md#gxc_ngd_mechanic_effect)

**Original script (complete definition)**

```text
GXC_NGD_small_effect = {
	add_popularity = {
		ideology = authoritarian_democrat
		popularity = constant:party_pop.gain.small
	}
	GXC_NGD_mechanic_effect = yes
}
```


---

<a id="gxc_ngd_medium_effect"></a>
## GXC_NGD_medium_effect — `GXC_NGD_medium_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:967–973`

**Incoming references (40)**

- [GXC.earlygame.012](GXC_events_earlygame.md#gxcearlygame012) · `events/GXC events (Liangguang).txt:2778` — `GXC_NGD_medium_effect = yes`
- [GXC.earlygame.073](GXC_events_earlygame.md#gxcearlygame073) · `events/GXC events (Liangguang).txt:4159` — `GXC_NGD_medium_effect = yes`
- [GXC.earlygame.201](GXC_events_earlygame.md#gxcearlygame201) · `events/GXC events (Liangguang).txt:4824` — `GXC_NGD_medium_effect = yes`
- [GXC.earlygame.202](GXC_events_earlygame.md#gxcearlygame202) · `events/GXC events (Liangguang).txt:4918` — `GXC_NGD_medium_effect = yes`
- [GXC.earlygame.223](GXC_events_earlygame.md#gxcearlygame223) · `events/GXC events (Liangguang).txt:5230` — `GXC_NGD_medium_effect = yes`
- [GXC.earlygame.224](GXC_events_earlygame.md#gxcearlygame224) · `events/GXC events (Liangguang).txt:5357` — `GXC_NGD_medium_effect = yes`
- [GXC.earlygame.241](GXC_events_earlygame.md#gxcearlygame241) · `events/GXC events (Liangguang).txt:5406` — `GXC_NGD_medium_effect = yes`
- [GXC.earlygame.250](GXC_events_earlygame.md#gxcearlygame250) · `events/GXC events (Liangguang).txt:5558` — `GXC_NGD_medium_effect = yes`
- [GXC.earlygame.251](GXC_events_earlygame.md#gxcearlygame251) · `events/GXC events (Liangguang).txt:5629` — `GXC_NGD_medium_effect = yes`
- [GXC.earlygame.290](GXC_events_earlygame.md#gxcearlygame290) · `events/GXC events (Liangguang).txt:5880` — `GXC_NGD_medium_effect = yes`
- [GXC.earlygame.403](GXC_events_earlygame.md#gxcearlygame403) · `events/GXC events (Liangguang).txt:6599` — `GXC_NGD_medium_effect = yes`
- [GXC.earlygame.405](GXC_events_earlygame.md#gxcearlygame405) · `events/GXC events (Liangguang).txt:6695` — `GXC_NGD_medium_effect = yes`
- [GXC.midgame.431](GXC_events_midgame.md#gxcmidgame431) · `events/GXC events (Liangguang).txt:10329` — `GXC_NGD_medium_effect = yes`
- [GXC.midgame.438](GXC_events_midgame.md#gxcmidgame438) · `events/GXC events (Liangguang).txt:10617` — `GXC_NGD_medium_effect = yes`
- [GXC.midgame.462](GXC_events_midgame.md#gxcmidgame462) · `events/GXC events (Liangguang).txt:10821` — `GXC_NGD_medium_effect = yes`
- [GXC.midgame.463](GXC_events_midgame.md#gxcmidgame463) · `events/GXC events (Liangguang).txt:10855` — `GXC_NGD_medium_effect = yes`
- [GXC.midgame.464](GXC_events_midgame.md#gxcmidgame464) · `events/GXC events (Liangguang).txt:10894` — `GXC_NGD_medium_effect = yes`
- [GXC.midgame.505](GXC_events_midgame.md#gxcmidgame505) · `events/GXC events (Liangguang).txt:11573` — `GXC_NGD_medium_effect = yes`
- [GXC.midgame.592](GXC_events_midgame.md#gxcmidgame592) · `events/GXC events (Liangguang).txt:14581` — `GXC_NGD_medium_effect = yes`
- [GXC.midgame.593](GXC_events_midgame.md#gxcmidgame593) · `events/GXC events (Liangguang).txt:14673` — `GXC_NGD_medium_effect = yes`
- [GXC.midgame.594](GXC_events_midgame.md#gxcmidgame594) · `events/GXC events (Liangguang).txt:14702` — `GXC_NGD_medium_effect = yes`
- [GXC.lategame.002](GXC_events_lategame.md#gxclategame002) · `events/GXC events (Liangguang).txt:16811` — `GXC_NGD_medium_effect = yes`
- [GXC.lategame.251](GXC_events_lategame.md#gxclategame251) · `events/GXC events (Liangguang).txt:17345` — `GXC_NGD_medium_effect = yes`
- [GXC.lategame.402](GXC_events_lategame.md#gxclategame402) · `events/GXC events (Liangguang).txt:17533` — `GXC_NGD_medium_effect = yes`
- [GXC.lategame.465](GXC_events_lategame.md#gxclategame465) · `events/GXC events (Liangguang).txt:18687` — `GXC_NGD_medium_effect = yes`
- [GXC.lategame.500](GXC_events_lategame.md#gxclategame500) · `events/GXC events (Liangguang).txt:18741` — `GXC_NGD_medium_effect = yes`
- [GXC.lategame.509](GXC_events_lategame.md#gxclategame509) · `events/GXC events (Liangguang).txt:19173` — `GXC_NGD_medium_effect = yes`
- [GXC.lategame.531](GXC_events_lategame.md#gxclategame531) · `events/GXC events (Liangguang).txt:19710` — `GXC_NGD_medium_effect = yes`
- [GXC.lategame.532](GXC_events_lategame.md#gxclategame532) · `events/GXC events (Liangguang).txt:19738` — `GXC_NGD_medium_effect = yes`
- [GXC.lategame.533](GXC_events_lategame.md#gxclategame533) · `events/GXC events (Liangguang).txt:19770` — `GXC_NGD_medium_effect = yes`
- [GXC.endgame.004](GXC_events_endgame.md#gxcendgame004) · `events/GXC events (Liangguang).txt:23161` — `GXC_NGD_medium_effect = yes`
- [GXC.endgame.005](GXC_events_endgame.md#gxcendgame005) · `events/GXC events (Liangguang).txt:23224` — `GXC_NGD_medium_effect = yes`
- external · `common/characters/YUN characters.txt:2062` — `hidden_effect = { GXC_NGD_medium_effect = yes }`
- external · `common/characters/GXC characters.txt:368` — `hidden_effect = { GXC_NGD_medium_effect = yes }`
- [RKT_foster_regionalist_tendencies_decision](GXC_decisions.md#rkt_foster_regionalist_tendencies_decision) · `common/decisions/GXC decisions (Liangguang).txt:984` — `GXC_NGD_medium_effect = yes`
- Remaining 5 in `references.jsonl`.

**Outgoing indexed references:** [GXC_NGD_mechanic_effect](GXC_effects.md#gxc_ngd_mechanic_effect)

**Original script (complete definition)**

```text
GXC_NGD_medium_effect = {
	add_popularity = {
		ideology = authoritarian_democrat
		popularity = constant:party_pop.gain.medium
	}
	GXC_NGD_mechanic_effect = yes
}
```


---

<a id="gxc_ngd_large_effect"></a>
## GXC_NGD_large_effect — `GXC_NGD_large_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:974–980`

**Incoming references (21)**

- [GXC.earlygame.090](GXC_events_earlygame.md#gxcearlygame090) · `events/GXC events (Liangguang).txt:4237` — `GXC_NGD_large_effect = yes`
- [GXC.earlygame.242](GXC_events_earlygame.md#gxcearlygame242) · `events/GXC events (Liangguang).txt:5483` — `GXC_NGD_large_effect = yes`
- [GXC.earlygame.270](GXC_events_earlygame.md#gxcearlygame270) · `events/GXC events (Liangguang).txt:5678` — `GXC_NGD_large_effect = yes`
- [GXC.earlygame.272](GXC_events_earlygame.md#gxcearlygame272) · `events/GXC events (Liangguang).txt:5740` — `GXC_NGD_large_effect = yes`
- [GXC.earlygame.292](GXC_events_earlygame.md#gxcearlygame292) · `events/GXC events (Liangguang).txt:5975` — `GXC_NGD_large_effect = yes`
- [GXC.earlygame.402](GXC_events_earlygame.md#gxcearlygame402) · `events/GXC events (Liangguang).txt:6545` — `GXC_NGD_large_effect = yes`
- [GXC.earlygame.404](GXC_events_earlygame.md#gxcearlygame404) · `events/GXC events (Liangguang).txt:6642` — `GXC_NGD_large_effect = yes`
- [GXC.midgame.430](GXC_events_midgame.md#gxcmidgame430) · `events/GXC events (Liangguang).txt:10252` — `GXC_NGD_large_effect = yes`
- [GXC.midgame.434](GXC_events_midgame.md#gxcmidgame434) · `events/GXC events (Liangguang).txt:10439` — `GXC_NGD_large_effect = yes`
- [GXC.midgame.436](GXC_events_midgame.md#gxcmidgame436) · `events/GXC events (Liangguang).txt:10532` — `GXC_NGD_large_effect = yes`
- [GXC.midgame.561](GXC_events_midgame.md#gxcmidgame561) · `events/GXC events (Liangguang).txt:13643` — `GXC_NGD_large_effect = yes`
- [GXC.midgame.563](GXC_events_midgame.md#gxcmidgame563) · `events/GXC events (Liangguang).txt:13745` — `GXC_NGD_large_effect = yes`
- [GXC.midgame.590](GXC_events_midgame.md#gxcmidgame590) · `events/GXC events (Liangguang).txt:14469` — `GXC_NGD_large_effect = yes`
- [GXC.midgame.591](GXC_events_midgame.md#gxcmidgame591) · `events/GXC events (Liangguang).txt:14520` — `GXC_NGD_large_effect = yes`
- [GXC.lategame.461](GXC_events_lategame.md#gxclategame461) · `events/GXC events (Liangguang).txt:18561` — `GXC_NGD_large_effect = yes`
- [GXC.lategame.463](GXC_events_lategame.md#gxclategame463) · `events/GXC events (Liangguang).txt:18621` — `GXC_NGD_large_effect = yes`
- [GXC.lategame.503](GXC_events_lategame.md#gxclategame503) · `events/GXC events (Liangguang).txt:18821` — `GXC_NGD_large_effect = yes`
- [GXC.lategame.508](GXC_events_lategame.md#gxclategame508) · `events/GXC events (Liangguang).txt:19122` — `GXC_NGD_large_effect = yes`
- [GXC.endgame.006](GXC_events_endgame.md#gxcendgame006) · `events/GXC events (Liangguang).txt:23273` — `GXC_NGD_large_effect = yes`
- [GXC.endgame.042](GXC_events_endgame.md#gxcendgame042) · `events/GXC events (Liangguang).txt:23610` — `GXC_NGD_large_effect = yes`
- external · `common/characters/GXC characters.txt:292` — `hidden_effect = { GXC_NGD_large_effect = yes }`

**Outgoing indexed references:** [GXC_NGD_mechanic_effect](GXC_effects.md#gxc_ngd_mechanic_effect)

**Original script (complete definition)**

```text
GXC_NGD_large_effect = {
	add_popularity = {
		ideology = authoritarian_democrat
		popularity = constant:party_pop.gain.large
	}
	GXC_NGD_mechanic_effect = yes
}
```


---

<a id="gxc_ngd_mega_effect"></a>
## GXC_NGD_mega_effect — `GXC_NGD_mega_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:981–987`

**Incoming references (7)**

- [GXC.midgame.560](GXC_events_midgame.md#gxcmidgame560) · `events/GXC events (Liangguang).txt:13602` — `GXC_NGD_mega_effect = yes`
- [GXC.lategame.512](GXC_events_lategame.md#gxclategame512) · `events/GXC events (Liangguang).txt:19252` — `GXC_NGD_mega_effect = yes`
- [GXC.lategame.514](GXC_events_lategame.md#gxclategame514) · `events/GXC events (Liangguang).txt:19324` — `GXC_NGD_mega_effect = yes`
- [GXC.lategame.592](GXC_events_lategame.md#gxclategame592) · `events/GXC events (Liangguang).txt:20399` — `GXC_NGD_mega_effect = yes`
- [GXC.endgame.004](GXC_events_endgame.md#gxcendgame004) · `events/GXC events (Liangguang).txt:23175` — `GXC_NGD_mega_effect = yes`
- [GXC.endgame.005](GXC_events_endgame.md#gxcendgame005) · `events/GXC events (Liangguang).txt:23238` — `GXC_NGD_mega_effect = yes`
- [GXC_cradle_of_the_national_revolution](GXC_focus_politics.md#gxc_cradle_of_the_national_revolution) · `common/national_focus/GXC focus (Liangguang).txt:5493` — `GXC_NGD_mega_effect = yes`

**Outgoing indexed references:** [GXC_NGD_mechanic_effect](GXC_effects.md#gxc_ngd_mechanic_effect)

**Original script (complete definition)**

```text
GXC_NGD_mega_effect = {
	add_popularity = {
		ideology = authoritarian_democrat
		popularity = constant:party_pop.gain.mega
	}
	GXC_NGD_mechanic_effect = yes
}
```


---

<a id="gxc_ngd_giga_effect"></a>
## GXC_NGD_giga_effect — `GXC_NGD_giga_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:988–994`

**Incoming references (0)**


**Outgoing indexed references:** [GXC_NGD_mechanic_effect](GXC_effects.md#gxc_ngd_mechanic_effect)

**Original script (complete definition)**

```text
GXC_NGD_giga_effect = {
	add_popularity = {
		ideology = authoritarian_democrat
		popularity = constant:party_pop.gain.giga
	}
	GXC_NGD_mechanic_effect = yes
}
```


---

<a id="gxc_ngx_mechanic_effect"></a>
## GXC_NGX_mechanic_effect — `GXC_NGX_mechanic_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:997–1021`

**Incoming references (5)**

- [GXC_NGX_small_effect](GXC_effects.md#gxc_ngx_small_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1028` — `GXC_NGX_mechanic_effect = yes`
- [GXC_NGX_medium_effect](GXC_effects.md#gxc_ngx_medium_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1035` — `GXC_NGX_mechanic_effect = yes`
- [GXC_NGX_large_effect](GXC_effects.md#gxc_ngx_large_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1042` — `GXC_NGX_mechanic_effect = yes`
- [GXC_NGX_mega_effect](GXC_effects.md#gxc_ngx_mega_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1049` — `GXC_NGX_mechanic_effect = yes`
- [GXC_NGX_giga_effect](GXC_effects.md#gxc_ngx_giga_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1056` — `GXC_NGX_mechanic_effect = yes`

**Outgoing indexed references:** [GXC.midgame.464](GXC_events_midgame.md#gxcmidgame464), [GXC.midgame.465](GXC_events_midgame.md#gxcmidgame465), [GXC_NGX_level_one_trigger](GXC_triggers.md#gxc_ngx_level_one_trigger), [GXC_NGX_level_two_trigger](GXC_triggers.md#gxc_ngx_level_two_trigger), [GXC_is_phase_3_trigger](GXC_triggers.md#gxc_is_phase_3_trigger), [GXC_is_phase_4_trigger](GXC_triggers.md#gxc_is_phase_4_trigger), [GXC_is_phase_5_trigger](GXC_triggers.md#gxc_is_phase_5_trigger)

**Original script (complete definition)**

```text
GXC_NGX_mechanic_effect = {
	if = {
		limit = {
			OR = {
				GXC_is_phase_3_trigger = yes
				GXC_is_phase_4_trigger = yes
				GXC_is_phase_5_trigger = yes
			}
		}
		if = {
			limit = {
				NOT = { has_country_flag = GXC_NGX_event_one_flag }
				GXC_NGX_level_one_trigger = yes
			}
			hidden_effect = { country_event = { id = GXC.midgame.464 days = 3 } }
		}
		else_if = {
			limit = {
				NOT = { has_country_flag = GXC_NGX_event_two_flag }
				GXC_NGX_level_two_trigger = yes
			}
			hidden_effect = { country_event = { id = GXC.midgame.465 days = 3 } }
		}
	}
}
```


---

<a id="gxc_ngx_small_effect"></a>
## GXC_NGX_small_effect — `GXC_NGX_small_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1023–1029`

**Incoming references (39)**

- external · `events/01 China events.txt:10726` — `GXC_NGX_small_effect = yes`
- [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) · `events/GXC events (Liangguang).txt:2638` — `GXC_NGX_small_effect = yes`
- [GXC.earlygame.050](GXC_events_earlygame.md#gxcearlygame050) · `events/GXC events (Liangguang).txt:3733` — `GXC_NGX_small_effect = yes`
- [GXC.earlygame.051](GXC_events_earlygame.md#gxcearlygame051) · `events/GXC events (Liangguang).txt:3781` — `GXC_NGX_small_effect = yes`
- [GXC.earlygame.051](GXC_events_earlygame.md#gxcearlygame051) · `events/GXC events (Liangguang).txt:3786` — `GXC_NGX_small_effect = yes`
- [GXC.earlygame.270](GXC_events_earlygame.md#gxcearlygame270) · `events/GXC events (Liangguang).txt:5660` — `GXC_NGX_small_effect = yes`
- [GXC.earlygame.402](GXC_events_earlygame.md#gxcearlygame402) · `events/GXC events (Liangguang).txt:6544` — `GXC_NGX_small_effect = yes`
- [GXC.midgame.401](GXC_events_midgame.md#gxcmidgame401) · `events/GXC events (Liangguang).txt:9884` — `GXC_NGX_small_effect = yes`
- [GXC.midgame.402](GXC_events_midgame.md#gxcmidgame402) · `events/GXC events (Liangguang).txt:9909` — `GXC_NGX_small_effect = yes`
- [GXC.midgame.403](GXC_events_midgame.md#gxcmidgame403) · `events/GXC events (Liangguang).txt:9934` — `GXC_NGX_small_effect = yes`
- [GXC.midgame.404](GXC_events_midgame.md#gxcmidgame404) · `events/GXC events (Liangguang).txt:9958` — `GXC_NGX_small_effect = yes`
- [GXC.midgame.405](GXC_events_midgame.md#gxcmidgame405) · `events/GXC events (Liangguang).txt:9985` — `GXC_NGX_small_effect = yes`
- [GXC.midgame.460](GXC_events_midgame.md#gxcmidgame460) · `events/GXC events (Liangguang).txt:10743` — `GXC_NGX_small_effect = yes`
- [GXC.midgame.463](GXC_events_midgame.md#gxcmidgame463) · `events/GXC events (Liangguang).txt:10862` — `GXC_NGX_small_effect = yes`
- [GXC.midgame.466](GXC_events_midgame.md#gxcmidgame466) · `events/GXC events (Liangguang).txt:10961` — `GXC_NGX_small_effect = yes`
- [GXC.midgame.502](GXC_events_midgame.md#gxcmidgame502) · `events/GXC events (Liangguang).txt:11464` — `GXC_NGX_small_effect = yes`
- [GXC.midgame.504](GXC_events_midgame.md#gxcmidgame504) · `events/GXC events (Liangguang).txt:11534` — `GXC_NGX_small_effect = yes`
- [GXC.midgame.512](GXC_events_midgame.md#gxcmidgame512) · `events/GXC events (Liangguang).txt:11944` — `GXC_NGX_small_effect = yes`
- [GXC.midgame.523](GXC_events_midgame.md#gxcmidgame523) · `events/GXC events (Liangguang).txt:12190` — `GXC_NGX_small_effect = yes`
- [GXC.midgame.524](GXC_events_midgame.md#gxcmidgame524) · `events/GXC events (Liangguang).txt:12233` — `GXC_NGX_small_effect = yes`
- [GXC.midgame.576](GXC_events_midgame.md#gxcmidgame576) · `events/GXC events (Liangguang).txt:14169` — `GXC_NGX_small_effect = yes`
- [GXC.midgame.591](GXC_events_midgame.md#gxcmidgame591) · `events/GXC events (Liangguang).txt:14548` — `GXC_NGX_small_effect = yes`
- [GXC.lategame.000](GXC_events_lategame.md#gxclategame000) · `events/GXC events (Liangguang).txt:16762` — `GXC_NGX_small_effect = yes`
- [GXC.lategame.252](GXC_events_lategame.md#gxclategame252) · `events/GXC events (Liangguang).txt:17415` — `GXC_NGX_small_effect = yes`
- [GXC.lategame.253](GXC_events_lategame.md#gxclategame253) · `events/GXC events (Liangguang).txt:17448` — `GXC_NGX_small_effect = yes`
- [GXC.lategame.402](GXC_events_lategame.md#gxclategame402) · `events/GXC events (Liangguang).txt:17534` — `GXC_NGX_small_effect = yes`
- [GXC.lategame.503](GXC_events_lategame.md#gxclategame503) · `events/GXC events (Liangguang).txt:18829` — `GXC_NGX_small_effect = yes`
- [GXC.lategame.565](GXC_events_lategame.md#gxclategame565) · `events/GXC events (Liangguang).txt:20052` — `GXC_NGX_small_effect = yes`
- external · `common/characters/GXC characters.txt:664` — `hidden_effect = { GXC_NGX_small_effect = yes }`
- external · `common/characters/GXC characters.txt:697` — `hidden_effect = { GXC_NGX_small_effect = yes }`
- external · `common/characters/GXC characters.txt:744` — `hidden_effect = { GXC_NGX_small_effect = yes }`
- external · `common/decisions/01 KMT decisions.txt:1487` — `GXC_NGX_small_effect = yes`
- external · `common/decisions/01 KMT decisions.txt:2934` — `GXC_NGX_small_effect = yes`
- external · `common/decisions/01 KMT decisions.txt:3244` — `GXC_NGX_small_effect = yes`
- external · `common/decisions/01 KMT decisions.txt:3409` — `GXC_NGX_small_effect = yes`
- Remaining 4 in `references.jsonl`.

**Outgoing indexed references:** [GXC_NGX_mechanic_effect](GXC_effects.md#gxc_ngx_mechanic_effect)

**Original script (complete definition)**

```text
GXC_NGX_small_effect = {
	add_popularity = {
		ideology = paternal_autocrat
		popularity = constant:party_pop.gain.small
	}
	GXC_NGX_mechanic_effect = yes
}
```


---

<a id="gxc_ngx_medium_effect"></a>
## GXC_NGX_medium_effect — `GXC_NGX_medium_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1030–1036`

**Incoming references (68)**

- [GXC.earlygame.001](GXC_events_earlygame.md#gxcearlygame001) · `events/GXC events (Liangguang).txt:2426` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) · `events/GXC events (Liangguang).txt:2684` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.012](GXC_events_earlygame.md#gxcearlygame012) · `events/GXC events (Liangguang).txt:2777` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.050](GXC_events_earlygame.md#gxcearlygame050) · `events/GXC events (Liangguang).txt:3726` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.051](GXC_events_earlygame.md#gxcearlygame051) · `events/GXC events (Liangguang).txt:3759` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.051](GXC_events_earlygame.md#gxcearlygame051) · `events/GXC events (Liangguang).txt:3763` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.053](GXC_events_earlygame.md#gxcearlygame053) · `events/GXC events (Liangguang).txt:3858` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.054](GXC_events_earlygame.md#gxcearlygame054) · `events/GXC events (Liangguang).txt:3904` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.054](GXC_events_earlygame.md#gxcearlygame054) · `events/GXC events (Liangguang).txt:3909` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.073](GXC_events_earlygame.md#gxcearlygame073) · `events/GXC events (Liangguang).txt:4158` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.200](GXC_events_earlygame.md#gxcearlygame200) · `events/GXC events (Liangguang).txt:4705` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.202](GXC_events_earlygame.md#gxcearlygame202) · `events/GXC events (Liangguang).txt:4917` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.203](GXC_events_earlygame.md#gxcearlygame203) · `events/GXC events (Liangguang).txt:4959` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.221](GXC_events_earlygame.md#gxcearlygame221) · `events/GXC events (Liangguang).txt:5103` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.222](GXC_events_earlygame.md#gxcearlygame222) · `events/GXC events (Liangguang).txt:5189` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.241](GXC_events_earlygame.md#gxcearlygame241) · `events/GXC events (Liangguang).txt:5407` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.250](GXC_events_earlygame.md#gxcearlygame250) · `events/GXC events (Liangguang).txt:5559` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.251](GXC_events_earlygame.md#gxcearlygame251) · `events/GXC events (Liangguang).txt:5630` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.270](GXC_events_earlygame.md#gxcearlygame270) · `events/GXC events (Liangguang).txt:5664` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.275](GXC_events_earlygame.md#gxcearlygame275) · `events/GXC events (Liangguang).txt:5850` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.291](GXC_events_earlygame.md#gxcearlygame291) · `events/GXC events (Liangguang).txt:5941` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.292](GXC_events_earlygame.md#gxcearlygame292) · `events/GXC events (Liangguang).txt:5968` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.402](GXC_events_earlygame.md#gxcearlygame402) · `events/GXC events (Liangguang).txt:6558` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.405](GXC_events_earlygame.md#gxcearlygame405) · `events/GXC events (Liangguang).txt:6684` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.430](GXC_events_earlygame.md#gxcearlygame430) · `events/GXC events (Liangguang).txt:6744` — `GXC_NGX_medium_effect = yes`
- [GXC.earlygame.434](GXC_events_earlygame.md#gxcearlygame434) · `events/GXC events (Liangguang).txt:6919` — `GXC_NGX_medium_effect = yes`
- [GXC.midgame.431](GXC_events_midgame.md#gxcmidgame431) · `events/GXC events (Liangguang).txt:10330` — `GXC_NGX_medium_effect = yes`
- [GXC.midgame.4610](GXC_events_midgame.md#gxcmidgame4610) · `events/GXC events (Liangguang).txt:10797` — `GXC_NGX_medium_effect = yes`
- [GXC.midgame.462](GXC_events_midgame.md#gxcmidgame462) · `events/GXC events (Liangguang).txt:10829` — `GXC_NGX_medium_effect = yes`
- [GXC.midgame.464](GXC_events_midgame.md#gxcmidgame464) · `events/GXC events (Liangguang).txt:10886` — `GXC_NGX_medium_effect = yes`
- [GXC.midgame.465](GXC_events_midgame.md#gxcmidgame465) · `events/GXC events (Liangguang).txt:10920` — `GXC_NGX_medium_effect = yes`
- [GXC.midgame.467](GXC_events_midgame.md#gxcmidgame467) · `events/GXC events (Liangguang).txt:10996` — `GXC_NGX_medium_effect = yes`
- [GXC.midgame.502](GXC_events_midgame.md#gxcmidgame502) · `events/GXC events (Liangguang).txt:11456` — `GXC_NGX_medium_effect = yes`
- [GXC.midgame.522](GXC_events_midgame.md#gxcmidgame522) · `events/GXC events (Liangguang).txt:12143` — `GXC_NGX_medium_effect = yes`
- [GXC.midgame.531](GXC_events_midgame.md#gxcmidgame531) · `events/GXC events (Liangguang).txt:12364` — `GXC_NGX_medium_effect = yes`
- Remaining 33 in `references.jsonl`.

**Outgoing indexed references:** [GXC_NGX_mechanic_effect](GXC_effects.md#gxc_ngx_mechanic_effect)

**Original script (complete definition)**

```text
GXC_NGX_medium_effect = {
	add_popularity = {
		ideology = paternal_autocrat
		popularity = constant:party_pop.gain.medium
	}
	GXC_NGX_mechanic_effect = yes
}
```


---

<a id="gxc_ngx_large_effect"></a>
## GXC_NGX_large_effect — `GXC_NGX_large_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1037–1043`

**Incoming references (36)**

- [GXC.earlygame.001](GXC_events_earlygame.md#gxcearlygame001) · `events/GXC events (Liangguang).txt:2432` — `GXC_NGX_large_effect = yes`
- [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) · `events/GXC events (Liangguang).txt:2646` — `GXC_NGX_large_effect = yes`
- [GXC.earlygame.052](GXC_events_earlygame.md#gxcearlygame052) · `events/GXC events (Liangguang).txt:3828` — `GXC_NGX_large_effect = yes`
- [GXC.earlygame.052](GXC_events_earlygame.md#gxcearlygame052) · `events/GXC events (Liangguang).txt:3832` — `GXC_NGX_large_effect = yes`
- [GXC.earlygame.053](GXC_events_earlygame.md#gxcearlygame053) · `events/GXC events (Liangguang).txt:3854` — `GXC_NGX_large_effect = yes`
- [GXC.earlygame.070](GXC_events_earlygame.md#gxcearlygame070) · `events/GXC events (Liangguang).txt:4002` — `GXC_NGX_large_effect = yes`
- [GXC.earlygame.271](GXC_events_earlygame.md#gxcearlygame271) · `events/GXC events (Liangguang).txt:5708` — `GXC_NGX_large_effect = yes`
- [GXC.earlygame.273](GXC_events_earlygame.md#gxcearlygame273) · `events/GXC events (Liangguang).txt:5762` — `GXC_NGX_large_effect = yes`
- [GXC.earlygame.274](GXC_events_earlygame.md#gxcearlygame274) · `events/GXC events (Liangguang).txt:5800` — `GXC_NGX_large_effect = yes`
- [GXC.earlygame.403](GXC_events_earlygame.md#gxcearlygame403) · `events/GXC events (Liangguang).txt:6587` — `GXC_NGX_large_effect = yes`
- [GXC.midgame.430](GXC_events_midgame.md#gxcmidgame430) · `events/GXC events (Liangguang).txt:10274` — `GXC_NGX_large_effect = yes`
- [GXC.midgame.432](GXC_events_midgame.md#gxcmidgame432) · `events/GXC events (Liangguang).txt:10360` — `GXC_NGX_large_effect = yes`
- [GXC.midgame.433](GXC_events_midgame.md#gxcmidgame433) · `events/GXC events (Liangguang).txt:10399` — `GXC_NGX_large_effect = yes`
- [GXC.midgame.434](GXC_events_midgame.md#gxcmidgame434) · `events/GXC events (Liangguang).txt:10456` — `GXC_NGX_large_effect = yes`
- [GXC.midgame.435](GXC_events_midgame.md#gxcmidgame435) · `events/GXC events (Liangguang).txt:10503` — `GXC_NGX_large_effect = yes`
- [GXC.midgame.436](GXC_events_midgame.md#gxcmidgame436) · `events/GXC events (Liangguang).txt:10533` — `GXC_NGX_large_effect = yes`
- [GXC.midgame.437](GXC_events_midgame.md#gxcmidgame437) · `events/GXC events (Liangguang).txt:10586` — `GXC_NGX_large_effect = yes`
- [GXC.midgame.438](GXC_events_midgame.md#gxcmidgame438) · `events/GXC events (Liangguang).txt:10616` — `GXC_NGX_large_effect = yes`
- [GXC.midgame.439](GXC_events_midgame.md#gxcmidgame439) · `events/GXC events (Liangguang).txt:10657` — `GXC_NGX_large_effect = yes`
- [GXC.midgame.509](GXC_events_midgame.md#gxcmidgame509) · `events/GXC events (Liangguang).txt:11826` — `GXC_NGX_large_effect = yes`
- [GXC.midgame.512](GXC_events_midgame.md#gxcmidgame512) · `events/GXC events (Liangguang).txt:11935` — `GXC_NGX_large_effect = yes`
- [GXC.lategame.030](GXC_events_lategame.md#gxclategame030) · `events/GXC events (Liangguang).txt:17082` — `GXC_NGX_large_effect = yes`
- [GXC.lategame.460](GXC_events_lategame.md#gxclategame460) · `events/GXC events (Liangguang).txt:18539` — `GXC_NGX_large_effect = yes`
- [GXC.lategame.463](GXC_events_lategame.md#gxclategame463) · `events/GXC events (Liangguang).txt:18620` — `GXC_NGX_large_effect = yes`
- [GXC.lategame.466](GXC_events_lategame.md#gxclategame466) · `events/GXC events (Liangguang).txt:18713` — `GXC_NGX_large_effect = yes`
- [GXC.lategame.506](GXC_events_lategame.md#gxclategame506) · `events/GXC events (Liangguang).txt:19044` — `GXC_NGX_large_effect = yes`
- [GXC.endgame.004](GXC_events_endgame.md#gxcendgame004) · `events/GXC events (Liangguang).txt:23147` — `GXC_NGX_large_effect = yes`
- [GXC.endgame.006](GXC_events_endgame.md#gxcendgame006) · `events/GXC events (Liangguang).txt:23269` — `GXC_NGX_large_effect = yes`
- [GXC.endgame.063](GXC_events_endgame.md#gxcendgame063) · `events/GXC events (Liangguang).txt:23799` — `GXC_NGX_large_effect = yes`
- [GXC.endgame.065](GXC_events_endgame.md#gxcendgame065) · `events/GXC events (Liangguang).txt:23853` — `GXC_NGX_large_effect = yes`
- external · `common/characters/GXC characters.txt:524` — `hidden_effect = { GXC_NGX_large_effect = yes }`
- external · `common/characters/GXC characters.txt:598` — `hidden_effect = { GXC_NGX_large_effect = yes }`
- [GXC_embrace_the_guangxi_style](GXC_focus_military.md#gxc_embrace_the_guangxi_style) · `common/national_focus/GXC focus (Liangguang).txt:719` — `GXC_NGX_large_effect = yes`
- [GXC_revitalise_primary_school_education](GXC_focus_politics.md#gxc_revitalise_primary_school_education) · `common/national_focus/GXC focus (Liangguang).txt:5598` — `GXC_NGX_large_effect = yes`
- [GXC_embrace_autarky](GXC_focus_politics.md#gxc_embrace_autarky) · `common/national_focus/GXC focus (Liangguang).txt:8010` — `GXC_NGX_large_effect = yes`
- Remaining 1 in `references.jsonl`.

**Outgoing indexed references:** [GXC_NGX_mechanic_effect](GXC_effects.md#gxc_ngx_mechanic_effect)

**Original script (complete definition)**

```text
GXC_NGX_large_effect = {
	add_popularity = {
		ideology = paternal_autocrat
		popularity = constant:party_pop.gain.large
	}
	GXC_NGX_mechanic_effect = yes
}
```


---

<a id="gxc_ngx_mega_effect"></a>
## GXC_NGX_mega_effect — `GXC_NGX_mega_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1044–1050`

**Incoming references (4)**

- [GXC.lategame.511](GXC_events_lategame.md#gxclategame511) · `events/GXC events (Liangguang).txt:19214` — `GXC_NGX_mega_effect = yes`
- [GXC.endgame.004](GXC_events_endgame.md#gxcendgame004) · `events/GXC events (Liangguang).txt:23171` — `GXC_NGX_mega_effect = yes`
- [GXC.endgame.005](GXC_events_endgame.md#gxcendgame005) · `events/GXC events (Liangguang).txt:23209` — `GXC_NGX_mega_effect = yes`
- [GXC.endgame.005](GXC_events_endgame.md#gxcendgame005) · `events/GXC events (Liangguang).txt:23234` — `GXC_NGX_mega_effect = yes`

**Outgoing indexed references:** [GXC_NGX_mechanic_effect](GXC_effects.md#gxc_ngx_mechanic_effect)

**Original script (complete definition)**

```text
GXC_NGX_mega_effect = {
	add_popularity = {
		ideology = paternal_autocrat
		popularity = constant:party_pop.gain.mega
	}
	GXC_NGX_mechanic_effect = yes
}
```


---

<a id="gxc_ngx_giga_effect"></a>
## GXC_NGX_giga_effect — `GXC_NGX_giga_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1051–1057`

**Incoming references (1)**

- [GXC.earlygame.462](GXC_events_earlygame.md#gxcearlygame462) · `events/GXC events (Liangguang).txt:7052` — `GXC_NGX_giga_effect = yes`

**Outgoing indexed references:** [GXC_NGX_mechanic_effect](GXC_effects.md#gxc_ngx_mechanic_effect)

**Original script (complete definition)**

```text
GXC_NGX_giga_effect = {
	add_popularity = {
		ideology = paternal_autocrat
		popularity = constant:party_pop.gain.giga
	}
	GXC_NGX_mechanic_effect = yes
}
```


---

<a id="gxc_whc_mechanic_effect"></a>
## GXC_WHC_mechanic_effect — `GXC_WHC_mechanic_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1060–1084`

**Incoming references (5)**

- [GXC_WHC_small_effect](GXC_effects.md#gxc_whc_small_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1091` — `GXC_WHC_mechanic_effect = yes`
- [GXC_WHC_medium_effect](GXC_effects.md#gxc_whc_medium_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1098` — `GXC_WHC_mechanic_effect = yes`
- [GXC_WHC_large_effect](GXC_effects.md#gxc_whc_large_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1105` — `GXC_WHC_mechanic_effect = yes`
- [GXC_WHC_mega_effect](GXC_effects.md#gxc_whc_mega_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1112` — `GXC_WHC_mechanic_effect = yes`
- [GXC_WHC_giga_effect](GXC_effects.md#gxc_whc_giga_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1119` — `GXC_WHC_mechanic_effect = yes`

**Outgoing indexed references:** [GXC.midgame.468](GXC_events_midgame.md#gxcmidgame468), [GXC.midgame.469](GXC_events_midgame.md#gxcmidgame469), [GXC_WHC_level_one_trigger](GXC_triggers.md#gxc_whc_level_one_trigger), [GXC_WHC_level_two_trigger](GXC_triggers.md#gxc_whc_level_two_trigger), [GXC_is_phase_3_trigger](GXC_triggers.md#gxc_is_phase_3_trigger), [GXC_is_phase_4_trigger](GXC_triggers.md#gxc_is_phase_4_trigger), [GXC_is_phase_5_trigger](GXC_triggers.md#gxc_is_phase_5_trigger)

**Original script (complete definition)**

```text
GXC_WHC_mechanic_effect = {
	if = {
		limit = {
			OR = {
				GXC_is_phase_3_trigger = yes
				GXC_is_phase_4_trigger = yes
				GXC_is_phase_5_trigger = yes
			}
		}
		if = {
			limit = {
				NOT = { has_country_flag = GXC_WHC_event_one_flag }
				GXC_WHC_level_one_trigger = yes
			}
			hidden_effect = { country_event = { id = GXC.midgame.468 days = 3 } }
		}
		else_if = {
			limit = {
				NOT = { has_country_flag = GXC_WHC_event_two_flag }
				GXC_WHC_level_two_trigger = yes
			}
			hidden_effect = { country_event = { id = GXC.midgame.469 days = 3 } }
		}
	}
}
```


---

<a id="gxc_whc_small_effect"></a>
## GXC_WHC_small_effect — `GXC_WHC_small_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1086–1092`

**Incoming references (49)**

- external · `events/01 China events.txt:10727` — `GXC_WHC_small_effect = yes`
- [GXC.earlygame.003](GXC_events_earlygame.md#gxcearlygame003) · `events/GXC events (Liangguang).txt:2534` — `GXC_WHC_small_effect = yes`
- [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) · `events/GXC events (Liangguang).txt:2727` — `GXC_WHC_small_effect = yes`
- [GXC.earlygame.012](GXC_events_earlygame.md#gxcearlygame012) · `events/GXC events (Liangguang).txt:2811` — `GXC_WHC_small_effect = yes`
- [GXC.earlygame.052](GXC_events_earlygame.md#gxcearlygame052) · `events/GXC events (Liangguang).txt:3811` — `GXC_WHC_small_effect = yes`
- [GXC.earlygame.054](GXC_events_earlygame.md#gxcearlygame054) · `events/GXC events (Liangguang).txt:3923` — `GXC_WHC_small_effect = yes`
- [GXC.earlygame.221](GXC_events_earlygame.md#gxcearlygame221) · `events/GXC events (Liangguang).txt:5104` — `GXC_WHC_small_effect = yes`
- [GXC.earlygame.250](GXC_events_earlygame.md#gxcearlygame250) · `events/GXC events (Liangguang).txt:5550` — `GXC_WHC_small_effect = yes`
- [GXC.earlygame.275](GXC_events_earlygame.md#gxcearlygame275) · `events/GXC events (Liangguang).txt:5839` — `GXC_WHC_small_effect = yes`
- [GXC.earlygame.290](GXC_events_earlygame.md#gxcearlygame290) · `events/GXC events (Liangguang).txt:5896` — `GXC_WHC_small_effect = yes`
- [GXC.earlygame.403](GXC_events_earlygame.md#gxcearlygame403) · `events/GXC events (Liangguang).txt:6606` — `GXC_WHC_small_effect = yes`
- [GXC.midgame.404](GXC_events_midgame.md#gxcmidgame404) · `events/GXC events (Liangguang).txt:9960` — `GXC_WHC_small_effect = yes`
- [GXC.midgame.405](GXC_events_midgame.md#gxcmidgame405) · `events/GXC events (Liangguang).txt:9979` — `GXC_WHC_small_effect = yes`
- [GXC.midgame.438](GXC_events_midgame.md#gxcmidgame438) · `events/GXC events (Liangguang).txt:10627` — `GXC_WHC_small_effect = yes`
- [GXC.midgame.462](GXC_events_midgame.md#gxcmidgame462) · `events/GXC events (Liangguang).txt:10830` — `GXC_WHC_small_effect = yes`
- [GXC.midgame.464](GXC_events_midgame.md#gxcmidgame464) · `events/GXC events (Liangguang).txt:10895` — `GXC_WHC_small_effect = yes`
- [GXC.midgame.465](GXC_events_midgame.md#gxcmidgame465) · `events/GXC events (Liangguang).txt:10929` — `GXC_WHC_small_effect = yes`
- [GXC.midgame.467](GXC_events_midgame.md#gxcmidgame467) · `events/GXC events (Liangguang).txt:10987` — `GXC_WHC_small_effect = yes`
- [GXC.midgame.506](GXC_events_midgame.md#gxcmidgame506) · `events/GXC events (Liangguang).txt:11612` — `GXC_WHC_small_effect = yes`
- [GXC.midgame.523](GXC_events_midgame.md#gxcmidgame523) · `events/GXC events (Liangguang).txt:12179` — `GXC_WHC_small_effect = yes`
- [GXC.midgame.523](GXC_events_midgame.md#gxcmidgame523) · `events/GXC events (Liangguang).txt:12189` — `GXC_WHC_small_effect = yes`
- [GXC.midgame.530](GXC_events_midgame.md#gxcmidgame530) · `events/GXC events (Liangguang).txt:12326` — `GXC_WHC_small_effect = yes`
- [GXC.midgame.591](GXC_events_midgame.md#gxcmidgame591) · `events/GXC events (Liangguang).txt:14536` — `GXC_WHC_small_effect = yes`
- [GXC.lategame.053](GXC_events_lategame.md#gxclategame053) · `events/GXC events (Liangguang).txt:17199` — `GXC_WHC_small_effect = yes`
- [GXC.lategame.252](GXC_events_lategame.md#gxclategame252) · `events/GXC events (Liangguang).txt:17398` — `GXC_WHC_small_effect = yes`
- [GXC.lategame.253](GXC_events_lategame.md#gxclategame253) · `events/GXC events (Liangguang).txt:17449` — `GXC_WHC_small_effect = yes`
- [GXC.lategame.402](GXC_events_lategame.md#gxclategame402) · `events/GXC events (Liangguang).txt:17543` — `GXC_WHC_small_effect = yes`
- [GXC.lategame.501](GXC_events_lategame.md#gxclategame501) · `events/GXC events (Liangguang).txt:18777` — `GXC_WHC_small_effect = yes`
- [GXC.lategame.534](GXC_events_lategame.md#gxclategame534) · `events/GXC events (Liangguang).txt:19805` — `GXC_WHC_small_effect = yes`
- [GXC.endgame.044](GXC_events_endgame.md#gxcendgame044) · `events/GXC events (Liangguang).txt:23662` — `GXC_WHC_small_effect = yes`
- [GXC.endgame.045](GXC_events_endgame.md#gxcendgame045) · `events/GXC events (Liangguang).txt:23686` — `GXC_WHC_small_effect = yes`
- [GXC.endgame.060](GXC_events_endgame.md#gxcendgame060) · `events/GXC events (Liangguang).txt:23736` — `GXC_WHC_small_effect = yes`
- [GXC.endgame.062](GXC_events_endgame.md#gxcendgame062) · `events/GXC events (Liangguang).txt:23782` — `GXC_WHC_small_effect = yes`
- [GXC.endgame.063](GXC_events_endgame.md#gxcendgame063) · `events/GXC events (Liangguang).txt:23805` — `GXC_WHC_small_effect = yes`
- [GXC.endgame.064](GXC_events_endgame.md#gxcendgame064) · `events/GXC events (Liangguang).txt:23828` — `GXC_WHC_small_effect = yes`
- Remaining 14 in `references.jsonl`.

**Outgoing indexed references:** [GXC_WHC_mechanic_effect](GXC_effects.md#gxc_whc_mechanic_effect)

**Original script (complete definition)**

```text
GXC_WHC_small_effect = {
	add_popularity = {
		ideology = social_conservative
		popularity = constant:party_pop.gain.small
	}
	GXC_WHC_mechanic_effect = yes
}
```


---

<a id="gxc_whc_medium_effect"></a>
## GXC_WHC_medium_effect — `GXC_WHC_medium_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1093–1099`

**Incoming references (64)**

- [GXC.earlygame.070](GXC_events_earlygame.md#gxcearlygame070) · `events/GXC events (Liangguang).txt:3985` — `GXC_WHC_medium_effect = yes`
- [GXC.earlygame.073](GXC_events_earlygame.md#gxcearlygame073) · `events/GXC events (Liangguang).txt:4151` — `GXC_WHC_medium_effect = yes`
- [GXC.earlygame.074](GXC_events_earlygame.md#gxcearlygame074) · `events/GXC events (Liangguang).txt:4201` — `GXC_WHC_medium_effect = yes`
- [GXC.earlygame.201](GXC_events_earlygame.md#gxcearlygame201) · `events/GXC events (Liangguang).txt:4796` — `GXC_WHC_medium_effect = yes`
- [GXC.earlygame.224](GXC_events_earlygame.md#gxcearlygame224) · `events/GXC events (Liangguang).txt:5356` — `GXC_WHC_medium_effect = yes`
- [GXC.earlygame.242](GXC_events_earlygame.md#gxcearlygame242) · `events/GXC events (Liangguang).txt:5515` — `GXC_WHC_medium_effect = yes`
- [GXC.earlygame.251](GXC_events_earlygame.md#gxcearlygame251) · `events/GXC events (Liangguang).txt:5620` — `GXC_WHC_medium_effect = yes`
- [GXC.earlygame.270](GXC_events_earlygame.md#gxcearlygame270) · `events/GXC events (Liangguang).txt:5658` — `GXC_WHC_medium_effect = yes`
- [GXC.earlygame.274](GXC_events_earlygame.md#gxcearlygame274) · `events/GXC events (Liangguang).txt:5811` — `GXC_WHC_medium_effect = yes`
- [GXC.earlygame.405](GXC_events_earlygame.md#gxcearlygame405) · `events/GXC events (Liangguang).txt:6694` — `GXC_WHC_medium_effect = yes`
- [GXC.earlygame.430](GXC_events_earlygame.md#gxcearlygame430) · `events/GXC events (Liangguang).txt:6715` — `GXC_WHC_medium_effect = yes`
- [GXC.midgame.431](GXC_events_midgame.md#gxcmidgame431) · `events/GXC events (Liangguang).txt:10331` — `GXC_WHC_medium_effect = yes`
- [GXC.midgame.432](GXC_events_midgame.md#gxcmidgame432) · `events/GXC events (Liangguang).txt:10369` — `GXC_WHC_medium_effect = yes`
- [GXC.midgame.433](GXC_events_midgame.md#gxcmidgame433) · `events/GXC events (Liangguang).txt:10408` — `GXC_WHC_medium_effect = yes`
- [GXC.midgame.434](GXC_events_midgame.md#gxcmidgame434) · `events/GXC events (Liangguang).txt:10448` — `GXC_WHC_medium_effect = yes`
- [GXC.midgame.439](GXC_events_midgame.md#gxcmidgame439) · `events/GXC events (Liangguang).txt:10658` — `GXC_WHC_medium_effect = yes`
- [GXC.midgame.468](GXC_events_midgame.md#gxcmidgame468) · `events/GXC events (Liangguang).txt:11022` — `GXC_WHC_medium_effect = yes`
- [GXC.midgame.469](GXC_events_midgame.md#gxcmidgame469) · `events/GXC events (Liangguang).txt:11054` — `GXC_WHC_medium_effect = yes`
- [GXC.midgame.506](GXC_events_midgame.md#gxcmidgame506) · `events/GXC events (Liangguang).txt:11604` — `GXC_WHC_medium_effect = yes`
- [GXC.midgame.531](GXC_events_midgame.md#gxcmidgame531) · `events/GXC events (Liangguang).txt:12347` — `GXC_WHC_medium_effect = yes`
- [GXC.midgame.532](GXC_events_midgame.md#gxcmidgame532) · `events/GXC events (Liangguang).txt:12385` — `GXC_WHC_medium_effect = yes`
- [GXC.midgame.561](GXC_events_midgame.md#gxcmidgame561) · `events/GXC events (Liangguang).txt:13644` — `GXC_WHC_medium_effect = yes`
- [GXC.midgame.591](GXC_events_midgame.md#gxcmidgame591) · `events/GXC events (Liangguang).txt:14552` — `GXC_WHC_medium_effect = yes`
- [GXC.midgame.592](GXC_events_midgame.md#gxcmidgame592) · `events/GXC events (Liangguang).txt:14612` — `GXC_WHC_medium_effect = yes`
- [GXC.midgame.593](GXC_events_midgame.md#gxcmidgame593) · `events/GXC events (Liangguang).txt:14657` — `GXC_WHC_medium_effect = yes`
- [GXC.lategame.002](GXC_events_lategame.md#gxclategame002) · `events/GXC events (Liangguang).txt:16819` — `GXC_WHC_medium_effect = yes`
- [GXC.lategame.003](GXC_events_lategame.md#gxclategame003) · `events/GXC events (Liangguang).txt:16891` — `GXC_WHC_medium_effect = yes`
- [GXC.lategame.251](GXC_events_lategame.md#gxclategame251) · `events/GXC events (Liangguang).txt:17336` — `GXC_WHC_medium_effect = yes`
- [GXC.lategame.401](GXC_events_lategame.md#gxclategame401) · `events/GXC events (Liangguang).txt:17507` — `GXC_WHC_medium_effect = yes`
- [GXC.lategame.403](GXC_events_lategame.md#gxclategame403) · `events/GXC events (Liangguang).txt:17570` — `GXC_WHC_medium_effect = yes`
- [GXC.lategame.404](GXC_events_lategame.md#gxclategame404) · `events/GXC events (Liangguang).txt:17608` — `GXC_WHC_medium_effect = yes`
- [GXC.lategame.430](GXC_events_lategame.md#gxclategame430) · `events/GXC events (Liangguang).txt:17668` — `GXC_WHC_medium_effect = yes`
- [GXC.lategame.431](GXC_events_lategame.md#gxclategame431) · `events/GXC events (Liangguang).txt:17694` — `GXC_WHC_medium_effect = yes`
- [GXC.lategame.433](GXC_events_lategame.md#gxclategame433) · `events/GXC events (Liangguang).txt:17745` — `GXC_WHC_medium_effect = yes`
- [GXC.lategame.439](GXC_events_lategame.md#gxclategame439) · `events/GXC events (Liangguang).txt:18144` — `GXC_WHC_medium_effect = yes`
- Remaining 29 in `references.jsonl`.

**Outgoing indexed references:** [GXC_WHC_mechanic_effect](GXC_effects.md#gxc_whc_mechanic_effect)

**Original script (complete definition)**

```text
GXC_WHC_medium_effect = {
	add_popularity = {
		ideology = social_conservative
		popularity = constant:party_pop.gain.medium
	}
	GXC_WHC_mechanic_effect = yes
}
```


---

<a id="gxc_whc_large_effect"></a>
## GXC_WHC_large_effect — `GXC_WHC_large_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1100–1106`

**Incoming references (20)**

- [GXC.earlygame.051](GXC_events_earlygame.md#gxcearlygame051) · `events/GXC events (Liangguang).txt:3782` — `GXC_WHC_large_effect = yes`
- [GXC.earlygame.200](GXC_events_earlygame.md#gxcearlygame200) · `events/GXC events (Liangguang).txt:4743` — `GXC_WHC_large_effect = yes`
- [GXC.earlygame.292](GXC_events_earlygame.md#gxcearlygame292) · `events/GXC events (Liangguang).txt:5981` — `GXC_WHC_large_effect = yes`
- [GXC.earlygame.432](GXC_events_earlygame.md#gxcearlygame432) · `events/GXC events (Liangguang).txt:6817` — `GXC_WHC_large_effect = yes`
- [GXC.midgame.430](GXC_events_midgame.md#gxcmidgame430) · `events/GXC events (Liangguang).txt:10267` — `GXC_WHC_large_effect = yes`
- [GXC.midgame.436](GXC_events_midgame.md#gxcmidgame436) · `events/GXC events (Liangguang).txt:10540` — `GXC_WHC_large_effect = yes`
- [GXC.midgame.437](GXC_events_midgame.md#gxcmidgame437) · `events/GXC events (Liangguang).txt:10570` — `GXC_WHC_large_effect = yes`
- [GXC.midgame.440](GXC_events_midgame.md#gxcmidgame440) · `events/GXC events (Liangguang).txt:10709` — `GXC_WHC_large_effect = yes`
- [GXC.midgame.509](GXC_events_midgame.md#gxcmidgame509) · `events/GXC events (Liangguang).txt:11819` — `GXC_WHC_large_effect = yes`
- [GXC.midgame.594](GXC_events_midgame.md#gxcmidgame594) · `events/GXC events (Liangguang).txt:14732` — `GXC_WHC_large_effect = yes`
- [GXC.lategame.400](GXC_events_lategame.md#gxclategame400) · `events/GXC events (Liangguang).txt:17484` — `GXC_WHC_large_effect = yes`
- [GXC.lategame.432](GXC_events_lategame.md#gxclategame432) · `events/GXC events (Liangguang).txt:17712` — `GXC_WHC_large_effect = yes`
- [GXC.lategame.437](GXC_events_lategame.md#gxclategame437) · `events/GXC events (Liangguang).txt:18060` — `GXC_WHC_large_effect = yes`
- [GXC.lategame.460](GXC_events_lategame.md#gxclategame460) · `events/GXC events (Liangguang).txt:18533` — `GXC_WHC_large_effect = yes`
- [GXC.lategame.465](GXC_events_lategame.md#gxclategame465) · `events/GXC events (Liangguang).txt:18678` — `GXC_WHC_large_effect = yes`
- [GXC.lategame.502](GXC_events_lategame.md#gxclategame502) · `events/GXC events (Liangguang).txt:18802` — `GXC_WHC_large_effect = yes`
- [GXC.lategame.507](GXC_events_lategame.md#gxclategame507) · `events/GXC events (Liangguang).txt:19083` — `GXC_WHC_large_effect = yes`
- [GXC.endgame.103](GXC_events_endgame.md#gxcendgame103) · `events/GXC events (Liangguang).txt:23946` — `GXC_WHC_large_effect = yes`
- [GXC.endgame.120](GXC_events_endgame.md#gxcendgame120) · `events/GXC events (Liangguang).txt:24351` — `GXC_WHC_large_effect = yes`
- external · `common/characters/GXC characters.txt:936` — `hidden_effect = { GXC_WHC_large_effect = yes }`

**Outgoing indexed references:** [GXC_WHC_mechanic_effect](GXC_effects.md#gxc_whc_mechanic_effect)

**Original script (complete definition)**

```text
GXC_WHC_large_effect = {
	add_popularity = {
		ideology = social_conservative
		popularity = constant:party_pop.gain.large
	}
	GXC_WHC_mechanic_effect = yes
}
```


---

<a id="gxc_whc_mega_effect"></a>
## GXC_WHC_mega_effect — `GXC_WHC_mega_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1107–1113`

**Incoming references (2)**

- [GXC.lategame.442](GXC_events_lategame.md#gxclategame442) · `events/GXC events (Liangguang).txt:18219` — `GXC_WHC_mega_effect = yes`
- [GXC.lategame.513](GXC_events_lategame.md#gxclategame513) · `events/GXC events (Liangguang).txt:19288` — `GXC_WHC_mega_effect = yes`

**Outgoing indexed references:** [GXC_WHC_mechanic_effect](GXC_effects.md#gxc_whc_mechanic_effect)

**Original script (complete definition)**

```text
GXC_WHC_mega_effect = {
	add_popularity = {
		ideology = social_conservative
		popularity = constant:party_pop.gain.mega
	}
	GXC_WHC_mechanic_effect = yes
}
```


---

<a id="gxc_whc_giga_effect"></a>
## GXC_WHC_giga_effect — `GXC_WHC_giga_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1114–1120`

**Incoming references (0)**


**Outgoing indexed references:** [GXC_WHC_mechanic_effect](GXC_effects.md#gxc_whc_mechanic_effect)

**Original script (complete definition)**

```text
GXC_WHC_giga_effect = {
	add_popularity = {
		ideology = social_conservative
		popularity = constant:party_pop.gain.giga
	}
	GXC_WHC_mechanic_effect = yes
}
```


---

<a id="gxc_rcf_mechanic_effect"></a>
## GXC_RCF_mechanic_effect — `GXC_RCF_mechanic_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1123–1147`

**Incoming references (5)**

- [GXC_RCF_small_effect](GXC_effects.md#gxc_rcf_small_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1154` — `GXC_RCF_mechanic_effect = yes`
- [GXC_RCF_medium_effect](GXC_effects.md#gxc_rcf_medium_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1161` — `GXC_RCF_mechanic_effect = yes`
- [GXC_RCF_large_effect](GXC_effects.md#gxc_rcf_large_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1168` — `GXC_RCF_mechanic_effect = yes`
- [GXC_RCF_mega_effect](GXC_effects.md#gxc_rcf_mega_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1175` — `GXC_RCF_mechanic_effect = yes`
- [GXC_RCF_giga_effect](GXC_effects.md#gxc_rcf_giga_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1182` — `GXC_RCF_mechanic_effect = yes`

**Outgoing indexed references:** [GXC.midgame.466](GXC_events_midgame.md#gxcmidgame466), [GXC.midgame.467](GXC_events_midgame.md#gxcmidgame467), [GXC_RCF_level_one_trigger](GXC_triggers.md#gxc_rcf_level_one_trigger), [GXC_RCF_level_two_trigger](GXC_triggers.md#gxc_rcf_level_two_trigger), [GXC_is_phase_3_trigger](GXC_triggers.md#gxc_is_phase_3_trigger), [GXC_is_phase_4_trigger](GXC_triggers.md#gxc_is_phase_4_trigger), [GXC_is_phase_5_trigger](GXC_triggers.md#gxc_is_phase_5_trigger)

**Original script (complete definition)**

```text
GXC_RCF_mechanic_effect = {
	if = {
		limit = {
			OR = {
				GXC_is_phase_3_trigger = yes
				GXC_is_phase_4_trigger = yes
				GXC_is_phase_5_trigger = yes
			}
		}
		if = {
			limit = {
				NOT = { has_country_flag = GXC_RCF_event_one_flag }
				GXC_RCF_level_one_trigger = yes
			}
			hidden_effect = { country_event = { id = GXC.midgame.466 days = 3 } }
		}
		else_if = {
			limit = {
				NOT = { has_country_flag = GXC_RCF_event_two_flag }
				GXC_RCF_level_two_trigger = yes
			}
			hidden_effect = { country_event = { id = GXC.midgame.467 days = 3 } }
		}
	}
}
```


---

<a id="gxc_rcf_small_effect"></a>
## GXC_RCF_small_effect — `GXC_RCF_small_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1149–1155`

**Incoming references (87)**

- external · `events/01 China events.txt:10752` — `GXC_RCF_small_effect = yes`
- [GXC.earlygame.003](GXC_events_earlygame.md#gxcearlygame003) · `events/GXC events (Liangguang).txt:2541` — `GXC_RCF_small_effect = yes`
- [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) · `events/GXC events (Liangguang).txt:2726` — `GXC_RCF_small_effect = yes`
- [GXC.earlygame.042](GXC_events_earlygame.md#gxcearlygame042) · `events/GXC events (Liangguang).txt:3361` — `GXC_RCF_small_effect = yes`
- [GXC.earlygame.052](GXC_events_earlygame.md#gxcearlygame052) · `events/GXC events (Liangguang).txt:3810` — `GXC_RCF_small_effect = yes`
- [GXC.earlygame.053](GXC_events_earlygame.md#gxcearlygame053) · `events/GXC events (Liangguang).txt:3871` — `GXC_RCF_small_effect = yes`
- [GXC.earlygame.053](GXC_events_earlygame.md#gxcearlygame053) · `events/GXC events (Liangguang).txt:3877` — `GXC_RCF_small_effect = yes`
- [GXC.earlygame.054](GXC_events_earlygame.md#gxcearlygame054) · `events/GXC events (Liangguang).txt:3924` — `GXC_RCF_small_effect = yes`
- [GXC.earlygame.250](GXC_events_earlygame.md#gxcearlygame250) · `events/GXC events (Liangguang).txt:5551` — `GXC_RCF_small_effect = yes`
- [GXC.earlygame.270](GXC_events_earlygame.md#gxcearlygame270) · `events/GXC events (Liangguang).txt:5659` — `GXC_RCF_small_effect = yes`
- [GXC.earlygame.274](GXC_events_earlygame.md#gxcearlygame274) · `events/GXC events (Liangguang).txt:5816` — `GXC_RCF_small_effect = yes`
- [GXC.earlygame.275](GXC_events_earlygame.md#gxcearlygame275) · `events/GXC events (Liangguang).txt:5838` — `GXC_RCF_small_effect = yes`
- [GXC.earlygame.290](GXC_events_earlygame.md#gxcearlygame290) · `events/GXC events (Liangguang).txt:5897` — `GXC_RCF_small_effect = yes`
- [GXC.earlygame.403](GXC_events_earlygame.md#gxcearlygame403) · `events/GXC events (Liangguang).txt:6607` — `GXC_RCF_small_effect = yes`
- [GXC.earlygame.467](GXC_events_earlygame.md#gxcearlygame467) · `events/GXC events (Liangguang).txt:7426` — `GXC_RCF_small_effect = yes`
- [GXC.midgame.403](GXC_events_midgame.md#gxcmidgame403) · `events/GXC events (Liangguang).txt:9928` — `GXC_RCF_small_effect = yes`
- [GXC.midgame.410](GXC_events_midgame.md#gxcmidgame410) · `events/GXC events (Liangguang).txt:10178` — `GXC_RCF_small_effect = yes`
- [GXC.midgame.438](GXC_events_midgame.md#gxcmidgame438) · `events/GXC events (Liangguang).txt:10626` — `GXC_RCF_small_effect = yes`
- [GXC.midgame.462](GXC_events_midgame.md#gxcmidgame462) · `events/GXC events (Liangguang).txt:10831` — `GXC_RCF_small_effect = yes`
- [GXC.midgame.464](GXC_events_midgame.md#gxcmidgame464) · `events/GXC events (Liangguang).txt:10896` — `GXC_RCF_small_effect = yes`
- [GXC.midgame.465](GXC_events_midgame.md#gxcmidgame465) · `events/GXC events (Liangguang).txt:10930` — `GXC_RCF_small_effect = yes`
- [GXC.midgame.501](GXC_events_midgame.md#gxcmidgame501) · `events/GXC events (Liangguang).txt:11400` — `GXC_RCF_small_effect = yes`
- [GXC.midgame.503](GXC_events_midgame.md#gxcmidgame503) · `events/GXC events (Liangguang).txt:11500` — `GXC_RCF_small_effect = yes`
- [GXC.midgame.520](GXC_events_midgame.md#gxcmidgame520) · `events/GXC events (Liangguang).txt:12022` — `GXC_RCF_small_effect = yes`
- [GXC.midgame.524](GXC_events_midgame.md#gxcmidgame524) · `events/GXC events (Liangguang).txt:12243` — `GXC_RCF_small_effect = yes`
- [GXC.midgame.530](GXC_events_midgame.md#gxcmidgame530) · `events/GXC events (Liangguang).txt:12327` — `GXC_RCF_small_effect = yes`
- [GXC.midgame.531](GXC_events_midgame.md#gxcmidgame531) · `events/GXC events (Liangguang).txt:12348` — `GXC_RCF_small_effect = yes`
- [GXC.midgame.532](GXC_events_midgame.md#gxcmidgame532) · `events/GXC events (Liangguang).txt:12402` — `GXC_RCF_small_effect = yes`
- [GXC.midgame.571](GXC_events_midgame.md#gxcmidgame571) · `events/GXC events (Liangguang).txt:13929` — `GXC_RCF_small_effect = yes`
- [GXC.midgame.574](GXC_events_midgame.md#gxcmidgame574) · `events/GXC events (Liangguang).txt:14074` — `GXC_RCF_small_effect = yes`
- [GXC.midgame.576](GXC_events_midgame.md#gxcmidgame576) · `events/GXC events (Liangguang).txt:14170` — `GXC_RCF_small_effect = yes`
- [GXC.midgame.584](GXC_events_midgame.md#gxcmidgame584) · `events/GXC events (Liangguang).txt:14408` — `GXC_RCF_small_effect = yes`
- [GXC.midgame.591](GXC_events_midgame.md#gxcmidgame591) · `events/GXC events (Liangguang).txt:14531` — `GXC_RCF_small_effect = yes`
- [GXC.midgame.591](GXC_events_midgame.md#gxcmidgame591) · `events/GXC events (Liangguang).txt:14553` — `GXC_RCF_small_effect = yes`
- [GXC.midgame.592](GXC_events_midgame.md#gxcmidgame592) · `events/GXC events (Liangguang).txt:14597` — `GXC_RCF_small_effect = yes`
- Remaining 52 in `references.jsonl`.

**Outgoing indexed references:** [GXC_RCF_mechanic_effect](GXC_effects.md#gxc_rcf_mechanic_effect)

**Original script (complete definition)**

```text
GXC_RCF_small_effect = {
	add_popularity = {
		ideology = social_liberal
		popularity = constant:party_pop.gain.small
	}
	GXC_RCF_mechanic_effect = yes
}
```


---

<a id="gxc_rcf_medium_effect"></a>
## GXC_RCF_medium_effect — `GXC_RCF_medium_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1156–1162`

**Incoming references (85)**

- [GXC.earlygame.003](GXC_events_earlygame.md#gxcearlygame003) · `events/GXC events (Liangguang).txt:2533` — `GXC_RCF_medium_effect = yes`
- [GXC.earlygame.042](GXC_events_earlygame.md#gxcearlygame042) · `events/GXC events (Liangguang).txt:3357` — `GXC_RCF_medium_effect = yes`
- [GXC.earlygame.043](GXC_events_earlygame.md#gxcearlygame043) · `events/GXC events (Liangguang).txt:3524` — `GXC_RCF_medium_effect = yes`
- [GXC.earlygame.044](GXC_events_earlygame.md#gxcearlygame044) · `events/GXC events (Liangguang).txt:3681` — `GXC_RCF_medium_effect = yes`
- [GXC.earlygame.052](GXC_events_earlygame.md#gxcearlygame052) · `events/GXC events (Liangguang).txt:3815` — `GXC_RCF_medium_effect = yes`
- [GXC.earlygame.074](GXC_events_earlygame.md#gxcearlygame074) · `events/GXC events (Liangguang).txt:4205` — `GXC_RCF_medium_effect = yes`
- [GXC.earlygame.090](GXC_events_earlygame.md#gxcearlygame090) · `events/GXC events (Liangguang).txt:4231` — `GXC_RCF_medium_effect = yes`
- [GXC.earlygame.201](GXC_events_earlygame.md#gxcearlygame201) · `events/GXC events (Liangguang).txt:4795` — `GXC_RCF_medium_effect = yes`
- [GXC.earlygame.202](GXC_events_earlygame.md#gxcearlygame202) · `events/GXC events (Liangguang).txt:4887` — `GXC_RCF_medium_effect = yes`
- [GXC.earlygame.203](GXC_events_earlygame.md#gxcearlygame203) · `events/GXC events (Liangguang).txt:5003` — `GXC_RCF_medium_effect = yes`
- [GXC.earlygame.242](GXC_events_earlygame.md#gxcearlygame242) · `events/GXC events (Liangguang).txt:5516` — `GXC_RCF_medium_effect = yes`
- [GXC.earlygame.270](GXC_events_earlygame.md#gxcearlygame270) · `events/GXC events (Liangguang).txt:5663` — `GXC_RCF_medium_effect = yes`
- [GXC.earlygame.273](GXC_events_earlygame.md#gxcearlygame273) · `events/GXC events (Liangguang).txt:5775` — `GXC_RCF_medium_effect = yes`
- [GXC.earlygame.273](GXC_events_earlygame.md#gxcearlygame273) · `events/GXC events (Liangguang).txt:5780` — `GXC_RCF_medium_effect = yes`
- [GXC.earlygame.290](GXC_events_earlygame.md#gxcearlygame290) · `events/GXC events (Liangguang).txt:5901` — `GXC_RCF_medium_effect = yes`
- [GXC.earlygame.291](GXC_events_earlygame.md#gxcearlygame291) · `events/GXC events (Liangguang).txt:5949` — `GXC_RCF_medium_effect = yes`
- [GXC.earlygame.430](GXC_events_earlygame.md#gxcearlygame430) · `events/GXC events (Liangguang).txt:6714` — `GXC_RCF_medium_effect = yes`
- [GXC.earlygame.430](GXC_events_earlygame.md#gxcearlygame430) · `events/GXC events (Liangguang).txt:6718` — `GXC_RCF_medium_effect = yes`
- [GXC.earlygame.467](GXC_events_earlygame.md#gxcearlygame467) · `events/GXC events (Liangguang).txt:7414` — `GXC_RCF_medium_effect = yes`
- [GXC.midgame.432](GXC_events_midgame.md#gxcmidgame432) · `events/GXC events (Liangguang).txt:10370` — `GXC_RCF_medium_effect = yes`
- [GXC.midgame.433](GXC_events_midgame.md#gxcmidgame433) · `events/GXC events (Liangguang).txt:10409` — `GXC_RCF_medium_effect = yes`
- [GXC.midgame.434](GXC_events_midgame.md#gxcmidgame434) · `events/GXC events (Liangguang).txt:10449` — `GXC_RCF_medium_effect = yes`
- [GXC.midgame.466](GXC_events_midgame.md#gxcmidgame466) · `events/GXC events (Liangguang).txt:10954` — `GXC_RCF_medium_effect = yes`
- [GXC.midgame.467](GXC_events_midgame.md#gxcmidgame467) · `events/GXC events (Liangguang).txt:10986` — `GXC_RCF_medium_effect = yes`
- [GXC.midgame.501](GXC_events_midgame.md#gxcmidgame501) · `events/GXC events (Liangguang).txt:11392` — `GXC_RCF_medium_effect = yes`
- [GXC.midgame.521](GXC_events_midgame.md#gxcmidgame521) · `events/GXC events (Liangguang).txt:12073` — `GXC_RCF_medium_effect = yes`
- [GXC.midgame.540](GXC_events_midgame.md#gxcmidgame540) · `events/GXC events (Liangguang).txt:12435` — `GXC_RCF_medium_effect = yes`
- [GXC.midgame.543](GXC_events_midgame.md#gxcmidgame543) · `events/GXC events (Liangguang).txt:12601` — `GXC_RCF_medium_effect = yes`
- [GXC.midgame.561](GXC_events_midgame.md#gxcmidgame561) · `events/GXC events (Liangguang).txt:13645` — `GXC_RCF_medium_effect = yes`
- [GXC.midgame.576](GXC_events_midgame.md#gxcmidgame576) · `events/GXC events (Liangguang).txt:14164` — `GXC_RCF_medium_effect = yes`
- [GXC.midgame.577](GXC_events_midgame.md#gxcmidgame577) · `events/GXC events (Liangguang).txt:14258` — `GXC_RCF_medium_effect = yes`
- [GXC.midgame.580](GXC_events_midgame.md#gxcmidgame580) · `events/GXC events (Liangguang).txt:14290` — `GXC_RCF_medium_effect = yes`
- [GXC.midgame.581](GXC_events_midgame.md#gxcmidgame581) · `events/GXC events (Liangguang).txt:14318` — `GXC_RCF_medium_effect = yes`
- [GXC.midgame.583](GXC_events_midgame.md#gxcmidgame583) · `events/GXC events (Liangguang).txt:14374` — `GXC_RCF_medium_effect = yes`
- [GXC.midgame.585](GXC_events_midgame.md#gxcmidgame585) · `events/GXC events (Liangguang).txt:14443` — `GXC_RCF_medium_effect = yes`
- Remaining 50 in `references.jsonl`.

**Outgoing indexed references:** [GXC_RCF_mechanic_effect](GXC_effects.md#gxc_rcf_mechanic_effect)

**Original script (complete definition)**

```text
GXC_RCF_medium_effect = {
	add_popularity = {
		ideology = social_liberal
		popularity = constant:party_pop.gain.medium
	}
	GXC_RCF_mechanic_effect = yes
}
```


---

<a id="gxc_rcf_large_effect"></a>
## GXC_RCF_large_effect — `GXC_RCF_large_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1163–1169`

**Incoming references (27)**

- [GXC.earlygame.041](GXC_events_earlygame.md#gxcearlygame041) · `events/GXC events (Liangguang).txt:3304` — `GXC_RCF_large_effect = yes`
- [GXC.earlygame.251](GXC_events_earlygame.md#gxcearlygame251) · `events/GXC events (Liangguang).txt:5610` — `GXC_RCF_large_effect = yes`
- [GXC.midgame.410](GXC_events_midgame.md#gxcmidgame410) · `events/GXC events (Liangguang).txt:10162` — `GXC_RCF_large_effect = yes`
- [GXC.midgame.430](GXC_events_midgame.md#gxcmidgame430) · `events/GXC events (Liangguang).txt:10284` — `GXC_RCF_large_effect = yes`
- [GXC.midgame.431](GXC_events_midgame.md#gxcmidgame431) · `events/GXC events (Liangguang).txt:10320` — `GXC_RCF_large_effect = yes`
- [GXC.midgame.435](GXC_events_midgame.md#gxcmidgame435) · `events/GXC events (Liangguang).txt:10494` — `GXC_RCF_large_effect = yes`
- [GXC.midgame.436](GXC_events_midgame.md#gxcmidgame436) · `events/GXC events (Liangguang).txt:10541` — `GXC_RCF_large_effect = yes`
- [GXC.midgame.440](GXC_events_midgame.md#gxcmidgame440) · `events/GXC events (Liangguang).txt:10694` — `GXC_RCF_large_effect = yes`
- [GXC.midgame.520](GXC_events_midgame.md#gxcmidgame520) · `events/GXC events (Liangguang).txt:12012` — `GXC_RCF_large_effect = yes`
- [GXC.midgame.543](GXC_events_midgame.md#gxcmidgame543) · `events/GXC events (Liangguang).txt:12607` — `GXC_RCF_large_effect = yes`
- [GXC.midgame.575](GXC_events_midgame.md#gxcmidgame575) · `events/GXC events (Liangguang).txt:14114` — `GXC_RCF_large_effect = yes`
- [GXC.midgame.594](GXC_events_midgame.md#gxcmidgame594) · `events/GXC events (Liangguang).txt:14717` — `GXC_RCF_large_effect = yes`
- [GXC.lategame.403](GXC_events_lategame.md#gxclategame403) · `events/GXC events (Liangguang).txt:17561` — `GXC_RCF_large_effect = yes`
- [GXC.lategame.405](GXC_events_lategame.md#gxclategame405) · `events/GXC events (Liangguang).txt:17626` — `GXC_RCF_large_effect = yes`
- [GXC.lategame.438](GXC_events_lategame.md#gxclategame438) · `events/GXC events (Liangguang).txt:18099` — `GXC_RCF_large_effect = yes`
- [GXC.lategame.561](GXC_events_lategame.md#gxclategame561) · `events/GXC events (Liangguang).txt:19911` — `GXC_RCF_large_effect = yes`
- [GXC.lategame.566](GXC_events_lategame.md#gxclategame566) · `events/GXC events (Liangguang).txt:20087` — `GXC_RCF_large_effect = yes`
- [GXC.endgame.026](GXC_events_endgame.md#gxcendgame026) · `events/GXC events (Liangguang).txt:23501` — `GXC_RCF_large_effect = yes`
- [GXC.endgame.026](GXC_events_endgame.md#gxcendgame026) · `events/GXC events (Liangguang).txt:23509` — `GXC_RCF_large_effect = yes`
- [GXC.endgame.103](GXC_events_endgame.md#gxcendgame103) · `events/GXC events (Liangguang).txt:23936` — `GXC_RCF_large_effect = yes`
- [GXC.endgame.204](GXC_events_endgame.md#gxcendgame204) · `events/GXC events (Liangguang).txt:24740` — `GXC_RCF_large_effect = yes`
- [GXC.endgame.205](GXC_events_endgame.md#gxcendgame205) · `events/GXC events (Liangguang).txt:24822` — `GXC_RCF_large_effect = yes`
- external · `common/characters/CHI characters.txt:1198` — `hidden_effect = { GXC_RCF_large_effect = yes }`
- [GXC_reach_out_to_overseas_contacts](GXC_focus_politics.md#gxc_reach_out_to_overseas_contacts) · `common/national_focus/GXC focus (Liangguang).txt:5576` — `GXC_RCF_large_effect = yes`
- [GXC_the_eye_of_the_storm](GXC_focus_politics.md#gxc_the_eye_of_the_storm) · `common/national_focus/GXC focus (Liangguang).txt:6376` — `GXC_RCF_large_effect = yes`
- [GXC_rally_the_intellegentsia](GXC_focus_politics.md#gxc_rally_the_intellegentsia) · `common/national_focus/GXC focus (Liangguang).txt:7004` — `GXC_RCF_large_effect = yes`
- [GXC_sway_hawaiis_ambivalence](GXC_focus_politics.md#gxc_sway_hawaiis_ambivalence) · `common/national_focus/GXC focus (Liangguang).txt:8641` — `GXC_RCF_large_effect = yes`

**Outgoing indexed references:** [GXC_RCF_mechanic_effect](GXC_effects.md#gxc_rcf_mechanic_effect)

**Original script (complete definition)**

```text
GXC_RCF_large_effect = {
	add_popularity = {
		ideology = social_liberal
		popularity = constant:party_pop.gain.large
	}
	GXC_RCF_mechanic_effect = yes
}
```


---

<a id="gxc_rcf_mega_effect"></a>
## GXC_RCF_mega_effect — `GXC_RCF_mega_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1170–1176`

**Incoming references (1)**

- [GXC.lategame.443](GXC_events_lategame.md#gxclategame443) · `events/GXC events (Liangguang).txt:18250` — `GXC_RCF_mega_effect = yes`

**Outgoing indexed references:** [GXC_RCF_mechanic_effect](GXC_effects.md#gxc_rcf_mechanic_effect)

**Original script (complete definition)**

```text
GXC_RCF_mega_effect = {
	add_popularity = {
		ideology = social_liberal
		popularity = constant:party_pop.gain.mega
	}
	GXC_RCF_mechanic_effect = yes
}
```


---

<a id="gxc_rcf_giga_effect"></a>
## GXC_RCF_giga_effect — `GXC_RCF_giga_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1177–1183`

**Incoming references (0)**


**Outgoing indexed references:** [GXC_RCF_mechanic_effect](GXC_effects.md#gxc_rcf_mechanic_effect)

**Original script (complete definition)**

```text
GXC_RCF_giga_effect = {
	add_popularity = {
		ideology = social_liberal
		popularity = constant:party_pop.gain.giga
	}
	GXC_RCF_mechanic_effect = yes
}
```


---

<a id="gxc_ppp_small_effect"></a>
## GXC_PPP_small_effect — `GXC_PPP_small_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1185–1190`

**Incoming references (36)**

- external · `events/01 China events.txt:10700` — `GXC_PPP_small_effect = yes`
- [GXC.earlygame.001](GXC_events_earlygame.md#gxcearlygame001) · `events/GXC events (Liangguang).txt:2431` — `GXC_PPP_small_effect = yes`
- [GXC.earlygame.001](GXC_events_earlygame.md#gxcearlygame001) · `events/GXC events (Liangguang).txt:2455` — `GXC_PPP_small_effect = yes`
- [GXC.earlygame.003](GXC_events_earlygame.md#gxcearlygame003) · `events/GXC events (Liangguang).txt:2535` — `GXC_PPP_small_effect = yes`
- [GXC.earlygame.052](GXC_events_earlygame.md#gxcearlygame052) · `events/GXC events (Liangguang).txt:3833` — `GXC_PPP_small_effect = yes`
- [GXC.earlygame.053](GXC_events_earlygame.md#gxcearlygame053) · `events/GXC events (Liangguang).txt:3872` — `GXC_PPP_small_effect = yes`
- [GXC.earlygame.053](GXC_events_earlygame.md#gxcearlygame053) · `events/GXC events (Liangguang).txt:3878` — `GXC_PPP_small_effect = yes`
- [GXC.earlygame.054](GXC_events_earlygame.md#gxcearlygame054) · `events/GXC events (Liangguang).txt:3930` — `GXC_PPP_small_effect = yes`
- [GXC.earlygame.055](GXC_events_earlygame.md#gxcearlygame055) · `events/GXC events (Liangguang).txt:3947` — `GXC_PPP_small_effect = yes`
- [GXC.earlygame.223](GXC_events_earlygame.md#gxcearlygame223) · `events/GXC events (Liangguang).txt:5265` — `GXC_PPP_small_effect = yes`
- [GXC.earlygame.270](GXC_events_earlygame.md#gxcearlygame270) · `events/GXC events (Liangguang).txt:5683` — `GXC_PPP_small_effect = yes`
- [GXC.earlygame.271](GXC_events_earlygame.md#gxcearlygame271) · `events/GXC events (Liangguang).txt:5723` — `GXC_PPP_small_effect = yes`
- [GXC.earlygame.465](GXC_events_earlygame.md#gxcearlygame465) · `events/GXC events (Liangguang).txt:7357` — `GXC_PPP_small_effect = yes`
- [GXC.earlygame.466](GXC_events_earlygame.md#gxcearlygame466) · `events/GXC events (Liangguang).txt:7390` — `GXC_PPP_small_effect = yes`
- [GXC.earlygame.467](GXC_events_earlygame.md#gxcearlygame467) · `events/GXC events (Liangguang).txt:7425` — `GXC_PPP_small_effect = yes`
- [GXC.midgame.522](GXC_events_midgame.md#gxcmidgame522) · `events/GXC events (Liangguang).txt:12134` — `GXC_PPP_small_effect = yes`
- [GXC.midgame.544](GXC_events_midgame.md#gxcmidgame544) · `events/GXC events (Liangguang).txt:12644` — `GXC_PPP_small_effect = yes`
- [GXC.midgame.547](GXC_events_midgame.md#gxcmidgame547) · `events/GXC events (Liangguang).txt:12756` — `GXC_PPP_small_effect = yes`
- [GXC.midgame.571](GXC_events_midgame.md#gxcmidgame571) · `events/GXC events (Liangguang).txt:13937` — `GXC_PPP_small_effect = yes`
- [GXC.midgame.571](GXC_events_midgame.md#gxcmidgame571) · `events/GXC events (Liangguang).txt:13945` — `GXC_PPP_small_effect = yes`
- [GXC.midgame.581](GXC_events_midgame.md#gxcmidgame581) · `events/GXC events (Liangguang).txt:14311` — `GXC_PPP_small_effect = yes`
- [GXC.midgame.584](GXC_events_midgame.md#gxcmidgame584) · `events/GXC events (Liangguang).txt:14407` — `GXC_PPP_small_effect = yes`
- [GXC.lategame.000](GXC_events_lategame.md#gxclategame000) · `events/GXC events (Liangguang).txt:16756` — `GXC_PPP_small_effect = yes`
- [GXC.lategame.464](GXC_events_lategame.md#gxclategame464) · `events/GXC events (Liangguang).txt:18659` — `GXC_PPP_small_effect = yes`
- [GXC.lategame.572](GXC_events_lategame.md#gxclategame572) · `events/GXC events (Liangguang).txt:20210` — `GXC_PPP_small_effect = yes`
- [GXC.endgame.242](GXC_events_endgame.md#gxcendgame242) · `events/GXC events (Liangguang).txt:25175` — `GXC_PPP_small_effect = yes`
- [GXC.endgame.243](GXC_events_endgame.md#gxcendgame243) · `events/GXC events (Liangguang).txt:25198` — `GXC_PPP_small_effect = yes`
- [GXC.endgame.244](GXC_events_endgame.md#gxcendgame244) · `events/GXC events (Liangguang).txt:25220` — `GXC_PPP_small_effect = yes`
- external · `common/characters/CHI characters.txt:412` — `hidden_effect = { GXC_PPP_small_effect = yes }`
- external · `common/characters/YUN characters.txt:518` — `hidden_effect = { GXC_PPP_small_effect = yes }`
- external · `common/characters/YUN characters.txt:563` — `hidden_effect = { GXC_PPP_small_effect = yes }`
- external · `common/characters/YUN characters.txt:625` — `hidden_effect = { GXC_PPP_small_effect = yes }`
- external · `common/characters/GXC characters.txt:1236` — `hidden_effect = { GXC_PPP_small_effect = yes }`
- external · `common/characters/GXC characters.txt:1292` — `hidden_effect = { GXC_PPP_small_effect = yes }`
- external · `common/characters/SIK characters.txt:167` — `hidden_effect = { GXC_PPP_small_effect = yes }`
- Remaining 1 in `references.jsonl`.

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_PPP_small_effect = {
	add_popularity = {
		ideology = social_democrat
		popularity = constant:party_pop.gain.small
	}
}
```


---

<a id="gxc_ppp_medium_effect"></a>
## GXC_PPP_medium_effect — `GXC_PPP_medium_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1191–1196`

**Incoming references (68)**

- [GXC.earlygame.042](GXC_events_earlygame.md#gxcearlygame042) · `events/GXC events (Liangguang).txt:3362` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.053](GXC_events_earlygame.md#gxcearlygame053) · `events/GXC events (Liangguang).txt:3859` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.071](GXC_events_earlygame.md#gxcearlygame071) · `events/GXC events (Liangguang).txt:4083` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.074](GXC_events_earlygame.md#gxcearlygame074) · `events/GXC events (Liangguang).txt:4179` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.074](GXC_events_earlygame.md#gxcearlygame074) · `events/GXC events (Liangguang).txt:4188` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.090](GXC_events_earlygame.md#gxcearlygame090) · `events/GXC events (Liangguang).txt:4230` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.201](GXC_events_earlygame.md#gxcearlygame201) · `events/GXC events (Liangguang).txt:4825` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.202](GXC_events_earlygame.md#gxcearlygame202) · `events/GXC events (Liangguang).txt:4886` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.203](GXC_events_earlygame.md#gxcearlygame203) · `events/GXC events (Liangguang).txt:4960` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.221](GXC_events_earlygame.md#gxcearlygame221) · `events/GXC events (Liangguang).txt:5069` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.222](GXC_events_earlygame.md#gxcearlygame222) · `events/GXC events (Liangguang).txt:5190` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.224](GXC_events_earlygame.md#gxcearlygame224) · `events/GXC events (Liangguang).txt:5332` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.242](GXC_events_earlygame.md#gxcearlygame242) · `events/GXC events (Liangguang).txt:5517` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.273](GXC_events_earlygame.md#gxcearlygame273) · `events/GXC events (Liangguang).txt:5779` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.275](GXC_events_earlygame.md#gxcearlygame275) · `events/GXC events (Liangguang).txt:5842` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.290](GXC_events_earlygame.md#gxcearlygame290) · `events/GXC events (Liangguang).txt:5885` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.290](GXC_events_earlygame.md#gxcearlygame290) · `events/GXC events (Liangguang).txt:5911` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.402](GXC_events_earlygame.md#gxcearlygame402) · `events/GXC events (Liangguang).txt:6559` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.403](GXC_events_earlygame.md#gxcearlygame403) · `events/GXC events (Liangguang).txt:6600` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.404](GXC_events_earlygame.md#gxcearlygame404) · `events/GXC events (Liangguang).txt:6657` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.405](GXC_events_earlygame.md#gxcearlygame405) · `events/GXC events (Liangguang).txt:6685` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.430](GXC_events_earlygame.md#gxcearlygame430) · `events/GXC events (Liangguang).txt:6719` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.430](GXC_events_earlygame.md#gxcearlygame430) · `events/GXC events (Liangguang).txt:6730` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.465](GXC_events_earlygame.md#gxcearlygame465) · `events/GXC events (Liangguang).txt:7346` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.466](GXC_events_earlygame.md#gxcearlygame466) · `events/GXC events (Liangguang).txt:7379` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.467](GXC_events_earlygame.md#gxcearlygame467) · `events/GXC events (Liangguang).txt:7413` — `GXC_PPP_medium_effect = yes`
- [GXC.earlygame.468](GXC_events_earlygame.md#gxcearlygame468) · `events/GXC events (Liangguang).txt:7465` — `GXC_PPP_medium_effect = yes`
- [GXC.midgame.431](GXC_events_midgame.md#gxcmidgame431) · `events/GXC events (Liangguang).txt:10321` — `GXC_PPP_medium_effect = yes`
- [GXC.midgame.521](GXC_events_midgame.md#gxcmidgame521) · `events/GXC events (Liangguang).txt:12082` — `GXC_PPP_medium_effect = yes`
- [GXC.midgame.540](GXC_events_midgame.md#gxcmidgame540) · `events/GXC events (Liangguang).txt:12434` — `GXC_PPP_medium_effect = yes`
- [GXC.midgame.541](GXC_events_midgame.md#gxcmidgame541) · `events/GXC events (Liangguang).txt:12479` — `GXC_PPP_medium_effect = yes`
- [GXC.midgame.543](GXC_events_midgame.md#gxcmidgame543) · `events/GXC events (Liangguang).txt:12600` — `GXC_PPP_medium_effect = yes`
- [GXC.midgame.571](GXC_events_midgame.md#gxcmidgame571) · `events/GXC events (Liangguang).txt:13928` — `GXC_PPP_medium_effect = yes`
- [GXC.midgame.572](GXC_events_midgame.md#gxcmidgame572) · `events/GXC events (Liangguang).txt:13976` — `GXC_PPP_medium_effect = yes`
- [GXC.midgame.573](GXC_events_midgame.md#gxcmidgame573) · `events/GXC events (Liangguang).txt:14024` — `GXC_PPP_medium_effect = yes`
- Remaining 33 in `references.jsonl`.

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_PPP_medium_effect = {
	add_popularity = {
		ideology = social_democrat
		popularity = constant:party_pop.gain.medium
	}
}
```


---

<a id="gxc_ppp_large_effect"></a>
## GXC_PPP_large_effect — `GXC_PPP_large_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1197–1202`

**Incoming references (37)**

- [GXC.earlygame.001](GXC_events_earlygame.md#gxcearlygame001) · `events/GXC events (Liangguang).txt:2460` — `GXC_PPP_large_effect = yes`
- [GXC.earlygame.003](GXC_events_earlygame.md#gxcearlygame003) · `events/GXC events (Liangguang).txt:2540` — `GXC_PPP_large_effect = yes`
- [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) · `events/GXC events (Liangguang).txt:2692` — `GXC_PPP_large_effect = yes`
- [GXC.earlygame.012](GXC_events_earlygame.md#gxcearlygame012) · `events/GXC events (Liangguang).txt:2784` — `GXC_PPP_large_effect = yes`
- [GXC.earlygame.051](GXC_events_earlygame.md#gxcearlygame051) · `events/GXC events (Liangguang).txt:3787` — `GXC_PPP_large_effect = yes`
- [GXC.earlygame.070](GXC_events_earlygame.md#gxcearlygame070) · `events/GXC events (Liangguang).txt:4052` — `GXC_PPP_large_effect = yes`
- [GXC.earlygame.251](GXC_events_earlygame.md#gxcearlygame251) · `events/GXC events (Liangguang).txt:5598` — `GXC_PPP_large_effect = yes`
- [GXC.earlygame.272](GXC_events_earlygame.md#gxcearlygame272) · `events/GXC events (Liangguang).txt:5746` — `GXC_PPP_large_effect = yes`
- [GXC.earlygame.432](GXC_events_earlygame.md#gxcearlygame432) · `events/GXC events (Liangguang).txt:6824` — `GXC_PPP_large_effect = yes`
- [GXC.earlygame.432](GXC_events_earlygame.md#gxcearlygame432) · `events/GXC events (Liangguang).txt:6835` — `GXC_PPP_large_effect = yes`
- [GXC.earlygame.468](GXC_events_earlygame.md#gxcearlygame468) · `events/GXC events (Liangguang).txt:7451` — `GXC_PPP_large_effect = yes`
- [GXC.midgame.543](GXC_events_midgame.md#gxcmidgame543) · `events/GXC events (Liangguang).txt:12606` — `GXC_PPP_large_effect = yes`
- [GXC.midgame.544](GXC_events_midgame.md#gxcmidgame544) · `events/GXC events (Liangguang).txt:12637` — `GXC_PPP_large_effect = yes`
- [GXC.midgame.551](GXC_events_midgame.md#gxcmidgame551) · `events/GXC events (Liangguang).txt:13023` — `GXC_PPP_large_effect = yes`
- [GXC.midgame.555](GXC_events_midgame.md#gxcmidgame555) · `events/GXC events (Liangguang).txt:13267` — `GXC_PPP_large_effect = yes`
- [GXC.midgame.576](GXC_events_midgame.md#gxcmidgame576) · `events/GXC events (Liangguang).txt:14162` — `GXC_PPP_large_effect = yes`
- [GXC.midgame.590](GXC_events_midgame.md#gxcmidgame590) · `events/GXC events (Liangguang).txt:14466` — `GXC_PPP_large_effect = yes`
- [GXC.midgame.590](GXC_events_midgame.md#gxcmidgame590) · `events/GXC events (Liangguang).txt:14492` — `GXC_PPP_large_effect = yes`
- [GXC.lategame.561](GXC_events_lategame.md#gxclategame561) · `events/GXC events (Liangguang).txt:19922` — `GXC_PPP_large_effect = yes`
- [GXC.lategame.566](GXC_events_lategame.md#gxclategame566) · `events/GXC events (Liangguang).txt:20086` — `GXC_PPP_large_effect = yes`
- [GXC.endgame.004](GXC_events_endgame.md#gxcendgame004) · `events/GXC events (Liangguang).txt:23148` — `GXC_PPP_large_effect = yes`
- [GXC.endgame.204](GXC_events_endgame.md#gxcendgame204) · `events/GXC events (Liangguang).txt:24711` — `GXC_PPP_large_effect = yes`
- [GXC.endgame.205](GXC_events_endgame.md#gxcendgame205) · `events/GXC events (Liangguang).txt:24793` — `GXC_PPP_large_effect = yes`
- [GXC.endgame.206](GXC_events_endgame.md#gxcendgame206) · `events/GXC events (Liangguang).txt:24881` — `GXC_PPP_large_effect = yes`
- [GXC.endgame.222](GXC_events_endgame.md#gxcendgame222) · `events/GXC events (Liangguang).txt:24957` — `GXC_PPP_large_effect = yes`
- [GXC.endgame.223](GXC_events_endgame.md#gxcendgame223) · `events/GXC events (Liangguang).txt:24983` — `GXC_PPP_large_effect = yes`
- [GXC.endgame.224](GXC_events_endgame.md#gxcendgame224) · `events/GXC events (Liangguang).txt:25007` — `GXC_PPP_large_effect = yes`
- [GXC.endgame.225](GXC_events_endgame.md#gxcendgame225) · `events/GXC events (Liangguang).txt:25027` — `GXC_PPP_large_effect = yes`
- [GXC.endgame.226](GXC_events_endgame.md#gxcendgame226) · `events/GXC events (Liangguang).txt:25050` — `GXC_PPP_large_effect = yes`
- [GXC.endgame.227](GXC_events_endgame.md#gxcendgame227) · `events/GXC events (Liangguang).txt:25073` — `GXC_PPP_large_effect = yes`
- external · `common/characters/GXC characters.txt:1171` — `hidden_effect = { GXC_PPP_large_effect = yes }`
- [GXC_kuomintang_united_front](GXC_focus_politics.md#gxc_kuomintang_united_front) · `common/national_focus/GXC focus (Liangguang).txt:5675` — `GXC_PPP_large_effect = yes`
- [GXC_rally_the_mass_movement](GXC_focus_politics.md#gxc_rally_the_mass_movement) · `common/national_focus/GXC focus (Liangguang).txt:5729` — `GXC_PPP_large_effect = yes`
- [GXC_rally_the_intellegentsia](GXC_focus_politics.md#gxc_rally_the_intellegentsia) · `common/national_focus/GXC focus (Liangguang).txt:7003` — `GXC_PPP_large_effect = yes`
- [GXC_reorganise_new_fourth_army](GXC_focus_politics.md#gxc_reorganise_new_fourth_army) · `common/national_focus/GXC focus (Liangguang).txt:7089` — `GXC_PPP_large_effect = yes`
- Remaining 2 in `references.jsonl`.

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_PPP_large_effect = {
	add_popularity = {
		ideology = social_democrat
		popularity = constant:party_pop.gain.large
	}
}
```


---

<a id="gxc_ppp_mega_effect"></a>
## GXC_PPP_mega_effect — `GXC_PPP_mega_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1203–1208`

**Incoming references (6)**

- [GXC.midgame.521](GXC_events_midgame.md#gxcmidgame521) · `events/GXC events (Liangguang).txt:12072` — `GXC_PPP_mega_effect = yes`
- [GXC.midgame.550](GXC_events_midgame.md#gxcmidgame550) · `events/GXC events (Liangguang).txt:12964` — `GXC_PPP_mega_effect = yes`
- [GXC.endgame.005](GXC_events_endgame.md#gxcendgame005) · `events/GXC events (Liangguang).txt:23210` — `GXC_PPP_mega_effect = yes`
- [GXC.endgame.204](GXC_events_endgame.md#gxcendgame204) · `events/GXC events (Liangguang).txt:24766` — `GXC_PPP_mega_effect = yes`
- [GXC.endgame.205](GXC_events_endgame.md#gxcendgame205) · `events/GXC events (Liangguang).txt:24849` — `GXC_PPP_mega_effect = yes`
- [GXC_kuomintang_united_front](GXC_focus_politics.md#gxc_kuomintang_united_front) · `common/national_focus/GXC focus (Liangguang).txt:5682` — `GXC_PPP_mega_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_PPP_mega_effect = {
	add_popularity = {
		ideology = social_democrat
		popularity = constant:party_pop.gain.mega
	}
}
```


---

<a id="gxc_ppp_giga_effect"></a>
## GXC_PPP_giga_effect — `GXC_PPP_giga_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1209–1214`

**Incoming references (0)**


**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_PPP_giga_effect = {
	add_popularity = {
		ideology = social_democrat
		popularity = constant:party_pop.gain.giga
	}
}
```


---

<a id="gxc_gpa_small_effect"></a>
## GXC_GPA_small_effect — `GXC_GPA_small_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1217–1222`

**Incoming references (21)**

- external · `events/01 China events.txt:10678` — `GXC_GPA_small_effect = yes`
- [GXC.earlygame.012](GXC_events_earlygame.md#gxcearlygame012) · `events/GXC events (Liangguang).txt:2819` — `GXC_GPA_small_effect = yes`
- [GXC.earlygame.270](GXC_events_earlygame.md#gxcearlygame270) · `events/GXC events (Liangguang).txt:5682` — `GXC_GPA_small_effect = yes`
- [GXC.earlygame.274](GXC_events_earlygame.md#gxcearlygame274) · `events/GXC events (Liangguang).txt:5815` — `GXC_GPA_small_effect = yes`
- [GXC.earlygame.432](GXC_events_earlygame.md#gxcearlygame432) · `events/GXC events (Liangguang).txt:6840` — `GXC_GPA_small_effect = yes`
- [GXC.midgame.545](GXC_events_midgame.md#gxcmidgame545) · `events/GXC events (Liangguang).txt:12678` — `GXC_GPA_small_effect = yes`
- [GXC.midgame.572](GXC_events_midgame.md#gxcmidgame572) · `events/GXC events (Liangguang).txt:13977` — `GXC_GPA_small_effect = yes`
- [GXC.midgame.572](GXC_events_midgame.md#gxcmidgame572) · `events/GXC events (Liangguang).txt:13985` — `GXC_GPA_small_effect = yes`
- [GXC.midgame.591](GXC_events_midgame.md#gxcmidgame591) · `events/GXC events (Liangguang).txt:14517` — `GXC_GPA_small_effect = yes`
- [GXC.endgame.220](GXC_events_endgame.md#gxcendgame220) · `events/GXC events (Liangguang).txt:24912` — `GXC_GPA_small_effect = yes`
- [GXC.endgame.242](GXC_events_endgame.md#gxcendgame242) · `events/GXC events (Liangguang).txt:25169` — `GXC_GPA_small_effect = yes`
- external · `common/characters/CHI characters.txt:1735` — `hidden_effect = { GXC_GPA_small_effect = yes }`
- external · `common/characters/CHI characters.txt:1740` — `hidden_effect = { GXC_GPA_small_effect = yes }`
- external · `common/characters/YUN characters.txt:382` — `hidden_effect = { GXC_GPA_small_effect = yes }`
- external · `common/characters/YUN characters.txt:435` — `hidden_effect = { GXC_GPA_small_effect = yes }`
- external · `common/characters/GXC characters.txt:1380` — `hidden_effect = { GXC_GPA_small_effect = yes }`
- external · `common/characters/GXC characters.txt:1443` — `hidden_effect = { GXC_GPA_small_effect = yes }`
- external · `common/characters/GXC characters.txt:1481` — `hidden_effect = { GXC_GPA_small_effect = yes }`
- external · `common/characters/GXC characters.txt:1519` — `hidden_effect = { GXC_GPA_small_effect = yes }`
- external · `common/characters/GXC characters.txt:1576` — `hidden_effect = { GXC_GPA_small_effect = yes }`
- external · `common/characters/GXC characters.txt:1605` — `hidden_effect = { GXC_GPA_small_effect = yes }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_GPA_small_effect = {
	add_popularity = {
		ideology = syndicalist
		popularity = constant:party_pop.gain.small
	}
}
```


---

<a id="gxc_gpa_medium_effect"></a>
## GXC_GPA_medium_effect — `GXC_GPA_medium_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1223–1228`

**Incoming references (49)**

- [GXC.earlygame.003](GXC_events_earlygame.md#gxcearlygame003) · `events/GXC events (Liangguang).txt:2569` — `GXC_GPA_medium_effect = yes`
- [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) · `events/GXC events (Liangguang).txt:2735` — `GXC_GPA_medium_effect = yes`
- [GXC.earlygame.042](GXC_events_earlygame.md#gxcearlygame042) · `events/GXC events (Liangguang).txt:3402` — `GXC_GPA_medium_effect = yes`
- [GXC.earlygame.052](GXC_events_earlygame.md#gxcearlygame052) · `events/GXC events (Liangguang).txt:3816` — `GXC_GPA_medium_effect = yes`
- [GXC.earlygame.053](GXC_events_earlygame.md#gxcearlygame053) · `events/GXC events (Liangguang).txt:3876` — `GXC_GPA_medium_effect = yes`
- [GXC.earlygame.070](GXC_events_earlygame.md#gxcearlygame070) · `events/GXC events (Liangguang).txt:4021` — `GXC_GPA_medium_effect = yes`
- [GXC.earlygame.071](GXC_events_earlygame.md#gxcearlygame071) · `events/GXC events (Liangguang).txt:4098` — `GXC_GPA_medium_effect = yes`
- [GXC.earlygame.074](GXC_events_earlygame.md#gxcearlygame074) · `events/GXC events (Liangguang).txt:4192` — `GXC_GPA_medium_effect = yes`
- [GXC.earlygame.224](GXC_events_earlygame.md#gxcearlygame224) · `events/GXC events (Liangguang).txt:5333` — `GXC_GPA_medium_effect = yes`
- [GXC.earlygame.271](GXC_events_earlygame.md#gxcearlygame271) · `events/GXC events (Liangguang).txt:5722` — `GXC_GPA_medium_effect = yes`
- [GXC.earlygame.290](GXC_events_earlygame.md#gxcearlygame290) · `events/GXC events (Liangguang).txt:5916` — `GXC_GPA_medium_effect = yes`
- [GXC.earlygame.430](GXC_events_earlygame.md#gxcearlygame430) · `events/GXC events (Liangguang).txt:6733` — `GXC_GPA_medium_effect = yes`
- [GXC.midgame.540](GXC_events_midgame.md#gxcmidgame540) · `events/GXC events (Liangguang).txt:12443` — `GXC_GPA_medium_effect = yes`
- [GXC.midgame.541](GXC_events_midgame.md#gxcmidgame541) · `events/GXC events (Liangguang).txt:12480` — `GXC_GPA_medium_effect = yes`
- [GXC.midgame.543](GXC_events_midgame.md#gxcmidgame543) · `events/GXC events (Liangguang).txt:12572` — `GXC_GPA_medium_effect = yes`
- [GXC.midgame.571](GXC_events_midgame.md#gxcmidgame571) · `events/GXC events (Liangguang).txt:13936` — `GXC_GPA_medium_effect = yes`
- [GXC.midgame.572](GXC_events_midgame.md#gxcmidgame572) · `events/GXC events (Liangguang).txt:13992` — `GXC_GPA_medium_effect = yes`
- [GXC.midgame.573](GXC_events_midgame.md#gxcmidgame573) · `events/GXC events (Liangguang).txt:14040` — `GXC_GPA_medium_effect = yes`
- [GXC.midgame.574](GXC_events_midgame.md#gxcmidgame574) · `events/GXC events (Liangguang).txt:14081` — `GXC_GPA_medium_effect = yes`
- [GXC.midgame.577](GXC_events_midgame.md#gxcmidgame577) · `events/GXC events (Liangguang).txt:14249` — `GXC_GPA_medium_effect = yes`
- [GXC.midgame.580](GXC_events_midgame.md#gxcmidgame580) · `events/GXC events (Liangguang).txt:14289` — `GXC_GPA_medium_effect = yes`
- [GXC.midgame.581](GXC_events_midgame.md#gxcmidgame581) · `events/GXC events (Liangguang).txt:14310` — `GXC_GPA_medium_effect = yes`
- [GXC.midgame.582](GXC_events_midgame.md#gxcmidgame582) · `events/GXC events (Liangguang).txt:14338` — `GXC_GPA_medium_effect = yes`
- [GXC.midgame.583](GXC_events_midgame.md#gxcmidgame583) · `events/GXC events (Liangguang).txt:14381` — `GXC_GPA_medium_effect = yes`
- [GXC.midgame.584](GXC_events_midgame.md#gxcmidgame584) · `events/GXC events (Liangguang).txt:14401` — `GXC_GPA_medium_effect = yes`
- [GXC.midgame.585](GXC_events_midgame.md#gxcmidgame585) · `events/GXC events (Liangguang).txt:14429` — `GXC_GPA_medium_effect = yes`
- [GXC.midgame.590](GXC_events_midgame.md#gxcmidgame590) · `events/GXC events (Liangguang).txt:14488` — `GXC_GPA_medium_effect = yes`
- [GXC.midgame.591](GXC_events_midgame.md#gxcmidgame591) · `events/GXC events (Liangguang).txt:14530` — `GXC_GPA_medium_effect = yes`
- [GXC.midgame.592](GXC_events_midgame.md#gxcmidgame592) · `events/GXC events (Liangguang).txt:14578` — `GXC_GPA_medium_effect = yes`
- [GXC.midgame.593](GXC_events_midgame.md#gxcmidgame593) · `events/GXC events (Liangguang).txt:14636` — `GXC_GPA_medium_effect = yes`
- [GXC.midgame.594](GXC_events_midgame.md#gxcmidgame594) · `events/GXC events (Liangguang).txt:14698` — `GXC_GPA_medium_effect = yes`
- [GXC.lategame.053](GXC_events_lategame.md#gxclategame053) · `events/GXC events (Liangguang).txt:17205` — `GXC_GPA_medium_effect = yes`
- [GXC.endgame.204](GXC_events_endgame.md#gxcendgame204) · `events/GXC events (Liangguang).txt:24724` — `GXC_GPA_medium_effect = yes`
- [GXC.endgame.205](GXC_events_endgame.md#gxcendgame205) · `events/GXC events (Liangguang).txt:24805` — `GXC_GPA_medium_effect = yes`
- [GXC.endgame.206](GXC_events_endgame.md#gxcendgame206) · `events/GXC events (Liangguang).txt:24882` — `GXC_GPA_medium_effect = yes`
- Remaining 14 in `references.jsonl`.

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_GPA_medium_effect = {
	add_popularity = {
		ideology = syndicalist
		popularity = constant:party_pop.gain.medium
	}
}
```


---

<a id="gxc_gpa_large_effect"></a>
## GXC_GPA_large_effect — `GXC_GPA_large_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1229–1234`

**Incoming references (7)**

- [GXC.earlygame.054](GXC_events_earlygame.md#gxcearlygame054) · `events/GXC events (Liangguang).txt:3929` — `GXC_GPA_large_effect = yes`
- [GXC.earlygame.251](GXC_events_earlygame.md#gxcearlygame251) · `events/GXC events (Liangguang).txt:5589` — `GXC_GPA_large_effect = yes`
- [GXC.midgame.543](GXC_events_midgame.md#gxcmidgame543) · `events/GXC events (Liangguang).txt:12578` — `GXC_GPA_large_effect = yes`
- [GXC.midgame.545](GXC_events_midgame.md#gxcmidgame545) · `events/GXC events (Liangguang).txt:12669` — `GXC_GPA_large_effect = yes`
- [GXC.midgame.551](GXC_events_midgame.md#gxcmidgame551) · `events/GXC events (Liangguang).txt:13030` — `GXC_GPA_large_effect = yes`
- [GXC.midgame.553](GXC_events_midgame.md#gxcmidgame553) · `events/GXC events (Liangguang).txt:13174` — `GXC_GPA_large_effect = yes`
- [GXC.midgame.576](GXC_events_midgame.md#gxcmidgame576) · `events/GXC events (Liangguang).txt:14190` — `GXC_GPA_large_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_GPA_large_effect = {
	add_popularity = {
		ideology = syndicalist
		popularity = constant:party_pop.gain.large
	}
}
```


---

<a id="gxc_gpa_mega_effect"></a>
## GXC_GPA_mega_effect — `GXC_GPA_mega_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1235–1240`

**Incoming references (5)**

- [GXC.midgame.548](GXC_events_midgame.md#gxcmidgame548) · `events/GXC events (Liangguang).txt:12808` — `GXC_GPA_mega_effect = yes`
- [GXC.midgame.576](GXC_events_midgame.md#gxcmidgame576) · `events/GXC events (Liangguang).txt:14186` — `GXC_GPA_mega_effect = yes`
- [GXC.lategame.562](GXC_events_lategame.md#gxclategame562) · `events/GXC events (Liangguang).txt:19946` — `GXC_GPA_mega_effect = yes`
- [GXC.endgame.204](GXC_events_endgame.md#gxcendgame204) · `events/GXC events (Liangguang).txt:24769` — `GXC_GPA_mega_effect = yes`
- [GXC.endgame.205](GXC_events_endgame.md#gxcendgame205) · `events/GXC events (Liangguang).txt:24852` — `GXC_GPA_mega_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_GPA_mega_effect = {
	add_popularity = {
		ideology = syndicalist
		popularity = constant:party_pop.gain.mega
	}
}
```


---

<a id="gxc_gpa_giga_effect"></a>
## GXC_GPA_giga_effect — `GXC_GPA_giga_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1241–1246`

**Incoming references (0)**


**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_GPA_giga_effect = {
	add_popularity = {
		ideology = syndicalist
		popularity = constant:party_pop.gain.giga
	}
}
```


---

<a id="gxc_gfa_small_effect"></a>
## GXC_GFA_small_effect — `GXC_GFA_small_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1249–1254`

**Incoming references (23)**

- [GXC.earlygame.012](GXC_events_earlygame.md#gxcearlygame012) · `events/GXC events (Liangguang).txt:2818` — `GXC_GFA_small_effect = yes`
- [GXC.earlygame.042](GXC_events_earlygame.md#gxcearlygame042) · `events/GXC events (Liangguang).txt:3401` — `GXC_GFA_small_effect = yes`
- [GXC.earlygame.271](GXC_events_earlygame.md#gxcearlygame271) · `events/GXC events (Liangguang).txt:5721` — `GXC_GFA_small_effect = yes`
- [GXC.earlygame.274](GXC_events_earlygame.md#gxcearlygame274) · `events/GXC events (Liangguang).txt:5814` — `GXC_GFA_small_effect = yes`
- [GXC.earlygame.432](GXC_events_earlygame.md#gxcearlygame432) · `events/GXC events (Liangguang).txt:6836` — `GXC_GFA_small_effect = yes`
- [GXC.earlygame.465](GXC_events_earlygame.md#gxcearlygame465) · `events/GXC events (Liangguang).txt:7358` — `GXC_GFA_small_effect = yes`
- [GXC.midgame.546](GXC_events_midgame.md#gxcmidgame546) · `events/GXC events (Liangguang).txt:12715` — `GXC_GFA_small_effect = yes`
- [GXC.midgame.573](GXC_events_midgame.md#gxcmidgame573) · `events/GXC events (Liangguang).txt:14025` — `GXC_GFA_small_effect = yes`
- [GXC.midgame.573](GXC_events_midgame.md#gxcmidgame573) · `events/GXC events (Liangguang).txt:14041` — `GXC_GFA_small_effect = yes`
- [GXC.midgame.591](GXC_events_midgame.md#gxcmidgame591) · `events/GXC events (Liangguang).txt:14516` — `GXC_GFA_small_effect = yes`
- [GXC.midgame.591](GXC_events_midgame.md#gxcmidgame591) · `events/GXC events (Liangguang).txt:14532` — `GXC_GFA_small_effect = yes`
- [GXC.midgame.591](GXC_events_midgame.md#gxcmidgame591) · `events/GXC events (Liangguang).txt:14549` — `GXC_GFA_small_effect = yes`
- [GXC.endgame.220](GXC_events_endgame.md#gxcendgame220) · `events/GXC events (Liangguang).txt:24911` — `GXC_GFA_small_effect = yes`
- [GXC.endgame.242](GXC_events_endgame.md#gxcendgame242) · `events/GXC events (Liangguang).txt:25176` — `GXC_GFA_small_effect = yes`
- external · `common/characters/GXC characters.txt:1775` — `hidden_effect = { GXC_GFA_small_effect = yes }`
- external · `common/characters/GXC characters.txt:1951` — `hidden_effect = { GXC_GFA_small_effect = yes }`
- external · `common/characters/GXC characters.txt:1988` — `hidden_effect = { GXC_GFA_small_effect = yes }`
- external · `common/decisions/01 KMT decisions.txt:2695` — `GXC_GFA_small_effect = yes`
- external · `common/decisions/01 KMT decisions.txt:2777` — `GXC_GFA_small_effect = yes`
- external · `common/decisions/01 KMT decisions.txt:3005` — `GXC_GFA_small_effect = yes`
- external · `common/decisions/01 KMT decisions.txt:3083` — `GXC_GFA_small_effect = yes`
- external · `common/decisions/01 KMT decisions.txt:4380` — `GXC_GFA_small_effect = yes`
- external · `common/decisions/01 KMT decisions.txt:4462` — `GXC_GFA_small_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_GFA_small_effect = {
	add_popularity = {
		ideology = radical_socialist
		popularity = constant:party_pop.gain.small
	}
}
```


---

<a id="gxc_gfa_medium_effect"></a>
## GXC_GFA_medium_effect — `GXC_GFA_medium_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1255–1260`

**Incoming references (43)**

- [GXC.earlygame.003](GXC_events_earlygame.md#gxcearlygame003) · `events/GXC events (Liangguang).txt:2570` — `GXC_GFA_medium_effect = yes`
- [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) · `events/GXC events (Liangguang).txt:2734` — `GXC_GFA_medium_effect = yes`
- [GXC.earlygame.051](GXC_events_earlygame.md#gxcearlygame051) · `events/GXC events (Liangguang).txt:3764` — `GXC_GFA_medium_effect = yes`
- [GXC.earlygame.054](GXC_events_earlygame.md#gxcearlygame054) · `events/GXC events (Liangguang).txt:3910` — `GXC_GFA_medium_effect = yes`
- [GXC.earlygame.070](GXC_events_earlygame.md#gxcearlygame070) · `events/GXC events (Liangguang).txt:4022` — `GXC_GFA_medium_effect = yes`
- [GXC.earlygame.071](GXC_events_earlygame.md#gxcearlygame071) · `events/GXC events (Liangguang).txt:4099` — `GXC_GFA_medium_effect = yes`
- [GXC.earlygame.200](GXC_events_earlygame.md#gxcearlygame200) · `events/GXC events (Liangguang).txt:4706` — `GXC_GFA_medium_effect = yes`
- [GXC.earlygame.222](GXC_events_earlygame.md#gxcearlygame222) · `events/GXC events (Liangguang).txt:5157` — `GXC_GFA_medium_effect = yes`
- [GXC.earlygame.270](GXC_events_earlygame.md#gxcearlygame270) · `events/GXC events (Liangguang).txt:5681` — `GXC_GFA_medium_effect = yes`
- [GXC.earlygame.430](GXC_events_earlygame.md#gxcearlygame430) · `events/GXC events (Liangguang).txt:6734` — `GXC_GFA_medium_effect = yes`
- [GXC.earlygame.465](GXC_events_earlygame.md#gxcearlygame465) · `events/GXC events (Liangguang).txt:7347` — `GXC_GFA_medium_effect = yes`
- [GXC.midgame.540](GXC_events_midgame.md#gxcmidgame540) · `events/GXC events (Liangguang).txt:12444` — `GXC_GFA_medium_effect = yes`
- [GXC.midgame.541](GXC_events_midgame.md#gxcmidgame541) · `events/GXC events (Liangguang).txt:12488` — `GXC_GFA_medium_effect = yes`
- [GXC.midgame.543](GXC_events_midgame.md#gxcmidgame543) · `events/GXC events (Liangguang).txt:12573` — `GXC_GFA_medium_effect = yes`
- [GXC.midgame.571](GXC_events_midgame.md#gxcmidgame571) · `events/GXC events (Liangguang).txt:13944` — `GXC_GFA_medium_effect = yes`
- [GXC.midgame.572](GXC_events_midgame.md#gxcmidgame572) · `events/GXC events (Liangguang).txt:13984` — `GXC_GFA_medium_effect = yes`
- [GXC.midgame.573](GXC_events_midgame.md#gxcmidgame573) · `events/GXC events (Liangguang).txt:14032` — `GXC_GFA_medium_effect = yes`
- [GXC.midgame.574](GXC_events_midgame.md#gxcmidgame574) · `events/GXC events (Liangguang).txt:14082` — `GXC_GFA_medium_effect = yes`
- [GXC.midgame.577](GXC_events_midgame.md#gxcmidgame577) · `events/GXC events (Liangguang).txt:14241` — `GXC_GFA_medium_effect = yes`
- [GXC.midgame.580](GXC_events_midgame.md#gxcmidgame580) · `events/GXC events (Liangguang).txt:14279` — `GXC_GFA_medium_effect = yes`
- [GXC.midgame.581](GXC_events_midgame.md#gxcmidgame581) · `events/GXC events (Liangguang).txt:14309` — `GXC_GFA_medium_effect = yes`
- [GXC.midgame.583](GXC_events_midgame.md#gxcmidgame583) · `events/GXC events (Liangguang).txt:14365` — `GXC_GFA_medium_effect = yes`
- [GXC.midgame.584](GXC_events_midgame.md#gxcmidgame584) · `events/GXC events (Liangguang).txt:14400` — `GXC_GFA_medium_effect = yes`
- [GXC.midgame.585](GXC_events_midgame.md#gxcmidgame585) · `events/GXC events (Liangguang).txt:14428` — `GXC_GFA_medium_effect = yes`
- [GXC.midgame.590](GXC_events_midgame.md#gxcmidgame590) · `events/GXC events (Liangguang).txt:14489` — `GXC_GFA_medium_effect = yes`
- [GXC.midgame.592](GXC_events_midgame.md#gxcmidgame592) · `events/GXC events (Liangguang).txt:14592` — `GXC_GFA_medium_effect = yes`
- [GXC.midgame.593](GXC_events_midgame.md#gxcmidgame593) · `events/GXC events (Liangguang).txt:14668` — `GXC_GFA_medium_effect = yes`
- [GXC.midgame.594](GXC_events_midgame.md#gxcmidgame594) · `events/GXC events (Liangguang).txt:14713` — `GXC_GFA_medium_effect = yes`
- [GXC.lategame.050](GXC_events_lategame.md#gxclategame050) · `events/GXC events (Liangguang).txt:17125` — `GXC_GFA_medium_effect = yes`
- [GXC.endgame.204](GXC_events_endgame.md#gxcendgame204) · `events/GXC events (Liangguang).txt:24753` — `GXC_GFA_medium_effect = yes`
- [GXC.endgame.205](GXC_events_endgame.md#gxcendgame205) · `events/GXC events (Liangguang).txt:24836` — `GXC_GFA_medium_effect = yes`
- [GXC.endgame.206](GXC_events_endgame.md#gxcendgame206) · `events/GXC events (Liangguang).txt:24871` — `GXC_GFA_medium_effect = yes`
- [GXC.endgame.222](GXC_events_endgame.md#gxcendgame222) · `events/GXC events (Liangguang).txt:24967` — `GXC_GFA_medium_effect = yes`
- [GXC.endgame.223](GXC_events_endgame.md#gxcendgame223) · `events/GXC events (Liangguang).txt:24991` — `GXC_GFA_medium_effect = yes`
- [GXC.endgame.225](GXC_events_endgame.md#gxcendgame225) · `events/GXC events (Liangguang).txt:25034` — `GXC_GFA_medium_effect = yes`
- Remaining 8 in `references.jsonl`.

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_GFA_medium_effect = {
	add_popularity = {
		ideology = radical_socialist
		popularity = constant:party_pop.gain.medium
	}
}
```


---

<a id="gxc_gfa_large_effect"></a>
## GXC_GFA_large_effect — `GXC_GFA_large_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1261–1266`

**Incoming references (10)**

- [GXC.earlygame.224](GXC_events_earlygame.md#gxcearlygame224) · `events/GXC events (Liangguang).txt:5331` — `GXC_GFA_large_effect = yes`
- [GXC.earlygame.432](GXC_events_earlygame.md#gxcearlygame432) · `events/GXC events (Liangguang).txt:6839` — `GXC_GFA_large_effect = yes`
- [GXC.midgame.522](GXC_events_midgame.md#gxcmidgame522) · `events/GXC events (Liangguang).txt:12133` — `GXC_GFA_large_effect = yes`
- [GXC.midgame.543](GXC_events_midgame.md#gxcmidgame543) · `events/GXC events (Liangguang).txt:12579` — `GXC_GFA_large_effect = yes`
- [GXC.midgame.546](GXC_events_midgame.md#gxcmidgame546) · `events/GXC events (Liangguang).txt:12708` — `GXC_GFA_large_effect = yes`
- [GXC.midgame.551](GXC_events_midgame.md#gxcmidgame551) · `events/GXC events (Liangguang).txt:13036` — `GXC_GFA_large_effect = yes`
- [GXC.midgame.554](GXC_events_midgame.md#gxcmidgame554) · `events/GXC events (Liangguang).txt:13224` — `GXC_GFA_large_effect = yes`
- [GXC.midgame.582](GXC_events_midgame.md#gxcmidgame582) · `events/GXC events (Liangguang).txt:14345` — `GXC_GFA_large_effect = yes`
- external · `common/characters/GXC characters.txt:1900` — `hidden_effect = { GXC_GFA_large_effect = yes }`
- [GXC_reestablish_the_pmti](GXC_focus_politics.md#gxc_reestablish_the_pmti) · `common/national_focus/GXC focus (Liangguang).txt:6954` — `GXC_GFA_large_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_GFA_large_effect = {
	add_popularity = {
		ideology = radical_socialist
		popularity = constant:party_pop.gain.large
	}
}
```


---

<a id="gxc_gfa_mega_effect"></a>
## GXC_GFA_mega_effect — `GXC_GFA_mega_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1267–1272`

**Incoming references (3)**

- [GXC.midgame.549](GXC_events_midgame.md#gxcmidgame549) · `events/GXC events (Liangguang).txt:12891` — `GXC_GFA_mega_effect = yes`
- [GXC.endgame.204](GXC_events_endgame.md#gxcendgame204) · `events/GXC events (Liangguang).txt:24762` — `GXC_GFA_mega_effect = yes`
- [GXC.endgame.205](GXC_events_endgame.md#gxcendgame205) · `events/GXC events (Liangguang).txt:24845` — `GXC_GFA_mega_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_GFA_mega_effect = {
	add_popularity = {
		ideology = radical_socialist
		popularity = constant:party_pop.gain.mega
	}
}
```


---

<a id="gxc_gfa_giga_effect"></a>
## GXC_GFA_giga_effect — `GXC_GFA_giga_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1273–1278`

**Incoming references (0)**


**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_GFA_giga_effect = {
	add_popularity = {
		ideology = radical_socialist
		popularity = constant:party_pop.gain.giga
	}
}
```


---

<a id="gxc_spo_small_effect"></a>
## GXC_SPO_small_effect — `GXC_SPO_small_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1281–1286`

**Incoming references (11)**

- [GXC.earlygame.001](GXC_events_earlygame.md#gxcearlygame001) · `events/GXC events (Liangguang).txt:2461` — `GXC_SPO_small_effect = yes`
- [GXC.earlygame.404](GXC_events_earlygame.md#gxcearlygame404) · `events/GXC events (Liangguang).txt:6658` — `GXC_SPO_small_effect = yes`
- [GXC.earlygame.466](GXC_events_earlygame.md#gxcearlygame466) · `events/GXC events (Liangguang).txt:7391` — `GXC_SPO_small_effect = yes`
- [GXC.midgame.523](GXC_events_midgame.md#gxcmidgame523) · `events/GXC events (Liangguang).txt:12188` — `GXC_SPO_small_effect = yes`
- [GXC.midgame.584](GXC_events_midgame.md#gxcmidgame584) · `events/GXC events (Liangguang).txt:14409` — `GXC_SPO_small_effect = yes`
- [GXC.lategame.053](GXC_events_lategame.md#gxclategame053) · `events/GXC events (Liangguang).txt:17219` — `GXC_SPO_small_effect = yes`
- [GXC.lategame.572](GXC_events_lategame.md#gxclategame572) · `events/GXC events (Liangguang).txt:20221` — `GXC_SPO_small_effect = yes`
- [GXC.endgame.206](GXC_events_endgame.md#gxcendgame206) · `events/GXC events (Liangguang).txt:24872` — `GXC_SPO_small_effect = yes`
- external · `common/characters/GXC characters.txt:1641` — `hidden_effect = { GXC_SPO_small_effect = yes }`
- external · `common/characters/GXC characters.txt:1708` — `hidden_effect = { GXC_SPO_small_effect = yes }`
- external · `common/characters/GXC characters.txt:1737` — `hidden_effect = { GXC_SPO_small_effect = yes }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_SPO_small_effect = {
	add_popularity = {
		ideology = syndicalist
		popularity = constant:party_pop.gain.small
	}
}
```


---

<a id="gxc_spo_medium_effect"></a>
## GXC_SPO_medium_effect — `GXC_SPO_medium_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1287–1292`

**Incoming references (8)**

- [GXC.earlygame.466](GXC_events_earlygame.md#gxcearlygame466) · `events/GXC events (Liangguang).txt:7380` — `GXC_SPO_medium_effect = yes`
- [GXC.midgame.523](GXC_events_midgame.md#gxcmidgame523) · `events/GXC events (Liangguang).txt:12177` — `GXC_SPO_medium_effect = yes`
- [GXC.midgame.570](GXC_events_midgame.md#gxcmidgame570) · `events/GXC events (Liangguang).txt:13878` — `GXC_SPO_medium_effect = yes`
- [GXC.midgame.585](GXC_events_midgame.md#gxcmidgame585) · `events/GXC events (Liangguang).txt:14436` — `GXC_SPO_medium_effect = yes`
- [GXC_win_over_unions_decision](GXC_decisions.md#gxc_win_over_unions_decision) · `common/decisions/GXC decisions (Liangguang).txt:1147` — `GXC_SPO_medium_effect = yes`
- [GXC_invite_mmic_advisors](GXC_focus_politics.md#gxc_invite_mmic_advisors) · `common/national_focus/GXC focus (Liangguang).txt:6983` — `GXC_SPO_medium_effect = yes`
- [GXC_rally_hk_labour_contacts](GXC_focus_politics.md#gxc_rally_hk_labour_contacts) · `common/national_focus/GXC focus (Liangguang).txt:7142` — `GXC_SPO_medium_effect = yes`
- [GXC_rally_hk_labour_contacts](GXC_focus_politics.md#gxc_rally_hk_labour_contacts) · `common/national_focus/GXC focus (Liangguang).txt:7147` — `GXC_SPO_medium_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_SPO_medium_effect = {
	add_popularity = {
		ideology = syndicalist
		popularity = constant:party_pop.gain.medium
	}
}
```


---

<a id="gxc_spo_large_effect"></a>
## GXC_SPO_large_effect — `GXC_SPO_large_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1293–1298`

**Incoming references (4)**

- [GXC.midgame.575](GXC_events_midgame.md#gxcmidgame575) · `events/GXC events (Liangguang).txt:14122` — `GXC_SPO_large_effect = yes`
- [GXC.midgame.593](GXC_events_midgame.md#gxcmidgame593) · `events/GXC events (Liangguang).txt:14641` — `GXC_SPO_large_effect = yes`
- [GXC_the_third_all_china_trade_union_congress](GXC_focus_politics.md#gxc_the_third_all_china_trade_union_congress) · `common/national_focus/GXC focus (Liangguang).txt:6918` — `GXC_SPO_large_effect = yes`
- [GXC_reaffirm_the_united_front](GXC_focus_politics.md#gxc_reaffirm_the_united_front) · `common/national_focus/GXC focus (Liangguang).txt:8740` — `GXC_SPO_large_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_SPO_large_effect = {
	add_popularity = {
		ideology = syndicalist
		popularity = constant:party_pop.gain.large
	}
}
```


---

<a id="gxc_spo_mega_effect"></a>
## GXC_SPO_mega_effect — `GXC_SPO_mega_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1299–1304`

**Incoming references (0)**


**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_SPO_mega_effect = {
	add_popularity = {
		ideology = syndicalist
		popularity = constant:party_pop.gain.mega
	}
}
```


---

<a id="gxc_spo_giga_effect"></a>
## GXC_SPO_giga_effect — `GXC_SPO_giga_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1305–1310`

**Incoming references (0)**


**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_SPO_giga_effect = {
	add_popularity = {
		ideology = syndicalist
		popularity = constant:party_pop.gain.giga
	}
}
```


---

<a id="gxc_spr_small_effect"></a>
## GXC_SPR_small_effect — `GXC_SPR_small_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1313–1318`

**Incoming references (16)**

- [GXC.earlygame.404](GXC_events_earlygame.md#gxcearlygame404) · `events/GXC events (Liangguang).txt:6659` — `GXC_SPR_small_effect = yes`
- [GXC.midgame.524](GXC_events_midgame.md#gxcmidgame524) · `events/GXC events (Liangguang).txt:12242` — `GXC_SPR_small_effect = yes`
- [GXC.midgame.572](GXC_events_midgame.md#gxcmidgame572) · `events/GXC events (Liangguang).txt:13993` — `GXC_SPR_small_effect = yes`
- [GXC.midgame.573](GXC_events_midgame.md#gxcmidgame573) · `events/GXC events (Liangguang).txt:14033` — `GXC_SPR_small_effect = yes`
- [GXC.midgame.574](GXC_events_midgame.md#gxcmidgame574) · `events/GXC events (Liangguang).txt:14083` — `GXC_SPR_small_effect = yes`
- [GXC.lategame.053](GXC_events_lategame.md#gxclategame053) · `events/GXC events (Liangguang).txt:17220` — `GXC_SPR_small_effect = yes`
- [GXC.endgame.206](GXC_events_endgame.md#gxcendgame206) · `events/GXC events (Liangguang).txt:24873` — `GXC_SPR_small_effect = yes`
- external · `events/CHI events (Left Kuomintang).txt:3563` — `GXC_SPR_small_effect = yes`
- external · `common/characters/GXC characters.txt:1817` — `hidden_effect = { GXC_SPR_small_effect = yes }`
- external · `common/characters/GXC characters.txt:2043` — `GXC_SPR_small_effect = yes`
- external · `common/characters/GXC characters.txt:2074` — `GXC_SPR_small_effect = yes`
- external · `common/decisions/01 KMT decisions.txt:2032` — `GXC_SPR_small_effect = yes`
- external · `common/decisions/01 KMT decisions.txt:2103` — `GXC_SPR_small_effect = yes`
- external · `common/decisions/01 KMT decisions.txt:2856` — `GXC_SPR_small_effect = yes`
- external · `common/decisions/01 KMT decisions.txt:5032` — `GXC_SPR_small_effect = yes`
- [GXC_rally_hk_labour_contacts](GXC_focus_politics.md#gxc_rally_hk_labour_contacts) · `common/national_focus/GXC focus (Liangguang).txt:7143` — `GXC_SPR_small_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_SPR_small_effect = {
	add_popularity = {
		ideology = totalist
		popularity = constant:party_pop.gain.small
	}
}
```


---

<a id="gxc_spr_medium_effect"></a>
## GXC_SPR_medium_effect — `GXC_SPR_medium_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1319–1324`

**Incoming references (11)**

- [GXC.earlygame.430](GXC_events_earlygame.md#gxcearlygame430) · `events/GXC events (Liangguang).txt:6748` — `GXC_SPR_medium_effect = yes`
- [GXC.midgame.524](GXC_events_midgame.md#gxcmidgame524) · `events/GXC events (Liangguang).txt:12232` — `GXC_SPR_medium_effect = yes`
- [GXC.midgame.540](GXC_events_midgame.md#gxcmidgame540) · `events/GXC events (Liangguang).txt:12445` — `GXC_SPR_medium_effect = yes`
- [GXC.midgame.575](GXC_events_midgame.md#gxcmidgame575) · `events/GXC events (Liangguang).txt:14123` — `GXC_SPR_medium_effect = yes`
- [GXC.midgame.576](GXC_events_midgame.md#gxcmidgame576) · `events/GXC events (Liangguang).txt:14211` — `GXC_SPR_medium_effect = yes`
- [GXC.midgame.577](GXC_events_midgame.md#gxcmidgame577) · `events/GXC events (Liangguang).txt:14250` — `GXC_SPR_medium_effect = yes`
- [GXC.midgame.580](GXC_events_midgame.md#gxcmidgame580) · `events/GXC events (Liangguang).txt:14280` — `GXC_SPR_medium_effect = yes`
- [GXC.midgame.582](GXC_events_midgame.md#gxcmidgame582) · `events/GXC events (Liangguang).txt:14346` — `GXC_SPR_medium_effect = yes`
- [GXC.midgame.583](GXC_events_midgame.md#gxcmidgame583) · `events/GXC events (Liangguang).txt:14366` — `GXC_SPR_medium_effect = yes`
- [GXC_in_the_dark_of_the_night](GXC_focus_politics.md#gxc_in_the_dark_of_the_night) · `common/national_focus/GXC focus (Liangguang).txt:8677` — `GXC_SPR_medium_effect = yes`
- [GXC_reaffirm_the_united_front](GXC_focus_politics.md#gxc_reaffirm_the_united_front) · `common/national_focus/GXC focus (Liangguang).txt:8741` — `GXC_SPR_medium_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_SPR_medium_effect = {
	add_popularity = {
		ideology = totalist
		popularity = constant:party_pop.gain.medium
	}
}
```


---

<a id="gxc_spr_large_effect"></a>
## GXC_SPR_large_effect — `GXC_SPR_large_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1325–1330`

**Incoming references (2)**

- [GXC.midgame.576](GXC_events_midgame.md#gxcmidgame576) · `events/GXC events (Liangguang).txt:14206` — `GXC_SPR_large_effect = yes`
- [GXC_the_third_all_china_trade_union_congress](GXC_focus_politics.md#gxc_the_third_all_china_trade_union_congress) · `common/national_focus/GXC focus (Liangguang).txt:6919` — `GXC_SPR_large_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_SPR_large_effect = {
	add_popularity = {
		ideology = totalist
		popularity = constant:party_pop.gain.large
	}
}
```


---

<a id="gxc_spr_mega_effect"></a>
## GXC_SPR_mega_effect — `GXC_SPR_mega_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1331–1336`

**Incoming references (0)**


**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_SPR_mega_effect = {
	add_popularity = {
		ideology = totalist
		popularity = constant:party_pop.gain.mega
	}
}
```


---

<a id="gxc_spr_giga_effect"></a>
## GXC_SPR_giga_effect — `GXC_SPR_giga_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1337–1342`

**Incoming references (0)**


**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_SPR_giga_effect = {
	add_popularity = {
		ideology = totalist
		popularity = constant:party_pop.gain.giga
	}
}
```


---

<a id="gxc_dsp_mechanic_effect"></a>
## GXC_DSP_mechanic_effect — `GXC_DSP_mechanic_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1345–1369`

**Incoming references (5)**

- [GXC_DSP_small_effect](GXC_effects.md#gxc_dsp_small_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1376` — `GXC_DSP_mechanic_effect = yes`
- [GXC_DSP_medium_effect](GXC_effects.md#gxc_dsp_medium_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1383` — `GXC_DSP_mechanic_effect = yes`
- [GXC_DSP_large_effect](GXC_effects.md#gxc_dsp_large_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1390` — `GXC_DSP_mechanic_effect = yes`
- [GXC_DSP_mega_effect](GXC_effects.md#gxc_dsp_mega_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1397` — `GXC_DSP_mechanic_effect = yes`
- [GXC_DSP_giga_effect](GXC_effects.md#gxc_dsp_giga_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1404` — `GXC_DSP_mechanic_effect = yes`

**Outgoing indexed references:** [GXC.midgame.640](GXC_events_midgame.md#gxcmidgame640), [GXC.midgame.641](GXC_events_midgame.md#gxcmidgame641), [GXC_DSP_level_one_trigger](GXC_triggers.md#gxc_dsp_level_one_trigger), [GXC_DSP_level_two_trigger](GXC_triggers.md#gxc_dsp_level_two_trigger), [GXC_is_phase_3_trigger](GXC_triggers.md#gxc_is_phase_3_trigger), [GXC_is_phase_4_trigger](GXC_triggers.md#gxc_is_phase_4_trigger), [GXC_is_phase_5_trigger](GXC_triggers.md#gxc_is_phase_5_trigger)

**Original script (complete definition)**

```text
GXC_DSP_mechanic_effect = {
	if = {
		limit = {
			OR = {
				GXC_is_phase_3_trigger = yes
				GXC_is_phase_4_trigger = yes
				GXC_is_phase_5_trigger = yes
			}
		}
		if = {
			limit = {
				NOT = { has_country_flag = GXC_DSP_event_one_flag }
				GXC_DSP_level_one_trigger = yes
			}
			hidden_effect = { country_event = { id = GXC.midgame.640 days = 3 } } #The Two Zhangs of the DSP
		}
		else_if = {
			limit = {
				NOT = { has_country_flag = GXC_DSP_event_two_flag }
				GXC_DSP_level_two_trigger = yes
			}
			hidden_effect = { country_event = { id = GXC.midgame.641 days = 3 } } #Democracy Among Democratic Socialists
		}
	}
}
```


---

<a id="gxc_dsp_small_effect"></a>
## GXC_DSP_small_effect — `GXC_DSP_small_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1371–1377`

**Incoming references (32)**

- [UPC.digestionevents.001](UPC_events_digestionevents.md#upcdigestionevents001) · `events/UPC events (Federalist China).txt:636` — `GXC_DSP_small_effect = yes`
- [UPC.digestionevents.001](UPC_events_digestionevents.md#upcdigestionevents001) · `events/UPC events (Federalist China).txt:668` — `GXC_DSP_small_effect = yes`
- [UPC.digestionevents.003](UPC_events_digestionevents.md#upcdigestionevents003) · `events/UPC events (Federalist China).txt:796` — `GXC_DSP_small_effect = yes`
- [UPC.digestionevents.003](UPC_events_digestionevents.md#upcdigestionevents003) · `events/UPC events (Federalist China).txt:837` — `GXC_DSP_small_effect = yes`
- [UPC.digestionevents.005](UPC_events_digestionevents.md#upcdigestionevents005) · `events/UPC events (Federalist China).txt:977` — `GXC_DSP_small_effect = yes`
- [GXC.earlygame.003](GXC_events_earlygame.md#gxcearlygame003) · `events/GXC events (Liangguang).txt:2545` — `GXC_DSP_small_effect = yes`
- [GXC.earlygame.042](GXC_events_earlygame.md#gxcearlygame042) · `events/GXC events (Liangguang).txt:3406` — `GXC_DSP_small_effect = yes`
- [GXC.earlygame.043](GXC_events_earlygame.md#gxcearlygame043) · `events/GXC events (Liangguang).txt:3528` — `GXC_DSP_small_effect = yes`
- [GXC.earlygame.043](GXC_events_earlygame.md#gxcearlygame043) · `events/GXC events (Liangguang).txt:3533` — `GXC_DSP_small_effect = yes`
- [GXC.earlygame.044](GXC_events_earlygame.md#gxcearlygame044) · `events/GXC events (Liangguang).txt:3685` — `GXC_DSP_small_effect = yes`
- [GXC.earlygame.044](GXC_events_earlygame.md#gxcearlygame044) · `events/GXC events (Liangguang).txt:3690` — `GXC_DSP_small_effect = yes`
- [GXC.earlygame.200](GXC_events_earlygame.md#gxcearlygame200) · `events/GXC events (Liangguang).txt:4748` — `GXC_DSP_small_effect = yes`
- [GXC.earlygame.222](GXC_events_earlygame.md#gxcearlygame222) · `events/GXC events (Liangguang).txt:5164` — `GXC_DSP_small_effect = yes`
- [GXC.earlygame.223](GXC_events_earlygame.md#gxcearlygame223) · `events/GXC events (Liangguang).txt:5270` — `GXC_DSP_small_effect = yes`
- [GXC.earlygame.305](GXC_events_earlygame.md#gxcearlygame305) · `events/GXC events (Liangguang).txt:6123` — `GXC_DSP_small_effect = yes`
- [GXC.earlygame.308](GXC_events_earlygame.md#gxcearlygame308) · `events/GXC events (Liangguang).txt:6203` — `GXC_DSP_small_effect = yes`
- [GXC.earlygame.705](GXC_events_earlygame.md#gxcearlygame705) · `events/GXC events (Liangguang).txt:7875` — `GXC_DSP_small_effect = yes`
- [GXC.earlygame.706](GXC_events_earlygame.md#gxcearlygame706) · `events/GXC events (Liangguang).txt:7901` — `GXC_DSP_small_effect = yes`
- [GXC.midgame.620](GXC_events_midgame.md#gxcmidgame620) · `events/GXC events (Liangguang).txt:15041` — `GXC_DSP_small_effect = yes`
- [GXC.midgame.622](GXC_events_midgame.md#gxcmidgame622) · `events/GXC events (Liangguang).txt:15104` — `GXC_DSP_small_effect = yes`
- [GXC.midgame.624](GXC_events_midgame.md#gxcmidgame624) · `events/GXC events (Liangguang).txt:15176` — `GXC_DSP_small_effect = yes`
- external · `common/characters/LEP characters.txt:146` — `GXC_DSP_small_effect = yes`
- external · `common/characters/LEP characters.txt:199` — `GXC_DSP_small_effect = yes`
- external · `common/characters/YUN characters.txt:2830` — `GXC_DSP_small_effect = yes`
- external · `common/characters/YUN characters.txt:2899` — `GXC_DSP_small_effect = yes`
- external · `common/characters/YUN characters.txt:2945` — `GXC_DSP_small_effect = yes`
- external · `common/characters/GXC characters.txt:2663` — `hidden_effect = { GXC_DSP_small_effect = yes }`
- external · `common/characters/GXC characters.txt:2686` — `hidden_effect = { GXC_DSP_small_effect = yes }`
- external · `common/characters/GXC characters.txt:2722` — `hidden_effect = { GXC_DSP_small_effect = yes }`
- external · `common/characters/GXC characters.txt:2739` — `hidden_effect = { GXC_DSP_small_effect = yes }`
- [GXC_democracy_from_the_bottom_up](GXC_focus_politics.md#gxc_democracy_from_the_bottom_up) · `common/national_focus/GXC focus (Liangguang).txt:5176` — `GXC_DSP_small_effect = yes`
- [GXC_cooperate_with_southern_intelligentsia](GXC_focus_later.md#gxc_cooperate_with_southern_intelligentsia) · `common/national_focus/GXC focus (Liangguang).txt:15044` — `GXC_DSP_small_effect = yes`

**Outgoing indexed references:** [GXC_DSP_mechanic_effect](GXC_effects.md#gxc_dsp_mechanic_effect)

**Original script (complete definition)**

```text
GXC_DSP_small_effect = {
	add_popularity = {
		ideology = social_democrat
		popularity = constant:party_pop.gain.small
	}
	GXC_DSP_mechanic_effect = yes
}
```


---

<a id="gxc_dsp_medium_effect"></a>
## GXC_DSP_medium_effect — `GXC_DSP_medium_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1378–1384`

**Incoming references (64)**

- [UPC.digestionevents.002](UPC_events_digestionevents.md#upcdigestionevents002) · `events/UPC events (Federalist China).txt:701` — `GXC_DSP_medium_effect = yes`
- [UPC.digestionevents.005](UPC_events_digestionevents.md#upcdigestionevents005) · `events/UPC events (Federalist China).txt:941` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.002](GXC_events_earlygame.md#gxcearlygame002) · `events/GXC events (Liangguang).txt:2486` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.031](GXC_events_earlygame.md#gxcearlygame031) · `events/GXC events (Liangguang).txt:3059` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.041](GXC_events_earlygame.md#gxcearlygame041) · `events/GXC events (Liangguang).txt:3299` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.100](GXC_events_earlygame.md#gxcearlygame100) · `events/GXC events (Liangguang).txt:4266` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.106](GXC_events_earlygame.md#gxcearlygame106) · `events/GXC events (Liangguang).txt:4346` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.112](GXC_events_earlygame.md#gxcearlygame112) · `events/GXC events (Liangguang).txt:4444` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.113](GXC_events_earlygame.md#gxcearlygame113) · `events/GXC events (Liangguang).txt:4461` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.202](GXC_events_earlygame.md#gxcearlygame202) · `events/GXC events (Liangguang).txt:4891` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.202](GXC_events_earlygame.md#gxcearlygame202) · `events/GXC events (Liangguang).txt:4896` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.203](GXC_events_earlygame.md#gxcearlygame203) · `events/GXC events (Liangguang).txt:5007` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.221](GXC_events_earlygame.md#gxcearlygame221) · `events/GXC events (Liangguang).txt:5075` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.221](GXC_events_earlygame.md#gxcearlygame221) · `events/GXC events (Liangguang).txt:5080` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.224](GXC_events_earlygame.md#gxcearlygame224) · `events/GXC events (Liangguang).txt:5338` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.241](GXC_events_earlygame.md#gxcearlygame241) · `events/GXC events (Liangguang).txt:5438` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.241](GXC_events_earlygame.md#gxcearlygame241) · `events/GXC events (Liangguang).txt:5443` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.307](GXC_events_earlygame.md#gxcearlygame307) · `events/GXC events (Liangguang).txt:6170` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.314](GXC_events_earlygame.md#gxcearlygame314) · `events/GXC events (Liangguang).txt:6372` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.602](GXC_events_earlygame.md#gxcearlygame602) · `events/GXC events (Liangguang).txt:7645` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.604](GXC_events_earlygame.md#gxcearlygame604) · `events/GXC events (Liangguang).txt:7706` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.702](GXC_events_earlygame.md#gxcearlygame702) · `events/GXC events (Liangguang).txt:7766` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.703](GXC_events_earlygame.md#gxcearlygame703) · `events/GXC events (Liangguang).txt:7817` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.707](GXC_events_earlygame.md#gxcearlygame707) · `events/GXC events (Liangguang).txt:7935` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.708](GXC_events_earlygame.md#gxcearlygame708) · `events/GXC events (Liangguang).txt:7952` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.803](GXC_events_earlygame.md#gxcearlygame803) · `events/GXC events (Liangguang).txt:8165` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.804](GXC_events_earlygame.md#gxcearlygame804) · `events/GXC events (Liangguang).txt:8241` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.805](GXC_events_earlygame.md#gxcearlygame805) · `events/GXC events (Liangguang).txt:8281` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.902](GXC_events_earlygame.md#gxcearlygame902) · `events/GXC events (Liangguang).txt:9283` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.903](GXC_events_earlygame.md#gxcearlygame903) · `events/GXC events (Liangguang).txt:9400` — `GXC_DSP_medium_effect = yes`
- [GXC.earlygame.909](GXC_events_earlygame.md#gxcearlygame909) · `events/GXC events (Liangguang).txt:9729` — `GXC_DSP_medium_effect = yes`
- [GXC.midgame.600](GXC_events_midgame.md#gxcmidgame600) · `events/GXC events (Liangguang).txt:14762` — `GXC_DSP_medium_effect = yes`
- [GXC.midgame.603](GXC_events_midgame.md#gxcmidgame603) · `events/GXC events (Liangguang).txt:14868` — `GXC_DSP_medium_effect = yes`
- [GXC.midgame.605](GXC_events_midgame.md#gxcmidgame605) · `events/GXC events (Liangguang).txt:14928` — `GXC_DSP_medium_effect = yes`
- [GXC.midgame.622](GXC_events_midgame.md#gxcmidgame622) · `events/GXC events (Liangguang).txt:15096` — `GXC_DSP_medium_effect = yes`
- Remaining 29 in `references.jsonl`.

**Outgoing indexed references:** [GXC_DSP_mechanic_effect](GXC_effects.md#gxc_dsp_mechanic_effect)

**Original script (complete definition)**

```text
GXC_DSP_medium_effect = {
	add_popularity = {
		ideology = social_democrat
		popularity = constant:party_pop.gain.medium
	}
	GXC_DSP_mechanic_effect = yes
}
```


---

<a id="gxc_dsp_large_effect"></a>
## GXC_DSP_large_effect — `GXC_DSP_large_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1385–1391`

**Incoming references (17)**

- [UPC.chinademocraticleague.002](UPC_events_chinademocraticleague.md#upcchinademocraticleague002) · `events/UPC events (Federalist China).txt:107` — `GXC_DSP_large_effect = yes`
- [GXC.earlygame.242](GXC_events_earlygame.md#gxcearlygame242) · `events/GXC events (Liangguang).txt:5521` — `GXC_DSP_large_effect = yes`
- [GXC.earlygame.306](GXC_events_earlygame.md#gxcearlygame306) · `events/GXC events (Liangguang).txt:6144` — `GXC_DSP_large_effect = yes`
- [GXC.earlygame.311](GXC_events_earlygame.md#gxcearlygame311) · `events/GXC events (Liangguang).txt:6290` — `GXC_DSP_large_effect = yes`
- [GXC.earlygame.313](GXC_events_earlygame.md#gxcearlygame313) · `events/GXC events (Liangguang).txt:6343` — `GXC_DSP_large_effect = yes`
- [GXC.midgame.603](GXC_events_midgame.md#gxcmidgame603) · `events/GXC events (Liangguang).txt:14861` — `GXC_DSP_large_effect = yes`
- [GXC.midgame.622](GXC_events_midgame.md#gxcmidgame622) · `events/GXC events (Liangguang).txt:15114` — `GXC_DSP_large_effect = yes`
- [GXC.midgame.627](GXC_events_midgame.md#gxcmidgame627) · `events/GXC events (Liangguang).txt:15273` — `GXC_DSP_large_effect = yes`
- [GXC.midgame.680](GXC_events_midgame.md#gxcmidgame680) · `events/GXC events (Liangguang).txt:16065` — `GXC_DSP_large_effect = yes`
- [GXC.midgame.804](GXC_events_midgame.md#gxcmidgame804) · `events/GXC events (Liangguang).txt:16214` — `GXC_DSP_large_effect = yes`
- [GXC.lategame.603](GXC_events_lategame.md#gxclategame603) · `events/GXC events (Liangguang).txt:20728` — `GXC_DSP_large_effect = yes`
- external · `common/characters/GXC characters.txt:2586` — `hidden_effect = { GXC_DSP_large_effect = yes }`
- external · `common/characters/GXC characters.txt:2634` — `hidden_effect = { GXC_DSP_large_effect = yes }`
- [GXC_building_a_new_federalist_coalition](GXC_focus_politics.md#gxc_building_a_new_federalist_coalition) · `common/national_focus/GXC focus (Liangguang).txt:5135` — `GXC_DSP_large_effect = yes`
- [GXC_solicit_the_third_party_vote](GXC_focus_later.md#gxc_solicit_the_third_party_vote) · `common/national_focus/GXC focus (Liangguang).txt:15223` — `GXC_DSP_large_effect = yes`
- [GXC_victory_of_the_southerners](GXC_focus_later.md#gxc_victory_of_the_southerners) · `common/national_focus/GXC focus (Liangguang).txt:16864` — `GXC_DSP_large_effect = yes`
- [GXC_an_era_of_good_feelings](GXC_focus_later.md#gxc_an_era_of_good_feelings) · `common/national_focus/GXC focus (Liangguang).txt:17189` — `GXC_DSP_large_effect = yes`

**Outgoing indexed references:** [GXC_DSP_mechanic_effect](GXC_effects.md#gxc_dsp_mechanic_effect)

**Original script (complete definition)**

```text
GXC_DSP_large_effect = {
	add_popularity = {
		ideology = social_democrat
		popularity = constant:party_pop.gain.large
	}
	GXC_DSP_mechanic_effect = yes
}
```


---

<a id="gxc_dsp_mega_effect"></a>
## GXC_DSP_mega_effect — `GXC_DSP_mega_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1392–1398`

**Incoming references (0)**


**Outgoing indexed references:** [GXC_DSP_mechanic_effect](GXC_effects.md#gxc_dsp_mechanic_effect)

**Original script (complete definition)**

```text
GXC_DSP_mega_effect = {
	add_popularity = {
		ideology = social_democrat
		popularity = constant:party_pop.gain.mega
	}
	GXC_DSP_mechanic_effect = yes
}
```


---

<a id="gxc_dsp_giga_effect"></a>
## GXC_DSP_giga_effect — `GXC_DSP_giga_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1399–1405`

**Incoming references (0)**


**Outgoing indexed references:** [GXC_DSP_mechanic_effect](GXC_effects.md#gxc_dsp_mechanic_effect)

**Original script (complete definition)**

```text
GXC_DSP_giga_effect = {
	add_popularity = {
		ideology = social_democrat
		popularity = constant:party_pop.gain.giga
	}
	GXC_DSP_mechanic_effect = yes
}
```


---

<a id="gxc_pip_mechanic_effect"></a>
## GXC_PIP_mechanic_effect — `GXC_PIP_mechanic_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1408–1444`

**Incoming references (5)**

- [GXC_PIP_small_effect](GXC_effects.md#gxc_pip_small_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1451` — `GXC_PIP_mechanic_effect = yes`
- [GXC_PIP_medium_effect](GXC_effects.md#gxc_pip_medium_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1458` — `GXC_PIP_mechanic_effect = yes`
- [GXC_PIP_large_effect](GXC_effects.md#gxc_pip_large_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1465` — `GXC_PIP_mechanic_effect = yes`
- [GXC_PIP_mega_effect](GXC_effects.md#gxc_pip_mega_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1472` — `GXC_PIP_mechanic_effect = yes`
- [GXC_PIP_giga_effect](GXC_effects.md#gxc_pip_giga_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1479` — `GXC_PIP_mechanic_effect = yes`

**Outgoing indexed references:** [GXC.midgame.642](GXC_events_midgame.md#gxcmidgame642), [GXC.midgame.643](GXC_events_midgame.md#gxcmidgame643), [GXC.midgame.830](GXC_events_midgame.md#gxcmidgame830), [GXC.midgame.831](GXC_events_midgame.md#gxcmidgame831), [GXC_PIP_level_one_trigger](GXC_triggers.md#gxc_pip_level_one_trigger), [GXC_PIP_level_two_trigger](GXC_triggers.md#gxc_pip_level_two_trigger), [GXC_is_phase_3_trigger](GXC_triggers.md#gxc_is_phase_3_trigger), [GXC_is_phase_4_trigger](GXC_triggers.md#gxc_is_phase_4_trigger), [GXC_is_phase_5_trigger](GXC_triggers.md#gxc_is_phase_5_trigger)

**Original script (complete definition)**

```text
GXC_PIP_mechanic_effect = {
	if = {
		limit = {
			OR = {
				GXC_is_phase_3_trigger = yes
				GXC_is_phase_4_trigger = yes
				GXC_is_phase_5_trigger = yes
			}
		}
		if = {
			limit = {
				NOT = { has_country_flag = GXC_PIP_event_one_flag }
				GXC_PIP_level_one_trigger = yes
			}
			if = {
				limit = { china_is_aligned_with_federalists = yes }
				hidden_effect = { country_event = { id = GXC.midgame.642 days = 3 } } #Chen Jiongming, the Reformer?
			}
			else = {
				hidden_effect = { country_event = { id = GXC.midgame.830 days = 3 } } #New Tricks for an Old Warlord
			}
		}
		else_if = {
			limit = {
				NOT = { has_country_flag = GXC_PIP_event_two_flag }
				GXC_PIP_level_two_trigger = yes
			}
			if = {
				limit = { china_is_aligned_with_federalists = yes }
				hidden_effect = { country_event = { id = GXC.midgame.643 days = 3 } } #The PIP Grows in Size
			}
			else = {
				hidden_effect = { country_event = { id = GXC.midgame.831 days = 3 } } #Resurgence of the Yue Clique
			}
		}
	}
}
```


---

<a id="gxc_pip_small_effect"></a>
## GXC_PIP_small_effect — `GXC_PIP_small_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1446–1452`

**Incoming references (33)**

- [UPC.digestionevents.001](UPC_events_digestionevents.md#upcdigestionevents001) · `events/UPC events (Federalist China).txt:667` — `GXC_PIP_small_effect = yes`
- [UPC.digestionevents.002](UPC_events_digestionevents.md#upcdigestionevents002) · `events/UPC events (Federalist China).txt:702` — `GXC_PIP_small_effect = yes`
- [UPC.digestionevents.002](UPC_events_digestionevents.md#upcdigestionevents002) · `events/UPC events (Federalist China).txt:749` — `GXC_PIP_small_effect = yes`
- [UPC.digestionevents.003](UPC_events_digestionevents.md#upcdigestionevents003) · `events/UPC events (Federalist China).txt:795` — `GXC_PIP_small_effect = yes`
- [GXC.earlygame.001](GXC_events_earlygame.md#gxcearlygame001) · `events/GXC events (Liangguang).txt:2466` — `GXC_PIP_small_effect = yes`
- [GXC.earlygame.002](GXC_events_earlygame.md#gxcearlygame002) · `events/GXC events (Liangguang).txt:2507` — `GXC_PIP_small_effect = yes`
- [GXC.earlygame.012](GXC_events_earlygame.md#gxcearlygame012) · `events/GXC events (Liangguang).txt:2827` — `GXC_PIP_small_effect = yes`
- [GXC.earlygame.042](GXC_events_earlygame.md#gxcearlygame042) · `events/GXC events (Liangguang).txt:3370` — `GXC_PIP_small_effect = yes`
- [GXC.earlygame.042](GXC_events_earlygame.md#gxcearlygame042) · `events/GXC events (Liangguang).txt:3408` — `GXC_PIP_small_effect = yes`
- [GXC.earlygame.043](GXC_events_earlygame.md#gxcearlygame043) · `events/GXC events (Liangguang).txt:3530` — `GXC_PIP_small_effect = yes`
- [GXC.earlygame.043](GXC_events_earlygame.md#gxcearlygame043) · `events/GXC events (Liangguang).txt:3534` — `GXC_PIP_small_effect = yes`
- [GXC.earlygame.044](GXC_events_earlygame.md#gxcearlygame044) · `events/GXC events (Liangguang).txt:3687` — `GXC_PIP_small_effect = yes`
- [GXC.earlygame.044](GXC_events_earlygame.md#gxcearlygame044) · `events/GXC events (Liangguang).txt:3691` — `GXC_PIP_small_effect = yes`
- [GXC.earlygame.106](GXC_events_earlygame.md#gxcearlygame106) · `events/GXC events (Liangguang).txt:4339` — `GXC_PIP_small_effect = yes`
- [GXC.earlygame.112](GXC_events_earlygame.md#gxcearlygame112) · `events/GXC events (Liangguang).txt:4437` — `GXC_PIP_small_effect = yes`
- [GXC.earlygame.200](GXC_events_earlygame.md#gxcearlygame200) · `events/GXC events (Liangguang).txt:4747` — `GXC_PIP_small_effect = yes`
- [GXC.earlygame.221](GXC_events_earlygame.md#gxcearlygame221) · `events/GXC events (Liangguang).txt:5076` — `GXC_PIP_small_effect = yes`
- [GXC.earlygame.222](GXC_events_earlygame.md#gxcearlygame222) · `events/GXC events (Liangguang).txt:5165` — `GXC_PIP_small_effect = yes`
- [GXC.earlygame.223](GXC_events_earlygame.md#gxcearlygame223) · `events/GXC events (Liangguang).txt:5271` — `GXC_PIP_small_effect = yes`
- [GXC.earlygame.310](GXC_events_earlygame.md#gxcearlygame310) · `events/GXC events (Liangguang).txt:6258` — `GXC_PIP_small_effect = yes`
- [GXC.earlygame.702](GXC_events_earlygame.md#gxcearlygame702) · `events/GXC events (Liangguang).txt:7785` — `GXC_PIP_small_effect = yes`
- [GXC.earlygame.706](GXC_events_earlygame.md#gxcearlygame706) · `events/GXC events (Liangguang).txt:7908` — `GXC_PIP_small_effect = yes`
- [GXC.earlygame.803](GXC_events_earlygame.md#gxcearlygame803) · `events/GXC events (Liangguang).txt:8166` — `GXC_PIP_small_effect = yes`
- [GXC.midgame.600](GXC_events_midgame.md#gxcmidgame600) · `events/GXC events (Liangguang).txt:14765` — `GXC_PIP_small_effect = yes`
- [GXC.midgame.833](GXC_events_midgame.md#gxcmidgame833) · `events/GXC events (Liangguang).txt:16387` — `GXC_PIP_small_effect = yes`
- external · `common/characters/YUN characters.txt:2667` — `GXC_PIP_small_effect = yes`
- external · `common/characters/GXC characters.txt:2501` — `hidden_effect = { GXC_PIP_small_effect = yes }`
- external · `common/characters/GXC characters.txt:2535` — `hidden_effect = { GXC_PIP_small_effect = yes }`
- [GXC_blending_confucianism_and_progress](GXC_focus_politics.md#gxc_blending_confucianism_and_progress) · `common/national_focus/GXC focus (Liangguang).txt:4803` — `GXC_PIP_small_effect = yes`
- [GXC_democracy_from_the_bottom_up](GXC_focus_politics.md#gxc_democracy_from_the_bottom_up) · `common/national_focus/GXC focus (Liangguang).txt:5175` — `GXC_PIP_small_effect = yes`
- [GXC_approaching_the_ivory_tower](GXC_focus_politics.md#gxc_approaching_the_ivory_tower) · `common/national_focus/GXC focus (Liangguang).txt:7445` — `GXC_PIP_small_effect = yes`
- [GXC_cooperate_with_southern_intelligentsia](GXC_focus_later.md#gxc_cooperate_with_southern_intelligentsia) · `common/national_focus/GXC focus (Liangguang).txt:15043` — `GXC_PIP_small_effect = yes`
- [GXC_reconstituting_the_confucian_order](GXC_focus_later.md#gxc_reconstituting_the_confucian_order) · `common/national_focus/GXC focus (Liangguang).txt:15342` — `GXC_PIP_small_effect = yes`

**Outgoing indexed references:** [GXC_PIP_mechanic_effect](GXC_effects.md#gxc_pip_mechanic_effect)

**Original script (complete definition)**

```text
GXC_PIP_small_effect = {
	add_popularity = {
		ideology = social_liberal
		popularity = constant:party_pop.gain.small
	}
	GXC_PIP_mechanic_effect = yes
}
```


---

<a id="gxc_pip_medium_effect"></a>
## GXC_PIP_medium_effect — `GXC_PIP_medium_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1453–1459`

**Incoming references (58)**

- [UPC.digestionevents.001](UPC_events_digestionevents.md#upcdigestionevents001) · `events/UPC events (Federalist China).txt:635` — `GXC_PIP_medium_effect = yes`
- [UPC.digestionevents.005](UPC_events_digestionevents.md#upcdigestionevents005) · `events/UPC events (Federalist China).txt:940` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.003](GXC_events_earlygame.md#gxcearlygame003) · `events/GXC events (Liangguang).txt:2544` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.021](GXC_events_earlygame.md#gxcearlygame021) · `events/GXC events (Liangguang).txt:2929` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.021](GXC_events_earlygame.md#gxcearlygame021) · `events/GXC events (Liangguang).txt:2933` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.041](GXC_events_earlygame.md#gxcearlygame041) · `events/GXC events (Liangguang).txt:3307` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.100](GXC_events_earlygame.md#gxcearlygame100) · `events/GXC events (Liangguang).txt:4265` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.113](GXC_events_earlygame.md#gxcearlygame113) · `events/GXC events (Liangguang).txt:4462` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.201](GXC_events_earlygame.md#gxcearlygame201) · `events/GXC events (Liangguang).txt:4829` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.202](GXC_events_earlygame.md#gxcearlygame202) · `events/GXC events (Liangguang).txt:4892` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.202](GXC_events_earlygame.md#gxcearlygame202) · `events/GXC events (Liangguang).txt:4897` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.203](GXC_events_earlygame.md#gxcearlygame203) · `events/GXC events (Liangguang).txt:5008` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.305](GXC_events_earlygame.md#gxcearlygame305) · `events/GXC events (Liangguang).txt:6116` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.306](GXC_events_earlygame.md#gxcearlygame306) · `events/GXC events (Liangguang).txt:6150` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.307](GXC_events_earlygame.md#gxcearlygame307) · `events/GXC events (Liangguang).txt:6177` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.309](GXC_events_earlygame.md#gxcearlygame309) · `events/GXC events (Liangguang).txt:6228` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.310](GXC_events_earlygame.md#gxcearlygame310) · `events/GXC events (Liangguang).txt:6267` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.312](GXC_events_earlygame.md#gxcearlygame312) · `events/GXC events (Liangguang).txt:6324` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.314](GXC_events_earlygame.md#gxcearlygame314) · `events/GXC events (Liangguang).txt:6380` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.602](GXC_events_earlygame.md#gxcearlygame602) · `events/GXC events (Liangguang).txt:7644` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.604](GXC_events_earlygame.md#gxcearlygame604) · `events/GXC events (Liangguang).txt:7700` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.705](GXC_events_earlygame.md#gxcearlygame705) · `events/GXC events (Liangguang).txt:7882` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.707](GXC_events_earlygame.md#gxcearlygame707) · `events/GXC events (Liangguang).txt:7936` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.708](GXC_events_earlygame.md#gxcearlygame708) · `events/GXC events (Liangguang).txt:7960` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.804](GXC_events_earlygame.md#gxcearlygame804) · `events/GXC events (Liangguang).txt:8242` — `GXC_PIP_medium_effect = yes`
- [GXC.earlygame.902](GXC_events_earlygame.md#gxcearlygame902) · `events/GXC events (Liangguang).txt:9284` — `GXC_PIP_medium_effect = yes`
- [GXC.midgame.600](GXC_events_midgame.md#gxcmidgame600) · `events/GXC events (Liangguang).txt:14755` — `GXC_PIP_medium_effect = yes`
- [GXC.midgame.602](GXC_events_midgame.md#gxcmidgame602) · `events/GXC events (Liangguang).txt:14834` — `GXC_PIP_medium_effect = yes`
- [GXC.midgame.603](GXC_events_midgame.md#gxcmidgame603) · `events/GXC events (Liangguang).txt:14877` — `GXC_PIP_medium_effect = yes`
- [GXC.midgame.605](GXC_events_midgame.md#gxcmidgame605) · `events/GXC events (Liangguang).txt:14929` — `GXC_PIP_medium_effect = yes`
- [GXC.midgame.621](GXC_events_midgame.md#gxcmidgame621) · `events/GXC events (Liangguang).txt:15068` — `GXC_PIP_medium_effect = yes`
- [GXC.midgame.623](GXC_events_midgame.md#gxcmidgame623) · `events/GXC events (Liangguang).txt:15141` — `GXC_PIP_medium_effect = yes`
- [GXC.midgame.626](GXC_events_midgame.md#gxcmidgame626) · `events/GXC events (Liangguang).txt:15252` — `GXC_PIP_medium_effect = yes`
- [GXC.midgame.629](GXC_events_midgame.md#gxcmidgame629) · `events/GXC events (Liangguang).txt:15333` — `GXC_PIP_medium_effect = yes`
- [GXC.midgame.640](GXC_events_midgame.md#gxcmidgame640) · `events/GXC events (Liangguang).txt:15378` — `GXC_PIP_medium_effect = yes`
- Remaining 23 in `references.jsonl`.

**Outgoing indexed references:** [GXC_PIP_mechanic_effect](GXC_effects.md#gxc_pip_mechanic_effect)

**Original script (complete definition)**

```text
GXC_PIP_medium_effect = {
	add_popularity = {
		ideology = social_liberal
		popularity = constant:party_pop.gain.medium
	}
	GXC_PIP_mechanic_effect = yes
}
```


---

<a id="gxc_pip_large_effect"></a>
## GXC_PIP_large_effect — `GXC_PIP_large_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1460–1466`

**Incoming references (11)**

- [GXC.earlygame.903](GXC_events_earlygame.md#gxcearlygame903) · `events/GXC events (Liangguang).txt:9374` — `GXC_PIP_large_effect = yes`
- [GXC.midgame.620](GXC_events_midgame.md#gxcmidgame620) · `events/GXC events (Liangguang).txt:15022` — `GXC_PIP_large_effect = yes`
- [GXC.midgame.625](GXC_events_midgame.md#gxcmidgame625) · `events/GXC events (Liangguang).txt:15199` — `GXC_PIP_large_effect = yes`
- [GXC.midgame.628](GXC_events_midgame.md#gxcmidgame628) · `events/GXC events (Liangguang).txt:15308` — `GXC_PIP_large_effect = yes`
- [GXC.midgame.804](GXC_events_midgame.md#gxcmidgame804) · `events/GXC events (Liangguang).txt:16215` — `GXC_PIP_large_effect = yes`
- [GXC.midgame.830](GXC_events_midgame.md#gxcmidgame830) · `events/GXC events (Liangguang).txt:16294` — `GXC_PIP_large_effect = yes`
- external · `common/characters/GXC characters.txt:2143` — `hidden_effect = { GXC_PIP_large_effect = yes }`
- [GXC_on_the_merits_of_federalism_and_centralism](GXC_focus_politics.md#gxc_on_the_merits_of_federalism_and_centralism) · `common/national_focus/GXC focus (Liangguang).txt:7392` — `GXC_PIP_large_effect = yes`
- [GXC_yues_dark_underbelly](GXC_focus_politics.md#gxc_yues_dark_underbelly) · `common/national_focus/GXC focus (Liangguang).txt:7475` — `GXC_PIP_large_effect = yes`
- [GXC_victory_of_the_southerners](GXC_focus_later.md#gxc_victory_of_the_southerners) · `common/national_focus/GXC focus (Liangguang).txt:16863` — `GXC_PIP_large_effect = yes`
- [GXC_an_era_of_good_feelings](GXC_focus_later.md#gxc_an_era_of_good_feelings) · `common/national_focus/GXC focus (Liangguang).txt:17188` — `GXC_PIP_large_effect = yes`

**Outgoing indexed references:** [GXC_PIP_mechanic_effect](GXC_effects.md#gxc_pip_mechanic_effect)

**Original script (complete definition)**

```text
GXC_PIP_large_effect = {
	add_popularity = {
		ideology = social_liberal
		popularity = constant:party_pop.gain.large
	}
	GXC_PIP_mechanic_effect = yes
}
```


---

<a id="gxc_pip_mega_effect"></a>
## GXC_PIP_mega_effect — `GXC_PIP_mega_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1467–1473`

**Incoming references (0)**


**Outgoing indexed references:** [GXC_PIP_mechanic_effect](GXC_effects.md#gxc_pip_mechanic_effect)

**Original script (complete definition)**

```text
GXC_PIP_mega_effect = {
	add_popularity = {
		ideology = social_liberal
		popularity = constant:party_pop.gain.mega
	}
	GXC_PIP_mechanic_effect = yes
}
```


---

<a id="gxc_pip_giga_effect"></a>
## GXC_PIP_giga_effect — `GXC_PIP_giga_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1474–1480`

**Incoming references (0)**


**Outgoing indexed references:** [GXC_PIP_mechanic_effect](GXC_effects.md#gxc_pip_mechanic_effect)

**Original script (complete definition)**

```text
GXC_PIP_giga_effect = {
	add_popularity = {
		ideology = social_liberal
		popularity = constant:party_pop.gain.giga
	}
	GXC_PIP_mechanic_effect = yes
}
```


---

<a id="gxc_cmc_mechanic_effect"></a>
## GXC_CMC_mechanic_effect — `GXC_CMC_mechanic_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1483–1526`

**Incoming references (5)**

- [GXC_CMC_small_effect](GXC_effects.md#gxc_cmc_small_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1545` — `GXC_CMC_mechanic_effect = yes`
- [GXC_CMC_medium_effect](GXC_effects.md#gxc_cmc_medium_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1564` — `GXC_CMC_mechanic_effect = yes`
- [GXC_CMC_large_effect](GXC_effects.md#gxc_cmc_large_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1583` — `GXC_CMC_mechanic_effect = yes`
- [GXC_CMC_mega_effect](GXC_effects.md#gxc_cmc_mega_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1602` — `GXC_CMC_mechanic_effect = yes`
- [GXC_CMC_giga_effect](GXC_effects.md#gxc_cmc_giga_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1621` — `GXC_CMC_mechanic_effect = yes`

**Outgoing indexed references:** [GXC.midgame.644](GXC_events_midgame.md#gxcmidgame644), [GXC.midgame.645](GXC_events_midgame.md#gxcmidgame645), [GXC.midgame.834](GXC_events_midgame.md#gxcmidgame834), [GXC.midgame.835](GXC_events_midgame.md#gxcmidgame835), [GXC_is_phase_3_trigger](GXC_triggers.md#gxc_is_phase_3_trigger), [GXC_is_phase_4_trigger](GXC_triggers.md#gxc_is_phase_4_trigger), [GXC_is_phase_5_trigger](GXC_triggers.md#gxc_is_phase_5_trigger)

**Original script (complete definition)**

```text
GXC_CMC_mechanic_effect = {
	if = {
		limit = {
			OR = {
				GXC_is_phase_3_trigger = yes
				GXC_is_phase_4_trigger = yes
				GXC_is_phase_5_trigger = yes
			}
		}
		if = {
			limit = { china_alignment_federalists = yes }
			if = {
				limit = {
					NOT = { has_country_flag = GXC_CMC_event_one_flag }
					market_liberal > 0.15
				}
				hidden_effect = { country_event = { id = GXC.midgame.644 days = 3 } } #Cantonese Liberalism in Government?
			}
			else_if = {
				limit = {
					NOT = { has_country_flag = GXC_CMC_event_two_flag }
					market_liberal > 0.35
				}
				hidden_effect = { country_event = { id = GXC.midgame.645 days = 3 } } #The Governor and His Mayor
			}
		}
		else = {
			if = {
				limit = {
					NOT = { has_country_flag = GXC_CMC_event_one_flag }
					social_conservative > 0.25
				}
				hidden_effect = { country_event = { id = GXC.midgame.834 days = 3 } } #Chen Lianbo, the Merchant Prince
			}
			else_if = {
				limit = {
					NOT = { has_country_flag = GXC_CMC_event_two_flag }
					social_conservative > 0.35
				}
				hidden_effect = { country_event = { id = GXC.midgame.835 days = 3 } } #The AACSG Entrenches Themselves
			}
		}
	}
}
```


---

<a id="gxc_cmc_small_effect"></a>
## GXC_CMC_small_effect — `GXC_CMC_small_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1528–1546`

**Incoming references (21)**

- [UPC.digestionevents.004](UPC_events_digestionevents.md#upcdigestionevents004) · `events/UPC events (Federalist China).txt:898` — `GXC_CMC_small_effect = yes`
- [GXC.earlygame.002](GXC_events_earlygame.md#gxcearlygame002) · `events/GXC events (Liangguang).txt:2510` — `GXC_CMC_small_effect = yes`
- [GXC.earlygame.003](GXC_events_earlygame.md#gxcearlygame003) · `events/GXC events (Liangguang).txt:2547` — `GXC_CMC_small_effect = yes`
- [GXC.earlygame.042](GXC_events_earlygame.md#gxcearlygame042) · `events/GXC events (Liangguang).txt:3372` — `GXC_CMC_small_effect = yes`
- [GXC.earlygame.042](GXC_events_earlygame.md#gxcearlygame042) · `events/GXC events (Liangguang).txt:3407` — `GXC_CMC_small_effect = yes`
- [GXC.earlygame.043](GXC_events_earlygame.md#gxcearlygame043) · `events/GXC events (Liangguang).txt:3529` — `GXC_CMC_small_effect = yes`
- [GXC.earlygame.044](GXC_events_earlygame.md#gxcearlygame044) · `events/GXC events (Liangguang).txt:3686` — `GXC_CMC_small_effect = yes`
- [GXC.earlygame.105](GXC_events_earlygame.md#gxcearlygame105) · `events/GXC events (Liangguang).txt:4322` — `GXC_CMC_small_effect = yes`
- [GXC.earlygame.111](GXC_events_earlygame.md#gxcearlygame111) · `events/GXC events (Liangguang).txt:4409` — `GXC_CMC_small_effect = yes`
- [GXC.earlygame.121](GXC_events_earlygame.md#gxcearlygame121) · `events/GXC events (Liangguang).txt:4620` — `GXC_CMC_small_effect = yes`
- [GXC.earlygame.122](GXC_events_earlygame.md#gxcearlygame122) · `events/GXC events (Liangguang).txt:4671` — `GXC_CMC_small_effect = yes`
- [GXC.earlygame.203](GXC_events_earlygame.md#gxcearlygame203) · `events/GXC events (Liangguang).txt:4965` — `GXC_CMC_small_effect = yes`
- [GXC.earlygame.241](GXC_events_earlygame.md#gxcearlygame241) · `events/GXC events (Liangguang).txt:5414` — `GXC_CMC_small_effect = yes`
- [GXC.earlygame.602](GXC_events_earlygame.md#gxcearlygame602) · `events/GXC events (Liangguang).txt:7653` — `GXC_CMC_small_effect = yes`
- [GXC.earlygame.706](GXC_events_earlygame.md#gxcearlygame706) · `events/GXC events (Liangguang).txt:7909` — `GXC_CMC_small_effect = yes`
- [GXC.midgame.600](GXC_events_midgame.md#gxcmidgame600) · `events/GXC events (Liangguang).txt:14763` — `GXC_CMC_small_effect = yes`
- [GXC.midgame.832](GXC_events_midgame.md#gxcmidgame832) · `events/GXC events (Liangguang).txt:16366` — `GXC_CMC_small_effect = yes`
- [GXC.midgame.833](GXC_events_midgame.md#gxcmidgame833) · `events/GXC events (Liangguang).txt:16395` — `GXC_CMC_small_effect = yes`
- external · `common/characters/GXC characters.txt:363` — `hidden_effect = { GXC_CMC_small_effect = yes }`
- external · `common/characters/GXC characters.txt:3414` — `hidden_effect = { GXC_CMC_small_effect = yes }`
- external · `common/characters/GXC characters.txt:3437` — `hidden_effect = { GXC_CMC_small_effect = yes }`

**Outgoing indexed references:** [GXC_CMC_mechanic_effect](GXC_effects.md#gxc_cmc_mechanic_effect)

**Original script (complete definition)**

```text
GXC_CMC_small_effect = {
	if = {
		limit = {
			china_is_aligned_with_federalists = no
			china_is_aligned_with_kmt = no
		}
		add_popularity = {
			ideology = social_conservative
			popularity = constant:party_pop.gain.small
		}
	}
	else = {
		add_popularity = {
			ideology = market_liberal
			popularity = constant:party_pop.gain.small
		}
	}
	GXC_CMC_mechanic_effect = yes
}
```


---

<a id="gxc_cmc_medium_effect"></a>
## GXC_CMC_medium_effect — `GXC_CMC_medium_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1547–1565`

**Incoming references (59)**

- [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) · `events/GXC events (Liangguang).txt:2738` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.021](GXC_events_earlygame.md#gxcearlygame021) · `events/GXC events (Liangguang).txt:2930` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.021](GXC_events_earlygame.md#gxcearlygame021) · `events/GXC events (Liangguang).txt:2934` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.041](GXC_events_earlygame.md#gxcearlygame041) · `events/GXC events (Liangguang).txt:3249` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.041](GXC_events_earlygame.md#gxcearlygame041) · `events/GXC events (Liangguang).txt:3300` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.043](GXC_events_earlygame.md#gxcearlygame043) · `events/GXC events (Liangguang).txt:3480` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.043](GXC_events_earlygame.md#gxcearlygame043) · `events/GXC events (Liangguang).txt:3483` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.044](GXC_events_earlygame.md#gxcearlygame044) · `events/GXC events (Liangguang).txt:3626` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.044](GXC_events_earlygame.md#gxcearlygame044) · `events/GXC events (Liangguang).txt:3629` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.111](GXC_events_earlygame.md#gxcearlygame111) · `events/GXC events (Liangguang).txt:4399` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.117](GXC_events_earlygame.md#gxcearlygame117) · `events/GXC events (Liangguang).txt:4543` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.200](GXC_events_earlygame.md#gxcearlygame200) · `events/GXC events (Liangguang).txt:4714` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.200](GXC_events_earlygame.md#gxcearlygame200) · `events/GXC events (Liangguang).txt:4753` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.201](GXC_events_earlygame.md#gxcearlygame201) · `events/GXC events (Liangguang).txt:4800` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.202](GXC_events_earlygame.md#gxcearlygame202) · `events/GXC events (Liangguang).txt:4927` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.203](GXC_events_earlygame.md#gxcearlygame203) · `events/GXC events (Liangguang).txt:4969` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.221](GXC_events_earlygame.md#gxcearlygame221) · `events/GXC events (Liangguang).txt:5113` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.222](GXC_events_earlygame.md#gxcearlygame222) · `events/GXC events (Liangguang).txt:5194` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.222](GXC_events_earlygame.md#gxcearlygame222) · `events/GXC events (Liangguang).txt:5198` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.223](GXC_events_earlygame.md#gxcearlygame223) · `events/GXC events (Liangguang).txt:5235` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.223](GXC_events_earlygame.md#gxcearlygame223) · `events/GXC events (Liangguang).txt:5240` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.224](GXC_events_earlygame.md#gxcearlygame224) · `events/GXC events (Liangguang).txt:5365` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.309](GXC_events_earlygame.md#gxcearlygame309) · `events/GXC events (Liangguang).txt:6229` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.703](GXC_events_earlygame.md#gxcearlygame703) · `events/GXC events (Liangguang).txt:7810` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.803](GXC_events_earlygame.md#gxcearlygame803) · `events/GXC events (Liangguang).txt:8133` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.832](GXC_events_earlygame.md#gxcearlygame832) · `events/GXC events (Liangguang).txt:8411` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.861](GXC_events_earlygame.md#gxcearlygame861) · `events/GXC events (Liangguang).txt:8654` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.862](GXC_events_earlygame.md#gxcearlygame862) · `events/GXC events (Liangguang).txt:8693` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.863](GXC_events_earlygame.md#gxcearlygame863) · `events/GXC events (Liangguang).txt:8736` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.864](GXC_events_earlygame.md#gxcearlygame864) · `events/GXC events (Liangguang).txt:8775` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.865](GXC_events_earlygame.md#gxcearlygame865) · `events/GXC events (Liangguang).txt:8811` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.900](GXC_events_earlygame.md#gxcearlygame900) · `events/GXC events (Liangguang).txt:9126` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.902](GXC_events_earlygame.md#gxcearlygame902) · `events/GXC events (Liangguang).txt:9281` — `GXC_CMC_medium_effect = yes`
- [GXC.earlygame.909](GXC_events_earlygame.md#gxcearlygame909) · `events/GXC events (Liangguang).txt:9744` — `GXC_CMC_medium_effect = yes`
- [GXC.midgame.603](GXC_events_midgame.md#gxcmidgame603) · `events/GXC events (Liangguang).txt:14869` — `GXC_CMC_medium_effect = yes`
- Remaining 24 in `references.jsonl`.

**Outgoing indexed references:** [GXC_CMC_mechanic_effect](GXC_effects.md#gxc_cmc_mechanic_effect)

**Original script (complete definition)**

```text
GXC_CMC_medium_effect = {
	if = {
		limit = {
			china_is_aligned_with_federalists = no
			china_is_aligned_with_kmt = no
		}
		add_popularity = {
			ideology = social_conservative
			popularity = constant:party_pop.gain.medium
		}
	}
	else = {
		add_popularity = {
			ideology = market_liberal
			popularity = constant:party_pop.gain.medium
		}
	}
	GXC_CMC_mechanic_effect = yes
}
```


---

<a id="gxc_cmc_large_effect"></a>
## GXC_CMC_large_effect — `GXC_CMC_large_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1566–1584`

**Incoming references (27)**

- [GXC.earlygame.021](GXC_events_earlygame.md#gxcearlygame021) · `events/GXC events (Liangguang).txt:2897` — `GXC_CMC_large_effect = yes`
- [GXC.earlygame.021](GXC_events_earlygame.md#gxcearlygame021) · `events/GXC events (Liangguang).txt:2900` — `GXC_CMC_large_effect = yes`
- [GXC.earlygame.201](GXC_events_earlygame.md#gxcearlygame201) · `events/GXC events (Liangguang).txt:4804` — `GXC_CMC_large_effect = yes`
- [GXC.earlygame.221](GXC_events_earlygame.md#gxcearlygame221) · `events/GXC events (Liangguang).txt:5109` — `GXC_CMC_large_effect = yes`
- [GXC.earlygame.241](GXC_events_earlygame.md#gxcearlygame241) · `events/GXC events (Liangguang).txt:5419` — `GXC_CMC_large_effect = yes`
- [GXC.earlygame.242](GXC_events_earlygame.md#gxcearlygame242) · `events/GXC events (Liangguang).txt:5488` — `GXC_CMC_large_effect = yes`
- [GXC.earlygame.242](GXC_events_earlygame.md#gxcearlygame242) · `events/GXC events (Liangguang).txt:5492` — `GXC_CMC_large_effect = yes`
- [GXC.earlygame.707](GXC_events_earlygame.md#gxcearlygame707) · `events/GXC events (Liangguang).txt:7925` — `GXC_CMC_large_effect = yes`
- [GXC.earlygame.802](GXC_events_earlygame.md#gxcearlygame802) · `events/GXC events (Liangguang).txt:8084` — `GXC_CMC_large_effect = yes`
- [GXC.earlygame.805](GXC_events_earlygame.md#gxcearlygame805) · `events/GXC events (Liangguang).txt:8283` — `GXC_CMC_large_effect = yes`
- [GXC.earlygame.833](GXC_events_earlygame.md#gxcearlygame833) · `events/GXC events (Liangguang).txt:8472` — `GXC_CMC_large_effect = yes`
- [GXC.earlygame.902](GXC_events_earlygame.md#gxcearlygame902) · `events/GXC events (Liangguang).txt:9301` — `GXC_CMC_large_effect = yes`
- [GXC.earlygame.903](GXC_events_earlygame.md#gxcearlygame903) · `events/GXC events (Liangguang).txt:9348` — `GXC_CMC_large_effect = yes`
- [GXC.earlygame.906](GXC_events_earlygame.md#gxcearlygame906) · `events/GXC events (Liangguang).txt:9561` — `GXC_CMC_large_effect = yes`
- [GXC.earlygame.907](GXC_events_earlygame.md#gxcearlygame907) · `events/GXC events (Liangguang).txt:9606` — `GXC_CMC_large_effect = yes`
- [GXC.earlygame.908](GXC_events_earlygame.md#gxcearlygame908) · `events/GXC events (Liangguang).txt:9686` — `GXC_CMC_large_effect = yes`
- [GXC.midgame.606](GXC_events_midgame.md#gxcmidgame606) · `events/GXC events (Liangguang).txt:14956` — `GXC_CMC_large_effect = yes`
- [GXC.midgame.803](GXC_events_midgame.md#gxcmidgame803) · `events/GXC events (Liangguang).txt:16195` — `GXC_CMC_large_effect = yes`
- [GXC.lategame.803](GXC_events_lategame.md#gxclategame803) · `events/GXC events (Liangguang).txt:22168` — `GXC_CMC_large_effect = yes`
- external · `common/characters/GXC characters.txt:3338` — `hidden_effect = { GXC_CMC_large_effect = yes }`
- [GXC_legacy_of_the_cohong](GXC_focus_politics.md#gxc_legacy_of_the_cohong) · `common/national_focus/GXC focus (Liangguang).txt:4704` — `GXC_CMC_large_effect = yes`
- [GXC_canton_shows_the_way](GXC_focus_politics.md#gxc_canton_shows_the_way) · `common/national_focus/GXC focus (Liangguang).txt:5200` — `GXC_CMC_large_effect = yes`
- [GXC_favouring_the_banks](GXC_focus_later.md#gxc_favouring_the_banks) · `common/national_focus/GXC focus (Liangguang).txt:14377` — `GXC_CMC_large_effect = yes`
- [GXC_elevating_the_merchants_of_china](GXC_focus_later.md#gxc_elevating_the_merchants_of_china) · `common/national_focus/GXC focus (Liangguang).txt:14721` — `GXC_CMC_large_effect = yes`
- [GXC_the_merchant_government](GXC_focus_later.md#gxc_the_merchant_government) · `common/national_focus/GXC focus (Liangguang).txt:15097` — `GXC_CMC_large_effect = yes`
- [GXC_thousand_years_of_kinship_not_thousand_years_of_government](GXC_focus_later.md#gxc_thousand_years_of_kinship_not_thousand_years_of_government) · `common/national_focus/GXC focus (Liangguang).txt:15156` — `GXC_CMC_large_effect = yes`
- [GXC_demonstrate_the_power_of_banking](GXC_focus_later.md#gxc_demonstrate_the_power_of_banking) · `common/national_focus/GXC focus (Liangguang).txt:16041` — `GXC_CMC_large_effect = yes`

**Outgoing indexed references:** [GXC_CMC_mechanic_effect](GXC_effects.md#gxc_cmc_mechanic_effect)

**Original script (complete definition)**

```text
GXC_CMC_large_effect = {
	if = {
		limit = {
			china_is_aligned_with_federalists = no
			china_is_aligned_with_kmt = no
		}
		add_popularity = {
			ideology = social_conservative
			popularity = constant:party_pop.gain.large
		}
	}
	else = {
		add_popularity = {
			ideology = market_liberal
			popularity = constant:party_pop.gain.large
		}
	}
	GXC_CMC_mechanic_effect = yes
}
```


---

<a id="gxc_cmc_mega_effect"></a>
## GXC_CMC_mega_effect — `GXC_CMC_mega_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1585–1603`

**Incoming references (5)**

- [GXC.earlygame.902](GXC_events_earlygame.md#gxcearlygame902) · `events/GXC events (Liangguang).txt:9252` — `GXC_CMC_mega_effect = yes`
- [GXC.earlygame.904](GXC_events_earlygame.md#gxcearlygame904) · `events/GXC events (Liangguang).txt:9455` — `GXC_CMC_mega_effect = yes`
- [GXC.midgame.835](GXC_events_midgame.md#gxcmidgame835) · `events/GXC events (Liangguang).txt:16474` — `GXC_CMC_mega_effect = yes`
- [GXC.midgame.860](GXC_events_midgame.md#gxcmidgame860) · `events/GXC events (Liangguang).txt:16720` — `GXC_CMC_mega_effect = yes`
- [GXC.lategame.930](GXC_events_lategame.md#gxclategame930) · `events/GXC events (Liangguang).txt:22842` — `GXC_CMC_mega_effect = yes`

**Outgoing indexed references:** [GXC_CMC_mechanic_effect](GXC_effects.md#gxc_cmc_mechanic_effect)

**Original script (complete definition)**

```text
GXC_CMC_mega_effect = {
	if = {
		limit = {
			china_is_aligned_with_federalists = no
			china_is_aligned_with_kmt = no
		}
		add_popularity = {
			ideology = social_conservative
			popularity = constant:party_pop.gain.mega
		}
	}
	else = {
		add_popularity = {
			ideology = market_liberal
			popularity = constant:party_pop.gain.mega
		}
	}
	GXC_CMC_mechanic_effect = yes
}
```


---

<a id="gxc_cmc_giga_effect"></a>
## GXC_CMC_giga_effect — `GXC_CMC_giga_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1604–1622`

**Incoming references (0)**


**Outgoing indexed references:** [GXC_CMC_mechanic_effect](GXC_effects.md#gxc_cmc_mechanic_effect)

**Original script (complete definition)**

```text
GXC_CMC_giga_effect = {
	if = {
		limit = {
			china_is_aligned_with_federalists = no
			china_is_aligned_with_kmt = no
		}
		add_popularity = {
			ideology = social_conservative
			popularity = constant:party_pop.gain.giga
		}
	}
	else = {
		add_popularity = {
			ideology = market_liberal
			popularity = constant:party_pop.gain.giga
		}
	}
	GXC_CMC_mechanic_effect = yes
}
```


---

<a id="gxc_gim_mechanic_effect"></a>
## GXC_GIM_mechanic_effect — `GXC_GIM_mechanic_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1625–1651`

**Incoming references (5)**

- [GXC_GIM_small_effect](GXC_effects.md#gxc_gim_small_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1658` — `GXC_GIM_mechanic_effect = yes`
- [GXC_GIM_medium_effect](GXC_effects.md#gxc_gim_medium_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1665` — `GXC_GIM_mechanic_effect = yes`
- [GXC_GIM_large_effect](GXC_effects.md#gxc_gim_large_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1672` — `GXC_GIM_mechanic_effect = yes`
- [GXC_GIM_mega_effect](GXC_effects.md#gxc_gim_mega_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1679` — `GXC_GIM_mechanic_effect = yes`
- [GXC_GIM_giga_effect](GXC_effects.md#gxc_gim_giga_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1686` — `GXC_GIM_mechanic_effect = yes`

**Outgoing indexed references:** [GXC.midgame.646](GXC_events_midgame.md#gxcmidgame646), [GXC.midgame.647](GXC_events_midgame.md#gxcmidgame647), [GXC_GIM_level_one_trigger](GXC_triggers.md#gxc_gim_level_one_trigger), [GXC_GIM_level_two_trigger](GXC_triggers.md#gxc_gim_level_two_trigger), [GXC_is_phase_3_trigger](GXC_triggers.md#gxc_is_phase_3_trigger), [GXC_is_phase_4_trigger](GXC_triggers.md#gxc_is_phase_4_trigger), [GXC_is_phase_5_trigger](GXC_triggers.md#gxc_is_phase_5_trigger)

**Original script (complete definition)**

```text
GXC_GIM_mechanic_effect = {
	if = {
		limit = {
			OR = {
				GXC_is_phase_3_trigger = yes
				GXC_is_phase_4_trigger = yes
				GXC_is_phase_5_trigger = yes
			}
		}
		if = {
			limit = {
				NOT = { has_country_flag = GXC_GIM_event_one_flag }
				GXC_GIM_level_one_trigger = yes
				china_is_aligned_with_federalists = yes
			}
			hidden_effect = { country_event = { id = GXC.midgame.646 days = 3 } } #Chen Jiongming and the Chens of Haifeng
		}
		else_if = {
			limit = {
				NOT = { has_country_flag = GXC_GIM_event_two_flag }
				GXC_GIM_level_two_trigger = yes
				china_is_aligned_with_federalists = yes
			}
			hidden_effect = { country_event = { id = GXC.midgame.647 days = 3 } } #The GIMA Expands in Size!
		}
	}
}
```


---

<a id="gxc_gim_small_effect"></a>
## GXC_GIM_small_effect — `GXC_GIM_small_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1653–1659`

**Incoming references (8)**

- [GXC.earlygame.105](GXC_events_earlygame.md#gxcearlygame105) · `events/GXC events (Liangguang).txt:4323` — `GXC_GIM_small_effect = yes`
- [GXC.earlygame.111](GXC_events_earlygame.md#gxcearlygame111) · `events/GXC events (Liangguang).txt:4410` — `GXC_GIM_small_effect = yes`
- [GXC.earlygame.112](GXC_events_earlygame.md#gxcearlygame112) · `events/GXC events (Liangguang).txt:4438` — `GXC_GIM_small_effect = yes`
- [GXC.earlygame.307](GXC_events_earlygame.md#gxcearlygame307) · `events/GXC events (Liangguang).txt:6178` — `GXC_GIM_small_effect = yes`
- [GXC.earlygame.310](GXC_events_earlygame.md#gxcearlygame310) · `events/GXC events (Liangguang).txt:6259` — `GXC_GIM_small_effect = yes`
- [GXC.earlygame.602](GXC_events_earlygame.md#gxcearlygame602) · `events/GXC events (Liangguang).txt:7652` — `GXC_GIM_small_effect = yes`
- [GXC.midgame.620](GXC_events_midgame.md#gxcmidgame620) · `events/GXC events (Liangguang).txt:15042` — `GXC_GIM_small_effect = yes`
- external · `common/characters/GXC characters.txt:3548` — `hidden_effect = { GXC_GIM_small_effect = yes }`

**Outgoing indexed references:** [GXC_GIM_mechanic_effect](GXC_effects.md#gxc_gim_mechanic_effect)

**Original script (complete definition)**

```text
GXC_GIM_small_effect = {
	add_popularity = {
		ideology = social_conservative
		popularity = constant:party_pop.gain.small
	}
	GXC_GIM_mechanic_effect = yes
}
```


---

<a id="gxc_gim_medium_effect"></a>
## GXC_GIM_medium_effect — `GXC_GIM_medium_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1660–1666`

**Incoming references (17)**

- [UPC.digestionevents.004](UPC_events_digestionevents.md#upcdigestionevents004) · `events/UPC events (Federalist China).txt:897` — `GXC_GIM_medium_effect = yes`
- [GXC.earlygame.117](GXC_events_earlygame.md#gxcearlygame117) · `events/GXC events (Liangguang).txt:4567` — `GXC_GIM_medium_effect = yes`
- [GXC.earlygame.200](GXC_events_earlygame.md#gxcearlygame200) · `events/GXC events (Liangguang).txt:4749` — `GXC_GIM_medium_effect = yes`
- [GXC.earlygame.201](GXC_events_earlygame.md#gxcearlygame201) · `events/GXC events (Liangguang).txt:4801` — `GXC_GIM_medium_effect = yes`
- [GXC.earlygame.202](GXC_events_earlygame.md#gxcearlygame202) · `events/GXC events (Liangguang).txt:4922` — `GXC_GIM_medium_effect = yes`
- [GXC.earlygame.203](GXC_events_earlygame.md#gxcearlygame203) · `events/GXC events (Liangguang).txt:4964` — `GXC_GIM_medium_effect = yes`
- [GXC.earlygame.223](GXC_events_earlygame.md#gxcearlygame223) · `events/GXC events (Liangguang).txt:5236` — `GXC_GIM_medium_effect = yes`
- [GXC.earlygame.706](GXC_events_earlygame.md#gxcearlygame706) · `events/GXC events (Liangguang).txt:7899` — `GXC_GIM_medium_effect = yes`
- [GXC.midgame.600](GXC_events_midgame.md#gxcmidgame600) · `events/GXC events (Liangguang).txt:14756` — `GXC_GIM_medium_effect = yes`
- [GXC.midgame.605](GXC_events_midgame.md#gxcmidgame605) · `events/GXC events (Liangguang).txt:14921` — `GXC_GIM_medium_effect = yes`
- [GXC.midgame.607](GXC_events_midgame.md#gxcmidgame607) · `events/GXC events (Liangguang).txt:14982` — `GXC_GIM_medium_effect = yes`
- [GXC.midgame.621](GXC_events_midgame.md#gxcmidgame621) · `events/GXC events (Liangguang).txt:15075` — `GXC_GIM_medium_effect = yes`
- [GXC.midgame.625](GXC_events_midgame.md#gxcmidgame625) · `events/GXC events (Liangguang).txt:15217` — `GXC_GIM_medium_effect = yes`
- [GXC.midgame.626](GXC_events_midgame.md#gxcmidgame626) · `events/GXC events (Liangguang).txt:15238` — `GXC_GIM_medium_effect = yes`
- [GXC.midgame.628](GXC_events_midgame.md#gxcmidgame628) · `events/GXC events (Liangguang).txt:15316` — `GXC_GIM_medium_effect = yes`
- [GXC.midgame.648](GXC_events_midgame.md#gxcmidgame648) · `events/GXC events (Liangguang).txt:15681` — `GXC_GIM_medium_effect = yes`
- [GXC_utilise_gentry_connections_decision](GXC_decisions.md#gxc_utilise_gentry_connections_decision) · `common/decisions/GXC decisions (Liangguang).txt:1302` — `GXC_GIM_medium_effect = yes`

**Outgoing indexed references:** [GXC_GIM_mechanic_effect](GXC_effects.md#gxc_gim_mechanic_effect)

**Original script (complete definition)**

```text
GXC_GIM_medium_effect = {
	add_popularity = {
		ideology = social_conservative
		popularity = constant:party_pop.gain.medium
	}
	GXC_GIM_mechanic_effect = yes
}
```


---

<a id="gxc_gim_large_effect"></a>
## GXC_GIM_large_effect — `GXC_GIM_large_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1667–1673`

**Incoming references (8)**

- [GXC.earlygame.222](GXC_events_earlygame.md#gxcearlygame222) · `events/GXC events (Liangguang).txt:5161` — `GXC_GIM_large_effect = yes`
- [GXC.earlygame.242](GXC_events_earlygame.md#gxcearlygame242) · `events/GXC events (Liangguang).txt:5522` — `GXC_GIM_large_effect = yes`
- [GXC.earlygame.704](GXC_events_earlygame.md#gxcearlygame704) · `events/GXC events (Liangguang).txt:7851` — `GXC_GIM_large_effect = yes`
- [GXC.midgame.620](GXC_events_midgame.md#gxcmidgame620) · `events/GXC events (Liangguang).txt:15031` — `GXC_GIM_large_effect = yes`
- external · `common/characters/GXC characters.txt:3491` — `hidden_effect = { GXC_GIM_large_effect = yes }`
- [GXC_assuring_our_honest_partners](GXC_focus_politics.md#gxc_assuring_our_honest_partners) · `common/national_focus/GXC focus (Liangguang).txt:5430` — `GXC_GIM_large_effect = yes`
- [GXC_constitutionalist_promises](GXC_focus_later.md#gxc_constitutionalist_promises) · `common/national_focus/GXC focus (Liangguang).txt:11160` — `GXC_GIM_large_effect = yes`
- [GXC_constitutionalist_promises](GXC_focus_later.md#gxc_constitutionalist_promises) · `common/national_focus/GXC focus (Liangguang).txt:11167` — `GXC_GIM_large_effect = yes`

**Outgoing indexed references:** [GXC_GIM_mechanic_effect](GXC_effects.md#gxc_gim_mechanic_effect)

**Original script (complete definition)**

```text
GXC_GIM_large_effect = {
	add_popularity = {
		ideology = social_conservative
		popularity = constant:party_pop.gain.large
	}
	GXC_GIM_mechanic_effect = yes
}
```


---

<a id="gxc_gim_mega_effect"></a>
## GXC_GIM_mega_effect — `GXC_GIM_mega_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1674–1680`

**Incoming references (0)**


**Outgoing indexed references:** [GXC_GIM_mechanic_effect](GXC_effects.md#gxc_gim_mechanic_effect)

**Original script (complete definition)**

```text
GXC_GIM_mega_effect = {
	add_popularity = {
		ideology = social_conservative
		popularity = constant:party_pop.gain.mega
	}
	GXC_GIM_mechanic_effect = yes
}
```


---

<a id="gxc_gim_giga_effect"></a>
## GXC_GIM_giga_effect — `GXC_GIM_giga_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1681–1687`

**Incoming references (0)**


**Outgoing indexed references:** [GXC_GIM_mechanic_effect](GXC_effects.md#gxc_gim_mechanic_effect)

**Original script (complete definition)**

```text
GXC_GIM_giga_effect = {
	add_popularity = {
		ideology = social_conservative
		popularity = constant:party_pop.gain.giga
	}
	GXC_GIM_mechanic_effect = yes
}
```


---

<a id="gxc_yue_mechanic_effect"></a>
## GXC_YUE_mechanic_effect — `GXC_YUE_mechanic_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1690–1716`

**Incoming references (5)**

- [GXC_YUE_small_effect](GXC_effects.md#gxc_yue_small_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1735` — `GXC_YUE_mechanic_effect = yes`
- [GXC_YUE_medium_effect](GXC_effects.md#gxc_yue_medium_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1754` — `GXC_YUE_mechanic_effect = yes`
- [GXC_YUE_large_effect](GXC_effects.md#gxc_yue_large_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1773` — `GXC_YUE_mechanic_effect = yes`
- [GXC_YUE_mega_effect](GXC_effects.md#gxc_yue_mega_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1792` — `GXC_YUE_mechanic_effect = yes`
- [GXC_YUE_giga_effect](GXC_effects.md#gxc_yue_giga_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1811` — `GXC_YUE_mechanic_effect = yes`

**Outgoing indexed references:** [GXC.midgame.648](GXC_events_midgame.md#gxcmidgame648), [GXC.midgame.649](GXC_events_midgame.md#gxcmidgame649), [GXC_YUE_level_one_trigger](GXC_triggers.md#gxc_yue_level_one_trigger), [GXC_YUE_level_two_trigger](GXC_triggers.md#gxc_yue_level_two_trigger), [GXC_is_phase_3_trigger](GXC_triggers.md#gxc_is_phase_3_trigger), [GXC_is_phase_4_trigger](GXC_triggers.md#gxc_is_phase_4_trigger), [GXC_is_phase_5_trigger](GXC_triggers.md#gxc_is_phase_5_trigger)

**Original script (complete definition)**

```text
GXC_YUE_mechanic_effect = {
	if = {
		limit = {
			OR = {
				GXC_is_phase_3_trigger = yes
				GXC_is_phase_4_trigger = yes
				GXC_is_phase_5_trigger = yes
			}
		}
		if = {
			limit = {
				NOT = { has_country_flag = GXC_YUE_event_one_flag }
				GXC_YUE_level_one_trigger = yes
				china_is_aligned_with_federalists = yes
			}
			hidden_effect = { country_event = { id = GXC.midgame.648 days = 3 } } #Chen Jiongming, Defender of Order
		}
		else_if = {
			limit = {
				NOT = { has_country_flag = GXC_YUE_event_two_flag }
				GXC_YUE_level_two_trigger = yes
				china_is_aligned_with_federalists = yes
			}
			hidden_effect = { country_event = { id = GXC.midgame.649 days = 3 } } #The Dominance of the Yue Army
		}
	}
}
```


---

<a id="gxc_yue_small_effect"></a>
## GXC_YUE_small_effect — `GXC_YUE_small_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1718–1736`

**Incoming references (21)**

- [GXC.earlygame.001](GXC_events_earlygame.md#gxcearlygame001) · `events/GXC events (Liangguang).txt:2437` — `GXC_YUE_small_effect = yes`
- [GXC.earlygame.002](GXC_events_earlygame.md#gxcearlygame002) · `events/GXC events (Liangguang).txt:2506` — `GXC_YUE_small_effect = yes`
- [GXC.earlygame.042](GXC_events_earlygame.md#gxcearlygame042) · `events/GXC events (Liangguang).txt:3367` — `GXC_YUE_small_effect = yes`
- [GXC.earlygame.105](GXC_events_earlygame.md#gxcearlygame105) · `events/GXC events (Liangguang).txt:4321` — `GXC_YUE_small_effect = yes`
- [GXC.earlygame.307](GXC_events_earlygame.md#gxcearlygame307) · `events/GXC events (Liangguang).txt:6179` — `GXC_YUE_small_effect = yes`
- [GXC.earlygame.702](GXC_events_earlygame.md#gxcearlygame702) · `events/GXC events (Liangguang).txt:7776` — `GXC_YUE_small_effect = yes`
- [GXC.midgame.622](GXC_events_midgame.md#gxcmidgame622) · `events/GXC events (Liangguang).txt:15106` — `GXC_YUE_small_effect = yes`
- [GXC.midgame.628](GXC_events_midgame.md#gxcmidgame628) · `events/GXC events (Liangguang).txt:15309` — `GXC_YUE_small_effect = yes`
- [GXC.midgame.644](GXC_events_midgame.md#gxcmidgame644) · `events/GXC events (Liangguang).txt:15526` — `GXC_YUE_small_effect = yes`
- external · `common/characters/YUN characters.txt:2398` — `GXC_YUE_small_effect = yes`
- external · `common/characters/YUN characters.txt:2436` — `GXC_YUE_small_effect = yes`
- external · `common/characters/GXC characters.txt:2292` — `hidden_effect = { GXC_YUE_small_effect = yes }`
- external · `common/characters/GXC characters.txt:2329` — `hidden_effect = { GXC_YUE_small_effect = yes }`
- external · `common/characters/GXC characters.txt:2346` — `hidden_effect = { GXC_YUE_small_effect = yes }`
- external · `common/characters/GXC characters.txt:2380` — `hidden_effect = { GXC_YUE_small_effect = yes }`
- external · `common/characters/GXC characters.txt:2439` — `hidden_effect = { GXC_YUE_small_effect = yes }`
- external · `common/characters/HNN characters.txt:1040` — `hidden_effect = { GXC_YUE_small_effect = yes }`
- external · `common/characters/HNN characters.txt:1087` — `hidden_effect = { GXC_YUE_small_effect = yes }`
- external · `common/characters/HNN characters.txt:1110` — `hidden_effect = { GXC_YUE_small_effect = yes }`
- [GXC_rein_in_expenditures](GXC_focus_politics.md#gxc_rein_in_expenditures) · `common/national_focus/GXC focus (Liangguang).txt:5106` — `GXC_YUE_small_effect = yes`
- [GXC_democracy_from_the_bottom_up](GXC_focus_politics.md#gxc_democracy_from_the_bottom_up) · `common/national_focus/GXC focus (Liangguang).txt:5177` — `GXC_YUE_small_effect = yes`

**Outgoing indexed references:** [GXC_YUE_mechanic_effect](GXC_effects.md#gxc_yue_mechanic_effect)

**Original script (complete definition)**

```text
GXC_YUE_small_effect = {
	if = {
		limit = {
			has_government = paternal_autocrat
			has_country_leader = { character = GXC_ye_ju } #Ye Ju can be auth dem so need both checks
		}
		add_popularity = {
			ideology = paternal_autocrat
			popularity = constant:party_pop.gain.small
		}
	}
	else = {
		add_popularity = {
			ideology = authoritarian_democrat
			popularity = constant:party_pop.gain.small
		}
	}
	GXC_YUE_mechanic_effect = yes
}
```


---

<a id="gxc_yue_medium_effect"></a>
## GXC_YUE_medium_effect — `GXC_YUE_medium_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1737–1755`

**Incoming references (38)**

- [UPC.digestionevents.002](UPC_events_digestionevents.md#upcdigestionevents002) · `events/UPC events (Federalist China).txt:748` — `GXC_YUE_medium_effect = yes`
- [UPC.digestionevents.003](UPC_events_digestionevents.md#upcdigestionevents003) · `events/UPC events (Federalist China).txt:794` — `GXC_YUE_medium_effect = yes`
- [UPC.digestionevents.003](UPC_events_digestionevents.md#upcdigestionevents003) · `events/UPC events (Federalist China).txt:836` — `GXC_YUE_medium_effect = yes`
- [UPC.digestionevents.004](UPC_events_digestionevents.md#upcdigestionevents004) · `events/UPC events (Federalist China).txt:877` — `GXC_YUE_medium_effect = yes`
- [UPC.digestionevents.005](UPC_events_digestionevents.md#upcdigestionevents005) · `events/UPC events (Federalist China).txt:976` — `GXC_YUE_medium_effect = yes`
- [GXC.earlygame.111](GXC_events_earlygame.md#gxcearlygame111) · `events/GXC events (Liangguang).txt:4380` — `GXC_YUE_medium_effect = yes`
- [GXC.earlygame.112](GXC_events_earlygame.md#gxcearlygame112) · `events/GXC events (Liangguang).txt:4436` — `GXC_YUE_medium_effect = yes`
- [GXC.earlygame.113](GXC_events_earlygame.md#gxcearlygame113) · `events/GXC events (Liangguang).txt:4468` — `GXC_YUE_medium_effect = yes`
- [GXC.earlygame.201](GXC_events_earlygame.md#gxcearlygame201) · `events/GXC events (Liangguang).txt:4830` — `GXC_YUE_medium_effect = yes`
- [GXC.earlygame.202](GXC_events_earlygame.md#gxcearlygame202) · `events/GXC events (Liangguang).txt:4923` — `GXC_YUE_medium_effect = yes`
- [GXC.earlygame.222](GXC_events_earlygame.md#gxcearlygame222) · `events/GXC events (Liangguang).txt:5195` — `GXC_YUE_medium_effect = yes`
- [GXC.earlygame.224](GXC_events_earlygame.md#gxcearlygame224) · `events/GXC events (Liangguang).txt:5362` — `GXC_YUE_medium_effect = yes`
- [GXC.earlygame.241](GXC_events_earlygame.md#gxcearlygame241) · `events/GXC events (Liangguang).txt:5413` — `GXC_YUE_medium_effect = yes`
- [GXC.earlygame.310](GXC_events_earlygame.md#gxcearlygame310) · `events/GXC events (Liangguang).txt:6260` — `GXC_YUE_medium_effect = yes`
- [GXC.earlygame.602](GXC_events_earlygame.md#gxcearlygame602) · `events/GXC events (Liangguang).txt:7651` — `GXC_YUE_medium_effect = yes`
- [GXC.earlygame.603](GXC_events_earlygame.md#gxcearlygame603) · `events/GXC events (Liangguang).txt:7683` — `GXC_YUE_medium_effect = yes`
- [GXC.earlygame.704](GXC_events_earlygame.md#gxcearlygame704) · `events/GXC events (Liangguang).txt:7842` — `GXC_YUE_medium_effect = yes`
- [GXC.earlygame.705](GXC_events_earlygame.md#gxcearlygame705) · `events/GXC events (Liangguang).txt:7874` — `GXC_YUE_medium_effect = yes`
- [GXC.earlygame.706](GXC_events_earlygame.md#gxcearlygame706) · `events/GXC events (Liangguang).txt:7907` — `GXC_YUE_medium_effect = yes`
- [GXC.earlygame.707](GXC_events_earlygame.md#gxcearlygame707) · `events/GXC events (Liangguang).txt:7926` — `GXC_YUE_medium_effect = yes`
- [GXC.midgame.600](GXC_events_midgame.md#gxcmidgame600) · `events/GXC events (Liangguang).txt:14754` — `GXC_YUE_medium_effect = yes`
- [GXC.midgame.602](GXC_events_midgame.md#gxcmidgame602) · `events/GXC events (Liangguang).txt:14842` — `GXC_YUE_medium_effect = yes`
- [GXC.midgame.603](GXC_events_midgame.md#gxcmidgame603) · `events/GXC events (Liangguang).txt:14876` — `GXC_YUE_medium_effect = yes`
- [GXC.midgame.605](GXC_events_midgame.md#gxcmidgame605) · `events/GXC events (Liangguang).txt:14936` — `GXC_YUE_medium_effect = yes`
- [GXC.midgame.607](GXC_events_midgame.md#gxcmidgame607) · `events/GXC events (Liangguang).txt:14989` — `GXC_YUE_medium_effect = yes`
- [GXC.midgame.623](GXC_events_midgame.md#gxcmidgame623) · `events/GXC events (Liangguang).txt:15142` — `GXC_YUE_medium_effect = yes`
- [GXC.midgame.629](GXC_events_midgame.md#gxcmidgame629) · `events/GXC events (Liangguang).txt:15340` — `GXC_YUE_medium_effect = yes`
- [GXC.midgame.645](GXC_events_midgame.md#gxcmidgame645) · `events/GXC events (Liangguang).txt:15571` — `GXC_YUE_medium_effect = yes`
- [GXC.lategame.003](GXC_events_lategame.md#gxclategame003) · `events/GXC events (Liangguang).txt:16917` — `GXC_YUE_medium_effect = yes`
- [GXC.lategame.602](GXC_events_lategame.md#gxclategame602) · `events/GXC events (Liangguang).txt:20681` — `GXC_YUE_medium_effect = yes`
- [GXC.lategame.604](GXC_events_lategame.md#gxclategame604) · `events/GXC events (Liangguang).txt:20769` — `GXC_YUE_medium_effect = yes`
- external · `common/characters/SZC characters.txt:551` — `GXC_YUE_medium_effect = yes`
- external · `common/characters/LEP characters.txt:1032` — `GXC_YUE_medium_effect = yes`
- external · `common/characters/YUN characters.txt:2276` — `GXC_YUE_medium_effect = yes`
- [GXC_reward_the_armys_loyalty_decision](GXC_decisions.md#gxc_reward_the_armys_loyalty_decision) · `common/decisions/GXC decisions (Liangguang).txt:1331` — `GXC_YUE_medium_effect = yes`
- Remaining 3 in `references.jsonl`.

**Outgoing indexed references:** [GXC_YUE_mechanic_effect](GXC_effects.md#gxc_yue_mechanic_effect)

**Original script (complete definition)**

```text
GXC_YUE_medium_effect = {
	if = {
		limit = {
			has_government = paternal_autocrat
			has_country_leader = { character = GXC_ye_ju } #Ye Ju can be auth dem so need both checks
		}
		add_popularity = {
			ideology = paternal_autocrat
			popularity = constant:party_pop.gain.medium
		}
	}
	else = {
		add_popularity = {
			ideology = authoritarian_democrat
			popularity = constant:party_pop.gain.medium
		}
	}
	GXC_YUE_mechanic_effect = yes
}
```


---

<a id="gxc_yue_large_effect"></a>
## GXC_YUE_large_effect — `GXC_YUE_large_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1756–1774`

**Incoming references (17)**

- [GXC.earlygame.001](GXC_events_earlygame.md#gxcearlygame001) · `events/GXC events (Liangguang).txt:2465` — `GXC_YUE_large_effect = yes`
- [GXC.earlygame.031](GXC_events_earlygame.md#gxcearlygame031) · `events/GXC events (Liangguang).txt:3075` — `GXC_YUE_large_effect = yes`
- [GXC.earlygame.106](GXC_events_earlygame.md#gxcearlygame106) · `events/GXC events (Liangguang).txt:4340` — `GXC_YUE_large_effect = yes`
- [GXC.earlygame.701](GXC_events_earlygame.md#gxcearlygame701) · `events/GXC events (Liangguang).txt:7723` — `GXC_YUE_large_effect = yes`
- [GXC.earlygame.702](GXC_events_earlygame.md#gxcearlygame702) · `events/GXC events (Liangguang).txt:7784` — `GXC_YUE_large_effect = yes`
- [GXC.midgame.620](GXC_events_midgame.md#gxcmidgame620) · `events/GXC events (Liangguang).txt:15013` — `GXC_YUE_large_effect = yes`
- [GXC.midgame.621](GXC_events_midgame.md#gxcmidgame621) · `events/GXC events (Liangguang).txt:15062` — `GXC_YUE_large_effect = yes`
- [GXC.midgame.625](GXC_events_midgame.md#gxcmidgame625) · `events/GXC events (Liangguang).txt:15215` — `GXC_YUE_large_effect = yes`
- [GXC.midgame.626](GXC_events_midgame.md#gxcmidgame626) · `events/GXC events (Liangguang).txt:15245` — `GXC_YUE_large_effect = yes`
- [GXC.midgame.627](GXC_events_midgame.md#gxcmidgame627) · `events/GXC events (Liangguang).txt:15281` — `GXC_YUE_large_effect = yes`
- [GXC.midgame.647](GXC_events_midgame.md#gxcmidgame647) · `events/GXC events (Liangguang).txt:15651` — `GXC_YUE_large_effect = yes`
- [GXC.lategame.603](GXC_events_lategame.md#gxclategame603) · `events/GXC events (Liangguang).txt:20720` — `GXC_YUE_large_effect = yes`
- [GXC.lategame.605](GXC_events_lategame.md#gxclategame605) · `events/GXC events (Liangguang).txt:20880` — `GXC_YUE_large_effect = yes`
- [GXC.lategame.740](GXC_events_lategame.md#gxclategame740) · `events/GXC events (Liangguang).txt:22031` — `GXC_YUE_large_effect = yes`
- external · `common/characters/GXC characters.txt:2201` — `hidden_effect = { GXC_YUE_large_effect = yes }`
- [GXC_a_strong_hand_in_uneasy_times](GXC_focus_later.md#gxc_a_strong_hand_in_uneasy_times) · `common/national_focus/GXC focus (Liangguang).txt:11128` — `GXC_YUE_large_effect = yes`
- [GXC_protecting_regional_autonomy](GXC_focus_later.md#gxc_protecting_regional_autonomy) · `common/national_focus/GXC focus (Liangguang).txt:11187` — `GXC_YUE_large_effect = yes`

**Outgoing indexed references:** [GXC_YUE_mechanic_effect](GXC_effects.md#gxc_yue_mechanic_effect)

**Original script (complete definition)**

```text
GXC_YUE_large_effect = {
	if = {
		limit = {
			has_government = paternal_autocrat
			has_country_leader = { character = GXC_ye_ju } #Ye Ju can be auth dem so need both checks
		}
		add_popularity = {
			ideology = paternal_autocrat
			popularity = constant:party_pop.gain.large
		}
	}
	else = {
		add_popularity = {
			ideology = authoritarian_democrat
			popularity = constant:party_pop.gain.large
		}
	}
	GXC_YUE_mechanic_effect = yes
}
```


---

<a id="gxc_yue_mega_effect"></a>
## GXC_YUE_mega_effect — `GXC_YUE_mega_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1775–1793`

**Incoming references (1)**

- [GXC_the_second_return_to_canton](GXC_focus_politics.md#gxc_the_second_return_to_canton) · `common/national_focus/GXC focus (Liangguang).txt:5085` — `GXC_YUE_mega_effect = yes`

**Outgoing indexed references:** [GXC_YUE_mechanic_effect](GXC_effects.md#gxc_yue_mechanic_effect)

**Original script (complete definition)**

```text
GXC_YUE_mega_effect = {
	if = {
		limit = {
			has_government = paternal_autocrat
			has_country_leader = { character = GXC_ye_ju } #Ye Ju can be auth dem so need both checks
		}
		add_popularity = {
			ideology = paternal_autocrat
			popularity = constant:party_pop.gain.mega
		}
	}
	else = {
		add_popularity = {
			ideology = authoritarian_democrat
			popularity = constant:party_pop.gain.mega
		}
	}
	GXC_YUE_mechanic_effect = yes
}
```


---

<a id="gxc_yue_giga_effect"></a>
## GXC_YUE_giga_effect — `GXC_YUE_giga_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1794–1812`

**Incoming references (0)**


**Outgoing indexed references:** [GXC_YUE_mechanic_effect](GXC_effects.md#gxc_yue_mechanic_effect)

**Original script (complete definition)**

```text
GXC_YUE_giga_effect = {
	if = {
		limit = {
			has_government = paternal_autocrat
			has_country_leader = { character = GXC_ye_ju } #Ye Ju can be auth dem so need both checks
		}
		add_popularity = {
			ideology = paternal_autocrat
			popularity = constant:party_pop.gain.giga
		}
	}
	else = {
		add_popularity = {
			ideology = authoritarian_democrat
			popularity = constant:party_pop.gain.giga
		}
	}
	GXC_YUE_mechanic_effect = yes
}
```


---

<a id="gxc_saf_mechanic_effect"></a>
## GXC_SAF_mechanic_effect — `GXC_SAF_mechanic_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1815–1858`

**Incoming references (5)**

- [GXC_SAF_small_effect](GXC_effects.md#gxc_saf_small_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1865` — `GXC_SAF_mechanic_effect = yes`
- [GXC_SAF_medium_effect](GXC_effects.md#gxc_saf_medium_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1872` — `GXC_SAF_mechanic_effect = yes`
- [GXC_SAF_large_effect](GXC_effects.md#gxc_saf_large_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1879` — `GXC_SAF_mechanic_effect = yes`
- [GXC_SAF_mega_effect](GXC_effects.md#gxc_saf_mega_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1886` — `GXC_SAF_mechanic_effect = yes`
- [GXC_SAF_giga_effect](GXC_effects.md#gxc_saf_giga_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1893` — `GXC_SAF_mechanic_effect = yes`

**Outgoing indexed references:** [GXC.midgame.650](GXC_events_midgame.md#gxcmidgame650), [GXC.midgame.651](GXC_events_midgame.md#gxcmidgame651), [GXC.midgame.838](GXC_events_midgame.md#gxcmidgame838), [GXC.midgame.839](GXC_events_midgame.md#gxcmidgame839), [GXC_SAF_level_one_trigger](GXC_triggers.md#gxc_saf_level_one_trigger), [GXC_SAF_level_two_trigger](GXC_triggers.md#gxc_saf_level_two_trigger), [GXC_is_phase_3_trigger](GXC_triggers.md#gxc_is_phase_3_trigger), [GXC_is_phase_4_trigger](GXC_triggers.md#gxc_is_phase_4_trigger), [GXC_is_phase_5_trigger](GXC_triggers.md#gxc_is_phase_5_trigger)

**Original script (complete definition)**

```text
GXC_SAF_mechanic_effect = {
	if = {
		limit = {
			OR = {
				GXC_is_phase_3_trigger = yes
				GXC_is_phase_4_trigger = yes
				GXC_is_phase_5_trigger = yes
			}
		}
		if = {
			limit = { china_is_aligned_with_federalists = yes }
			if = {
				limit = {
					NOT = { has_country_flag = GXC_SAF_event_one_flag }
					GXC_SAF_level_one_trigger = yes
				}
				hidden_effect = { country_event = { id = GXC.midgame.650 days = 3 } } #Deng Benyin, a Progressive Warlord?
			}
			else_if = {
				limit = {
					NOT = { has_country_flag = GXC_SAF_event_two_flag }
					GXC_SAF_level_two_trigger = yes
				}
				hidden_effect = { country_event = { id = GXC.midgame.651 days = 3 } } #The Petty Warlords of Liangguang
			}
		}
		else = {
			if = {
				limit = {
					NOT = { has_country_flag = GXC_SAF_event_one_flag }
					GXC_SAF_level_one_trigger = yes
				}
				hidden_effect = { country_event = { id = GXC.midgame.838 days = 3 } } #From a Bandit to a Warlord
			}
			else_if = {
				limit = {
					NOT = { has_country_flag = GXC_SAF_event_two_flag }
					GXC_SAF_level_two_trigger = yes
				}
				hidden_effect = { country_event = { id = GXC.midgame.839 days = 3 } } #Zhu Jiahua, the Grey Eminence
			}
		}
	}
}
```


---

<a id="gxc_saf_small_effect"></a>
## GXC_SAF_small_effect — `GXC_SAF_small_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1860–1866`

**Incoming references (22)**

- [GXC.earlygame.002](GXC_events_earlygame.md#gxcearlygame002) · `events/GXC events (Liangguang).txt:2487` — `GXC_SAF_small_effect = yes`
- [GXC.earlygame.002](GXC_events_earlygame.md#gxcearlygame002) · `events/GXC events (Liangguang).txt:2491` — `GXC_SAF_small_effect = yes`
- [GXC.earlygame.203](GXC_events_earlygame.md#gxcearlygame203) · `events/GXC events (Liangguang).txt:4966` — `GXC_SAF_small_effect = yes`
- [GXC.earlygame.224](GXC_events_earlygame.md#gxcearlygame224) · `events/GXC events (Liangguang).txt:5366` — `GXC_SAF_small_effect = yes`
- [GXC.earlygame.241](GXC_events_earlygame.md#gxcearlygame241) · `events/GXC events (Liangguang).txt:5412` — `GXC_SAF_small_effect = yes`
- [GXC.earlygame.602](GXC_events_earlygame.md#gxcearlygame602) · `events/GXC events (Liangguang).txt:7654` — `GXC_SAF_small_effect = yes`
- [GXC.earlygame.703](GXC_events_earlygame.md#gxcearlygame703) · `events/GXC events (Liangguang).txt:7818` — `GXC_SAF_small_effect = yes`
- [GXC.earlygame.706](GXC_events_earlygame.md#gxcearlygame706) · `events/GXC events (Liangguang).txt:7900` — `GXC_SAF_small_effect = yes`
- [GXC.midgame.600](GXC_events_midgame.md#gxcmidgame600) · `events/GXC events (Liangguang).txt:14764` — `GXC_SAF_small_effect = yes`
- [GXC.midgame.602](GXC_events_midgame.md#gxcmidgame602) · `events/GXC events (Liangguang).txt:14835` — `GXC_SAF_small_effect = yes`
- [GXC.midgame.622](GXC_events_midgame.md#gxcmidgame622) · `events/GXC events (Liangguang).txt:15105` — `GXC_SAF_small_effect = yes`
- [GXC.midgame.833](GXC_events_midgame.md#gxcmidgame833) · `events/GXC events (Liangguang).txt:16394` — `GXC_SAF_small_effect = yes`
- external · `common/characters/YUN characters.txt:3069` — `GXC_SAF_small_effect = yes`
- external · `common/characters/YUN characters.txt:3180` — `GXC_SAF_small_effect = yes`
- external · `common/characters/YUN characters.txt:3373` — `GXC_SAF_small_effect = yes`
- external · `common/characters/YUN characters.txt:3430` — `GXC_SAF_small_effect = yes`
- external · `common/characters/GXC characters.txt:3285` — `hidden_effect = { GXC_SAF_small_effect = yes }`
- external · `common/characters/HNN characters.txt:869` — `GXC_SAF_small_effect = yes`
- external · `common/characters/HNN characters.txt:913` — `GXC_SAF_small_effect = yes`
- [GXC_freedom_of_thought_and_inclusiveness](GXC_focus_later.md#gxc_freedom_of_thought_and_inclusiveness) · `common/national_focus/GXC focus (Liangguang).txt:14409` — `GXC_SAF_small_effect = yes`
- [GXC_reconcile_with_beiyang](GXC_focus_later.md#gxc_reconcile_with_beiyang) · `common/national_focus/GXC focus (Liangguang).txt:14928` — `GXC_SAF_small_effect = yes`
- [GXC_reconstituting_the_confucian_order](GXC_focus_later.md#gxc_reconstituting_the_confucian_order) · `common/national_focus/GXC focus (Liangguang).txt:15345` — `GXC_SAF_small_effect = yes`

**Outgoing indexed references:** [GXC_SAF_mechanic_effect](GXC_effects.md#gxc_saf_mechanic_effect)

**Original script (complete definition)**

```text
GXC_SAF_small_effect = {
	add_popularity = {
		ideology = paternal_autocrat
		popularity = constant:party_pop.gain.small
	}
	GXC_SAF_mechanic_effect = yes
}
```


---

<a id="gxc_saf_medium_effect"></a>
## GXC_SAF_medium_effect — `GXC_SAF_medium_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1867–1873`

**Incoming references (50)**

- [UPC.digestionevents.004](UPC_events_digestionevents.md#upcdigestionevents004) · `events/UPC events (Federalist China).txt:876` — `GXC_SAF_medium_effect = yes`
- [UPC.digestionevents.004](UPC_events_digestionevents.md#upcdigestionevents004) · `events/UPC events (Federalist China).txt:896` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.041](GXC_events_earlygame.md#gxcearlygame041) · `events/GXC events (Liangguang).txt:3217` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.042](GXC_events_earlygame.md#gxcearlygame042) · `events/GXC events (Liangguang).txt:3366` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.042](GXC_events_earlygame.md#gxcearlygame042) · `events/GXC events (Liangguang).txt:3411` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.043](GXC_events_earlygame.md#gxcearlygame043) · `events/GXC events (Liangguang).txt:3449` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.043](GXC_events_earlygame.md#gxcearlygame043) · `events/GXC events (Liangguang).txt:3452` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.044](GXC_events_earlygame.md#gxcearlygame044) · `events/GXC events (Liangguang).txt:3584` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.044](GXC_events_earlygame.md#gxcearlygame044) · `events/GXC events (Liangguang).txt:3587` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.111](GXC_events_earlygame.md#gxcearlygame111) · `events/GXC events (Liangguang).txt:4379` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.117](GXC_events_earlygame.md#gxcearlygame117) · `events/GXC events (Liangguang).txt:4566` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.200](GXC_events_earlygame.md#gxcearlygame200) · `events/GXC events (Liangguang).txt:4713` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.202](GXC_events_earlygame.md#gxcearlygame202) · `events/GXC events (Liangguang).txt:4926` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.203](GXC_events_earlygame.md#gxcearlygame203) · `events/GXC events (Liangguang).txt:4970` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.221](GXC_events_earlygame.md#gxcearlygame221) · `events/GXC events (Liangguang).txt:5114` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.222](GXC_events_earlygame.md#gxcearlygame222) · `events/GXC events (Liangguang).txt:5199` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.224](GXC_events_earlygame.md#gxcearlygame224) · `events/GXC events (Liangguang).txt:5361` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.242](GXC_events_earlygame.md#gxcearlygame242) · `events/GXC events (Liangguang).txt:5525` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.702](GXC_events_earlygame.md#gxcearlygame702) · `events/GXC events (Liangguang).txt:7767` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.703](GXC_events_earlygame.md#gxcearlygame703) · `events/GXC events (Liangguang).txt:7803` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.704](GXC_events_earlygame.md#gxcearlygame704) · `events/GXC events (Liangguang).txt:7843` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.705](GXC_events_earlygame.md#gxcearlygame705) · `events/GXC events (Liangguang).txt:7867` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.803](GXC_events_earlygame.md#gxcearlygame803) · `events/GXC events (Liangguang).txt:8135` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.832](GXC_events_earlygame.md#gxcearlygame832) · `events/GXC events (Liangguang).txt:8410` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.861](GXC_events_earlygame.md#gxcearlygame861) · `events/GXC events (Liangguang).txt:8657` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.862](GXC_events_earlygame.md#gxcearlygame862) · `events/GXC events (Liangguang).txt:8696` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.863](GXC_events_earlygame.md#gxcearlygame863) · `events/GXC events (Liangguang).txt:8739` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.864](GXC_events_earlygame.md#gxcearlygame864) · `events/GXC events (Liangguang).txt:8778` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.865](GXC_events_earlygame.md#gxcearlygame865) · `events/GXC events (Liangguang).txt:8814` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.900](GXC_events_earlygame.md#gxcearlygame900) · `events/GXC events (Liangguang).txt:9118` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.902](GXC_events_earlygame.md#gxcearlygame902) · `events/GXC events (Liangguang).txt:9303` — `GXC_SAF_medium_effect = yes`
- [GXC.earlygame.909](GXC_events_earlygame.md#gxcearlygame909) · `events/GXC events (Liangguang).txt:9745` — `GXC_SAF_medium_effect = yes`
- [GXC.midgame.605](GXC_events_midgame.md#gxcmidgame605) · `events/GXC events (Liangguang).txt:14937` — `GXC_SAF_medium_effect = yes`
- [GXC.midgame.624](GXC_events_midgame.md#gxcmidgame624) · `events/GXC events (Liangguang).txt:15177` — `GXC_SAF_medium_effect = yes`
- [GXC.midgame.800](GXC_events_midgame.md#gxcmidgame800) · `events/GXC events (Liangguang).txt:16107` — `GXC_SAF_medium_effect = yes`
- Remaining 15 in `references.jsonl`.

**Outgoing indexed references:** [GXC_SAF_mechanic_effect](GXC_effects.md#gxc_saf_mechanic_effect)

**Original script (complete definition)**

```text
GXC_SAF_medium_effect = {
	add_popularity = {
		ideology = paternal_autocrat
		popularity = constant:party_pop.gain.medium
	}
	GXC_SAF_mechanic_effect = yes
}
```


---

<a id="gxc_saf_large_effect"></a>
## GXC_SAF_large_effect — `GXC_SAF_large_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1874–1880`

**Incoming references (43)**

- [UPC.digestionevents.001](UPC_events_digestionevents.md#upcdigestionevents001) · `events/UPC events (Federalist China).txt:634` — `GXC_SAF_large_effect = yes`
- [UPC.digestionevents.003](UPC_events_digestionevents.md#upcdigestionevents003) · `events/UPC events (Federalist China).txt:835` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.001](GXC_events_earlygame.md#gxcearlygame001) · `events/GXC events (Liangguang).txt:2436` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.003](GXC_events_earlygame.md#gxcearlygame003) · `events/GXC events (Liangguang).txt:2573` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) · `events/GXC events (Liangguang).txt:2695` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.012](GXC_events_earlygame.md#gxcearlygame012) · `events/GXC events (Liangguang).txt:2787` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.021](GXC_events_earlygame.md#gxcearlygame021) · `events/GXC events (Liangguang).txt:2873` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.021](GXC_events_earlygame.md#gxcearlygame021) · `events/GXC events (Liangguang).txt:2876` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.116](GXC_events_earlygame.md#gxcearlygame116) · `events/GXC events (Liangguang).txt:4495` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.121](GXC_events_earlygame.md#gxcearlygame121) · `events/GXC events (Liangguang).txt:4603` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.122](GXC_events_earlygame.md#gxcearlygame122) · `events/GXC events (Liangguang).txt:4646` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.200](GXC_events_earlygame.md#gxcearlygame200) · `events/GXC events (Liangguang).txt:4710` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.241](GXC_events_earlygame.md#gxcearlygame241) · `events/GXC events (Liangguang).txt:5418` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.603](GXC_events_earlygame.md#gxcearlygame603) · `events/GXC events (Liangguang).txt:7676` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.702](GXC_events_earlygame.md#gxcearlygame702) · `events/GXC events (Liangguang).txt:7775` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.704](GXC_events_earlygame.md#gxcearlygame704) · `events/GXC events (Liangguang).txt:7835` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.704](GXC_events_earlygame.md#gxcearlygame704) · `events/GXC events (Liangguang).txt:7850` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.802](GXC_events_earlygame.md#gxcearlygame802) · `events/GXC events (Liangguang).txt:8085` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.804](GXC_events_earlygame.md#gxcearlygame804) · `events/GXC events (Liangguang).txt:8224` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.805](GXC_events_earlygame.md#gxcearlygame805) · `events/GXC events (Liangguang).txt:8300` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.831](GXC_events_earlygame.md#gxcearlygame831) · `events/GXC events (Liangguang).txt:8355` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.833](GXC_events_earlygame.md#gxcearlygame833) · `events/GXC events (Liangguang).txt:8521` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.901](GXC_events_earlygame.md#gxcearlygame901) · `events/GXC events (Liangguang).txt:9181` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.901](GXC_events_earlygame.md#gxcearlygame901) · `events/GXC events (Liangguang).txt:9206` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.903](GXC_events_earlygame.md#gxcearlygame903) · `events/GXC events (Liangguang).txt:9373` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.904](GXC_events_earlygame.md#gxcearlygame904) · `events/GXC events (Liangguang).txt:9439` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.907](GXC_events_earlygame.md#gxcearlygame907) · `events/GXC events (Liangguang).txt:9624` — `GXC_SAF_large_effect = yes`
- [GXC.earlygame.908](GXC_events_earlygame.md#gxcearlygame908) · `events/GXC events (Liangguang).txt:9687` — `GXC_SAF_large_effect = yes`
- [GXC.midgame.606](GXC_events_midgame.md#gxcmidgame606) · `events/GXC events (Liangguang).txt:14963` — `GXC_SAF_large_effect = yes`
- [GXC.midgame.803](GXC_events_midgame.md#gxcmidgame803) · `events/GXC events (Liangguang).txt:16189` — `GXC_SAF_large_effect = yes`
- [GXC.midgame.805](GXC_events_midgame.md#gxcmidgame805) · `events/GXC events (Liangguang).txt:16256` — `GXC_SAF_large_effect = yes`
- [GXC.midgame.838](GXC_events_midgame.md#gxcmidgame838) · `events/GXC events (Liangguang).txt:16583` — `GXC_SAF_large_effect = yes`
- [GXC.lategame.801](GXC_events_lategame.md#gxclategame801) · `events/GXC events (Liangguang).txt:22096` — `GXC_SAF_large_effect = yes`
- [GXC.lategame.803](GXC_events_lategame.md#gxclategame803) · `events/GXC events (Liangguang).txt:22169` — `GXC_SAF_large_effect = yes`
- external · `common/characters/GXC characters.txt:3172` — `hidden_effect = { GXC_SAF_large_effect = yes }`
- Remaining 8 in `references.jsonl`.

**Outgoing indexed references:** [GXC_SAF_mechanic_effect](GXC_effects.md#gxc_saf_mechanic_effect)

**Original script (complete definition)**

```text
GXC_SAF_large_effect = {
	add_popularity = {
		ideology = paternal_autocrat
		popularity = constant:party_pop.gain.large
	}
	GXC_SAF_mechanic_effect = yes
}
```


---

<a id="gxc_saf_mega_effect"></a>
## GXC_SAF_mega_effect — `GXC_SAF_mega_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1881–1887`

**Incoming references (5)**

- [GXC.earlygame.701](GXC_events_earlygame.md#gxcearlygame701) · `events/GXC events (Liangguang).txt:7729` — `GXC_SAF_mega_effect = yes`
- [GXC.earlygame.901](GXC_events_earlygame.md#gxcearlygame901) · `events/GXC events (Liangguang).txt:9164` — `GXC_SAF_mega_effect = yes`
- [GXC.earlygame.905](GXC_events_earlygame.md#gxcearlygame905) · `events/GXC events (Liangguang).txt:9508` — `GXC_SAF_mega_effect = yes`
- [GXC.midgame.839](GXC_events_midgame.md#gxcmidgame839) · `events/GXC events (Liangguang).txt:16612` — `GXC_SAF_mega_effect = yes`
- [GXC.midgame.860](GXC_events_midgame.md#gxcmidgame860) · `events/GXC events (Liangguang).txt:16702` — `GXC_SAF_mega_effect = yes`

**Outgoing indexed references:** [GXC_SAF_mechanic_effect](GXC_effects.md#gxc_saf_mechanic_effect)

**Original script (complete definition)**

```text
GXC_SAF_mega_effect = {
	add_popularity = {
		ideology = paternal_autocrat
		popularity = constant:party_pop.gain.mega
	}
	GXC_SAF_mechanic_effect = yes
}
```


---

<a id="gxc_saf_giga_effect"></a>
## GXC_SAF_giga_effect — `GXC_SAF_giga_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1888–1894`

**Incoming references (0)**


**Outgoing indexed references:** [GXC_SAF_mechanic_effect](GXC_effects.md#gxc_saf_mechanic_effect)

**Original script (complete definition)**

```text
GXC_SAF_giga_effect = {
	add_popularity = {
		ideology = paternal_autocrat
		popularity = constant:party_pop.gain.giga
	}
	GXC_SAF_mechanic_effect = yes
}
```


---

<a id="gxc_ygf_mechanic_effect"></a>
## GXC_YGF_mechanic_effect — `GXC_YGF_mechanic_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1897–1921`

**Incoming references (5)**

- [GXC_YGF_small_effect](GXC_effects.md#gxc_ygf_small_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1940` — `GXC_YGF_mechanic_effect = yes`
- [GXC_YGF_medium_effect](GXC_effects.md#gxc_ygf_medium_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1959` — `GXC_YGF_mechanic_effect = yes`
- [GXC_YGF_large_effect](GXC_effects.md#gxc_ygf_large_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1978` — `GXC_YGF_mechanic_effect = yes`
- [GXC_YGF_mega_effect](GXC_effects.md#gxc_ygf_mega_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:1997` — `GXC_YGF_mechanic_effect = yes`
- [GXC_YGF_giga_effect](GXC_effects.md#gxc_ygf_giga_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:2016` — `GXC_YGF_mechanic_effect = yes`

**Outgoing indexed references:** [GXC.midgame.836](GXC_events_midgame.md#gxcmidgame836), [GXC.midgame.837](GXC_events_midgame.md#gxcmidgame837), [GXC_YGF_level_one_trigger](GXC_triggers.md#gxc_ygf_level_one_trigger), [GXC_YGF_level_two_trigger](GXC_triggers.md#gxc_ygf_level_two_trigger), [GXC_is_phase_3_trigger](GXC_triggers.md#gxc_is_phase_3_trigger), [GXC_is_phase_4_trigger](GXC_triggers.md#gxc_is_phase_4_trigger), [GXC_is_phase_5_trigger](GXC_triggers.md#gxc_is_phase_5_trigger)

**Original script (complete definition)**

```text
GXC_YGF_mechanic_effect = {
	if = {
		limit = {
			OR = {
				GXC_is_phase_3_trigger = yes
				GXC_is_phase_4_trigger = yes
				GXC_is_phase_5_trigger = yes
			}
		}
		if = {
			limit = {
				NOT = { has_country_flag = GXC_YGF_event_one_flag }
				GXC_YGF_level_one_trigger = yes
			}
			hidden_effect = { country_event = { id = GXC.midgame.836 days = 3 } } #The Young Marshal of the South
		}
		else_if = {
			limit = {
				NOT = { has_country_flag = GXC_YGF_event_two_flag }
				GXC_YGF_level_two_trigger = yes
			}
			hidden_effect = { country_event = { id = GXC.midgame.837 days = 3 } } #Marshal Lu and the Triumvirs
		}
	}
}
```


---

<a id="gxc_ygf_small_effect"></a>
## GXC_YGF_small_effect — `GXC_YGF_small_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1923–1941`

**Incoming references (12)**

- [GXC.earlygame.003](GXC_events_earlygame.md#gxcearlygame003) · `events/GXC events (Liangguang).txt:2574` — `GXC_YGF_small_effect = yes`
- [GXC.earlygame.042](GXC_events_earlygame.md#gxcearlygame042) · `events/GXC events (Liangguang).txt:3412` — `GXC_YGF_small_effect = yes`
- [GXC.earlygame.202](GXC_events_earlygame.md#gxcearlygame202) · `events/GXC events (Liangguang).txt:4895` — `GXC_YGF_small_effect = yes`
- [GXC.earlygame.224](GXC_events_earlygame.md#gxcearlygame224) · `events/GXC events (Liangguang).txt:5367` — `GXC_YGF_small_effect = yes`
- [GXC.midgame.832](GXC_events_midgame.md#gxcmidgame832) · `events/GXC events (Liangguang).txt:16365` — `GXC_YGF_small_effect = yes`
- [GXC.midgame.833](GXC_events_midgame.md#gxcmidgame833) · `events/GXC events (Liangguang).txt:16393` — `GXC_YGF_small_effect = yes`
- external · `common/characters/GXC characters.txt:3069` — `hidden_effect = { GXC_YGF_small_effect = yes }`
- [GXC_blending_confucianism_and_progress](GXC_focus_politics.md#gxc_blending_confucianism_and_progress) · `common/national_focus/GXC focus (Liangguang).txt:4801` — `GXC_YGF_small_effect = yes`
- [GXC_freedom_of_thought_and_inclusiveness](GXC_focus_later.md#gxc_freedom_of_thought_and_inclusiveness) · `common/national_focus/GXC focus (Liangguang).txt:14408` — `GXC_YGF_small_effect = yes`
- [GXC_cooperate_with_southern_intelligentsia](GXC_focus_later.md#gxc_cooperate_with_southern_intelligentsia) · `common/national_focus/GXC focus (Liangguang).txt:15037` — `GXC_YGF_small_effect = yes`
- [GXC_cooperate_with_southern_intelligentsia](GXC_focus_later.md#gxc_cooperate_with_southern_intelligentsia) · `common/national_focus/GXC focus (Liangguang).txt:15045` — `GXC_YGF_small_effect = yes`
- [GXC_reconstituting_the_confucian_order](GXC_focus_later.md#gxc_reconstituting_the_confucian_order) · `common/national_focus/GXC focus (Liangguang).txt:15344` — `GXC_YGF_small_effect = yes`

**Outgoing indexed references:** [GXC_YGF_mechanic_effect](GXC_effects.md#gxc_ygf_mechanic_effect), [GXC_a_young_face_for_an_ancient_civilisation](GXC_focus_later.md#gxc_a_young_face_for_an_ancient_civilisation)

**Original script (complete definition)**

```text
GXC_YGF_small_effect = {
	if = {
		limit = {
			has_completed_focus = GXC_a_young_face_for_an_ancient_civilisation
			GXC_ma_ji = { is_second_in_command = yes }
		}
		add_popularity = {
			ideology = paternal_autocrat
			popularity = constant:party_pop.gain.small
		}
	}
	else = {
		add_popularity = {
			ideology = authoritarian_democrat
			popularity = constant:party_pop.gain.small
		}
	}
	GXC_YGF_mechanic_effect = yes
}
```


---

<a id="gxc_ygf_medium_effect"></a>
## GXC_YGF_medium_effect — `GXC_YGF_medium_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1942–1960`

**Incoming references (25)**

- [GXC.earlygame.116](GXC_events_earlygame.md#gxcearlygame116) · `events/GXC events (Liangguang).txt:4510` — `GXC_YGF_medium_effect = yes`
- [GXC.earlygame.117](GXC_events_earlygame.md#gxcearlygame117) · `events/GXC events (Liangguang).txt:4542` — `GXC_YGF_medium_effect = yes`
- [GXC.earlygame.121](GXC_events_earlygame.md#gxcearlygame121) · `events/GXC events (Liangguang).txt:4619` — `GXC_YGF_medium_effect = yes`
- [GXC.earlygame.122](GXC_events_earlygame.md#gxcearlygame122) · `events/GXC events (Liangguang).txt:4670` — `GXC_YGF_medium_effect = yes`
- [GXC.earlygame.200](GXC_events_earlygame.md#gxcearlygame200) · `events/GXC events (Liangguang).txt:4752` — `GXC_YGF_medium_effect = yes`
- [GXC.earlygame.221](GXC_events_earlygame.md#gxcearlygame221) · `events/GXC events (Liangguang).txt:5081` — `GXC_YGF_medium_effect = yes`
- [GXC.earlygame.222](GXC_events_earlygame.md#gxcearlygame222) · `events/GXC events (Liangguang).txt:5167` — `GXC_YGF_medium_effect = yes`
- [GXC.earlygame.242](GXC_events_earlygame.md#gxcearlygame242) · `events/GXC events (Liangguang).txt:5526` — `GXC_YGF_medium_effect = yes`
- [GXC.earlygame.803](GXC_events_earlygame.md#gxcearlygame803) · `events/GXC events (Liangguang).txt:8134` — `GXC_YGF_medium_effect = yes`
- [GXC.earlygame.832](GXC_events_earlygame.md#gxcearlygame832) · `events/GXC events (Liangguang).txt:8438` — `GXC_YGF_medium_effect = yes`
- [GXC.earlygame.900](GXC_events_earlygame.md#gxcearlygame900) · `events/GXC events (Liangguang).txt:9117` — `GXC_YGF_medium_effect = yes`
- [GXC.earlygame.900](GXC_events_earlygame.md#gxcearlygame900) · `events/GXC events (Liangguang).txt:9125` — `GXC_YGF_medium_effect = yes`
- [GXC.earlygame.902](GXC_events_earlygame.md#gxcearlygame902) · `events/GXC events (Liangguang).txt:9302` — `GXC_YGF_medium_effect = yes`
- [GXC.earlygame.909](GXC_events_earlygame.md#gxcearlygame909) · `events/GXC events (Liangguang).txt:9728` — `GXC_YGF_medium_effect = yes`
- [GXC.midgame.804](GXC_events_midgame.md#gxcmidgame804) · `events/GXC events (Liangguang).txt:16221` — `GXC_YGF_medium_effect = yes`
- [GXC.midgame.836](GXC_events_midgame.md#gxcmidgame836) · `events/GXC events (Liangguang).txt:16504` — `GXC_YGF_medium_effect = yes`
- [GXC.lategame.003](GXC_events_lategame.md#gxclategame003) · `events/GXC events (Liangguang).txt:16963` — `GXC_YGF_medium_effect = yes`
- external · `common/characters/GXC characters.txt:2949` — `hidden_effect = { GXC_YGF_medium_effect = yes }`
- external · `common/characters/GXC characters.txt:2991` — `hidden_effect = { GXC_YGF_medium_effect = yes }`
- [GXC_reaffirm_interprovincial_hegemony](GXC_decisions.md#gxc_reaffirm_interprovincial_hegemony) · `common/decisions/GXC decisions (Liangguang).txt:1911` — `GXC_YGF_medium_effect = yes`
- [GXC_heirs_of_lu_rongting](GXC_focus_politics.md#gxc_heirs_of_lu_rongting) · `common/national_focus/GXC focus (Liangguang).txt:4580` — `GXC_YGF_medium_effect = yes`
- [GXC_embracing_constitutionalism](GXC_focus_later.md#gxc_embracing_constitutionalism) · `common/national_focus/GXC focus (Liangguang).txt:14280` — `GXC_YGF_medium_effect = yes`
- [GXC_reconcile_with_beiyang](GXC_focus_later.md#gxc_reconcile_with_beiyang) · `common/national_focus/GXC focus (Liangguang).txt:14926` — `GXC_YGF_medium_effect = yes`
- [GXC_a_legacy_of_heroism_and_chivalry](GXC_focus_later.md#gxc_a_legacy_of_heroism_and_chivalry) · `common/national_focus/GXC focus (Liangguang).txt:14994` — `GXC_YGF_medium_effect = yes`
- [GXC_clearing_house_and_paying_debts](GXC_focus_later.md#gxc_clearing_house_and_paying_debts) · `common/national_focus/GXC focus (Liangguang).txt:15372` — `GXC_YGF_medium_effect = yes`

**Outgoing indexed references:** [GXC_YGF_mechanic_effect](GXC_effects.md#gxc_ygf_mechanic_effect), [GXC_a_young_face_for_an_ancient_civilisation](GXC_focus_later.md#gxc_a_young_face_for_an_ancient_civilisation)

**Original script (complete definition)**

```text
GXC_YGF_medium_effect = {
	if = {
		limit = {
			has_completed_focus = GXC_a_young_face_for_an_ancient_civilisation
			GXC_ma_ji = { is_second_in_command = yes }
		}
		add_popularity = {
			ideology = paternal_autocrat
			popularity = constant:party_pop.gain.medium
		}
	}
	else = {
		add_popularity = {
			ideology = authoritarian_democrat
			popularity = constant:party_pop.gain.medium
		}
	}
	GXC_YGF_mechanic_effect = yes
}
```


---

<a id="gxc_ygf_large_effect"></a>
## GXC_YGF_large_effect — `GXC_YGF_large_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1961–1979`

**Incoming references (29)**

- [GXC.earlygame.002](GXC_events_earlygame.md#gxcearlygame002) · `events/GXC events (Liangguang).txt:2490` — `GXC_YGF_large_effect = yes`
- [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) · `events/GXC events (Liangguang).txt:2649` — `GXC_YGF_large_effect = yes`
- [GXC.earlygame.012](GXC_events_earlygame.md#gxcearlygame012) · `events/GXC events (Liangguang).txt:2826` — `GXC_YGF_large_effect = yes`
- [GXC.earlygame.201](GXC_events_earlygame.md#gxcearlygame201) · `events/GXC events (Liangguang).txt:4833` — `GXC_YGF_large_effect = yes`
- [GXC.earlygame.203](GXC_events_earlygame.md#gxcearlygame203) · `events/GXC events (Liangguang).txt:5011` — `GXC_YGF_large_effect = yes`
- [GXC.earlygame.223](GXC_events_earlygame.md#gxcearlygame223) · `events/GXC events (Liangguang).txt:5275` — `GXC_YGF_large_effect = yes`
- [GXC.earlygame.802](GXC_events_earlygame.md#gxcearlygame802) · `events/GXC events (Liangguang).txt:8111` — `GXC_YGF_large_effect = yes`
- [GXC.earlygame.805](GXC_events_earlygame.md#gxcearlygame805) · `events/GXC events (Liangguang).txt:8299` — `GXC_YGF_large_effect = yes`
- [GXC.earlygame.831](GXC_events_earlygame.md#gxcearlygame831) · `events/GXC events (Liangguang).txt:8340` — `GXC_YGF_large_effect = yes`
- [GXC.earlygame.833](GXC_events_earlygame.md#gxcearlygame833) · `events/GXC events (Liangguang).txt:8497` — `GXC_YGF_large_effect = yes`
- [GXC.earlygame.900](GXC_events_earlygame.md#gxcearlygame900) · `events/GXC events (Liangguang).txt:9109` — `GXC_YGF_large_effect = yes`
- [GXC.earlygame.901](GXC_events_earlygame.md#gxcearlygame901) · `events/GXC events (Liangguang).txt:9180` — `GXC_YGF_large_effect = yes`
- [GXC.earlygame.903](GXC_events_earlygame.md#gxcearlygame903) · `events/GXC events (Liangguang).txt:9399` — `GXC_YGF_large_effect = yes`
- [GXC.earlygame.905](GXC_events_earlygame.md#gxcearlygame905) · `events/GXC events (Liangguang).txt:9493` — `GXC_YGF_large_effect = yes`
- [GXC.earlygame.907](GXC_events_earlygame.md#gxcearlygame907) · `events/GXC events (Liangguang).txt:9623` — `GXC_YGF_large_effect = yes`
- [GXC.earlygame.908](GXC_events_earlygame.md#gxcearlygame908) · `events/GXC events (Liangguang).txt:9671` — `GXC_YGF_large_effect = yes`
- [GXC.midgame.800](GXC_events_midgame.md#gxcmidgame800) · `events/GXC events (Liangguang).txt:16099` — `GXC_YGF_large_effect = yes`
- [GXC.midgame.802](GXC_events_midgame.md#gxcmidgame802) · `events/GXC events (Liangguang).txt:16171` — `GXC_YGF_large_effect = yes`
- [GXC.midgame.805](GXC_events_midgame.md#gxcmidgame805) · `events/GXC events (Liangguang).txt:16255` — `GXC_YGF_large_effect = yes`
- [GXC.midgame.837](GXC_events_midgame.md#gxcmidgame837) · `events/GXC events (Liangguang).txt:16547` — `GXC_YGF_large_effect = yes`
- [GXC.midgame.860](GXC_events_midgame.md#gxcmidgame860) · `events/GXC events (Liangguang).txt:16686` — `GXC = { GXC_YGF_large_effect = yes }`
- [GXC.lategame.801](GXC_events_lategame.md#gxclategame801) · `events/GXC events (Liangguang).txt:22103` — `GXC_YGF_large_effect = yes`
- [GXC.lategame.802](GXC_events_lategame.md#gxclategame802) · `events/GXC events (Liangguang).txt:22136` — `GXC_YGF_large_effect = yes`
- [GXC.lategame.830](GXC_events_lategame.md#gxclategame830) · `events/GXC events (Liangguang).txt:22192` — `GXC_YGF_large_effect = yes`
- [GXC_five_races_of_many_cultures](GXC_focus_politics.md#gxc_five_races_of_many_cultures) · `common/national_focus/GXC focus (Liangguang).txt:4759` — `GXC_YGF_large_effect = yes`
- [GXC_the_south_submits](GXC_focus_politics.md#gxc_the_south_submits) · `common/national_focus/GXC focus (Liangguang).txt:7237` — `GXC_YGF_large_effect = yes`
- [GXC_funding_the_gui_jun_accelerated_school](GXC_focus_politics.md#gxc_funding_the_gui_jun_accelerated_school) · `common/national_focus/GXC focus (Liangguang).txt:7368` — `GXC_YGF_large_effect = yes`
- [GXC_ascension_of_the_young_marshal](GXC_focus_later.md#gxc_ascension_of_the_young_marshal) · `common/national_focus/GXC focus (Liangguang).txt:14873` — `GXC_YGF_large_effect = yes`
- [GXC_cult_of_the_young_marshal](GXC_focus_later.md#gxc_cult_of_the_young_marshal) · `common/national_focus/GXC focus (Liangguang).txt:16640` — `GXC_YGF_large_effect = yes`

**Outgoing indexed references:** [GXC_YGF_mechanic_effect](GXC_effects.md#gxc_ygf_mechanic_effect), [GXC_a_young_face_for_an_ancient_civilisation](GXC_focus_later.md#gxc_a_young_face_for_an_ancient_civilisation)

**Original script (complete definition)**

```text
GXC_YGF_large_effect = {
	if = {
		limit = {
			has_completed_focus = GXC_a_young_face_for_an_ancient_civilisation
			GXC_ma_ji = { is_second_in_command = yes }
		}
		add_popularity = {
			ideology = paternal_autocrat
			popularity = constant:party_pop.gain.large
		}
	}
	else = {
		add_popularity = {
			ideology = authoritarian_democrat
			popularity = constant:party_pop.gain.large
		}
	}
	GXC_YGF_mechanic_effect = yes
}
```


---

<a id="gxc_ygf_mega_effect"></a>
## GXC_YGF_mega_effect — `GXC_YGF_mega_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1980–1998`

**Incoming references (2)**

- [GXC.earlygame.906](GXC_events_earlygame.md#gxcearlygame906) · `events/GXC events (Liangguang).txt:9545` — `GXC_YGF_mega_effect = yes`
- [GXC.lategame.803](GXC_events_lategame.md#gxclategame803) · `events/GXC events (Liangguang).txt:22160` — `GXC_YGF_mega_effect = yes`

**Outgoing indexed references:** [GXC_YGF_mechanic_effect](GXC_effects.md#gxc_ygf_mechanic_effect), [GXC_a_young_face_for_an_ancient_civilisation](GXC_focus_later.md#gxc_a_young_face_for_an_ancient_civilisation)

**Original script (complete definition)**

```text
GXC_YGF_mega_effect = {
	if = {
		limit = {
			has_completed_focus = GXC_a_young_face_for_an_ancient_civilisation
			GXC_ma_ji = { is_second_in_command = yes }
		}
		add_popularity = {
			ideology = paternal_autocrat
			popularity = constant:party_pop.gain.mega
		}
	}
	else = {
		add_popularity = {
			ideology = authoritarian_democrat
			popularity = constant:party_pop.gain.mega
		}
	}
	GXC_YGF_mechanic_effect = yes
}
```


---

<a id="gxc_ygf_giga_effect"></a>
## GXC_YGF_giga_effect — `GXC_YGF_giga_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:1999–2017`

**Incoming references (0)**


**Outgoing indexed references:** [GXC_YGF_mechanic_effect](GXC_effects.md#gxc_ygf_mechanic_effect), [GXC_a_young_face_for_an_ancient_civilisation](GXC_focus_later.md#gxc_a_young_face_for_an_ancient_civilisation)

**Original script (complete definition)**

```text
GXC_YGF_giga_effect = {
	if = {
		limit = {
			has_completed_focus = GXC_a_young_face_for_an_ancient_civilisation
			GXC_ma_ji = { is_second_in_command = yes }
		}
		add_popularity = {
			ideology = paternal_autocrat
			popularity = constant:party_pop.gain.giga
		}
	}
	else = {
		add_popularity = {
			ideology = authoritarian_democrat
			popularity = constant:party_pop.gain.giga
		}
	}
	GXC_YGF_mechanic_effect = yes
}
```


---

<a id="gxc_psc_mechanic_effect"></a>
## GXC_PSC_mechanic_effect — `GXC_PSC_mechanic_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:2020–2048`

**Incoming references (5)**

- [GXC_PSC_small_effect](GXC_effects.md#gxc_psc_small_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:2055` — `GXC_PSC_mechanic_effect = yes`
- [GXC_PSC_medium_effect](GXC_effects.md#gxc_psc_medium_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:2062` — `GXC_PSC_mechanic_effect = yes`
- [GXC_PSC_large_effect](GXC_effects.md#gxc_psc_large_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:2069` — `GXC_PSC_mechanic_effect = yes`
- [GXC_PSC_mega_effect](GXC_effects.md#gxc_psc_mega_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:2076` — `GXC_PSC_mechanic_effect = yes`
- [GXC_PSC_giga_effect](GXC_effects.md#gxc_psc_giga_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:2083` — `GXC_PSC_mechanic_effect = yes`

**Outgoing indexed references:** [GXC.midgame.832](GXC_events_midgame.md#gxcmidgame832), [GXC.midgame.833](GXC_events_midgame.md#gxcmidgame833), [GXC_is_phase_3_trigger](GXC_triggers.md#gxc_is_phase_3_trigger), [GXC_is_phase_4_trigger](GXC_triggers.md#gxc_is_phase_4_trigger), [GXC_is_phase_5_trigger](GXC_triggers.md#gxc_is_phase_5_trigger)

**Original script (complete definition)**

```text
GXC_PSC_mechanic_effect = {
	if = {
		limit = {
			OR = {
				GXC_is_phase_3_trigger = yes
				GXC_is_phase_4_trigger = yes
				GXC_is_phase_5_trigger = yes
			}
		}
		if = {
			limit = {
				NOT = { has_country_flag = GXC_PSC_event_one_flag }
				market_liberal > 0.15
				china_is_aligned_with_federalists = no
				china_is_aligned_with_kmt = no
			}
			hidden_effect = { country_event = { id = GXC.midgame.832 days = 3 } } #\"Rebellious Boy\"; the Guangxi Playboy
		}
		else_if = {
			limit = {
				NOT = { has_country_flag = GXC_PSC_event_two_flag }
				market_liberal > 0.35
				china_is_aligned_with_federalists = no
				china_is_aligned_with_kmt = no
			}
			hidden_effect = { country_event = { id = GXC.midgame.833 days = 3 } } #Western Liberalism in Today's China
		}
	}
}
```


---

<a id="gxc_psc_small_effect"></a>
## GXC_PSC_small_effect — `GXC_PSC_small_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:2050–2056`

**Incoming references (16)**

- [GXC.earlygame.003](GXC_events_earlygame.md#gxcearlygame003) · `events/GXC events (Liangguang).txt:2546` — `GXC_PSC_small_effect = yes`
- [GXC.earlygame.012](GXC_events_earlygame.md#gxcearlygame012) · `events/GXC events (Liangguang).txt:2788` — `GXC_PSC_small_effect = yes`
- [GXC.earlygame.042](GXC_events_earlygame.md#gxcearlygame042) · `events/GXC events (Liangguang).txt:3371` — `GXC_PSC_small_effect = yes`
- [GXC.earlygame.043](GXC_events_earlygame.md#gxcearlygame043) · `events/GXC events (Liangguang).txt:3535` — `GXC_PSC_small_effect = yes`
- [GXC.earlygame.044](GXC_events_earlygame.md#gxcearlygame044) · `events/GXC events (Liangguang).txt:3692` — `GXC_PSC_small_effect = yes`
- [GXC.earlygame.121](GXC_events_earlygame.md#gxcearlygame121) · `events/GXC events (Liangguang).txt:4621` — `GXC_PSC_small_effect = yes`
- [GXC.earlygame.122](GXC_events_earlygame.md#gxcearlygame122) · `events/GXC events (Liangguang).txt:4672` — `GXC_PSC_small_effect = yes`
- [GXC.earlygame.222](GXC_events_earlygame.md#gxcearlygame222) · `events/GXC events (Liangguang).txt:5166` — `GXC_PSC_small_effect = yes`
- [GXC.midgame.833](GXC_events_midgame.md#gxcmidgame833) · `events/GXC events (Liangguang).txt:16386` — `GXC_PSC_small_effect = yes`
- external · `common/characters/GXC characters.txt:3840` — `hidden_effect = { GXC_PSC_small_effect = yes }`
- [GXC_heirs_of_lu_rongting](GXC_focus_politics.md#gxc_heirs_of_lu_rongting) · `common/national_focus/GXC focus (Liangguang).txt:4582` — `GXC_PSC_small_effect = yes`
- [GXC_blending_confucianism_and_progress](GXC_focus_politics.md#gxc_blending_confucianism_and_progress) · `common/national_focus/GXC focus (Liangguang).txt:4802` — `GXC_PSC_small_effect = yes`
- [GXC_star_of_guangdong](GXC_focus_politics.md#gxc_star_of_guangdong) · `common/national_focus/GXC focus (Liangguang).txt:7272` — `GXC_PSC_small_effect = yes`
- [GXC_reconcile_with_beiyang](GXC_focus_later.md#gxc_reconcile_with_beiyang) · `common/national_focus/GXC focus (Liangguang).txt:14927` — `GXC_PSC_small_effect = yes`
- [GXC_reconstituting_the_confucian_order](GXC_focus_later.md#gxc_reconstituting_the_confucian_order) · `common/national_focus/GXC focus (Liangguang).txt:15343` — `GXC_PSC_small_effect = yes`
- [GXC_clearing_house_and_paying_debts](GXC_focus_later.md#gxc_clearing_house_and_paying_debts) · `common/national_focus/GXC focus (Liangguang).txt:15373` — `GXC_PSC_small_effect = yes`

**Outgoing indexed references:** [GXC_PSC_mechanic_effect](GXC_effects.md#gxc_psc_mechanic_effect)

**Original script (complete definition)**

```text
GXC_PSC_small_effect = {
	add_popularity = {
		ideology = market_liberal
		popularity = constant:party_pop.gain.small
	}
	GXC_PSC_mechanic_effect = yes
}
```


---

<a id="gxc_psc_medium_effect"></a>
## GXC_PSC_medium_effect — `GXC_PSC_medium_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:2057–2063`

**Incoming references (21)**

- [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) · `events/GXC events (Liangguang).txt:2739` — `GXC_PSC_medium_effect = yes`
- [GXC.earlygame.041](GXC_events_earlygame.md#gxcearlygame041) · `events/GXC events (Liangguang).txt:3308` — `GXC_PSC_medium_effect = yes`
- [GXC.earlygame.223](GXC_events_earlygame.md#gxcearlygame223) · `events/GXC events (Liangguang).txt:5241` — `GXC_PSC_medium_effect = yes`
- [GXC.earlygame.242](GXC_events_earlygame.md#gxcearlygame242) · `events/GXC events (Liangguang).txt:5527` — `GXC_PSC_medium_effect = yes`
- [GXC.earlygame.805](GXC_events_earlygame.md#gxcearlygame805) · `events/GXC events (Liangguang).txt:8282` — `GXC_PSC_medium_effect = yes`
- [GXC.earlygame.832](GXC_events_earlygame.md#gxcearlygame832) · `events/GXC events (Liangguang).txt:8439` — `GXC_PSC_medium_effect = yes`
- [GXC.earlygame.900](GXC_events_earlygame.md#gxcearlygame900) · `events/GXC events (Liangguang).txt:9127` — `GXC_PSC_medium_effect = yes`
- [GXC.earlygame.902](GXC_events_earlygame.md#gxcearlygame902) · `events/GXC events (Liangguang).txt:9282` — `GXC_PSC_medium_effect = yes`
- [GXC.earlygame.909](GXC_events_earlygame.md#gxcearlygame909) · `events/GXC events (Liangguang).txt:9746` — `GXC_PSC_medium_effect = yes`
- [GXC.midgame.800](GXC_events_midgame.md#gxcmidgame800) · `events/GXC events (Liangguang).txt:16106` — `GXC_PSC_medium_effect = yes`
- [GXC.midgame.805](GXC_events_midgame.md#gxcmidgame805) · `events/GXC events (Liangguang).txt:16245` — `GXC_PSC_medium_effect = yes`
- [GXC.midgame.832](GXC_events_midgame.md#gxcmidgame832) · `events/GXC events (Liangguang).txt:16358` — `GXC_PSC_medium_effect = yes`
- [GXC.lategame.802](GXC_events_lategame.md#gxclategame802) · `events/GXC events (Liangguang).txt:22129` — `GXC_PSC_medium_effect = yes`
- external · `common/characters/GXC characters.txt:3725` — `hidden_effect = { GXC_PSC_medium_effect = yes }`
- external · `common/characters/GXC characters.txt:3758` — `hidden_effect = { GXC_PSC_medium_effect = yes }`
- external · `common/characters/GXC characters.txt:3806` — `hidden_effect = { GXC_PSC_medium_effect = yes }`
- [GXC_rebuilding_a_southern_political_establishment](GXC_decisions.md#gxc_rebuilding_a_southern_political_establishment) · `common/decisions/GXC decisions (Liangguang).txt:2065` — `GXC_PSC_medium_effect = yes`
- [GXC_approaching_the_yue_clique](GXC_focus_politics.md#gxc_approaching_the_yue_clique) · `common/national_focus/GXC focus (Liangguang).txt:4663` — `GXC_PSC_medium_effect = yes`
- [GXC_approaching_the_ivory_tower](GXC_focus_politics.md#gxc_approaching_the_ivory_tower) · `common/national_focus/GXC focus (Liangguang).txt:7444` — `GXC_PSC_medium_effect = yes`
- [GXC_embracing_constitutionalism](GXC_focus_later.md#gxc_embracing_constitutionalism) · `common/national_focus/GXC focus (Liangguang).txt:14248` — `GXC_PSC_medium_effect = yes`
- [GXC_cooperate_with_southern_intelligentsia](GXC_focus_later.md#gxc_cooperate_with_southern_intelligentsia) · `common/national_focus/GXC focus (Liangguang).txt:15042` — `GXC_PSC_medium_effect = yes`

**Outgoing indexed references:** [GXC_PSC_mechanic_effect](GXC_effects.md#gxc_psc_mechanic_effect)

**Original script (complete definition)**

```text
GXC_PSC_medium_effect = {
	add_popularity = {
		ideology = market_liberal
		popularity = constant:party_pop.gain.medium
	}
	GXC_PSC_mechanic_effect = yes
}
```


---

<a id="gxc_psc_large_effect"></a>
## GXC_PSC_large_effect — `GXC_PSC_large_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:2064–2070`

**Incoming references (10)**

- [GXC.earlygame.002](GXC_events_earlygame.md#gxcearlygame002) · `events/GXC events (Liangguang).txt:2511` — `GXC_PSC_large_effect = yes`
- [GXC.earlygame.804](GXC_events_earlygame.md#gxcearlygame804) · `events/GXC events (Liangguang).txt:8199` — `GXC_PSC_large_effect = yes`
- [GXC.earlygame.901](GXC_events_earlygame.md#gxcearlygame901) · `events/GXC events (Liangguang).txt:9205` — `GXC_PSC_large_effect = yes`
- [GXC.earlygame.903](GXC_events_earlygame.md#gxcearlygame903) · `events/GXC events (Liangguang).txt:9349` — `GXC_PSC_large_effect = yes`
- [GXC.earlygame.907](GXC_events_earlygame.md#gxcearlygame907) · `events/GXC events (Liangguang).txt:9607` — `GXC_PSC_large_effect = yes`
- [GXC.lategame.801](GXC_events_lategame.md#gxclategame801) · `events/GXC events (Liangguang).txt:22095` — `GXC_PSC_large_effect = yes`
- [GXC.lategame.803](GXC_events_lategame.md#gxclategame803) · `events/GXC events (Liangguang).txt:22161` — `GXC_PSC_large_effect = yes`
- [GXC.lategame.830](GXC_events_lategame.md#gxclategame830) · `events/GXC events (Liangguang).txt:22193` — `GXC_PSC_large_effect = yes`
- [GXC_cooperate_with_southern_intelligentsia](GXC_focus_later.md#gxc_cooperate_with_southern_intelligentsia) · `common/national_focus/GXC focus (Liangguang).txt:15034` — `GXC_PSC_large_effect = yes`
- [GXC_victory_of_the_southerners](GXC_focus_later.md#gxc_victory_of_the_southerners) · `common/national_focus/GXC focus (Liangguang).txt:16865` — `GXC_PSC_large_effect = yes`

**Outgoing indexed references:** [GXC_PSC_mechanic_effect](GXC_effects.md#gxc_psc_mechanic_effect)

**Original script (complete definition)**

```text
GXC_PSC_large_effect = {
	add_popularity = {
		ideology = market_liberal
		popularity = constant:party_pop.gain.large
	}
	GXC_PSC_mechanic_effect = yes
}
```


---

<a id="gxc_psc_mega_effect"></a>
## GXC_PSC_mega_effect — `GXC_PSC_mega_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:2071–2077`

**Incoming references (1)**

- [GXC.lategame.930](GXC_events_lategame.md#gxclategame930) · `events/GXC events (Liangguang).txt:22849` — `GXC_PSC_mega_effect = yes`

**Outgoing indexed references:** [GXC_PSC_mechanic_effect](GXC_effects.md#gxc_psc_mechanic_effect)

**Original script (complete definition)**

```text
GXC_PSC_mega_effect = {
	add_popularity = {
		ideology = market_liberal
		popularity = constant:party_pop.gain.mega
	}
	GXC_PSC_mechanic_effect = yes
}
```


---

<a id="gxc_psc_giga_effect"></a>
## GXC_PSC_giga_effect — `GXC_PSC_giga_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:2078–2084`

**Incoming references (0)**


**Outgoing indexed references:** [GXC_PSC_mechanic_effect](GXC_effects.md#gxc_psc_mechanic_effect)

**Original script (complete definition)**

```text
GXC_PSC_giga_effect = {
	add_popularity = {
		ideology = market_liberal
		popularity = constant:party_pop.gain.giga
	}
	GXC_PSC_mechanic_effect = yes
}
```


---

<a id="gxc_kmt_popular_support_effect"></a>
## GXC_KMT_popular_support_effect — `GXC_KMT_popular_support_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:2092–2126`

**Incoming references (22)**

- [GXC_intensify_propaganda_efforts](GXC_focus_politics.md#gxc_intensify_propaganda_efforts) · `common/national_focus/GXC focus (Liangguang).txt:5515` — `GXC_KMT_popular_support_effect = yes`
- [GXC_local_government_initiatives](GXC_focus_politics.md#gxc_local_government_initiatives) · `common/national_focus/GXC focus (Liangguang).txt:5804` — `GXC_KMT_popular_support_effect = yes`
- [GXC_fostering_national_consciousness](GXC_focus_politics.md#gxc_fostering_national_consciousness) · `common/national_focus/GXC focus (Liangguang).txt:8196` — `GXC_KMT_popular_support_effect = yes`
- [GXC_establish_a_provisional_legislature](GXC_focus_politics.md#gxc_establish_a_provisional_legislature) · `common/national_focus/GXC focus (Liangguang).txt:8378` — `GXC_KMT_popular_support_effect = yes`
- [GXC_consolidate_the_unions](GXC_focus_politics.md#gxc_consolidate_the_unions) · `common/national_focus/GXC focus (Liangguang).txt:8515` — `GXC_KMT_popular_support_effect = yes`
- [GXC_escalate_rent_reduction_campaigns](GXC_focus_politics.md#gxc_escalate_rent_reduction_campaigns) · `common/national_focus/GXC focus (Liangguang).txt:8621` — `GXC_KMT_popular_support_effect = yes`
- [GXC_the_third_party_prevails](GXC_focus_politics.md#gxc_the_third_party_prevails) · `common/national_focus/GXC focus (Liangguang).txt:9442` — `GXC_KMT_popular_support_effect = yes`
- [GXC_strive_towards_universal_suffrage](GXC_focus_politics.md#gxc_strive_towards_universal_suffrage) · `common/national_focus/GXC focus (Liangguang).txt:9973` — `GXC_KMT_popular_support_effect = yes`
- [GXC_awaken_the_peoples_consciousness](GXC_focus_politics.md#gxc_awaken_the_peoples_consciousness) · `common/national_focus/GXC focus (Liangguang).txt:10020` — `GXC_KMT_popular_support_effect = yes`
- [GXC_longing_for_the_lost_golden_age](GXC_focus_politics.md#gxc_longing_for_the_lost_golden_age) · `common/national_focus/GXC focus (Liangguang).txt:10251` — `GXC_KMT_popular_support_effect = yes`
- [GXC_sunset_of_the_white_sun](GXC_focus_politics.md#gxc_sunset_of_the_white_sun) · `common/national_focus/GXC focus (Liangguang).txt:10477` — `GXC_KMT_popular_support_effect = yes`
- [GXC_towards_a_realistic_datong](GXC_focus_politics.md#gxc_towards_a_realistic_datong) · `common/national_focus/GXC focus (Liangguang).txt:10558` — `GXC_KMT_popular_support_effect = yes`
- [GXC_victory_of_the_reconstruction_faction](GXC_focus_later.md#gxc_victory_of_the_reconstruction_faction) · `common/national_focus/GXC focus (Liangguang).txt:19784` — `GXC_KMT_popular_support_effect = yes`
- [GXC_true_self_government](GXC_focus_later.md#gxc_true_self_government) · `common/national_focus/GXC focus (Liangguang).txt:20030` — `GXC_KMT_popular_support_effect = yes`
- [GXC_triumph_of_the_western_hills](GXC_focus_later.md#gxc_triumph_of_the_western_hills) · `common/national_focus/GXC focus (Liangguang).txt:20367` — `GXC_KMT_popular_support_effect = yes`
- [GXC_restoration_of_self_confidence_in_chinese_culture](GXC_focus_later.md#gxc_restoration_of_self_confidence_in_chinese_culture) · `common/national_focus/GXC focus (Liangguang).txt:20600` — `GXC_KMT_popular_support_effect = yes`
- [GXC_vision_of_the_elders_clique](GXC_focus_later.md#gxc_vision_of_the_elders_clique) · `common/national_focus/GXC focus (Liangguang).txt:20744` — `GXC_KMT_popular_support_effect = yes`
- [GXC_the_six_years_of_necessary_tutelage](GXC_focus_later.md#gxc_the_six_years_of_necessary_tutelage) · `common/national_focus/GXC focus (Liangguang).txt:20831` — `GXC_KMT_popular_support_effect = yes`
- [GXC_dominance_of_new_guangdong](GXC_focus_later.md#gxc_dominance_of_new_guangdong) · `common/national_focus/GXC focus (Liangguang).txt:21145` — `GXC_KMT_popular_support_effect = yes`
- [GXC_junmin_funzhi](GXC_focus_later.md#gxc_junmin_funzhi) · `common/national_focus/GXC focus (Liangguang).txt:21236` — `GXC_KMT_popular_support_effect = yes`
- [GXC_new_guangxi_unbowed](GXC_focus_later.md#gxc_new_guangxi_unbowed) · `common/national_focus/GXC focus (Liangguang).txt:21599` — `GXC_KMT_popular_support_effect = yes`
- [GXC_replicate_the_qi_hegemony](GXC_focus_later.md#gxc_replicate_the_qi_hegemony) · `common/national_focus/GXC focus (Liangguang).txt:21687` — `GXC_KMT_popular_support_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_KMT_popular_support_effect = {
	#Upgrade from 0 to Level 1 start of Phase II
	#Need this twice effect in Phase II (one mandatory, one optional)
	#None of this effect in Phase III
	#Need this effect in Phase IV + backup
	#Need this effect in Phase V + backup + epilogue
	if = {
		limit = { has_idea = GXC_KMT_popular_support_1 }
		swap_ideas = {
			remove_idea = GXC_KMT_popular_support_1
			add_idea = GXC_KMT_popular_support_2
		}
	}
	else_if = {
		limit = { has_idea = GXC_KMT_popular_support_2 }
		swap_ideas = {
			remove_idea = GXC_KMT_popular_support_2
			add_idea = GXC_KMT_popular_support_3
		}
	}
	else_if = {
		limit = { has_idea = GXC_KMT_popular_support_3 }
		swap_ideas = {
			remove_idea = GXC_KMT_popular_support_3
			add_idea = GXC_KMT_popular_support_4
		}
	}
	else_if = {
		limit = { has_idea = GXC_KMT_popular_support_4 }
		swap_ideas = {
			remove_idea = GXC_KMT_popular_support_4
			add_idea = GXC_KMT_popular_support_5
		}
	}
}
```


---

<a id="gxc_upc_popular_support_effect"></a>
## GXC_UPC_popular_support_effect — `GXC_UPC_popular_support_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:2128–2162`

**Incoming references (15)**

- [GXC_building_a_new_federalist_coalition](GXC_focus_politics.md#gxc_building_a_new_federalist_coalition) · `common/national_focus/GXC focus (Liangguang).txt:5136` — `GXC_UPC_popular_support_effect = yes`
- [GXC_democracy_from_the_bottom_up](GXC_focus_politics.md#gxc_democracy_from_the_bottom_up) · `common/national_focus/GXC focus (Liangguang).txt:5178` — `GXC_UPC_popular_support_effect = yes`
- [GXC_bringing_social_democracy_to_china](GXC_focus_later.md#gxc_bringing_social_democracy_to_china) · `common/national_focus/GXC focus (Liangguang).txt:10924` — `GXC_UPC_popular_support_effect = yes`
- [GXC_constitutionalist_promises](GXC_focus_later.md#gxc_constitutionalist_promises) · `common/national_focus/GXC focus (Liangguang).txt:11171` — `GXC_UPC_popular_support_effect = yes`
- [GXC_continuing_federalist_reforms](GXC_focus_later.md#gxc_continuing_federalist_reforms) · `common/national_focus/GXC focus (Liangguang).txt:11257` — `GXC_UPC_popular_support_effect = yes`
- [GXC_constructing_a_national_democracy](GXC_focus_later.md#gxc_constructing_a_national_democracy) · `common/national_focus/GXC focus (Liangguang).txt:11946` — `GXC_UPC_popular_support_effect = yes`
- [GXC_disciplined_mass_movement](GXC_focus_later.md#gxc_disciplined_mass_movement) · `common/national_focus/GXC focus (Liangguang).txt:12117` — `GXC_UPC_popular_support_effect = yes`
- [GXC_a_multi_partisan_democracy](GXC_focus_later.md#gxc_a_multi_partisan_democracy) · `common/national_focus/GXC focus (Liangguang).txt:12232` — `GXC_UPC_popular_support_effect = yes`
- [GXC_funding_for_the_arts](GXC_focus_later.md#gxc_funding_for_the_arts) · `common/national_focus/GXC focus (Liangguang).txt:12529` — `GXC_UPC_popular_support_effect = yes`
- [GXC_pursuing_a_federal_democracy](GXC_focus_later.md#gxc_pursuing_a_federal_democracy) · `common/national_focus/GXC focus (Liangguang).txt:12554` — `GXC_UPC_popular_support_effect = yes`
- [GXC_steadying_our_democracy](GXC_focus_later.md#gxc_steadying_our_democracy) · `common/national_focus/GXC focus (Liangguang).txt:12702` — `GXC_UPC_popular_support_effect = yes`
- [GXC_democracy_sustained_by_morality](GXC_focus_later.md#gxc_democracy_sustained_by_morality) · `common/national_focus/GXC focus (Liangguang).txt:13181` — `GXC_UPC_popular_support_effect = yes`
- [GXC_reform_the_warlords](GXC_focus_later.md#gxc_reform_the_warlords) · `common/national_focus/GXC focus (Liangguang).txt:13507` — `GXC_UPC_popular_support_effect = yes`
- [GXC_promoting_chinese_culture](GXC_focus_later.md#gxc_promoting_chinese_culture) · `common/national_focus/GXC focus (Liangguang).txt:13701` — `GXC_UPC_popular_support_effect = yes`
- [GXC_bring_beiyang_back_in_line](GXC_focus_later.md#gxc_bring_beiyang_back_in_line) · `common/national_focus/GXC focus (Liangguang).txt:14013` — `GXC_UPC_popular_support_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_UPC_popular_support_effect = {
	#Upgrade from 0 to Level 1 start of Phase II
	#Need this twice effect in Phase II (one mandatory, one optional)
	#None of this effect in Phase III
	#Need this effect in Phase IV + backup
	#Need this effect in Phase V + backup + epilogue
	if = {
		limit = { has_idea = GXC_UPC_popular_support_1 }
		swap_ideas = {
			remove_idea = GXC_UPC_popular_support_1
			add_idea = GXC_UPC_popular_support_2
		}
	}
	else_if = {
		limit = { has_idea = GXC_UPC_popular_support_2 }
		swap_ideas = {
			remove_idea = GXC_UPC_popular_support_2
			add_idea = GXC_UPC_popular_support_3
		}
	}
	else_if = {
		limit = { has_idea = GXC_UPC_popular_support_3 }
		swap_ideas = {
			remove_idea = GXC_UPC_popular_support_3
			add_idea = GXC_UPC_popular_support_4
		}
	}
	else_if = {
		limit = { has_idea = GXC_UPC_popular_support_4 }
		swap_ideas = {
			remove_idea = GXC_UPC_popular_support_4
			add_idea = GXC_UPC_popular_support_5
		}
	}
}
```


---

<a id="gxc_npa_popular_support_effect"></a>
## GXC_NPA_popular_support_effect — `GXC_NPA_popular_support_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:2164–2193`

**Incoming references (10)**

- [GXC_approaching_the_yue_clique](GXC_focus_politics.md#gxc_approaching_the_yue_clique) · `common/national_focus/GXC focus (Liangguang).txt:4669` — `GXC_NPA_popular_support_effect = yes`
- [GXC_five_races_of_many_cultures](GXC_focus_politics.md#gxc_five_races_of_many_cultures) · `common/national_focus/GXC focus (Liangguang).txt:4762` — `GXC_NPA_popular_support_effect = yes`
- [GXC_embracing_constitutionalism](GXC_focus_later.md#gxc_embracing_constitutionalism) · `common/national_focus/GXC focus (Liangguang).txt:14235` — `GXC_NPA_popular_support_effect = yes`
- [GXC_reconcile_with_beiyang](GXC_focus_later.md#gxc_reconcile_with_beiyang) · `common/national_focus/GXC focus (Liangguang).txt:14923` — `GXC_NPA_popular_support_effect = yes`
- [GXC_solicit_the_third_party_vote](GXC_focus_later.md#gxc_solicit_the_third_party_vote) · `common/national_focus/GXC focus (Liangguang).txt:15222` — `GXC_NPA_popular_support_effect = yes`
- [GXC_clearing_house_and_paying_debts](GXC_focus_later.md#gxc_clearing_house_and_paying_debts) · `common/national_focus/GXC focus (Liangguang).txt:15386` — `GXC_NPA_popular_support_effect = yes`
- [GXC_taking_the_brave_step_forward](GXC_focus_later.md#gxc_taking_the_brave_step_forward) · `common/national_focus/GXC focus (Liangguang).txt:16017` — `GXC_NPA_popular_support_effect = yes`
- [GXC_maintaining_the_delicate_balance](GXC_focus_later.md#gxc_maintaining_the_delicate_balance) · `common/national_focus/GXC focus (Liangguang).txt:16372` — `GXC_NPA_popular_support_effect = yes`
- [GXC_cult_of_the_young_marshal](GXC_focus_later.md#gxc_cult_of_the_young_marshal) · `common/national_focus/GXC focus (Liangguang).txt:16676` — `GXC_NPA_popular_support_effect = yes`
- [GXC_bring_down_the_eternal_enemy](GXC_focus_later.md#gxc_bring_down_the_eternal_enemy) · `common/national_focus/GXC focus (Liangguang).txt:16985` — `GXC_NPA_popular_support_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_NPA_popular_support_effect = {
	if = {
		limit = { has_idea = GXC_NPA_popular_support_1 }
		swap_ideas = {
			remove_idea = GXC_NPA_popular_support_1
			add_idea = GXC_NPA_popular_support_2
		}
	}
	else_if = {
		limit = { has_idea = GXC_NPA_popular_support_2 }
		swap_ideas = {
			remove_idea = GXC_NPA_popular_support_2
			add_idea = GXC_NPA_popular_support_3
		}
	}
	else_if = {
		limit = { has_idea = GXC_NPA_popular_support_3 }
		swap_ideas = {
			remove_idea = GXC_NPA_popular_support_3
			add_idea = GXC_NPA_popular_support_4
		}
	}
	else_if = {
		limit = { has_idea = GXC_NPA_popular_support_4 }
		swap_ideas = {
			remove_idea = GXC_NPA_popular_support_4
			add_idea = GXC_NPA_popular_support_5
		}
	}
}
```


---

<a id="gxc_forts_effect"></a>
## GXC_forts_effect — `GXC_forts_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:2196–2307`

**Incoming references (1)**

- [GXC_blockhouse_tactics](GXC_focus_military.md#gxc_blockhouse_tactics) · `common/national_focus/GXC focus (Liangguang).txt:234` — `GXC_forts_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_forts_effect = {
	1012 = {
		add_building_construction = {
			type = bunker
			level = 1
			instant_build = yes
			province = 4050 #Huiyang
		}
	}
	800 = {
		add_building_construction = {
			type = bunker
			level = 1
			instant_build = yes
			province = 1120 #Shaoguan
		}
	}
	592 = {
		add_building_construction = {
			type = bunker
			level = 2
			instant_build = yes
			province = 1047 #Guangzhou
		}
	}
	593 = {
		add_building_construction = {
			type = bunker
			level = 1
			instant_build = yes
			province = 11941 #Qingyuan
		}
		add_building_construction = {
			type = bunker
			level = 1
			instant_build = yes
			province = 1187 #Taishan
		}
	}
	599 = {
		add_building_construction = {
			type = bunker
			level = 1
			instant_build = yes
			province = 4152 #Wuzhou
		}
		add_building_construction = {
			type = bunker
			level = 1
			instant_build = yes
			province = 10404 #Guilin
		}
	}
	1055 = {
		add_building_construction = {
			type = bunker
			level = 1
			instant_build = yes
			province = 4134 #Liuzhou
		}
	}
	594 = {
		add_building_construction = {
			type = bunker
			level = 2
			instant_build = yes
			province = 7137 #Nanning
		}
		add_building_construction = {
			type = bunker
			level = 1
			instant_build = yes
			province = 12023 #Yulin
		}
	}
	1054 = {
		add_building_construction = {
			type = bunker
			level = 1
			instant_build = yes
			province = 10459 #Baise
		}
		add_building_construction = {
			type = bunker
			level = 2
			instant_build = yes
			province = 4121 #Chongzuo
		}
	}
	1056 = {
		add_building_construction = {
			type = bunker
			level = 1
			instant_build = yes
			province = 4023 #Beihai
		}
	}
	591 = {
		add_building_construction = {
			type = bunker
			level = 1
			instant_build = yes
			province = 1070 #Haikou
		}
		add_building_construction = {
			type = bunker
			level = 1
			instant_build = yes
			province = 994 #Yaxian
		}
	}
}
```


---

<a id="gxc_coastal_forts_effect"></a>
## GXC_coastal_forts_effect — `GXC_coastal_forts_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:2309–2405`

**Incoming references (1)**

- [GXC_never_another_guangzhou](GXC_focus_military.md#gxc_never_another_guangzhou) · `common/national_focus/GXC focus (Liangguang).txt:271` — `GXC_coastal_forts_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_coastal_forts_effect = {
	1056 = {  #Beihai
		add_building_construction = {
			type = coastal_bunker
			level = 3
			instant_build = yes
			province = 4023
		}
	}
	591 = {  #Haikou
		add_building_construction = {
			type = coastal_bunker
			level = 3
			instant_build = yes
			province = 1070
		}
	}
	591 = {  #Yaxian
		add_building_construction = {
			type = coastal_bunker
			level = 3
			instant_build = yes
			province = 994
		}
	}
	1012 = {   #Huiyang
		add_building_construction = {
			type = coastal_bunker
			level = 3
			instant_build = yes
			province = 4050
		}
	}
	592 = {  #Guangzhou
		add_building_construction = {
			type = coastal_bunker
			level = 5
			instant_build = yes
			province = 1047
		}
		add_building_construction = {
			type = anti_air_building
			level = 2
			instant_build = yes
		}
		add_building_construction = {
			type = naval_base
			level = 2
			instant_build = yes
			province = 1047
		}
	}
	if = {   #Shantou
		limit = { owns_state = 801 }
		801 = {
			add_building_construction = {
				type = coastal_bunker
				level = 4
				instant_build = yes
				province = 9938
			}
		}
	}
	if = {   #Hong Kong
		limit = { owns_state = 326 }
		326 = {
			add_building_construction = {
				type = coastal_bunker
				level = 4
				instant_build = yes
				province = 10062
			}
		}
	}
	if = {   #Macau
		limit = { owns_state = 729 }
		729 = {
			add_building_construction = {
				type = coastal_bunker
				level = 4
				instant_build = yes
				province = 4189
			}
		}
	}
	if = {   #Zhanjiang
		limit = { owns_state = 728 }
		728 = {
			add_building_construction = {
				type = coastal_bunker
				level = 4
				instant_build = yes
				province = 11981
			}
		}
	}
}
```


---

<a id="gxc_increase_militia_cap"></a>
## GXC_increase_militia_cap — `GXC_increase_militia_cap`

`common/scripted_effects/GXC effects (Liangguang).txt:2410–2423`

**Incoming references (2)**

- [GXC_recruit_militias](GXC_decisions.md#gxc_recruit_militias) · `common/decisions/GXC decisions (Liangguang).txt:2617` — `GXC_increase_militia_cap = yes`
- [GXC_merge_army_and_militia](GXC_focus_military.md#gxc_merge_army_and_militia) · `common/national_focus/GXC focus (Liangguang).txt:835` — `GXC_increase_militia_cap = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_increase_militia_cap = {
	set_temp_variable = {
		GXC_militia_division_cap_new = {
			value = GXC_militia_division_cap?10 #Default cap is 10
			add = @GXC_militia_cap_increase
			clamp = { min = 0 max = @GXC_max_militia_division_cap }
		}
	}
	set_division_template_cap = {
		division_template = "Gui Minbing"
		division_cap = GXC_militia_division_cap_new
	}
	set_variable = { GXC_militia_division_cap = GXC_militia_division_cap_new }
}
```


---

<a id="gxc_increase_militia_cap_fourfold"></a>
## GXC_increase_militia_cap_fourfold — `GXC_increase_militia_cap_fourfold`

`common/scripted_effects/GXC effects (Liangguang).txt:2424–2437`

**Incoming references (1)**

- [GXC_mobilisation_of_the_masses](GXC_focus_later.md#gxc_mobilisation_of_the_masses) · `common/national_focus/GXC focus (Liangguang).txt:17265` — `GXC_increase_militia_cap_fourfold = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_increase_militia_cap_fourfold = {
	set_temp_variable = {
		GXC_militia_division_cap_new = {
			value = GXC_militia_division_cap?10 #Default cap is 10
			add = @GXC_militia_cap_increase_fourfold
			clamp = { min = 0 max = @GXC_max_militia_division_cap }
		}
	}
	set_division_template_cap = {
		division_template = "Gui Minbing"
		division_cap = GXC_militia_division_cap_new
	}
	set_variable = { GXC_militia_division_cap = GXC_militia_division_cap_new }
}
```


---

<a id="gxc_dockyards_effect"></a>
## GXC_dockyards_effect — `GXC_dockyards_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:2438–2494`

**Incoming references (1)**

- [GXC_refurbish_chinese_dockyards](GXC_focus_later.md#gxc_refurbish_chinese_dockyards) · `common/national_focus/GXC focus (Liangguang).txt:19359` — `GXC_dockyards_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_dockyards_effect = {
	if = {
		limit = { owns_state = 716 } #Shenyang
		716 = {
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = dockyard
				level = 1
				instant_build = yes
			}
		}
	}
	if = {
		limit = { owns_state = 1065 } #Jiadong
		1065 = {
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = dockyard
				level = 1
				instant_build = yes
			}
		}
	}
	if = {
		limit = { owns_state = 743 } #Shanghai
		743 = {
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = dockyard
				level = 1
				instant_build = yes
			}
		}
	}
	if = {
		limit = { owns_state = 747 } #Fuzhou
		747 = {
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = dockyard
				level = 1
				instant_build = yes
			}
		}
	}
	if = {
		limit = { owns_state = 592 } #Guangzhou
		592 = {
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = dockyard
				level = 1
				instant_build = yes
			}
		}
	}
}
```


---

<a id="gxc_air_reform_effect"></a>
## GXC_air_reform_effect — `GXC_air_reform_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:2496–2518`

**Incoming references (2)**

- [GXC_air_land_integration](GXC_focus_later.md#gxc_air_land_integration) · `common/national_focus/GXC focus (Liangguang).txt:18992` — `GXC_air_reform_effect = yes`
- [GXC_the_tactical_air_war](GXC_focus_later.md#gxc_the_tactical_air_war) · `common/national_focus/GXC focus (Liangguang).txt:19023` — `GXC_air_reform_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_air_reform_effect = {
	if = {
		limit = { has_idea = GXC_republic_of_china_air_force_idea }
		swap_ideas = {
			remove_idea = GXC_republic_of_china_air_force_idea
			add_idea = GXC_republic_of_china_air_force_idea2
		}
	}
	else_if = {
		limit = { has_idea = GXC_republic_of_china_air_force_idea2 }
		swap_ideas = {
			remove_idea = GXC_republic_of_china_air_force_idea2
			add_idea = GXC_republic_of_china_air_force_idea3
		}
	}
	else_if = {
		limit = { has_idea = GXC_republic_of_china_air_force_idea3 }
		swap_ideas = {
			remove_idea = GXC_republic_of_china_air_force_idea3
			add_idea = GXC_republic_of_china_air_force_idea4
		}
	}
}
```


---

<a id="gxc_air_defenses_effect"></a>
## GXC_air_defenses_effect — `GXC_air_defenses_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:2519–2669`

**Incoming references (2)**

- external · `common/national_focus/YUN focus (Yunnan).txt:7557` — `GXC_air_defenses_effect = yes`
- [GXC_prepare_air_defenses](GXC_focus_later.md#gxc_prepare_air_defenses) · `common/national_focus/GXC focus (Liangguang).txt:19187` — `GXC_air_defenses_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_air_defenses_effect = {
	if = {
		limit = {
			NOT = {
				has_tech = antiair2
			}
		}
		if = {
			limit = { owns_state = 592 }  #Guangzhou
			592 = {
				add_building_construction = {
					type = anti_air_building
					level = 2
					instant_build = yes
				}
			}
		}
		if = {
			limit = { owns_state = 326 } #Hong Kong
			326 = {
				add_building_construction = {
					type = anti_air_building
					level = 2
					instant_build = yes
				}
			}
		}
		if = {
			limit = { owns_state = 743 } #Shanghai
			743 = {
				add_building_construction = {
					type = anti_air_building
					level = 2
					instant_build = yes
				}
			}
		}
		if = {
			limit = { owns_state = 596 } #Hangzhou
			596 = {
				add_building_construction = {
					type = anti_air_building
					level = 2
					instant_build = yes
				}
			}
		}
		if = {
			limit = { owns_state = 1075 } #Nantong
			1075 = {
				add_building_construction = {
					type = anti_air_building
					level = 2
					instant_build = yes
				}
			}
		}
		if = {
			limit = { owns_state = 609 } #Tianjin
			609 = {
				add_building_construction = {
					type = anti_air_building
					level = 2
					instant_build = yes
				}
			}
		}
		if = {
			limit = { owns_state = 745 } #Port Arthur
			745 = {
				add_building_construction = {
					type = anti_air_building
					level = 2
					instant_build = yes
				}
			}
		}
	}
	else = {
		if = {
			limit = { owns_state = 592 }  #Guangzhou
			592 = {
				add_building_construction = {
					type = anti_air_building
					level = 3
					instant_build = yes
				}
			}
		}
		if = {
			limit = { owns_state = 326 } #Hong Kong
			326 = {
				add_building_construction = {
					type = anti_air_building
					level = 3
					instant_build = yes
				}
			}
		}
		if = {
			limit = { owns_state = 743 } #Shanghai
			743 = {
				add_building_construction = {
					type = anti_air_building
					level = 3
					instant_build = yes
				}
			}
		}
		if = {
			limit = { owns_state = 596 } #Hangzhou
			596 = {
				add_building_construction = {
					type = anti_air_building
					level = 3
					instant_build = yes
				}
			}
		}
		if = {
			limit = { owns_state = 1075 } #Nantong
			1075 = {
				add_building_construction = {
					type = anti_air_building
					level = 3
					instant_build = yes
				}
			}
		}
		if = {
			limit = { owns_state = 609 } #Tianjin
			609 = {
				add_building_construction = {
					type = anti_air_building
					level = 3
					instant_build = yes
				}
			}
		}
		if = {
			limit = { owns_state = 745 } #Port Arthur
			745 = {
				add_building_construction = {
					type = anti_air_building
					level = 3
					instant_build = yes
				}
			}
		}
	}
}
```


---

<a id="gxc_scorched_earth_effect"></a>
## GXC_scorched_earth_effect — `GXC_scorched_earth_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:2670–2715`

**Incoming references (1)**

- [GXC_one_thousands_sons_one_thousand_soldiers](GXC_focus_later.md#gxc_one_thousands_sons_one_thousand_soldiers) · `common/national_focus/GXC focus (Liangguang).txt:18831` — `GXC_scorched_earth_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_scorched_earth_effect = {
	if = {
		limit = { owns_state = 594 } #Nanning
		594 = {
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = fuel_silo
				level = 1
				instant_build = yes
			}
		}
	}
	if = {
		limit = { owns_state = 325 }  #Kunming
		325 = {
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = fuel_silo
				level = 1
				instant_build = yes
			}
		}
	}
	if = {
		limit = { owns_state = 650 } #Chongqing
		650 = {
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = fuel_silo
				level = 1
				instant_build = yes
			}
		}
	}
	if = {
		limit = { owns_state = 603 } #Guizhou
		603 = {
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = fuel_silo
				level = 1
				instant_build = yes
			}
		}
	}
}
```


---

<a id="gxc_lkmt_decide_phase_iv_effect"></a>
## GXC_LKMT_decide_phase_iv_effect — `GXC_LKMT_decide_phase_iv_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:2717–2765`

**Incoming references (1)**

- [GXC.midgame.547](GXC_events_midgame.md#gxcmidgame547) · `events/GXC events (Liangguang).txt:12777` — `GXC_LKMT_decide_phase_iv_effect = yes`

**Outgoing indexed references:** [GXC.midgame.548](GXC_events_midgame.md#gxcmidgame548), [GXC.midgame.549](GXC_events_midgame.md#gxcmidgame549), [GXC.midgame.550](GXC_events_midgame.md#gxcmidgame550)

**Original script (complete definition)**

```text
GXC_LKMT_decide_phase_iv_effect = {
	#Rig it if you have game rules active
	if = {
		limit = {
			is_ai = yes
			OR = {
				has_game_rule = { rule = GXC_KMT_path option = GXC_KMT_PATH_SYNDIE }
				has_game_rule = { rule = GXC_KMT_path option = GXC_KMT_PATH_RADSOC }
				has_game_rule = { rule = GXC_KMT_path option = GXC_KMT_PATH_SOCDEM }
			}
		}
		if = {
			limit = { has_game_rule = { rule = GXC_KMT_path option = GXC_KMT_PATH_SYNDIE } }
			GXC = { country_event = { id = GXC.midgame.548 days = 3 } } #The Fourth Guangzhou Uprising
			CHI = { country_event = { id = GXC.midgame.548 days = 5 } } #The Fourth Guangzhou Uprising
		}
		else_if = {
			limit = { has_game_rule = { rule = GXC_KMT_path option = GXC_KMT_PATH_RADSOC } }
			GXC = { country_event = { id = GXC.midgame.549 days = 3 } } #The Liangguang Agrarian Revolution
			CHI = { country_event = { id = GXC.midgame.549 days = 5 } } #The Liangguang Agrarian Revolution
		}
		else_if = {
			limit = { has_game_rule = { rule = GXC_KMT_path option = GXC_KMT_PATH_SOCDEM } }
			GXC = { country_event = { id = GXC.midgame.550 days = 3 } } #The Iron Army Restores Order
			CHI = { country_event = { id = GXC.midgame.550 days = 5 } } #The Iron Army Restores Order
		}
	}
	#The actual way this will work
	else_if = {
		limit = {
			check_variable = { ROOT.party_popularity@syndicalist > ROOT.party_popularity@social_democrat }
			check_variable = { ROOT.party_popularity@syndicalist > ROOT.party_popularity@radical_socialist }
		}
		GXC = { country_event = { id = GXC.midgame.548 days = 3 } } #The Fourth Guangzhou Uprising
		CHI = { country_event = { id = GXC.midgame.548 days = 5 } } #The Fourth Guangzhou Uprising
	}
	else_if = {
		limit = {
			check_variable = { ROOT.party_popularity@radical_socialist > ROOT.party_popularity@social_democrat }
			check_variable = { ROOT.party_popularity@radical_socialist > ROOT.party_popularity@syndicalist }
		}
		GXC = { country_event = { id = GXC.midgame.549 days = 3 } } #The Liangguang Agrarian Revolution
		CHI = { country_event = { id = GXC.midgame.549 days = 5 } } #The Liangguang Agrarian Revolution
	}
	else = {
		GXC = { country_event = { id = GXC.midgame.550 days = 3 } } #The Iron Army Restores Order
		CHI = { country_event = { id = GXC.midgame.550 days = 5 } } #The Iron Army Restores Order
	}
}
```


---

<a id="gxc_clear_phase2_debuffs"></a>
## GXC_clear_phase2_debuffs — `GXC_clear_phase2_debuffs`

`common/scripted_effects/GXC effects (Liangguang).txt:2770–2879`

**Incoming references (23)**

- external · `events/01 China events.txt:14786` — `GXC_clear_phase2_debuffs = yes`
- external · `events/01 China events.txt:15130` — `GXC_clear_phase2_debuffs = yes`
- external · `events/01 China events.txt:16125` — `GXC_clear_phase2_debuffs = yes`
- [GXC.midgame.498](GXC_events_midgame.md#gxcmidgame498) · `events/GXC events (Liangguang).txt:11298` — `GXC_clear_phase2_debuffs = yes`
- [GXC.lategame.441](GXC_events_lategame.md#gxclategame441) · `events/GXC events (Liangguang).txt:18195` — `GXC_clear_phase2_debuffs = yes`
- [GXC.lategame.442](GXC_events_lategame.md#gxclategame442) · `events/GXC events (Liangguang).txt:18230` — `GXC_clear_phase2_debuffs = yes`
- [GXC.lategame.443](GXC_events_lategame.md#gxclategame443) · `events/GXC events (Liangguang).txt:18261` — `GXC_clear_phase2_debuffs = yes`
- [GXC.lategame.511](GXC_events_lategame.md#gxclategame511) · `events/GXC events (Liangguang).txt:19225` — `GXC_clear_phase2_debuffs = yes`
- [GXC.lategame.512](GXC_events_lategame.md#gxclategame512) · `events/GXC events (Liangguang).txt:19263` — `GXC_clear_phase2_debuffs = yes`
- [GXC.lategame.513](GXC_events_lategame.md#gxclategame513) · `events/GXC events (Liangguang).txt:19299` — `GXC_clear_phase2_debuffs = yes`
- [GXC.lategame.514](GXC_events_lategame.md#gxclategame514) · `events/GXC events (Liangguang).txt:19335` — `GXC_clear_phase2_debuffs = yes`
- [GXC.lategame.592](GXC_events_lategame.md#gxclategame592) · `events/GXC events (Liangguang).txt:20421` — `GXC_clear_phase2_debuffs = yes`
- [GXC.lategame.600](GXC_events_lategame.md#gxclategame600) · `events/GXC events (Liangguang).txt:20610` — `GXC_clear_phase2_debuffs = yes`
- [GXC.lategame.800](GXC_events_lategame.md#gxclategame800) · `events/GXC events (Liangguang).txt:22070` — `GXC_clear_phase2_debuffs = yes`
- [GXC.lategame.902](GXC_events_lategame.md#gxclategame902) · `events/GXC events (Liangguang).txt:22408` — `GXC_clear_phase2_debuffs = yes`
- [GXC.lategame.910](GXC_events_lategame.md#gxclategame910) · `events/GXC events (Liangguang).txt:22646` — `GXC_clear_phase2_debuffs = yes`
- [GXC.lategame.911](GXC_events_lategame.md#gxclategame911) · `events/GXC events (Liangguang).txt:22742` — `GXC_clear_phase2_debuffs = yes`
- [GXC.endgame.020](GXC_events_endgame.md#gxcendgame020) · `events/GXC events (Liangguang).txt:23361` — `GXC_clear_phase2_debuffs = yes`
- [GXC.endgame.200](GXC_events_endgame.md#gxcendgame200) · `events/GXC events (Liangguang).txt:24642` — `GXC_clear_phase2_debuffs = yes`
- [GXC.endgame.300](GXC_events_endgame.md#gxcendgame300) · `events/GXC events (Liangguang).txt:25443` — `GXC_clear_phase2_debuffs = yes`
- [GXC.endgame.500](GXC_events_endgame.md#gxcendgame500) · `events/GXC events (Liangguang).txt:26343` — `GXC_clear_phase2_debuffs = yes`
- [GXC.endgame.600](GXC_events_endgame.md#gxcendgame600) · `events/GXC events (Liangguang).txt:27291` — `GXC_clear_phase2_debuffs = yes`
- [GXC_begin_national_reconstruction](GXC_focus_politics.md#gxc_begin_national_reconstruction) · `common/national_focus/GXC focus (Liangguang).txt:7540` — `GXC_clear_phase2_debuffs = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_clear_phase2_debuffs = {
	if = {
		limit = { has_idea = GXC_struggling_literacy_idea }
		remove_ideas = GXC_struggling_literacy_idea
	}
	if = {
		limit = { has_idea = GXC_begin_the_yuegui_three_year_plan_idea }
		remove_ideas = GXC_begin_the_yuegui_three_year_plan_idea
	}
	if = {
		limit = { has_idea = GXC_workers_unrest_idea }
		remove_ideas = GXC_workers_unrest_idea
	}
	if = {
		limit = { has_idea = GXC_production_bonus }
		remove_ideas = 	GXC_production_bonus
	}
	if = {
		limit = { has_idea = GXC_foreign_assets }
		remove_ideas = GXC_foreign_assets
	}
	if = {
		limit = { has_idea = GXC_exports }
		remove_ideas = GXC_exports
	}
	if = {
		limit = { has_idea = GXC_merchant_alliance }
		remove_ideas = 	GXC_merchant_alliance
	}
	if = {
		limit = { has_idea = GXC_liangguangs_developing_economy1 }
		remove_ideas = 	GXC_liangguangs_developing_economy1
	}
	if = {
		limit = { has_idea = GXC_liangguangs_developing_economy2 }
		remove_ideas = 	GXC_liangguangs_developing_economy2
	}
	if = {
		limit = { has_idea = GXC_liangguangs_developing_economy3 }
		remove_ideas = GXC_liangguangs_developing_economy3
	}
	if = {
		limit = { has_idea = GXC_liangguangs_developing_economy4a }
		remove_ideas = GXC_liangguangs_developing_economy4a
	}
	if = {
		limit = { has_idea = GXC_liangguangs_developing_economy4b }
		remove_ideas = GXC_liangguangs_developing_economy4b
	}
	if = {
		limit = { has_idea = GXC_liangguangs_developing_economy5a }
		remove_ideas = GXC_liangguangs_developing_economy5a
	}
	if = {
		limit = { has_idea = GXC_liangguangs_developing_economy5b }
		remove_ideas = GXC_liangguangs_developing_economy5b
	}
	if = {
		limit = { has_idea = GXC_agricultural_reform_idea1 }
		remove_ideas = GXC_agricultural_reform_idea1
	}
	if = {
		limit = { has_idea = GXC_agricultural_reform_idea2 }
		remove_ideas = GXC_agricultural_reform_idea2
	}
	if = {
		limit = { has_idea = GXC_agricultural_reform_idea3 }
		remove_ideas = GXC_agricultural_reform_idea3
	}
	if = {
		limit = { has_idea = GXC_agricultural_reform_idea4a }
		remove_ideas = GXC_agricultural_reform_idea4a
	}
	if = {
		limit = { has_idea = GXC_agricultural_reform_idea4b }
		remove_ideas = GXC_agricultural_reform_idea4b
	}
	if = {
		limit = { has_idea = GXC_agricultural_reform_idea5a }
		remove_ideas = 	GXC_agricultural_reform_idea5a
	}
	if = {
		limit = { has_idea = GXC_agricultural_reform_idea5b }
		remove_ideas = GXC_agricultural_reform_idea5b
	}
	if = {
		limit = { has_idea = GXC_guangdong_cooperative_idea }
		remove_ideas = 	GXC_guangdong_cooperative_idea
	}
	if = {
		limit = { has_idea = GXC_corvee_labour_system_idea }
		remove_ideas = 	GXC_corvee_labour_system_idea
	}
	if = {
		limit = { has_idea = GXC_peasant_and_autarkic_reform }
		remove_ideas = 	GXC_peasant_and_autarkic_reform
	}
	if = {
		limit = { has_idea = GXC_peasant_and_free_trade_reform }
		remove_ideas = GXC_peasant_and_free_trade_reform
	}
	if = {
		limit = { has_idea = GXC_modernized_and_autarkic_reform }
		remove_ideas = 	GXC_modernized_and_autarkic_reform
	}
	if = {
		limit = { has_idea = GXC_modernized_and_free_trade_reform }
		remove_ideas = GXC_modernized_and_free_trade_reform
	}
}
```


---

<a id="gxc_expand_civil_service_effect"></a>
## GXC_expand_civil_service_effect — `GXC_expand_civil_service_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:2881–2956`

**Incoming references (1)**

- [GXC_expand_civil_service](GXC_focus_politics.md#gxc_expand_civil_service) · `common/national_focus/GXC focus (Liangguang).txt:8435` — `GXC_expand_civil_service_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_expand_civil_service_effect = {
	if = {
		limit = {
			GXC_ju_zheng = {
				OR = {
					is_country_leader = yes
					is_political_advisor = yes
				}
			}
			GXC_gu_yingfen = {
				OR = {
					is_political_advisor = yes
					is_country_leader = yes
				}
			}
			GXC_wu_chaoshu = { is_political_advisor = yes }
		}
		add_timed_idea = {
			idea = GXC_stimulated_civil_bureaucracy_max
			days = 200
		}
	}
	else_if = {
		limit = {
			count_triggers = {
				amount = 2
				GXC_ju_zheng = {
					OR = {
						is_country_leader = yes
						is_political_advisor = yes
					}
				}
				GXC_gu_yingfen = {
					OR = {
						is_political_advisor = yes
						is_country_leader = yes
					}
				}
				GXC_wu_chaoshu = { is_political_advisor = yes }
			}
		}
		add_timed_idea = {
			idea = GXC_stimulated_civil_bureaucracy_tier_2
			days = 150
		}
	}
	else_if = {
		limit = {
			OR = {
				GXC_ju_zheng = {
					OR = {
						is_country_leader = yes
						is_political_advisor = yes
					}
				}
				GXC_gu_yingfen = {
					OR = {
						is_political_advisor = yes
						is_country_leader = yes
					}
				}
				GXC_wu_chaoshu = { is_political_advisor = yes }
			}
		}
		add_timed_idea = {
			idea = GXC_stimulated_civil_bureaucracy
			days = 150
		}
	}
	else = {
		add_timed_idea = {
			idea = GXC_stimulated_civil_bureaucracy_weak
			days = 150
		}
	}
}
```


---

<a id="gxc_light_the_torch_of_the_future_effect"></a>
## GXC_light_the_torch_of_the_future_effect — `GXC_light_the_torch_of_the_future_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:2958–2987`

**Incoming references (1)**

- [GXC_light_the_torch_of_the_future](GXC_focus_politics.md#gxc_light_the_torch_of_the_future) · `common/national_focus/GXC focus (Liangguang).txt:7986` — `GXC_light_the_torch_of_the_future_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_light_the_torch_of_the_future_effect = {
	if = {
		limit = {
			GXC_yu_youren = { is_political_advisor = yes }
			GXC_zou_lu = { is_political_advisor = yes }
		}
		add_timed_idea = {
			idea = GXC_mass_education_efforts
			days = 250
		}
	}
	else_if = {
		limit = {
			OR = {
				GXC_yu_youren = { is_political_advisor = yes }
				GXC_zou_lu = { is_political_advisor = yes }
			}
		}
		add_timed_idea = {
			idea = GXC_mass_education_efforts
			days = 200
		}
	}
	else = {
		add_timed_idea = {
			idea = GXC_mass_education_efforts_poor
			days = 200
		}
	}
}
```


---

<a id="gxc_recruit_rf_endgame_generals_effect"></a>
## GXC_recruit_RF_endgame_generals_effect — `GXC_recruit_RF_endgame_generals_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:2993–3008`

**Incoming references (1)**

- [GXC.endgame.004](GXC_events_endgame.md#gxcendgame004) · `events/GXC events (Liangguang).txt:23159` — `GXC_recruit_RF_endgame_generals_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_recruit_RF_endgame_generals_effect = {
	if = {
		limit = {
			NOT = { has_character = CHI_zhang_fakui }
			NOT = { has_character = CHI_xue_yue }
		}
		CHI_zhang_fakui = { CHN_recruit_character_effect = yes }
		CHI_xue_yue = { CHN_recruit_character_effect = yes }
	}
	if = {
		limit = {
			ANQ_sun_liren = { has_character_flag = CHI_RCF_military_loyalist_flag }
		}
		ANQ_sun_liren = { CHN_recruit_character_effect = yes }
	}
}
```


---

<a id="gxc_enshrine_the_primacy_of_law_and_order_nanjing_effect"></a>
## GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3010–3019`

**Incoming references (27)**

- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3078` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3082` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3094` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3099` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3112` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3118` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3132` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3139` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3154` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3195` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3199` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3211` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3216` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3229` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3235` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3249` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3256` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3271` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3847` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3851` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3863` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3868` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3881` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3887` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3901` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3915` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3937` — `GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = {
	613 = { #Nanjing
		add_extra_state_shared_building_slots = 2
		add_building_construction = {
			type = industrial_complex
			level = 2
			instant_build = yes
		}
	}
}
```


---

<a id="gxc_enshrine_the_primacy_of_law_and_order_guangzhou_effect"></a>
## GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3020–3029`

**Incoming references (21)**

- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3095` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3100` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3113` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3119` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3133` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3140` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3155` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3212` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3217` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3230` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3236` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3250` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3257` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3272` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3864` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3869` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3882` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3888` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3902` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3916` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3938` — `GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = {
	592 = { #Guangzhou
		add_extra_state_shared_building_slots = 2
		add_building_construction = {
			type = industrial_complex
			level = 2
			instant_build = yes
		}
	}
}
```


---

<a id="gxc_enshrine_the_primacy_of_law_and_order_wuhan_effect"></a>
## GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect — `GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3030–3039`

**Incoming references (15)**

- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3114` — `GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3120` — `GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3134` — `GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3141` — `GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3156` — `GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3231` — `GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3237` — `GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3251` — `GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3258` — `GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3273` — `GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3883` — `GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3889` — `GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3903` — `GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3917` — `GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes`
- [GXC_national_economic_coordination_effect](GXC_effects.md#gxc_national_economic_coordination_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3939` — `GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = {
	1048 = { #Wuhan
		add_extra_state_shared_building_slots = 2
		add_building_construction = {
			type = industrial_complex
			level = 2
			instant_build = yes
		}
	}
}
```


---

<a id="gxc_enshrine_the_primacy_of_law_and_order_beijing_effect"></a>
## GXC_enshrine_the_primacy_of_law_and_order_beijing_effect — `GXC_enshrine_the_primacy_of_law_and_order_beijing_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3040–3049`

**Incoming references (6)**

- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3135` — `GXC_enshrine_the_primacy_of_law_and_order_beijing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3142` — `GXC_enshrine_the_primacy_of_law_and_order_beijing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_rights_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_rights_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3157` — `GXC_enshrine_the_primacy_of_law_and_order_beijing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3252` — `GXC_enshrine_the_primacy_of_law_and_order_beijing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3259` — `GXC_enshrine_the_primacy_of_law_and_order_beijing_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order_PPP_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_ppp_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3274` — `GXC_enshrine_the_primacy_of_law_and_order_beijing_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_enshrine_the_primacy_of_law_and_order_beijing_effect = {
	608 = { #Beijing
		add_extra_state_shared_building_slots = 2
		add_building_construction = {
			type = industrial_complex
			level = 2
			instant_build = yes
		}
	}
}
```


---

<a id="gxc_enshrine_the_primacy_of_law_and_order_rights_effect"></a>
## GXC_enshrine_the_primacy_of_law_and_order_rights_effect — `GXC_enshrine_the_primacy_of_law_and_order_rights_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3051–3167`

**Incoming references (3)**

- [GXC_financial_transparency](GXC_focus_later.md#gxc_financial_transparency) · `common/national_focus/GXC focus (Liangguang).txt:12477` — `GXC_enshrine_the_primacy_of_law_and_order_rights_effect = yes`
- [GXC_enshrine_the_primacy_of_law_and_order](GXC_focus_later.md#gxc_enshrine_the_primacy_of_law_and_order) · `common/national_focus/GXC focus (Liangguang).txt:20177` — `GXC_enshrine_the_primacy_of_law_and_order_rights_effect = yes`
- [GXC_training_of_the_four_rights](GXC_focus_later.md#gxc_training_of_the_four_rights) · `common/national_focus/GXC focus (Liangguang).txt:20767` — `GXC_enshrine_the_primacy_of_law_and_order_rights_effect = yes`

**Outgoing indexed references:** [GXC_enshrine_the_primacy_of_law_and_order_beijing_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_beijing_effect), [GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_guangzhou_effect), [GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_nanjing_effect), [GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_wuhan_effect)

**Original script (complete definition)**

```text
GXC_enshrine_the_primacy_of_law_and_order_rights_effect = {
	custom_effect_tooltip = GXC_enshrine_the_primacy_of_law_and_order_tt
	set_temp_variable = {
		GXC_enshrine_the_primacy_of_law_and_order_temp_var = {
			value = party_popularity@social_democrat
			add = party_popularity@social_liberal
			add = party_popularity@market_liberal
			add = party_popularity@social_conservative
			add = party_popularity@authoritarian_democrat
			multiply = 10 #Party Pop ranges from 0-1. Multiply it by ten so range is 0-10
			clamp = { min = 0 max = 10 }
			round = yes
		}
	}
	if = {
		limit = { check_variable = { GXC_enshrine_the_primacy_of_law_and_order_temp_var < 2 } }
		613 = { #Nanjing
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_enshrine_the_primacy_of_law_and_order_temp_var < 3 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_enshrine_the_primacy_of_law_and_order_temp_var < 4 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		592 = { #Guangzhou
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_enshrine_the_primacy_of_law_and_order_temp_var < 5 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_enshrine_the_primacy_of_law_and_order_temp_var < 6 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
		1048 = { #Wuhan
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_enshrine_the_primacy_of_law_and_order_temp_var < 7 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_enshrine_the_primacy_of_law_and_order_temp_var < 8 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes
		608 = { #Beijing
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_enshrine_the_primacy_of_law_and_order_temp_var < 9 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_beijing_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_enshrine_the_primacy_of_law_and_order_temp_var < 10 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_beijing_effect = yes
		602 = { #Changsha
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_enshrine_the_primacy_of_law_and_order_temp_var < 11 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_beijing_effect = yes
		602 = { #Changsha
			add_extra_state_shared_building_slots = 2
			add_building_construction = {
				type = industrial_complex
				level = 2
				instant_build = yes
			}
		}
	}
}
```


---

<a id="gxc_enshrine_the_primacy_of_law_and_order_ppp_effect"></a>
## GXC_enshrine_the_primacy_of_law_and_order_PPP_effect — `GXC_enshrine_the_primacy_of_law_and_order_PPP_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3169–3284`

**Incoming references (1)**

- [GXC_achieving_the_spirit_of_progress](GXC_focus_politics.md#gxc_achieving_the_spirit_of_progress) · `common/national_focus/GXC focus (Liangguang).txt:10665` — `GXC_enshrine_the_primacy_of_law_and_order_PPP_effect = yes`

**Outgoing indexed references:** [GXC_enshrine_the_primacy_of_law_and_order_beijing_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_beijing_effect), [GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_guangzhou_effect), [GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_nanjing_effect), [GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_wuhan_effect)

**Original script (complete definition)**

```text
GXC_enshrine_the_primacy_of_law_and_order_PPP_effect = {
	custom_effect_tooltip = GXC_enshrine_the_primacy_of_law_and_order_tt
	set_temp_variable = {
		GXC_enshrine_the_primacy_of_law_and_order_temp_var = {
			value = party_popularity@social_democrat
			add = party_popularity@social_liberal
			add = party_popularity@radical_socialist
			add = party_popularity@syndicalist
			multiply = 10 #Party Pop ranges from 0-1. Multiply it by ten so range is 0-10
			clamp = { min = 0 max = 10 }
			round = yes
		}
	}
	if = {
		limit = { check_variable = { GXC_enshrine_the_primacy_of_law_and_order_temp_var < 2 } }
		613 = { #Nanjing
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_enshrine_the_primacy_of_law_and_order_temp_var < 3 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_enshrine_the_primacy_of_law_and_order_temp_var < 4 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		592 = { #Guangzhou
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_enshrine_the_primacy_of_law_and_order_temp_var < 5 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_enshrine_the_primacy_of_law_and_order_temp_var < 6 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
		1048 = { #Wuhan
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_enshrine_the_primacy_of_law_and_order_temp_var < 7 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_enshrine_the_primacy_of_law_and_order_temp_var < 8 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes
		608 = { #Beijing
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_enshrine_the_primacy_of_law_and_order_temp_var < 9 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_beijing_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_enshrine_the_primacy_of_law_and_order_temp_var < 10 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_beijing_effect = yes
		602 = { #Changsha
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_enshrine_the_primacy_of_law_and_order_temp_var < 11 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_beijing_effect = yes
		602 = { #Changsha
			add_extra_state_shared_building_slots = 2
			add_building_construction = {
				type = industrial_complex
				level = 2
				instant_build = yes
			}
		}
	}
}
```


---

<a id="gxc_new_guangxi_unbowed_effect"></a>
## GXC_new_guangxi_unbowed_effect — `GXC_new_guangxi_unbowed_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3286–3302`

**Incoming references (1)**

- [GXC_new_guangxi_unbowed](GXC_focus_later.md#gxc_new_guangxi_unbowed) · `common/national_focus/GXC focus (Liangguang).txt:21598` — `GXC_new_guangxi_unbowed_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_new_guangxi_unbowed_effect = {
	custom_effect_tooltip = GXC_new_guangxi_unbowed_effect_tt
	custom_effect_tooltip = tooltip_white_line
	set_temp_variable = {
		GXC_ngx_opposition_influence_var = {
			value = party_popularity@social_democrat
			add = party_popularity@social_liberal
			add = party_popularity@market_liberal
			add = party_popularity@social_conservative
			add = party_popularity@authoritarian_democrat
			#GXC_ngx_opposition_influence_var should range from 0-1, greater depending on higher opposition
			multiply = -0.75 #GXC_ngx_opposition_influence_var should now range from -0.75-0, lower depending on higher opposition.
			clamp = { min = -1 max = 0 }
		}
	}
	add_stability = GXC_ngx_opposition_influence_var
}
```


---

<a id="gxc_promise_a_thorough_tutelage_effect"></a>
## GXC_promise_a_thorough_tutelage_effect — `GXC_promise_a_thorough_tutelage_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3304–3314`

**Incoming references (1)**

- [GXC_promise_a_thorough_tutelage](GXC_focus_later.md#gxc_promise_a_thorough_tutelage) · `common/national_focus/GXC focus (Liangguang).txt:21011` — `GXC_promise_a_thorough_tutelage_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_promise_a_thorough_tutelage_effect = {
	set_temp_variable = {
		GXC_stability_loss_temp_var = {
			value = 1
			subtract = party_popularity@authoritarian_democrat
			multiply = -1
			clamp = { min = -1 max = 0 }
		}
	}
	add_stability = GXC_stability_loss_temp_var
}
```


---

<a id="gxc_empowering_the_national_legislature_beijing_effect"></a>
## GXC_empowering_the_national_legislature_beijing_effect — `GXC_empowering_the_national_legislature_beijing_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3316–3320`

**Incoming references (3)**

- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3400` — `GXC_empowering_the_national_legislature_beijing_effect = yes`
- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3407` — `GXC_empowering_the_national_legislature_beijing_effect = yes`
- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3417` — `GXC_empowering_the_national_legislature_beijing_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_empowering_the_national_legislature_beijing_effect = {
	608 = { #Beijing
		add_extra_state_shared_building_slots = 2
	}
}
```


---

<a id="gxc_empowering_the_national_legislature_baoding_effect"></a>
## GXC_empowering_the_national_legislature_baoding_effect — `GXC_empowering_the_national_legislature_baoding_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3322–3326`

**Incoming references (5)**

- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3384` — `GXC_empowering_the_national_legislature_baoding_effect = yes`
- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3390` — `GXC_empowering_the_national_legislature_baoding_effect = yes`
- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3399` — `GXC_empowering_the_national_legislature_baoding_effect = yes`
- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3406` — `GXC_empowering_the_national_legislature_baoding_effect = yes`
- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3416` — `GXC_empowering_the_national_legislature_baoding_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_empowering_the_national_legislature_baoding_effect = {
	1048 = { #Baoding
		add_extra_state_shared_building_slots = 2
	}
}
```


---

<a id="gxc_empowering_the_national_legislature_guanzhong_effect"></a>
## GXC_empowering_the_national_legislature_guanzhong_effect — `GXC_empowering_the_national_legislature_guanzhong_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3328–3332`

**Incoming references (7)**

- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3370` — `GXC_empowering_the_national_legislature_guanzhong_effect = yes`
- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3375` — `GXC_empowering_the_national_legislature_guanzhong_effect = yes`
- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3383` — `GXC_empowering_the_national_legislature_guanzhong_effect = yes`
- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3389` — `GXC_empowering_the_national_legislature_guanzhong_effect = yes`
- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3398` — `GXC_empowering_the_national_legislature_guanzhong_effect = yes`
- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3405` — `GXC_empowering_the_national_legislature_guanzhong_effect = yes`
- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3415` — `GXC_empowering_the_national_legislature_guanzhong_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_empowering_the_national_legislature_guanzhong_effect = {
	799 = { #guanzhong
		add_extra_state_shared_building_slots = 2
	}
}
```


---

<a id="gxc_empowering_the_national_legislature_taiyuan_effect"></a>
## GXC_empowering_the_national_legislature_taiyuan_effect — `GXC_empowering_the_national_legislature_taiyuan_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3334–3338`

**Incoming references (9)**

- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3358` — `GXC_empowering_the_national_legislature_taiyuan_effect = yes`
- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3362` — `GXC_empowering_the_national_legislature_taiyuan_effect = yes`
- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3369` — `GXC_empowering_the_national_legislature_taiyuan_effect = yes`
- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3374` — `GXC_empowering_the_national_legislature_taiyuan_effect = yes`
- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3382` — `GXC_empowering_the_national_legislature_taiyuan_effect = yes`
- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3388` — `GXC_empowering_the_national_legislature_taiyuan_effect = yes`
- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3397` — `GXC_empowering_the_national_legislature_taiyuan_effect = yes`
- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3404` — `GXC_empowering_the_national_legislature_taiyuan_effect = yes`
- [GXC_empowering_the_national_legislature_effect](GXC_effects.md#gxc_empowering_the_national_legislature_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:3414` — `GXC_empowering_the_national_legislature_taiyuan_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_empowering_the_national_legislature_taiyuan_effect = {
	1072 = { #taiyuan
		add_extra_state_shared_building_slots = 2
	}
}
```


---

<a id="gxc_empowering_the_national_legislature_effect"></a>
## GXC_empowering_the_national_legislature_effect — `GXC_empowering_the_national_legislature_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3340–3422`

**Incoming references (1)**

- [GXC_empowering_the_national_legislature](GXC_focus_later.md#gxc_empowering_the_national_legislature) · `common/national_focus/GXC focus (Liangguang).txt:20432` — `GXC_empowering_the_national_legislature_effect = yes`

**Outgoing indexed references:** [GXC_empowering_the_national_legislature_baoding_effect](GXC_effects.md#gxc_empowering_the_national_legislature_baoding_effect), [GXC_empowering_the_national_legislature_beijing_effect](GXC_effects.md#gxc_empowering_the_national_legislature_beijing_effect), [GXC_empowering_the_national_legislature_guanzhong_effect](GXC_effects.md#gxc_empowering_the_national_legislature_guanzhong_effect), [GXC_empowering_the_national_legislature_taiyuan_effect](GXC_effects.md#gxc_empowering_the_national_legislature_taiyuan_effect)

**Original script (complete definition)**

```text
GXC_empowering_the_national_legislature_effect = {
	custom_effect_tooltip = GXC_empowering_the_national_legislature_tt
	set_temp_variable = {
		GXC_empowering_the_national_legislature_temp_var = {
			value = party_popularity@social_conservative
			multiply = 10 #Party Pop ranges from 0-1. Multiply it by ten so range is 0-10
			clamp = { min = 0 max = 10 }
			round = yes
		}
	}
	if = {
		limit = { check_variable = { GXC_empowering_the_national_legislature_temp_var < 2 } }
		1072 = { #Taiyuan
			add_extra_state_shared_building_slots = 1
		}
	}
	else_if = {
		limit = { check_variable = { GXC_empowering_the_national_legislature_temp_var < 3 } }
		GXC_empowering_the_national_legislature_taiyuan_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_empowering_the_national_legislature_temp_var < 4 } }
		GXC_empowering_the_national_legislature_taiyuan_effect = yes
		799 = { #Guanzhong
			add_extra_state_shared_building_slots = 1
		}
	}
	else_if = {
		limit = { check_variable = { GXC_empowering_the_national_legislature_temp_var < 5 } }
		GXC_empowering_the_national_legislature_taiyuan_effect = yes
		GXC_empowering_the_national_legislature_guanzhong_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_empowering_the_national_legislature_temp_var < 6 } }
		GXC_empowering_the_national_legislature_taiyuan_effect = yes
		GXC_empowering_the_national_legislature_guanzhong_effect = yes
		1048 = { #Baoding
			add_extra_state_shared_building_slots = 1
		}
	}
	else_if = {
		limit = { check_variable = { GXC_empowering_the_national_legislature_temp_var < 7 } }
		GXC_empowering_the_national_legislature_taiyuan_effect = yes
		GXC_empowering_the_national_legislature_guanzhong_effect = yes
		GXC_empowering_the_national_legislature_baoding_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_empowering_the_national_legislature_temp_var < 8 } }
		GXC_empowering_the_national_legislature_taiyuan_effect = yes
		GXC_empowering_the_national_legislature_guanzhong_effect = yes
		GXC_empowering_the_national_legislature_baoding_effect = yes
		608 = { #Beijing
			add_extra_state_shared_building_slots = 1
		}
	}
	else_if = {
		limit = { check_variable = { GXC_empowering_the_national_legislature_temp_var < 9 } }
		GXC_empowering_the_national_legislature_taiyuan_effect = yes
		GXC_empowering_the_national_legislature_guanzhong_effect = yes
		GXC_empowering_the_national_legislature_baoding_effect = yes
		GXC_empowering_the_national_legislature_beijing_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_empowering_the_national_legislature_temp_var < 10 } }
		GXC_empowering_the_national_legislature_taiyuan_effect = yes
		GXC_empowering_the_national_legislature_guanzhong_effect = yes
		GXC_empowering_the_national_legislature_baoding_effect = yes
		GXC_empowering_the_national_legislature_beijing_effect = yes
		597 = { #Jinan
			add_extra_state_shared_building_slots = 1
		}
	}
	else_if = {
		limit = { check_variable = { GXC_empowering_the_national_legislature_temp_var < 11 } }
		GXC_empowering_the_national_legislature_taiyuan_effect = yes
		GXC_empowering_the_national_legislature_guanzhong_effect = yes
		GXC_empowering_the_national_legislature_baoding_effect = yes
		GXC_empowering_the_national_legislature_beijing_effect = yes
		597 = { #Jinan
			add_extra_state_shared_building_slots = 2
		}
	}
}
```


---

<a id="gxc_dismantle_the_yellow_unions_effect"></a>
## GXC_dismantle_the_yellow_unions_effect — `GXC_dismantle_the_yellow_unions_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3424–3461`

**Incoming references (1)**

- [GXC_dismantle_the_yellow_unions](GXC_focus_politics.md#gxc_dismantle_the_yellow_unions) · `common/national_focus/GXC focus (Liangguang).txt:9578` — `GXC_dismantle_the_yellow_unions_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_dismantle_the_yellow_unions_effect = {
	592 = { #Guangzhou
		remove_building = {
			type = industrial_complex
			level = 2
		}
	}
	613 = { #Nanjing
		remove_building = {
			type = industrial_complex
			level = 1
		}
	}
	608 = { #Beijing
		remove_building = {
			type = industrial_complex
			level = 1
		}
	}
	if = {
		limit = { owns_state = 716 } #Shenyang
		716 = {
			remove_building = {
				type = industrial_complex
				level = 1
			}
		}
	}
	if = {
		limit = { owns_state = 743 } #Shanghai
		743 = {
			remove_building = {
				type = industrial_complex
				level = 2
			}
		}
	}
}
```


---

<a id="gxc_political_consultative_conference_effect"></a>
## GXC_political_consultative_conference_effect — `GXC_political_consultative_conference_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3463–3490`

**Incoming references (1)**

- [GXC_political_consultative_conference](GXC_focus_later.md#gxc_political_consultative_conference) · `common/national_focus/GXC focus (Liangguang).txt:20094` — `GXC_political_consultative_conference_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_political_consultative_conference_effect = {
	custom_effect_tooltip = GXC_political_consultative_conference_effect_tt
	custom_effect_tooltip = tooltip_white_line
	set_temp_variable = {
		GXC_democratic_influence_var = {
			value = party_popularity@social_liberal
			add = party_popularity@social_conservative
			divide = 3
		}
	}
	add_stability = GXC_democratic_influence_var

	set_temp_variable = {
		GXC_authoritarian_influence_var_neg_var = {
			value = party_popularity_100@paternal_autocrat
			add = party_popularity_100@national_populist
			add = party_popularity_100@authoritarian_democrat
			add = party_popularity_100@social_democrat
			multiply = -1
		}
	}
	add_political_power = GXC_authoritarian_influence_var_neg_var

	set_temp_variable = { GXC_paternal_autocrat_pop_temp_var = { value = party_popularity@paternal_autocrat multiply = -0.5 } }
	set_temp_variable = { GXC_national_populist_pop_temp_var = { value = party_popularity@national_populist multiply = -0.5 } }
	add_popularity = { ideology = paternal_autocrat popularity = GXC_paternal_autocrat_pop_temp_var }
	add_popularity = { ideology = national_populist popularity = GXC_national_populist_pop_temp_var }
}
```


---

<a id="gxc_cabinet_takes_the_lead_effect"></a>
## GXC_cabinet_takes_the_lead_effect — `GXC_cabinet_takes_the_lead_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3492–3534`

**Incoming references (1)**

- [GXC_the_cabinet_takes_the_lead](GXC_focus_later.md#gxc_the_cabinet_takes_the_lead) · `common/national_focus/GXC focus (Liangguang).txt:20332` — `GXC_cabinet_takes_the_lead_effect = yes`

**Outgoing indexed references:** [GXC_EDC_medium_effect](GXC_effects.md#gxc_edc_medium_effect), [GXC_RCF_medium_effect](GXC_effects.md#gxc_rcf_medium_effect), [GXC_WHC_medium_effect](GXC_effects.md#gxc_whc_medium_effect)

**Original script (complete definition)**

```text
GXC_cabinet_takes_the_lead_effect = {
	if = {
		limit = {
			GXC_lin_sen = { is_political_advisor = yes }
			GXC_hu_hanmin = { is_political_advisor = yes }
			GXC_wu_chaoshu = { is_political_advisor = yes }
		}
		add_timed_idea = {
			idea = GXC_cabinet_takes_the_lead_max
			days = 200
		}
		GXC_RCF_medium_effect = yes
		GXC_EDC_medium_effect = yes
		GXC_WHC_medium_effect = yes
	}
	else_if = {
		limit = {
			count_triggers = {
				amount = 2
				GXC_lin_sen = { is_political_advisor = yes }
				GXC_hu_hanmin = { is_political_advisor = yes }
				GXC_wu_chaoshu = { is_political_advisor = yes }
			}
		}
		add_timed_idea = {
			idea = GXC_cabinet_takes_the_lead_tier_2
			days = 150
		}
	}
	else_if = {
		limit = {
			OR = {
				GXC_lin_sen = { is_political_advisor = yes }
				GXC_hu_hanmin = { is_political_advisor = yes }
				GXC_wu_chaoshu = { is_political_advisor = yes }
			}
		}
		add_timed_idea = {
			idea = GXC_cabinet_takes_the_lead_tier_1
			days = 150
		}
	}
}
```


---

<a id="gxc_recruit_gmj_effect"></a>
## GXC_recruit_gmj_effect — `GXC_recruit_gmj_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3536–3555`

**Incoming references (1)**

- [GXC.endgame.122](GXC_events_endgame.md#gxcendgame122) · `events/GXC events (Liangguang).txt:24417` — `GXC_recruit_gmj_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_recruit_gmj_effect = {
	SHX = {
		SHX_feng_yuxiang = {
			CHN_recruit_character_effect = yes
			remove_second_in_command_role = yes
		}
		SHX_sun_yue = {
			CHN_recruit_character_effect = yes
			remove_second_in_command_role = yes
		}
		SHX_zhang_zizhong = { CHN_recruit_character_effect = yes }
		SHX_shang_zhen = {
			CHN_recruit_character_effect = yes
			remove_second_in_command_role = yes
			set_portraits = {
				army = { large = GFX_portrait_SHX_shang_zhen_army_large_kuomintang }
			}
		}
	}
}
```


---

<a id="gxc_recruit_psc_effect"></a>
## GXC_recruit_psc_effect — `GXC_recruit_psc_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3557–3602`

**Incoming references (1)**

- [GXC.endgame.122](GXC_events_endgame.md#gxcendgame122) · `events/GXC events (Liangguang).txt:24407` — `GXC_recruit_psc_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_recruit_psc_effect = {
	QIE = {
		QIE_huang_fu = { CHN_recruit_character_effect = yes }
		QIE_gu_zhongxiu = { CHN_recruit_character_effect = yes }
		QIE_liu_zhenhua = { CHN_recruit_character_effect = yes }
	}
	YUN = {
		if = {
			limit = { exists = no }
			YUN_li_genyuan = { custom_effect_tooltip = character_becomes_a_general }
			hidden_effect = { YUN_li_genyuan = { CHN_recruit_character_effect = yes } }
		}
	}
	custom_effect_tooltip = tooltip_white_line
	set_party_name = {
		ideology = market_liberal
		long_name = QIE_Old_PSC_party_long_tt
		name = GXC_Old_PSC_party
	}
	promote_character = {
		character = QIE_huang_fu
		ideology = market_liberal_subtype
	}
	hidden_effect = {
		set_party_name = {
			ideology = market_liberal
			long_name = GXC_Old_PSC_party_long
			name = GXC_Old_PSC_party
		}
		if = {
			limit = { GXC = { has_character = QIE_huang_fu } }
			if = {
				limit = { QIE_huang_fu = { NOT = { has_advisor_role = political_advisor } } }
				add_advisor_role = {
					character = QIE_huang_fu
					advisor = {
						slot = political_advisor
						idea_token = QIE_huang_fu_advisor
						desc = QIE_huang_fu_advisor_desc
						traits = { KR_hero_of_chinese_liberalism }
					}
				}
			}
		}
	}
}
```


---

<a id="gxc_recruit_beiyang_intellectuals_effect"></a>
## GXC_recruit_beiyang_intellectuals_effect — `GXC_recruit_beiyang_intellectuals_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3604–3636`

**Incoming references (1)**

- [GXC.endgame.122](GXC_events_endgame.md#gxcendgame122) · `events/GXC events (Liangguang).txt:24398` — `GXC_recruit_beiyang_intellectuals_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_recruit_beiyang_intellectuals_effect = {
	QIE = {
		QIE_hu_shih = { CHN_recruit_character_effect = yes }
		QIE_li_huang = { CHN_recruit_character_effect = yes }
		QIE_zeng_qi = { CHN_recruit_character_effect = yes }
		QIE_wang_chonghui = { CHN_recruit_character_effect = yes }
	}
	LEP = {
		LEP_ding_wenjiang = { CHN_recruit_character_effect = yes }
	}
	if = {
		limit = { HNN = { exists = no } }
		HNN = {
			HNN_huang_yanpei = { CHN_recruit_character_effect = yes }
		}
	}
	hidden_effect = {
		if = {
			limit = { GXC = { has_character = QIE_li_huang } }
			QIE_li_huang = {
				remove_civilian_advisor_roles = yes
				add_advisor_role = {
					advisor = {
						slot = political_advisor
						idea_token = QIE_li_huang_advisor
						desc = QIE_li_huang_sic_desc
						traits = { KR_pragmatic_statesman }
					}
				}
			}
		}
	}
}
```


---

<a id="gxc_a_china_safe_for_liberalism_effect"></a>
## GXC_a_china_safe_for_liberalism_effect — `GXC_a_china_safe_for_liberalism_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3638–3683`

**Incoming references (1)**

- [GXC_a_china_safe_for_liberalism](GXC_focus_later.md#gxc_a_china_safe_for_liberalism) · `common/national_focus/GXC focus (Liangguang).txt:20014` — `GXC_a_china_safe_for_liberalism_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_a_china_safe_for_liberalism_effect = {
	QIE = {
		QIE_hu_shih = { CHN_recruit_character_effect = yes }
		QIE_li_huang = { CHN_recruit_character_effect = yes }
		QIE_huang_fu = { CHN_recruit_character_effect = yes }
		QIE_gu_zhongxiu = { CHN_recruit_character_effect = yes }
		QIE_wang_chonghui = { CHN_recruit_character_effect = yes }
	}
	if = {
		limit = { HNN = { exists = no } }
		HNN = {
			HNN_huang_yanpei = { CHN_recruit_character_effect = yes }
		}
	}
	hidden_effect = {
		if = {
			limit = { GXC = { has_character = QIE_li_huang } }
			QIE_li_huang = {
				remove_civilian_advisor_roles = yes
				add_advisor_role = {
					advisor = {
						slot = political_advisor
						idea_token = QIE_li_huang_advisor
						desc = QIE_li_huang_sic_desc
						traits = { KR_pragmatic_statesman }
					}
				}
			}
		}
		if = {
			limit = { GXC = { has_character = QIE_huang_fu } }
			if = {
				limit = { QIE_huang_fu = { NOT = { has_advisor_role = political_advisor } } }
				add_advisor_role = {
					character = QIE_huang_fu
					advisor = {
						slot = political_advisor
						idea_token = QIE_huang_fu_advisor
						desc = QIE_huang_fu_advisor_desc
						traits = { KR_hero_of_chinese_liberalism }
					}
				}
			}
		}
	}
}
```


---

<a id="gxc_vigilance_against_the_eternal_threat_effect"></a>
## GXC_vigilance_against_the_eternal_threat_effect — `GXC_vigilance_against_the_eternal_threat_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3685–3743`

**Incoming references (1)**

- [GXC_vigilance_against_the_eternal_threat](GXC_focus_later.md#gxc_vigilance_against_the_eternal_threat) · `common/national_focus/GXC focus (Liangguang).txt:20515` — `GXC_vigilance_against_the_eternal_threat_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_vigilance_against_the_eternal_threat_effect = {
	if = {
		limit = { NOT = { has_character = GXC_huang_xuchu } }
		GXC_huang_xuchu = { CHN_recruit_character_effect = yes }
	}
	if = {
		limit = { NOT = { has_character = GXC_bai_chongxi } }
		GXC_bai_chongxi = { CHN_recruit_character_effect = yes }
	}
	if = {
		limit = {
			NOT = { has_character = YUN_he_yingqin }
			NOT = { country_exists = YUN }
		}
		YUN = { YUN_he_yingqin = { CHN_recruit_character_effect = yes } }
	}
	if = {
		limit = {
			NOT = { has_character = YUN_gu_zhutong }
			NOT = { country_exists = YUN }
		}
		YUN = { YUN_gu_zhutong = { CHN_recruit_character_effect = yes } }
	}
	if = {
		limit = {
			NOT = { has_character = YUN_jiang_dingwen }
			NOT = { country_exists = YUN }
		}
		YUN = { YUN_jiang_dingwen = { CHN_recruit_character_effect = yes } }
	}
	if = {
		limit = {
			NOT = { has_character = YUN_liu_zhi }
			NOT = { country_exists = YUN }
		}
		YUN = { YUN_liu_zhi = { CHN_recruit_character_effect = yes } }
	}
	if = {
		limit = {
			NOT = { has_character = YUN_chen_lifu }
			NOT = { country_exists = YUN }
		}
		YUN = { YUN_chen_lifu = { CHN_recruit_character_effect = yes } }
	}
	if = {
		limit = {
			NOT = { has_character = YUN_chen_guofu }
			NOT = { country_exists = YUN }
		}
		YUN = { YUN_chen_guofu = { CHN_recruit_character_effect = yes } }
	}
	if = {
		limit = {
			NOT = { has_character = YUN_dai_jitao }
			NOT = { country_exists = YUN }
		}
		YUN = { YUN_dai_jitao = { CHN_recruit_character_effect = yes } }
	}
}
```


---

<a id="gxc_a_coalition_for_tomorrow_effect"></a>
## GXC_a_coalition_for_tomorrow_effect — `GXC_a_coalition_for_tomorrow_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3745–3778`

**Incoming references (1)**

- [GXC_a_coalition_for_tomorrow](GXC_focus_later.md#gxc_a_coalition_for_tomorrow) · `common/national_focus/GXC focus (Liangguang).txt:19988` — `GXC_a_coalition_for_tomorrow_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_a_coalition_for_tomorrow_effect = {
	if = {
		limit = { NOT = { has_character = CHI_chen_duxiu } }
		CHI = { CHI_chen_duxiu = { CHN_recruit_character_effect = yes } }
	}
	if = {
		limit = { NOT = { has_character = CHI_chen_youren } }
		CHI = { CHI_cai_yuanpei = { CHN_recruit_character_effect = yes } }
	}
	if = {
		limit = { NOT = { has_character = CHI_li_jishen } }
		CHI = { CHI_li_jishen = { CHN_recruit_character_effect = yes } }
	}
	if = {
		limit = { NOT = { has_character = CHI_huang_qixiang } }
		CHI = { CHI_huang_qixiang = { CHN_recruit_character_effect = yes } }
	}
	hidden_effect = {
		if = {
			limit = { GXC = { has_character = CHI_chen_duxiu } }
			CHI_chen_duxiu = {
				remove_civilian_advisor_roles = yes
				add_advisor_role = {
					advisor = {
						slot = political_advisor
						idea_token = CHI_chen_duxiu_advisor
						desc = CHI_chen_duxiu_sic_desc
						traits = { KR_union_advocate }
					}
				}
			}
		}
	}
}
```


---

<a id="gxc_set_up_socialist_agencies"></a>
## GXC_set_up_socialist_agencies — `GXC_set_up_socialist_agencies`

`common/scripted_effects/GXC effects (Liangguang).txt:3780–3818`

**Incoming references (1)**

- [GXC_in_the_dark_of_the_night](GXC_focus_politics.md#gxc_in_the_dark_of_the_night) · `common/national_focus/GXC focus (Liangguang).txt:8669` — `GXC_set_up_socialist_agencies = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_set_up_socialist_agencies = {
	if = {
		limit = {
			has_dlc_lar = no
			CHI = { has_country_flag = CHI_chose_teke_flag }
		}
		add_political_power = 50
		add_ideas = CHI_teke_idea
	}
	else_if = {
		limit = {
			has_dlc_lar = no
			CHI = { has_country_flag = CHI_chose_bis_flag }
		}
		add_political_power = 50
		add_ideas = CHI_bis_idea
	}
	else_if = {
		limit = {
			has_dlc_lar = no
			CHI = { has_country_flag = CHI_chose_mss_flag }
		}
		add_political_power = 50
		add_ideas = CHI_mss_idea
	}
	else_if = {
		limit = { has_intelligence_agency = no }
		create_intelligence_agency = yes
	}
	else_if = {
		limit = { NOT = { has_done_agency_upgrade = upgrade_form_department } }
		upgrade_intelligence_agency = upgrade_form_department
	}
	else_if = {
		limit = { NOT = { has_done_agency_upgrade = upgrade_psycho_warfare } }
		upgrade_intelligence_agency = upgrade_psycho_warfare
	}
	else = { add_political_power = 50 }
}
```


---

<a id="gxc_national_economic_coordination_effect"></a>
## GXC_national_economic_coordination_effect — `GXC_national_economic_coordination_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3820–3957`

**Incoming references (1)**

- [GXC_national_economic_coordination](GXC_focus_later.md#gxc_national_economic_coordination) · `common/national_focus/GXC focus (Liangguang).txt:11889` — `GXC_national_economic_coordination_effect = yes`

**Outgoing indexed references:** [GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_guangzhou_effect), [GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_nanjing_effect), [GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect](GXC_effects.md#gxc_enshrine_the_primacy_of_law_and_order_wuhan_effect)

**Original script (complete definition)**

```text
GXC_national_economic_coordination_effect = {
	custom_effect_tooltip = GXC_national_economic_coordination_effect_tt
	set_temp_variable = {
		GXC_national_economic_coordination_temp_var = {
			value = party_popularity@social_democrat
			add = party_popularity@social_liberal
			add = party_popularity@market_liberal
			add = party_popularity@social_conservative
			add = party_popularity@authoritarian_democrat
			multiply = 10 #Party Pop ranges from 0-1. Multiply it by ten so range is 0-10
			clamp = { min = 0 max = 10 }
			round = yes
		}
	}
	if = {
		limit = { check_variable = { GXC_national_economic_coordination_temp_var < 2 } }
		613 = { #Nanjing
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_national_economic_coordination_temp_var < 3 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_national_economic_coordination_temp_var < 4 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		592 = { #Guangzhou
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_national_economic_coordination_temp_var < 5 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_national_economic_coordination_temp_var < 6 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
		1048 = { #Wuhan
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_national_economic_coordination_temp_var < 7 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_national_economic_coordination_temp_var < 8 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes
		596 = { #Hangzhou
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_national_economic_coordination_temp_var < 9 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes
		596 = { #Hangzhou
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 2
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_national_economic_coordination_temp_var < 10 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes
		596 = { #Hangzhou
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 2
				instant_build = yes
			}
		}
		602 = { #Changsha
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_national_economic_coordination_temp_var < 11 } }
		GXC_enshrine_the_primacy_of_law_and_order_nanjing_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_guangzhou_effect = yes
		GXC_enshrine_the_primacy_of_law_and_order_wuhan_effect = yes
		596 = { #Hangzhou
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 2
				instant_build = yes
			}
		}
		602 = { #Changsha
			add_extra_state_shared_building_slots = 2
			add_building_construction = {
				type = industrial_complex
				level = 2
				instant_build = yes
			}
		}
	}
}
```


---

<a id="gxc_absolute_freedom_in_education_effect"></a>
## GXC_absolute_freedom_in_education_effect — `GXC_absolute_freedom_in_education_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:3959–4000`

**Incoming references (1)**

- [GXC_absolute_freedom_in_education](GXC_focus_later.md#gxc_absolute_freedom_in_education) · `common/national_focus/GXC focus (Liangguang).txt:12266` — `GXC_absolute_freedom_in_education_effect = yes`

**Outgoing indexed references:** [UPC_CDL_large_effect](UPC_effects.md#upc_cdl_large_effect), [UPC_REP_medium_effect](UPC_effects.md#upc_rep_medium_effect)

**Original script (complete definition)**

```text
GXC_absolute_freedom_in_education_effect = {
	if = {
		limit = {
			QIE_hu_shih = { is_political_advisor = yes }
			GXC_zhang_junmai = { is_political_advisor = yes }
			HNN_huang_yanpei = { is_political_advisor = yes }
		}
		add_timed_idea = {
			idea = GXC_absolute_freedom_in_education_idea_3
			days = 200
		}
		UPC_REP_medium_effect = yes
		UPC_CDL_large_effect = yes
	}
	else_if = {
		limit = {
			count_triggers = {
				amount = 2
				GXC_zhang_junmai = { is_political_advisor = yes }
				HNN_huang_yanpei = { is_political_advisor = yes }
				QIE_hu_shih = { is_political_advisor = yes }
			}
		}
		add_timed_idea = {
			idea = GXC_absolute_freedom_in_education_idea_2
			days = 150
		}
	}
	else_if = {
		limit = {
			OR = {
				GXC_zhang_junmai = { is_political_advisor = yes }
				QIE_hu_shih = { is_political_advisor = yes }
				HNN_huang_yanpei = { is_political_advisor = yes }
			}
		}
		add_timed_idea = {
			idea = GXC_absolute_freedom_in_education_idea
			days = 150
		}
	}
}
```


---

<a id="gxc_democratic_literati_effect"></a>
## GXC_democratic_literati_effect — `GXC_democratic_literati_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:4002–4041`

**Incoming references (1)**

- [GXC_a_new_democratic_literati](GXC_focus_later.md#gxc_a_new_democratic_literati) · `common/national_focus/GXC focus (Liangguang).txt:12155` — `GXC_democratic_literati_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_democratic_literati_effect = {
	if = {
		limit = {
			GXC_xu_fulin = { is_political_advisor = yes }
			SZC_Zhang_lan = { is_political_advisor = yes }
			QIE_shen_junru = { is_political_advisor = yes }
		}
		add_timed_idea = {
			idea = GXC_rule_of_the_democratic_literati_3
			days = 200
		}
	}
	else_if = {
		limit = {
			count_triggers = {
				amount = 2
				QIE_shen_junru = { is_political_advisor = yes }
				SZC_Zhang_lan = { is_political_advisor = yes }
				GXC_xu_fulin = { is_political_advisor = yes }
			}
		}
		add_timed_idea = {
			idea = GXC_rule_of_the_democratic_literati_2
			days = 150
		}
	}
	else_if = {
		limit = {
			OR = {
				QIE_shen_junru = { is_political_advisor = yes }
				GXC_xu_fulin = { is_political_advisor = yes }
				SZC_Zhang_lan = { is_political_advisor = yes }
			}
		}
		add_timed_idea = {
			idea = GXC_rule_of_the_democratic_literati_0
			days = 150
		}
	}
}
```


---

<a id="gxc_disarming_provincial_warlords_nanjing_effect"></a>
## GXC_disarming_provincial_warlords_nanjing_effect — `GXC_disarming_provincial_warlords_nanjing_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:4043–4052`

**Incoming references (18)**

- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4106` — `GXC_disarming_provincial_warlords_nanjing_effect = yes`
- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4110` — `GXC_disarming_provincial_warlords_nanjing_effect = yes`
- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4122` — `GXC_disarming_provincial_warlords_nanjing_effect = yes`
- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4127` — `GXC_disarming_provincial_warlords_nanjing_effect = yes`
- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4140` — `GXC_disarming_provincial_warlords_nanjing_effect = yes`
- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4146` — `GXC_disarming_provincial_warlords_nanjing_effect = yes`
- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4160` — `GXC_disarming_provincial_warlords_nanjing_effect = yes`
- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4167` — `GXC_disarming_provincial_warlords_nanjing_effect = yes`
- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4182` — `GXC_disarming_provincial_warlords_nanjing_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4498` — `GXC_disarming_provincial_warlords_nanjing_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4502` — `GXC_disarming_provincial_warlords_nanjing_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4514` — `GXC_disarming_provincial_warlords_nanjing_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4519` — `GXC_disarming_provincial_warlords_nanjing_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4532` — `GXC_disarming_provincial_warlords_nanjing_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4538` — `GXC_disarming_provincial_warlords_nanjing_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4552` — `GXC_disarming_provincial_warlords_nanjing_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4559` — `GXC_disarming_provincial_warlords_nanjing_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4574` — `GXC_disarming_provincial_warlords_nanjing_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_disarming_provincial_warlords_nanjing_effect = {
	613 = { #Nanjing
		add_extra_state_shared_building_slots = 1
		add_building_construction = {
			type = arms_factory
			level = 1
			instant_build = yes
		}
	}
}
```


---

<a id="gxc_disarming_provincial_warlords_guangzhou_effect"></a>
## GXC_disarming_provincial_warlords_guangzhou_effect — `GXC_disarming_provincial_warlords_guangzhou_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:4053–4062`

**Incoming references (14)**

- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4123` — `GXC_disarming_provincial_warlords_guangzhou_effect = yes`
- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4128` — `GXC_disarming_provincial_warlords_guangzhou_effect = yes`
- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4141` — `GXC_disarming_provincial_warlords_guangzhou_effect = yes`
- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4147` — `GXC_disarming_provincial_warlords_guangzhou_effect = yes`
- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4161` — `GXC_disarming_provincial_warlords_guangzhou_effect = yes`
- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4168` — `GXC_disarming_provincial_warlords_guangzhou_effect = yes`
- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4183` — `GXC_disarming_provincial_warlords_guangzhou_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4515` — `GXC_disarming_provincial_warlords_guangzhou_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4520` — `GXC_disarming_provincial_warlords_guangzhou_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4533` — `GXC_disarming_provincial_warlords_guangzhou_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4539` — `GXC_disarming_provincial_warlords_guangzhou_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4553` — `GXC_disarming_provincial_warlords_guangzhou_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4560` — `GXC_disarming_provincial_warlords_guangzhou_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4575` — `GXC_disarming_provincial_warlords_guangzhou_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_disarming_provincial_warlords_guangzhou_effect = {
	592 = { #Guangzhou
		add_extra_state_shared_building_slots = 1
		add_building_construction = {
			type = arms_factory
			level = 1
			instant_build = yes
		}
	}
}
```


---

<a id="gxc_disarming_provincial_warlords_wuhan_effect"></a>
## GXC_disarming_provincial_warlords_wuhan_effect — `GXC_disarming_provincial_warlords_wuhan_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:4063–4072`

**Incoming references (10)**

- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4142` — `GXC_disarming_provincial_warlords_wuhan_effect = yes`
- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4148` — `GXC_disarming_provincial_warlords_wuhan_effect = yes`
- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4162` — `GXC_disarming_provincial_warlords_wuhan_effect = yes`
- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4169` — `GXC_disarming_provincial_warlords_wuhan_effect = yes`
- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4184` — `GXC_disarming_provincial_warlords_wuhan_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4534` — `GXC_disarming_provincial_warlords_wuhan_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4540` — `GXC_disarming_provincial_warlords_wuhan_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4554` — `GXC_disarming_provincial_warlords_wuhan_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4561` — `GXC_disarming_provincial_warlords_wuhan_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4576` — `GXC_disarming_provincial_warlords_wuhan_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_disarming_provincial_warlords_wuhan_effect = {
	1048 = { #Wuhan
		add_extra_state_shared_building_slots = 1
		add_building_construction = {
			type = arms_factory
			level = 1
			instant_build = yes
		}
	}
}
```


---

<a id="gxc_disarming_provincial_warlords_beijing_effect"></a>
## GXC_disarming_provincial_warlords_beijing_effect — `GXC_disarming_provincial_warlords_beijing_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:4073–4082`

**Incoming references (6)**

- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4163` — `GXC_disarming_provincial_warlords_beijing_effect = yes`
- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4170` — `GXC_disarming_provincial_warlords_beijing_effect = yes`
- [GXC_disarming_provincial_warlords_effect](GXC_effects.md#gxc_disarming_provincial_warlords_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4185` — `GXC_disarming_provincial_warlords_beijing_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4555` — `GXC_disarming_provincial_warlords_beijing_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4562` — `GXC_disarming_provincial_warlords_beijing_effect = yes`
- [GXC_constructing_a_singular_economic_organ_effect](GXC_effects.md#gxc_constructing_a_singular_economic_organ_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4577` — `GXC_disarming_provincial_warlords_beijing_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_disarming_provincial_warlords_beijing_effect = {
	608 = { #Beijing
		add_extra_state_shared_building_slots = 1
		add_building_construction = {
			type = arms_factory
			level = 1
			instant_build = yes
		}
	}
}
```


---

<a id="gxc_disarming_provincial_warlords_effect"></a>
## GXC_disarming_provincial_warlords_effect — `GXC_disarming_provincial_warlords_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:4083–4195`

**Incoming references (1)**

- [GXC_disarming_provincial_warlords](GXC_focus_later.md#gxc_disarming_provincial_warlords) · `common/national_focus/GXC focus (Liangguang).txt:13682` — `GXC_disarming_provincial_warlords_effect = yes`

**Outgoing indexed references:** [GXC_disarming_provincial_warlords_beijing_effect](GXC_effects.md#gxc_disarming_provincial_warlords_beijing_effect), [GXC_disarming_provincial_warlords_guangzhou_effect](GXC_effects.md#gxc_disarming_provincial_warlords_guangzhou_effect), [GXC_disarming_provincial_warlords_nanjing_effect](GXC_effects.md#gxc_disarming_provincial_warlords_nanjing_effect), [GXC_disarming_provincial_warlords_wuhan_effect](GXC_effects.md#gxc_disarming_provincial_warlords_wuhan_effect)

**Original script (complete definition)**

```text
GXC_disarming_provincial_warlords_effect = {
	custom_effect_tooltip = GXC_disarming_provincial_warlords_effect_tt
	set_temp_variable = {
		GXC_disarming_provincial_warlords_var = {
			value = party_popularity@paternal_autocrat
			multiply = 10 #Party Pop ranges from 0-1. Multiply it by ten so range is 0-10
			clamp = { min = 0 max = 10 }
			round = yes
		}
	}
	if = {
		limit = { check_variable = { GXC_disarming_provincial_warlords_var < 2 } }
		613 = { #Nanjing
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = arms_factory
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_disarming_provincial_warlords_var < 3 } }
		GXC_disarming_provincial_warlords_nanjing_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_disarming_provincial_warlords_var < 4 } }
		GXC_disarming_provincial_warlords_nanjing_effect = yes
		592 = { #Guangzhou
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = arms_factory
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_disarming_provincial_warlords_var < 5 } }
		GXC_disarming_provincial_warlords_nanjing_effect = yes
		GXC_disarming_provincial_warlords_guangzhou_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_disarming_provincial_warlords_var < 6 } }
		GXC_disarming_provincial_warlords_nanjing_effect = yes
		GXC_disarming_provincial_warlords_guangzhou_effect = yes
		1048 = { #Wuhan
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = arms_factory
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_disarming_provincial_warlords_var < 7 } }
		GXC_disarming_provincial_warlords_nanjing_effect = yes
		GXC_disarming_provincial_warlords_guangzhou_effect = yes
		GXC_disarming_provincial_warlords_wuhan_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_disarming_provincial_warlords_var < 8 } }
		GXC_disarming_provincial_warlords_nanjing_effect = yes
		GXC_disarming_provincial_warlords_guangzhou_effect = yes
		GXC_disarming_provincial_warlords_wuhan_effect = yes
		608 = { #Beijing
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = arms_factory
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_disarming_provincial_warlords_var < 9 } }
		GXC_disarming_provincial_warlords_nanjing_effect = yes
		GXC_disarming_provincial_warlords_guangzhou_effect = yes
		GXC_disarming_provincial_warlords_wuhan_effect = yes
		GXC_disarming_provincial_warlords_beijing_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_disarming_provincial_warlords_var < 10 } }
		GXC_disarming_provincial_warlords_nanjing_effect = yes
		GXC_disarming_provincial_warlords_guangzhou_effect = yes
		GXC_disarming_provincial_warlords_wuhan_effect = yes
		GXC_disarming_provincial_warlords_beijing_effect = yes
		602 = { #Changsha
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = arms_factory
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_disarming_provincial_warlords_var < 11 } }
		GXC_disarming_provincial_warlords_nanjing_effect = yes
		GXC_disarming_provincial_warlords_guangzhou_effect = yes
		GXC_disarming_provincial_warlords_wuhan_effect = yes
		GXC_disarming_provincial_warlords_beijing_effect = yes
		602 = { #Changsha
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = arms_factory
				level = 1
				instant_build = yes
			}
		}
	}
}
```


---

<a id="gxc_fulfilling_our_social_promises_effect"></a>
## GXC_fulfilling_our_social_promises_effect — `GXC_fulfilling_our_social_promises_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:4197–4247`

**Incoming references (1)**

- [GXC_fulfilling_our_social_promises](GXC_focus_later.md#gxc_fulfilling_our_social_promises) · `common/national_focus/GXC focus (Liangguang).txt:13744` — `GXC_fulfilling_our_social_promises_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_fulfilling_our_social_promises_effect = {
	custom_effect_tooltip = GXC_fulfilling_our_social_promises_tt
	set_temp_variable = {
		GXC_fulfilling_our_social_promises_base_temp_var = {
			value = party_popularity@social_liberal
			add = party_popularity@authoritarian_democrat
			add = party_popularity@paternal_autocrat
			multiply = 5
			clamp = { min = 0 max = 10 }
			round = yes
		}
	}

	if = {
		limit = { check_variable = { GXC_fulfilling_our_social_promises_base_temp_var < 2 } }
		YUN_revolutionary_datong_aut_dem_nanjing_effect = yes #To save code repetition I am reusing the CCC effects
	}
	else_if = {
		limit = { check_variable = { GXC_fulfilling_our_social_promises_base_temp_var < 4 } }
		YUN_revolutionary_datong_aut_dem_nanjing_effect = yes
		YUN_revolutionary_datong_aut_dem_guangzhou_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_fulfilling_our_social_promises_base_temp_var < 6 } }
		YUN_revolutionary_datong_aut_dem_nanjing_effect = yes
		YUN_revolutionary_datong_aut_dem_guangzhou_effect = yes
		YUN_revolutionary_datong_aut_dem_wuhan_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_fulfilling_our_social_promises_base_temp_var < 8 } }
		YUN_revolutionary_datong_aut_dem_nanjing_effect = yes
		YUN_revolutionary_datong_aut_dem_guangzhou_effect = yes
		YUN_revolutionary_datong_aut_dem_wuhan_effect = yes
		YUN_revolutionary_datong_aut_dem_beijing_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_fulfilling_our_social_promises_base_temp_var < 11 } }
		YUN_revolutionary_datong_aut_dem_nanjing_effect = yes
		YUN_revolutionary_datong_aut_dem_guangzhou_effect = yes
		YUN_revolutionary_datong_aut_dem_wuhan_effect = yes
		YUN_revolutionary_datong_aut_dem_beijing_effect = yes
		602 = { #Changsha
			add_extra_state_shared_building_slots = 2
			add_building_construction = {
				type = industrial_complex
				level = 2
				instant_build = yes
			}
		}
	}
}
```


---

<a id="gxc_promoting_social_justice_kunming_effect"></a>
## GXC_promoting_social_justice_kunming_effect — `GXC_promoting_social_justice_kunming_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:4249–4258`

**Incoming references (3)**

- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4388` — `GXC_promoting_social_justice_kunming_effect = yes`
- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4395` — `GXC_promoting_social_justice_kunming_effect = yes`
- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4410` — `GXC_promoting_social_justice_kunming_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_promoting_social_justice_kunming_effect = {
	325 = { #Kunming
		increase_state_category_by_two_levels = yes
		add_building_construction = {
			type = industrial_complex
			level = 1
			instant_build = yes
		}
	}
}
```


---

<a id="gxc_promoting_social_justice_nanning_effect"></a>
## GXC_promoting_social_justice_nanning_effect — `GXC_promoting_social_justice_nanning_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:4260–4269`

**Incoming references (7)**

- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4348` — `GXC_promoting_social_justice_nanning_effect = yes`
- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4353` — `GXC_promoting_social_justice_nanning_effect = yes`
- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4366` — `GXC_promoting_social_justice_nanning_effect = yes`
- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4372` — `GXC_promoting_social_justice_nanning_effect = yes`
- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4386` — `GXC_promoting_social_justice_nanning_effect = yes`
- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4393` — `GXC_promoting_social_justice_nanning_effect = yes`
- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4408` — `GXC_promoting_social_justice_nanning_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_promoting_social_justice_nanning_effect = {
	594 = { #Nanning
		increase_state_category_by_two_levels = yes
		add_building_construction = {
			type = industrial_complex
			level = 1
			instant_build = yes
		}
	}
}
```


---

<a id="gxc_promoting_social_justice_changsha_effect"></a>
## GXC_promoting_social_justice_changsha_effect — `GXC_promoting_social_justice_changsha_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:4271–4280`

**Incoming references (5)**

- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4367` — `GXC_promoting_social_justice_changsha_effect = yes`
- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4373` — `GXC_promoting_social_justice_changsha_effect = yes`
- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4387` — `GXC_promoting_social_justice_changsha_effect = yes`
- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4394` — `GXC_promoting_social_justice_changsha_effect = yes`
- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4409` — `GXC_promoting_social_justice_changsha_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_promoting_social_justice_changsha_effect = {
	602 = { #Changsha
		increase_state_category_by_two_levels = yes
		add_building_construction = {
			type = industrial_complex
			level = 1
			instant_build = yes
		}
	}
}
```


---

<a id="gxc_promoting_social_justice_wuhan_effect"></a>
## GXC_promoting_social_justice_wuhan_effect — `GXC_promoting_social_justice_wuhan_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:4282–4291`

**Incoming references (1)**

- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4411` — `GXC_promoting_social_justice_wuhan_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_promoting_social_justice_wuhan_effect = {
	1048 = { #Wuhan
		increase_state_category_by_two_levels = yes
		add_building_construction = {
			type = industrial_complex
			level = 1
			instant_build = yes
		}
	}
}
```


---

<a id="gxc_promoting_social_justice_guangzhou_effect"></a>
## GXC_promoting_social_justice_guangzhou_effect — `GXC_promoting_social_justice_guangzhou_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:4293–4302`

**Incoming references (9)**

- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4331` — `GXC_promoting_social_justice_guangzhou_effect = yes`
- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4335` — `GXC_promoting_social_justice_guangzhou_effect = yes`
- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4347` — `GXC_promoting_social_justice_guangzhou_effect = yes`
- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4352` — `GXC_promoting_social_justice_guangzhou_effect = yes`
- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4365` — `GXC_promoting_social_justice_guangzhou_effect = yes`
- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4371` — `GXC_promoting_social_justice_guangzhou_effect = yes`
- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4385` — `GXC_promoting_social_justice_guangzhou_effect = yes`
- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4392` — `GXC_promoting_social_justice_guangzhou_effect = yes`
- [GXC_promoting_social_justice_effect](GXC_effects.md#gxc_promoting_social_justice_effect) · `common/scripted_effects/GXC effects (Liangguang).txt:4407` — `GXC_promoting_social_justice_guangzhou_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_promoting_social_justice_guangzhou_effect = {
	592 = { #Guangzhou
		increase_state_category_by_two_levels = yes
		add_building_construction = {
			type = industrial_complex
			level = 1
			instant_build = yes
		}
	}
}
```


---

<a id="gxc_promoting_social_justice_effect"></a>
## GXC_promoting_social_justice_effect — `GXC_promoting_social_justice_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:4304–4413`

**Incoming references (1)**

- [GXC_promoting_social_justice](GXC_focus_later.md#gxc_promoting_social_justice) · `common/national_focus/GXC focus (Liangguang).txt:13435` — `GXC_promoting_social_justice_effect = yes`

**Outgoing indexed references:** [GXC_promoting_social_justice_changsha_effect](GXC_effects.md#gxc_promoting_social_justice_changsha_effect), [GXC_promoting_social_justice_guangzhou_effect](GXC_effects.md#gxc_promoting_social_justice_guangzhou_effect), [GXC_promoting_social_justice_kunming_effect](GXC_effects.md#gxc_promoting_social_justice_kunming_effect), [GXC_promoting_social_justice_nanning_effect](GXC_effects.md#gxc_promoting_social_justice_nanning_effect), [GXC_promoting_social_justice_wuhan_effect](GXC_effects.md#gxc_promoting_social_justice_wuhan_effect)

**Original script (complete definition)**

```text
GXC_promoting_social_justice_effect = {
	custom_effect_tooltip = GXC_promote_social_justice_tt
	set_temp_variable = {
		GXC_promoting_social_justice_temp_var = {
			value = party_popularity@social_democrat
			add = party_popularity@social_liberal
			add = party_popularity@market_liberal
			add = party_popularity@social_conservative
			add = party_popularity@authoritarian_democrat
			multiply = 5
			clamp = { min = 0 max = 10 }
			round = yes
		}
	}
	if = {
		limit = { check_variable = { GXC_promoting_social_justice_temp_var < 2 } }
		592 = { #Guangzhou
			add_extra_state_shared_building_slots = 2
			add_building_construction = {
				type = industrial_complex
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_promoting_social_justice_temp_var < 3 } }
		GXC_promoting_social_justice_guangzhou_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_promoting_social_justice_temp_var < 4 } }
		GXC_promoting_social_justice_guangzhou_effect = yes
		594 = { #Nanning
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_promoting_social_justice_temp_var < 5 } }
		GXC_promoting_social_justice_guangzhou_effect = yes
		GXC_promoting_social_justice_nanning_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_promoting_social_justice_temp_var < 6 } }
		GXC_promoting_social_justice_guangzhou_effect = yes
		GXC_promoting_social_justice_nanning_effect = yes
		602 = { #Changsha
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_promoting_social_justice_temp_var < 7 } }
		GXC_promoting_social_justice_guangzhou_effect = yes
		GXC_promoting_social_justice_nanning_effect = yes
		GXC_promoting_social_justice_changsha_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_promoting_social_justice_temp_var < 8 } }
		GXC_promoting_social_justice_guangzhou_effect = yes
		GXC_promoting_social_justice_nanning_effect = yes
		GXC_promoting_social_justice_changsha_effect = yes
		325 = { #Kunming
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_promoting_social_justice_temp_var < 9 } }
		GXC_promoting_social_justice_guangzhou_effect = yes
		GXC_promoting_social_justice_nanning_effect = yes
		GXC_promoting_social_justice_changsha_effect = yes
		GXC_promoting_social_justice_kunming_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_promoting_social_justice_temp_var < 10 } }
		GXC_promoting_social_justice_guangzhou_effect = yes
		GXC_promoting_social_justice_nanning_effect = yes
		GXC_promoting_social_justice_changsha_effect = yes
		GXC_promoting_social_justice_kunming_effect = yes
		1048 = { #Wuhan
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = industrial_complex
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_promoting_social_justice_temp_var < 11 } }
		GXC_promoting_social_justice_guangzhou_effect = yes
		GXC_promoting_social_justice_nanning_effect = yes
		GXC_promoting_social_justice_changsha_effect = yes
		GXC_promoting_social_justice_kunming_effect = yes
		GXC_promoting_social_justice_wuhan_effect = yes
	}
}
```


---

<a id="gxc_purge_the_yue_clique"></a>
## GXC_purge_the_yue_clique — `GXC_purge_the_yue_clique`

`common/scripted_effects/GXC effects (Liangguang).txt:4415–4455`

**Incoming references (1)**

- [GXC.endgame.511](GXC_events_endgame.md#gxcendgame511) · `events/GXC events (Liangguang).txt:26667` — `GXC_purge_the_yue_clique = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_purge_the_yue_clique = {
	custom_effect_tooltip = characters_will_be_retired
	character_list_tooltip = {
		limit = {
			OR = {
				is_character = GXC_xiong_lue
				is_character = GXC_ye_ju
				is_character = GXC_ma_yuhang
				is_character = GXC_luo_xianxiang
				is_character = GXC_ge_zhaohuang
				is_character = GXC_hong_zhaolin
				is_character = GXC_weng_shiliang
				is_character = GXC_yang_kunru
				is_character = GXC_zhong_xiunan
				is_character = GXC_chen_lianbo
				is_character = GXC_lin_douwen
				is_character = GXC_zhong_xiunan
			}
		}
	}
	hidden_effect = {
		every_character = {
			limit = {
				OR = {
					is_character = GXC_xiong_lue
					is_character = GXC_ye_ju
					is_character = GXC_ma_yuhang
					is_character = GXC_luo_xianxiang
					is_character = GXC_ge_zhaohuang
					is_character = GXC_hong_zhaolin
					is_character = GXC_weng_shiliang
					is_character = GXC_yang_kunru
					is_character = GXC_zhong_xiunan
					is_character = GXC_chen_lianbo
					is_character = GXC_lin_douwen
				}
			}
			retire = yes
		}
	}
}
```


---

<a id="gxc_purge_the_anti_yue_plotters"></a>
## GXC_purge_the_anti_yue_plotters — `GXC_purge_the_anti_yue_plotters`

`common/scripted_effects/GXC effects (Liangguang).txt:4457–4472`

**Incoming references (1)**

- [GXC.endgame.512](GXC_events_endgame.md#gxcendgame512) · `events/GXC events (Liangguang).txt:26723` — `GXC_purge_the_anti_yue_plotters = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_purge_the_anti_yue_plotters = {
	custom_effect_tooltip = characters_will_be_retired
	every_character = {
		limit = {
			OR = {
				has_character_flag = YUN_CMS_character_flag
				has_character_flag = CHI_RCF_military_loyalist_flag
				has_character_flag = GXC_PPP_character_flag
				has_character_flag = GXC_DSP_character_flag
				is_character = GXC_lin_hu
				is_character = GXC_liu_zhenhuan
			}
		}
		retire = yes
	}
}
```


---

<a id="gxc_constructing_a_singular_economic_organ_effect"></a>
## GXC_constructing_a_singular_economic_organ_effect — `GXC_constructing_a_singular_economic_organ_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:4474–4587`

**Incoming references (1)**

- [GXC_constructing_a_single_economic_organ](GXC_focus_later.md#gxc_constructing_a_single_economic_organ) · `common/national_focus/GXC focus (Liangguang).txt:16071` — `GXC_constructing_a_singular_economic_organ_effect = yes`

**Outgoing indexed references:** [GXC_disarming_provincial_warlords_beijing_effect](GXC_effects.md#gxc_disarming_provincial_warlords_beijing_effect), [GXC_disarming_provincial_warlords_guangzhou_effect](GXC_effects.md#gxc_disarming_provincial_warlords_guangzhou_effect), [GXC_disarming_provincial_warlords_nanjing_effect](GXC_effects.md#gxc_disarming_provincial_warlords_nanjing_effect), [GXC_disarming_provincial_warlords_wuhan_effect](GXC_effects.md#gxc_disarming_provincial_warlords_wuhan_effect)

**Original script (complete definition)**

```text
GXC_constructing_a_singular_economic_organ_effect = {
	custom_effect_tooltip = GXC_constructing_a_single_economic_organ_effect_tt
	set_temp_variable = {
		GXC_constructing_a_singular_economic_organ_var = {
			value = party_popularity@authoritarian_democrat
			add = party_popularity@social_conservative
			multiply = 10 #Party Pop ranges from 0-1. Multiply it by ten so range is 0-10
			clamp = { min = 0 max = 10 }
			round = yes
		}
	}
	if = {
		limit = { check_variable = { GXC_constructing_a_singular_economic_organ_var < 2 } }
		613 = { #Nanjing
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = arms_factory
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_constructing_a_singular_economic_organ_var < 3 } }
		GXC_disarming_provincial_warlords_nanjing_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_constructing_a_singular_economic_organ_var < 4 } }
		GXC_disarming_provincial_warlords_nanjing_effect = yes
		592 = { #Guangzhou
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = arms_factory
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_constructing_a_singular_economic_organ_var < 5 } }
		GXC_disarming_provincial_warlords_nanjing_effect = yes
		GXC_disarming_provincial_warlords_guangzhou_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_constructing_a_singular_economic_organ_var < 6 } }
		GXC_disarming_provincial_warlords_nanjing_effect = yes
		GXC_disarming_provincial_warlords_guangzhou_effect = yes
		1048 = { #Wuhan
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = arms_factory
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_constructing_a_singular_economic_organ_var < 7 } }
		GXC_disarming_provincial_warlords_nanjing_effect = yes
		GXC_disarming_provincial_warlords_guangzhou_effect = yes
		GXC_disarming_provincial_warlords_wuhan_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_constructing_a_singular_economic_organ_var < 8 } }
		GXC_disarming_provincial_warlords_nanjing_effect = yes
		GXC_disarming_provincial_warlords_guangzhou_effect = yes
		GXC_disarming_provincial_warlords_wuhan_effect = yes
		608 = { #Beijing
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = arms_factory
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_constructing_a_singular_economic_organ_var < 9 } }
		GXC_disarming_provincial_warlords_nanjing_effect = yes
		GXC_disarming_provincial_warlords_guangzhou_effect = yes
		GXC_disarming_provincial_warlords_wuhan_effect = yes
		GXC_disarming_provincial_warlords_beijing_effect = yes
	}
	else_if = {
		limit = { check_variable = { GXC_constructing_a_singular_economic_organ_var < 10 } }
		GXC_disarming_provincial_warlords_nanjing_effect = yes
		GXC_disarming_provincial_warlords_guangzhou_effect = yes
		GXC_disarming_provincial_warlords_wuhan_effect = yes
		GXC_disarming_provincial_warlords_beijing_effect = yes
		602 = { #Changsha
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = arms_factory
				level = 1
				instant_build = yes
			}
		}
	}
	else_if = {
		limit = { check_variable = { GXC_constructing_a_singular_economic_organ_var < 11 } }
		GXC_disarming_provincial_warlords_nanjing_effect = yes
		GXC_disarming_provincial_warlords_guangzhou_effect = yes
		GXC_disarming_provincial_warlords_wuhan_effect = yes
		GXC_disarming_provincial_warlords_beijing_effect = yes
		602 = { #Changsha
			add_extra_state_shared_building_slots = 1
			add_building_construction = {
				type = arms_factory
				level = 1
				instant_build = yes
			}
		}
	}
}
```


---

<a id="gxc_new_republic_effect"></a>
## GXC_new_republic_effect — `GXC_new_republic_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:4589–4604`

**Incoming references (2)**

- [GXC_cult_of_the_young_marshal](GXC_focus_later.md#gxc_cult_of_the_young_marshal) · `common/national_focus/GXC focus (Liangguang).txt:16674` — `GXC_new_republic_effect = yes`
- [GXC_primacy_of_the_military_arm](GXC_focus_later.md#gxc_primacy_of_the_military_arm) · `common/national_focus/GXC focus (Liangguang).txt:16700` — `GXC_new_republic_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_new_republic_effect = {
	if = {
		limit = { has_idea = GXC_a_new_republic }
		swap_ideas = {
			remove_idea = GXC_a_new_republic
			add_idea = GXC_a_new_republic_1
		}
	}
	else_if = {
		limit = { has_idea = GXC_a_new_republic_1 }
		swap_ideas = {
			remove_idea = GXC_a_new_republic_1
			add_idea = GXC_a_new_republic_2
		}
	}
}
```


---

<a id="gxc_clear_popular_support_effect"></a>
## GXC_clear_popular_support_effect — `GXC_clear_popular_support_effect`

`common/scripted_effects/GXC effects (Liangguang).txt:4606–4653`

**Incoming references (3)**

- external · `events/01 China events.txt:14787` — `GXC_clear_popular_support_effect = yes`
- external · `events/01 China events.txt:15131` — `GXC_clear_popular_support_effect = yes`
- external · `events/01 China events.txt:16126` — `GXC_clear_popular_support_effect = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_clear_popular_support_effect = {
	remove_ideas = {
		GXC_KMT_popular_support_1
		GXC_KMT_popular_support_2
		GXC_KMT_popular_support_3
		GXC_KMT_popular_support_4
		GXC_KMT_popular_support_5

		GXC_KMT_popular_support_iron_necked_liberalism
		GXC_KMT_popular_support_western_hills_ascendant
		GXC_KMT_popular_support_harmonious_tutelage
		GXC_KMT_popular_support_exceptional_tutelage
		GXC_KMT_popular_support_revolutionary_diarchy
		GXC_KMT_popular_support_citizen_soldier_stratocracy
		GXC_KMT_popular_support_rule_of_the_heroic_general
		GXC_KMT_popular_support_third_way_ascendant
		GXC_KMT_popular_support_supervision_of_the_king_of_peasants

		GXC_UPC_popular_support_1
		GXC_UPC_popular_support_2
		GXC_UPC_popular_support_3
		GXC_UPC_popular_support_4
		GXC_UPC_popular_support_5

		GXC_UPC_popular_support_the_party_of_washington
		GXC_UPC_popular_support_republic_of_yin_and_yang
		GXC_UPC_popular_support_socialism_of_all_mankind
		GXC_UPC_popular_support_democracy_by_decree
		GXC_UPC_popular_support_the_party_in_pursuit_of_democracy
		GXC_UPC_popular_support_the_new_revolution
		GXC_UPC_popular_support_the_new_democratic_norm
		GXC_UPC_popular_support_harmonious_state_machine
		GXC_UPC_popular_support_governed_under_the_gun

		GXC_NPA_popular_support_1
		GXC_NPA_popular_support_2
		GXC_NPA_popular_support_3
		GXC_NPA_popular_support_4
		GXC_NPA_popular_support_5

		GXC_NPA_popular_support_unbridled_modernisers
		GXC_NPA_popular_support_rule_of_the_iron_men
		GXC_NPA_popular_support_the_young_consul
		GXC_NPA_popular_support_sword_of_progress
		GXC_NPA_popular_support_the_chinese_plutocracy
		GXC_NPA_popular_support_apostles_of_democracy
	}
}
```


---

<a id="gxc_create_nra_defectors_template"></a>
## GXC_create_NRA_defectors_template — `GXC_create_NRA_defectors_template`

`common/scripted_effects/GXC effects (Liangguang).txt:4655–4692`

**Incoming references (2)**

- external · `common/national_focus/YUN focus (Yunnan).txt:13568` — `GXC_create_NRA_defectors_template = yes`
- [GXC_reorganise_nra_defectors](GXC_focus_politics.md#gxc_reorganise_nra_defectors) · `common/national_focus/GXC focus (Liangguang).txt:6565` — `GXC_create_NRA_defectors_template = yes`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
GXC_create_NRA_defectors_template = {
	if = {
		limit = { NOT = { has_country_flag = unlocked_subunit_militia } }
		set_country_flag = unlocked_subunit_militia
		enable_tech_militias = yes
	}
	custom_override_tooltip = {
		tooltip = {
			localization_key = tooltip_create_division_template
			NAME = "NRA Defectors"
			LINE_1 = { localization_key = line_battalion_tt NAME = militia ICON = GFX_unit_militia_icon_small COUNT = 6 }
			SUPPORT_1 = { localization_key = support_battalion_tt NAME = recon ICON = GFX_unit_recon_icon_small }
			SUPPORT_2 = { localization_key = support_battalion_tt NAME = engineer ICON = GFX_unit_engineer_icon_small }
			SUPPORT_3 = { localization_key = support_battalion_tt NAME = artillery ICON = GFX_unit_artillery_icon_small }
		}
		if = {
			limit = { has_template = "NRA Defectors" }
			delete_unit_template_and_units = { division_template = "NRA Defectors" disband = yes } #No cheating
		}
		division_template = {
			name = "NRA Defectors"
			division_names_group = CHI_GAR_01
			regiments = {
				militia = { x = 0 y = 0 }
				militia = { x = 0 y = 1 }
				militia = { x = 0 y = 2 }
				militia = { x = 1 y = 0 }
				militia = { x = 1 y = 1 }
				militia = { x = 1 y = 2 }
			}
			support = {
				recon = { x = 0 y = 0 }
				engineer = { x = 0 y = 1 }
				artillery = { x = 0 y = 2 }
			}
		}
	}
}
```

