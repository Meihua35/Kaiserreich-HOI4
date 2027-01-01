# Focus → decisions → events: timing crosswalk

[Contents](README.md). These are direct textual relationships, including conditional branches, not a claim of guaranteed runtime availability. Raw focus cost units (not days). Read each linked full block for prerequisites, alternative branches, scopes, and cancellation. Decision cost can be variable; `days_remove` is project duration and `days_mission_timeout` a mission deadline.

## Focuses that explicitly schedule events or interact with decisions/missions

| Focus | Cost | Event IDs referenced | Mission or targeted-decision commands |
|---|---:|---|---|
| [GXC_integrate_provincial_security_forces](GXC_focus_military.md#gxc_integrate_provincial_security_forces) | 6 | [GXC.earlygame.000](GXC_events_earlygame.md#gxcearlygame000), [GXC.earlygame.001](GXC_events_earlygame.md#gxcearlygame001), [GXC.earlygame.002](GXC_events_earlygame.md#gxcearlygame002), [GXC.earlygame.003](GXC_events_earlygame.md#gxcearlygame003) | — |
| [GXC_embrace_the_guangxi_style](GXC_focus_military.md#gxc_embrace_the_guangxi_style) | 6 | [GXC.earlygame.010](GXC_events_earlygame.md#gxcearlygame010), [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) | — |
| [GXC_merge_army_and_militia](GXC_focus_military.md#gxc_merge_army_and_militia) | 6 | [GXC.earlygame.116](GXC_events_earlygame.md#gxcearlygame116) | activate_targeted_decision = { target = ROOT decision = GXC_add_support_recon } |
| [GXC_militia_cadre_academy](GXC_focus_military.md#gxc_militia_cadre_academy) | 6 | [GXC.earlygame.052](GXC_events_earlygame.md#gxcearlygame052) | — |
| [GXC_threefold_self_reliance_policy](GXC_focus_military.md#gxc_threefold_self_reliance_policy) | 6 | [GXC.earlygame.054](GXC_events_earlygame.md#gxcearlygame054), [GXC.earlygame.117](GXC_events_earlygame.md#gxcearlygame117) | — |
| [GXC_unify_the_volunteer_and_conscription_system](GXC_focus_military.md#gxc_unify_the_volunteer_and_conscription_system) | 6 | [GXC.earlygame.051](GXC_events_earlygame.md#gxcearlygame051) | — |
| [GXC_encapsulating_the_warrior_society](GXC_focus_military.md#gxc_encapsulating_the_warrior_society) | 6 | [GXC.earlygame.012](GXC_events_earlygame.md#gxcearlygame012) | activate_targeted_decision = { target = 594 decision = GXC_recruit_militias } #Nanning; activate_targeted_decision = { target = 592 decision = GXC_recruit_militias } #Guangzhou; activate_targeted_decision = { target = 325 decision = GXC_recruit_militias } #Kunming; activate_targeted_decision = { target = 603 decision = GXC_recruit_militias } #Guizhou; activate_targeted_decision = { target = 602 decision = GXC_recruit_militias } #Hunan; activate_targeted_decision = { target = 605 decision = GXC_recruit_militias } #Sichuan; activate_targeted_decision = { target = 283 decision = GXC_recruit_militias } #Gansu; activate_targeted_decision = { target = 1045 decision = GXC_recruit_militias } #Qinghai; activate_targeted_decision = { target = 348 decision = GXC_recruit_militias } #Ningxia; activate_targeted_decision = { target = 617 decision = GXC_recruit_militias } #Xinjiang; activate_targeted_decision = { target = 799 decision = GXC_recruit_militias } #Shaanxi; activate_targeted_decision = { target = 1072 decision = GXC_recruit_militias } #Shanxi; activate_targeted_decision = { target = 1059 decision = GXC_recruit_militias } #Henan; activate_targeted_decision = { target = 1048 decision = GXC_recruit_militias } #Hubei; activate_targeted_decision = { target = 608 decision = GXC_recruit_militias } #Zhili; activate_targeted_decision = { target = 621 decision = GXC_recruit_militias } #Suiyuan; activate_targeted_decision = { target = 612 decision = GXC_recruit_militias } #Chahar; activate_targeted_decision = { target = 610 decision = GXC_recruit_militias } #Jehol; activate_targeted_decision = { target = 716 decision = GXC_recruit_militias } #Fengtian; activate_targeted_decision = { target = 885 decision = GXC_recruit_militias } #Jilin; activate_targeted_decision = { target = 714 decision = GXC_recruit_militias } #Heilongjiang; activate_targeted_decision = { target = 597 decision = GXC_recruit_militias } #Shandong; activate_targeted_decision = { target = 613 decision = GXC_recruit_militias } #Jiangsu; activate_targeted_decision = { target = 606 decision = GXC_recruit_militias } #Anhui; activate_targeted_decision = { target = 596 decision = GXC_recruit_militias } #Zhejiang; activate_targeted_decision = { target = 595 decision = GXC_recruit_militias } #Fujian; activate_targeted_decision = { target = 600 decision = GXC_recruit_militias } #Jiangxi; activate_targeted_decision = { target = 322 decision = GXC_recruit_militias } #Tibet; activate_targeted_decision = { target = 330 decision = GXC_recruit_militias } #Mongolia; activate_targeted_decision = { target = 524 decision = GXC_recruit_militias } #Taiwan; activate_targeted_decision = { target = 601 decision = GXC_recruit_militias } #Xikiang |
| [GXC_from_a_budding_flower_may_ferocity_grow](GXC_focus_military.md#gxc_from_a_budding_flower_may_ferocity_grow) | 6 | [GXC.earlygame.053](GXC_events_earlygame.md#gxcearlygame053) | — |
| [GXC_building_the_eliteheer](GXC_focus_military.md#gxc_building_the_eliteheer) | 6 | [GXC.earlygame.020](GXC_events_earlygame.md#gxcearlygame020) | — |
| [GXC_song_and_dance_of_the_military_confucius](GXC_focus_military.md#gxc_song_and_dance_of_the_military_confucius) | 6 | [GXC.earlygame.021](GXC_events_earlygame.md#gxcearlygame021), [GXC.earlygame.121](GXC_events_earlygame.md#gxcearlygame121) | — |
| [GXC_modern_engineering_corps](GXC_focus_military.md#gxc_modern_engineering_corps) | 6 | [GXC.earlygame.106](GXC_events_earlygame.md#gxcearlygame106) | — |
| [GXC_thorough_logistical_chain](GXC_focus_military.md#gxc_thorough_logistical_chain) | 6 | [GXC.earlygame.022](GXC_events_earlygame.md#gxcearlygame022) | — |
| [GXC_local_officer_initiative](GXC_focus_military.md#gxc_local_officer_initiative) | 6 | [GXC.earlygame.105](GXC_events_earlygame.md#gxcearlygame105) | — |
| [GXC_legacy_of_whampoa](GXC_focus_military.md#gxc_legacy_of_whampoa) | 6 | [GXC.earlygame.030](GXC_events_earlygame.md#gxcearlygame030), [GXC.earlygame.070](GXC_events_earlygame.md#gxcearlygame070), [GXC.earlygame.111](GXC_events_earlygame.md#gxcearlygame111) | — |
| [GXC_will_wins_wars](GXC_focus_military.md#gxc_will_wins_wars) | 6 | [GXC.earlygame.071](GXC_events_earlygame.md#gxcearlygame071) | — |
| [GXC_exalt_the_martyrs](GXC_focus_military.md#gxc_exalt_the_martyrs) | 6 | [GXC.earlygame.031](GXC_events_earlygame.md#gxcearlygame031), [GXC.earlygame.112](GXC_events_earlygame.md#gxcearlygame112) | — |
| [GXC_the_renaissance_of_methodology](GXC_focus_military.md#gxc_the_renaissance_of_methodology) | 6 | [GXC.earlygame.073](GXC_events_earlygame.md#gxcearlygame073) | — |
| [GXC_quality_at_the_forefront](GXC_focus_military.md#gxc_quality_at_the_forefront) | 6 | [GXC.earlygame.072](GXC_events_earlygame.md#gxcearlygame072) | — |
| [GXC_constituting_tradition](GXC_focus_military.md#gxc_constituting_tradition) | 5 | [GXC.earlygame.032](GXC_events_earlygame.md#gxcearlygame032) | — |
| [GXC_spirit_of_the_country](GXC_focus_military.md#gxc_spirit_of_the_country) | 6 | [GXC.earlygame.074](GXC_events_earlygame.md#gxcearlygame074), [GXC.earlygame.113](GXC_events_earlygame.md#gxcearlygame113) | — |
| [GXC_secure_foreign_benefactors](GXC_focus_military.md#gxc_secure_foreign_benefactors) | 7 | [GXC.earlygame.041](GXC_events_earlygame.md#gxcearlygame041) | — |
| [GXC_swell_military_production](GXC_focus_military.md#gxc_swell_military_production) | 7 | — | activate_targeted_decision = { target = GXC decision = CHN_build_guangxi_arsenal } #Nanning; activate_targeted_decision = { target = GXC decision = CHN_refurbish_the_shijing_arsenal } #Nanning |
| [GXC_combine_the_aviation_programs](GXC_focus_military.md#gxc_combine_the_aviation_programs) | 7 | [GXC.earlygame.042](GXC_events_earlygame.md#gxcearlygame042) | — |
| [GXC_recall_the_pilot_trainers](GXC_focus_military.md#gxc_recall_the_pilot_trainers) | 4 | [GXC.earlygame.043](GXC_events_earlygame.md#gxcearlygame043) | — |
| [GXC_construct_aircraft_plants](GXC_focus_military.md#gxc_construct_aircraft_plants) | 6 | — | activate_targeted_decision = { target = GXC decision = CHN_build_guangxi_aircraft_assembly_plant } |
| [GXC_expand_guangdong_naval_academy](GXC_focus_military.md#gxc_expand_guangdong_naval_academy) | 6 | [GXC.earlygame.044](GXC_events_earlygame.md#gxcearlygame044), [GXC.earlygame.090](GXC_events_earlygame.md#gxcearlygame090), [GXC.earlygame.100](GXC_events_earlygame.md#gxcearlygame100) | — |
| [GXC_initiate_economic_stabilisation](GXC_focus_economy.md#gxc_initiate_economic_stabilisation) | 4 | [GXC.introgame.400](GXC_events_introgame.md#gxcintrogame400) | activate_mission = GXC_agricultural_stabilisation_mission_timer; activate_mission = GXC_industrial_stabilisation_mission_timer |
| [GXC_raise_miscellaneous_taxes_and_levies](GXC_focus_economy.md#gxc_raise_miscellaneous_taxes_and_levies) | 4 | — | add_days_mission_timeout = {; add_days_mission_timeout = { |
| [GXC_manipulate_the_liangguang_yuan](GXC_focus_economy.md#gxc_manipulate_the_liangguang_yuan) | 4 | — | add_days_mission_timeout = { |
| [GXC_bail_out_failing_industries](GXC_focus_economy.md#gxc_bail_out_failing_industries) | 4 | — | add_days_mission_timeout = { |
| [GXC_pare_military_spending](GXC_focus_economy.md#gxc_pare_military_spending) | 4 | — | add_days_mission_timeout = {; add_days_mission_timeout = { |
| [GXC_simplify_tax_and_duties](GXC_focus_economy.md#gxc_simplify_tax_and_duties) | 4 | [GXC.earlygame.203](GXC_events_earlygame.md#gxcearlygame203), [GXC.earlygame.301](GXC_events_earlygame.md#gxcearlygame301) | — |
| [GXC_rural_educational_effort](GXC_focus_economy.md#gxc_rural_educational_effort) | 5 | [GXC.earlygame.202](GXC_events_earlygame.md#gxcearlygame202) | — |
| [GXC_expand_guangdong_university](GXC_focus_economy.md#gxc_expand_guangdong_university) | 8 | [GXC.earlygame.251](GXC_events_earlygame.md#gxcearlygame251), [GXC.earlygame.308](GXC_events_earlygame.md#gxcearlygame308) | — |
| [GXC_the_good_earth](GXC_focus_economy.md#gxc_the_good_earth) | 5 | [GXC.earlygame.307](GXC_events_earlygame.md#gxcearlygame307) | — |
| [GXC_land_rent_caps](GXC_focus_economy.md#gxc_land_rent_caps) | 8 | [GXC.earlygame.220](GXC_events_earlygame.md#gxcearlygame220), [GXC.earlygame.221](GXC_events_earlygame.md#gxcearlygame221) | — |
| [GXC_negotiate_with_peasants_association](GXC_focus_economy.md#gxc_negotiate_with_peasants_association) | 4 | [GXC.earlygame.224](GXC_events_earlygame.md#gxcearlygame224) | — |
| [GXC_the_guangdong_cooperative_plan](GXC_focus_economy.md#gxc_the_guangdong_cooperative_plan) | 8 | [GXC.earlygame.270](GXC_events_earlygame.md#gxcearlygame270) | — |
| [GXC_farmers_bank_of_guangxi](GXC_focus_economy.md#gxc_farmers_bank_of_guangxi) | 4 | [GXC.earlygame.222](GXC_events_earlygame.md#gxcearlygame222) | GXC = { activate_targeted_decision = { target = PREV decision = china_generic_land_reform_decision } } |
| [GXC_promote_harmonious_land_cooperation](GXC_focus_economy.md#gxc_promote_harmonious_land_cooperation) | 8 | [GXC.earlygame.273](GXC_events_earlygame.md#gxcearlygame273) | — |
| [GXC_ally_with_the_sugar_barons](GXC_focus_economy.md#gxc_ally_with_the_sugar_barons) | 4 | [GXC.earlygame.223](GXC_events_earlygame.md#gxcearlygame223) | — |
| [GXC_harness_southern_industrial_might](GXC_focus_economy.md#gxc_harness_southern_industrial_might) | 5 | [GXC.earlygame.300](GXC_events_earlygame.md#gxcearlygame300) | — |
| [GXC_develop_guangdongs_rails](GXC_focus_economy.md#gxc_develop_guangdongs_rails) | 5 | [GXC.earlygame.302](GXC_events_earlygame.md#gxcearlygame302) | — |
| [GXC_domestic_textile_industries](GXC_focus_economy.md#gxc_domestic_textile_industries) | 8 | [GXC.earlygame.309](GXC_events_earlygame.md#gxcearlygame309) | — |
| [GXC_wealth_of_the_hinterlands](GXC_focus_economy.md#gxc_wealth_of_the_hinterlands) | 5 | — | activate_targeted_decision = { target = 800 decision = GXC_Fuguo_Coal_Mine } |
| [GXC_addressing_the_urban_plight](GXC_focus_economy.md#gxc_addressing_the_urban_plight) | 5 | [GXC.earlygame.250](GXC_events_earlygame.md#gxcearlygame250), [GXC.earlygame.290](GXC_events_earlygame.md#gxcearlygame290), [GXC.earlygame.310](GXC_events_earlygame.md#gxcearlygame310) | — |
| [GXC_promote_pearl_river_trade](GXC_focus_economy.md#gxc_promote_pearl_river_trade) | 5 | [GXC.earlygame.240](GXC_events_earlygame.md#gxcearlygame240) | — |
| [GXC_protect_trade_balance](GXC_focus_economy.md#gxc_protect_trade_balance) | 8 | [GXC.earlygame.291](GXC_events_earlygame.md#gxcearlygame291) | — |
| [GXC_mobilise_the_guangzhou_syndicates](GXC_focus_economy.md#gxc_mobilise_the_guangzhou_syndicates) | 5 | [GXC.earlygame.241](GXC_events_earlygame.md#gxcearlygame241), [GXC.earlygame.305](GXC_events_earlygame.md#gxcearlygame305) | — |
| [GXC_nationalise_foreign_assets](GXC_focus_economy.md#gxc_nationalise_foreign_assets) | 5 | [GXC.earlygame.292](GXC_events_earlygame.md#gxcearlygame292), [GXC.earlygame.306](GXC_events_earlygame.md#gxcearlygame306) | — |
| [GXC_facilitating_exports](GXC_focus_economy.md#gxc_facilitating_exports) | 5 | [GXC.earlygame.304](GXC_events_earlygame.md#gxcearlygame304) | — |
| [GXC_alliance_with_the_merchants](GXC_focus_economy.md#gxc_alliance_with_the_merchants) | 5 | [GXC.earlygame.242](GXC_events_earlygame.md#gxcearlygame242), [GXC.earlygame.303](GXC_events_earlygame.md#gxcearlygame303) | — |
| [GXC_putting_down_the_spectre_of_1927](GXC_focus_politics.md#gxc_putting_down_the_spectre_of_1927) | 3 | [GXC.earlygame.832](GXC_events_earlygame.md#gxcearlygame832) | — |
| [GXC_approaching_the_yue_clique](GXC_focus_politics.md#gxc_approaching_the_yue_clique) | 5 | [GXC.earlygame.833](GXC_events_earlygame.md#gxcearlygame833) | — |
| [GXC_five_races_of_many_cultures](GXC_focus_politics.md#gxc_five_races_of_many_cultures) | 5 | [GXC.earlygame.830](GXC_events_earlygame.md#gxcearlygame830) | — |
| [GXC_blending_confucianism_and_progress](GXC_focus_politics.md#gxc_blending_confucianism_and_progress) | 3 | [GXC.earlygame.834](GXC_events_earlygame.md#gxcearlygame834) | — |
| [GXC_salutations_to_the_kingmakers](GXC_focus_politics.md#gxc_salutations_to_the_kingmakers) | 3 | [GXC.earlygame.831](GXC_events_earlygame.md#gxcearlygame831) | — |
| [GXC_liangguangs_destiny](GXC_focus_politics.md#gxc_liangguangs_destiny) | 8 | [GXC.midgame.800](GXC_events_midgame.md#gxcmidgame800) | — |
| [GXC_rein_in_expenditures](GXC_focus_politics.md#gxc_rein_in_expenditures) | 3 | [GXC.earlygame.701](GXC_events_earlygame.md#gxcearlygame701), [GXC.earlygame.702](GXC_events_earlygame.md#gxcearlygame702) | — |
| [GXC_democracy_from_the_bottom_up](GXC_focus_politics.md#gxc_democracy_from_the_bottom_up) | 3 | [GXC.earlygame.706](GXC_events_earlygame.md#gxcearlygame706) | — |
| [GXC_canton_shows_the_way](GXC_focus_politics.md#gxc_canton_shows_the_way) | 3 | [GXC.earlygame.707](GXC_events_earlygame.md#gxcearlygame707) | — |
| [GXC_an_educational_cornucopia](GXC_focus_politics.md#gxc_an_educational_cornucopia) | 3 | [GXC.earlygame.708](GXC_events_earlygame.md#gxcearlygame708) | — |
| [GXC_a_new_federalist_conference](GXC_focus_politics.md#gxc_a_new_federalist_conference) | 8 | [GXC.midgame.600](GXC_events_midgame.md#gxcmidgame600) | — |
| [GXC_intensify_propaganda_efforts](GXC_focus_politics.md#gxc_intensify_propaganda_efforts) | 3 | [GXC.earlygame.430](GXC_events_earlygame.md#gxcearlygame430) | — |
| [GXC_reach_out_to_overseas_contacts](GXC_focus_politics.md#gxc_reach_out_to_overseas_contacts) | 3 | [GXC.earlygame.433](GXC_events_earlygame.md#gxcearlygame433) | — |
| [GXC_revitalise_primary_school_education](GXC_focus_politics.md#gxc_revitalise_primary_school_education) | 3 | [GXC.earlygame.434](GXC_events_earlygame.md#gxcearlygame434) | — |
| [GXC_deal_with_remnants](GXC_focus_politics.md#gxc_deal_with_remnants) | 3 | [GXC.earlygame.431](GXC_events_earlygame.md#gxcearlygame431) | — |
| [GXC_subdue_the_gentry](GXC_focus_politics.md#gxc_subdue_the_gentry) | 3 | [GXC.earlygame.432](GXC_events_earlygame.md#gxcearlygame432) | — |
| [GXC_return_of_the_moscow_committee](GXC_focus_politics.md#gxc_return_of_the_moscow_committee) | 3 | [GXC.earlygame.461](GXC_events_earlygame.md#gxcearlygame461), [GXC.midgame.400](GXC_events_midgame.md#gxcmidgame400), [GXC.midgame.411](GXC_events_midgame.md#gxcmidgame411), [GXC.midgame.430](GXC_events_midgame.md#gxcmidgame430) | — |
| [GXC_avenge_the_northern_expedition](GXC_focus_politics.md#gxc_avenge_the_northern_expedition) | 5 | — | activate_targeted_decision = { decision = china_demand_submission target = SHD }; activate_targeted_decision = { decision = china_demand_submission target = SHX }; activate_targeted_decision = { target = SHX decision = china_attack_decision }; activate_targeted_decision = { target = SHD decision = china_attack_decision } |
| [GXC_seize_the_guofus_capital](GXC_focus_politics.md#gxc_seize_the_guofus_capital) | 5 | — | activate_targeted_decision = { decision = china_demand_submission target = LEP }; activate_targeted_decision = { decision = china_demand_submission target = ANQ }; activate_targeted_decision = { decision = china_demand_submission target = CHI }; activate_targeted_decision = { decision = china_demand_submission target = SHD }; activate_targeted_decision = { target = CHI decision = china_attack_decision }; activate_targeted_decision = { target = ANQ decision = china_attack_decision }; activate_targeted_decision = { target = LEP decision = china_attack_decision }; activate_targeted_decision = { target = SHD decision = china_attack_decision } |
| [GXC_pacify_the_interior](GXC_focus_politics.md#gxc_pacify_the_interior) | 5 | — | activate_targeted_decision = { decision = china_demand_submission target = YUN }; activate_targeted_decision = { decision = china_demand_submission target = HNN }; activate_targeted_decision = { decision = china_demand_submission target = SZC }; activate_targeted_decision = { target = YUN decision = china_attack_decision }; activate_targeted_decision = { target = HNN decision = china_attack_decision }; activate_targeted_decision = { target = SZC decision = china_attack_decision } |
| [GXC_press_for_national_unification](GXC_focus_politics.md#gxc_press_for_national_unification) | 5 | — | activate_targeted_decision = { target = var:overlord decision = CHN_pressure_overlord_to_act_decision } |
| [GXC_return_of_the_true_chinese_patriots](GXC_focus_politics.md#gxc_return_of_the_true_chinese_patriots) | 5 | [GXC.lategame.591](GXC_events_lategame.md#gxclategame591) | — |
| [GXC_secure_hu_hanmins_return](GXC_focus_politics.md#gxc_secure_hu_hanmins_return) | 5 | [GXC.midgame.563](GXC_events_midgame.md#gxcmidgame563) | — |
| [GXC_initiate_pioneer_reforms](GXC_focus_politics.md#gxc_initiate_pioneer_reforms) | 3 | [GXC.midgame.583](GXC_events_midgame.md#gxcmidgame583) | — |
| [GXC_rally_the_intellegentsia](GXC_focus_politics.md#gxc_rally_the_intellegentsia) | 5 | [GXC.midgame.581](GXC_events_midgame.md#gxcmidgame581) | — |
| [GXC_bolster_the_nanjing_government](GXC_focus_politics.md#gxc_bolster_the_nanjing_government) | 5 | [GXC.midgame.580](GXC_events_midgame.md#gxcmidgame580) | activate_targeted_decision = { target = var:overlord decision = CHN_pressure_overlord_to_act_decision } |
| [GXC_living_newspapers](GXC_focus_politics.md#gxc_living_newspapers) | 5 | [GXC.midgame.584](GXC_events_midgame.md#gxcmidgame584) | — |
| [GXC_the_pupils_of_ma_the_big_beard](GXC_focus_politics.md#gxc_the_pupils_of_ma_the_big_beard) | 5 | [GXC.midgame.582](GXC_events_midgame.md#gxcmidgame582) | — |
| [GXC_sound_heart_sound_mind_sound_body](GXC_focus_politics.md#gxc_sound_heart_sound_mind_sound_body) | 5 | [GXC.midgame.585](GXC_events_midgame.md#gxcmidgame585) | — |
| [GXC_a_piece_in_chinese_unification](GXC_focus_politics.md#gxc_a_piece_in_chinese_unification) | 6 | — | activate_targeted_decision = { target = var:overlord decision = CHN_pressure_overlord_to_act_decision } |
| [GXC_begin_national_reconstruction](GXC_focus_politics.md#gxc_begin_national_reconstruction) | 8 | [GXC.lategame.250](GXC_events_lategame.md#gxclategame250) | activate_targeted_decision = { target = ROOT decision = CHN_evacuate_military_industry }; activate_targeted_decision = { target = ROOT decision = CHN_evacuate_civilian_industry } |
| [GXC_national_capitalism](GXC_focus_politics.md#gxc_national_capitalism) | 7 | [GXC.lategame.251](GXC_events_lategame.md#gxclategame251) | — |
| [GXC_establish_ministry_of_railways](GXC_focus_politics.md#gxc_establish_ministry_of_railways) | 8 | [GXC.lategame.253](GXC_events_lategame.md#gxclategame253) | — |
| [GXC_distribute_the_means_of_production](GXC_focus_politics.md#gxc_distribute_the_means_of_production) | 6 | [GXC.lategame.252](GXC_events_lategame.md#gxclategame252) | — |
| [GXC_cementing_dangguo](GXC_focus_politics.md#gxc_cementing_dangguo) | 6 | [GXC.lategame.531](GXC_events_lategame.md#gxclategame531) | — |
| [GXC_the_revolutionary_woman](GXC_focus_politics.md#gxc_the_revolutionary_woman) | 6 | [GXC.lategame.535](GXC_events_lategame.md#gxclategame535) | — |
| [GXC_reactionary_dissent](GXC_focus_politics.md#gxc_reactionary_dissent) | 6 | [GXC.lategame.532](GXC_events_lategame.md#gxclategame532) | — |
| [GXC_the_dawn_of_a_new_era](GXC_focus_politics.md#gxc_the_dawn_of_a_new_era) | 5 | [GXC.lategame.536](GXC_events_lategame.md#gxclategame536) | — |
| [GXC_establish_a_provisional_legislature](GXC_focus_politics.md#gxc_establish_a_provisional_legislature) | 5 | [GXC.lategame.534](GXC_events_lategame.md#gxclategame534) | — |
| [GXC_expand_civil_service](GXC_focus_politics.md#gxc_expand_civil_service) | 5 | [GXC.lategame.533](GXC_events_lategame.md#gxclategame533) | — |
| [GXC_complete_the_revolutionary_mission](GXC_focus_politics.md#gxc_complete_the_revolutionary_mission) | 6 | [GXC.lategame.430](GXC_events_lategame.md#gxclategame430), [GXC.lategame.461](GXC_events_lategame.md#gxclategame461), [GXC.lategame.500](GXC_events_lategame.md#gxclategame500) | — |
| [GXC_taking_the_reins](GXC_focus_politics.md#gxc_taking_the_reins) | 5 | [GXC.lategame.591](GXC_events_lategame.md#gxclategame591) | — |
| [GXC_taking_on_the_chinese_socialist_mantle](GXC_focus_politics.md#gxc_taking_on_the_chinese_socialist_mantle) | 7 | [GXC.endgame.201](GXC_events_endgame.md#gxcendgame201), [GXC.endgame.202](GXC_events_endgame.md#gxcendgame202), [GXC.endgame.203](GXC_events_endgame.md#gxcendgame203), [GXC.endgame.220](GXC_events_endgame.md#gxcendgame220), [GXC.endgame.240](GXC_events_endgame.md#gxcendgame240), [GXC.endgame.260](GXC_events_endgame.md#gxcendgame260) | — |
| [GXC_campaign_to_suppress_counter_revolutionaries](GXC_focus_politics.md#gxc_campaign_to_suppress_counter_revolutionaries) | 7 | [GXC.endgame.204](GXC_events_endgame.md#gxcendgame204) | — |
| [GXC_fate_of_the_nanjing_nra](GXC_focus_politics.md#gxc_fate_of_the_nanjing_nra) | 7 | [GXC.endgame.205](GXC_events_endgame.md#gxcendgame205) | — |
| [GXC_reform_through_labour](GXC_focus_politics.md#gxc_reform_through_labour) | 7 | [GXC.endgame.206](GXC_events_endgame.md#gxcendgame206) | — |
| [GXC_begin_the_land_reform_movement](GXC_focus_politics.md#gxc_begin_the_land_reform_movement) | 6 | [GXC.endgame.221](GXC_events_endgame.md#gxcendgame221), [GXC.endgame.241](GXC_events_endgame.md#gxcendgame241), [GXC.endgame.261](GXC_events_endgame.md#gxcendgame261) | — |
| [GXC_revolutionary_new_culture](GXC_focus_politics.md#gxc_revolutionary_new_culture) | 7 | [GXC.endgame.245](GXC_events_endgame.md#gxcendgame245) | activate_targeted_decision = { target = 283 decision = GXC_revolutionary_new_culture_decision } #Gansu; activate_targeted_decision = { target = 1045 decision = GXC_revolutionary_new_culture_decision } #Qinghai; activate_targeted_decision = { target = 348 decision = GXC_revolutionary_new_culture_decision } #Ningxia; activate_targeted_decision = { target = 617 decision = GXC_revolutionary_new_culture_decision } #Xinjiang; activate_targeted_decision = { target = 799 decision = GXC_revolutionary_new_culture_decision } #Shaanxi; activate_targeted_decision = { target = 1072 decision = GXC_revolutionary_new_culture_decision } #Shanxi; activate_targeted_decision = { target = 1059 decision = GXC_revolutionary_new_culture_decision } #Henan; activate_targeted_decision = { target = 1048 decision = GXC_revolutionary_new_culture_decision } #Hubei; activate_targeted_decision = { target = 608 decision = GXC_revolutionary_new_culture_decision } #Zhili; activate_targeted_decision = { target = 621 decision = GXC_revolutionary_new_culture_decision } #Suiyuan; activate_targeted_decision = { target = 612 decision = GXC_revolutionary_new_culture_decision } #Chahar; activate_targeted_decision = { target = 610 decision = GXC_revolutionary_new_culture_decision } #Jehol; activate_targeted_decision = { target = 716 decision = GXC_revolutionary_new_culture_decision } #Fengtian; activate_targeted_decision = { target = 885 decision = GXC_revolutionary_new_culture_decision } #Jilin; activate_targeted_decision = { target = 714 decision = GXC_revolutionary_new_culture_decision } #Heilongjiang; activate_targeted_decision = { target = 597 decision = GXC_revolutionary_new_culture_decision } #Shandong; activate_targeted_decision = { target = 322 decision = GXC_revolutionary_new_culture_decision } #Tibet; activate_targeted_decision = { target = 330 decision = GXC_revolutionary_new_culture_decision } #Mongolia; activate_targeted_decision = { target = 524 decision = GXC_revolutionary_new_culture_decision } #Taiwan; activate_targeted_decision = { target = 601 decision = GXC_revolutionary_new_culture_decision } #Xikiang |
| [GXC_shaoshuren_geming](GXC_focus_politics.md#gxc_shaoshuren_geming) | 7 | [GXC.endgame.242](GXC_events_endgame.md#gxcendgame242) | — |
| [GXC_a_true_chinese_revolution](GXC_focus_politics.md#gxc_a_true_chinese_revolution) | 7 | [GXC.endgame.247](GXC_events_endgame.md#gxcendgame247) | — |
| [GXC_the_passion_of_class_war](GXC_focus_politics.md#gxc_the_passion_of_class_war) | 7 | [GXC.endgame.244](GXC_events_endgame.md#gxcendgame244) | — |
| [GXC_in_the_footsteps_of_kautsky](GXC_focus_politics.md#gxc_in_the_footsteps_of_kautsky) | 7 | [GXC.endgame.243](GXC_events_endgame.md#gxcendgame243), [GXC.endgame.248](GXC_events_endgame.md#gxcendgame248) | — |
| [GXC_reform_the_land_tax](GXC_focus_politics.md#gxc_reform_the_land_tax) | 7 | [GXC.endgame.246](GXC_events_endgame.md#gxcendgame246) | — |
| [GXC_begin_mass_collectivisation_efforts](GXC_focus_politics.md#gxc_begin_mass_collectivisation_efforts) | 7 | — | activate_targeted_decision = { target = 594 decision = GXC_mass_collectivisation } #Nanning; activate_targeted_decision = { target = 592 decision = GXC_mass_collectivisation } #Guangzhou; activate_targeted_decision = { target = 325 decision = GXC_mass_collectivisation } #Kunming; activate_targeted_decision = { target = 603 decision = GXC_mass_collectivisation } #Guizhou; activate_targeted_decision = { target = 602 decision = GXC_mass_collectivisation } #Hunan; activate_targeted_decision = { target = 605 decision = GXC_mass_collectivisation } #Sichuan; activate_targeted_decision = { target = 283 decision = GXC_mass_collectivisation } #Gansu; activate_targeted_decision = { target = 1045 decision = GXC_mass_collectivisation } #Qinghai; activate_targeted_decision = { target = 348 decision = GXC_mass_collectivisation } #Ningxia; activate_targeted_decision = { target = 617 decision = GXC_mass_collectivisation } #Xinjiang; activate_targeted_decision = { target = 799 decision = GXC_mass_collectivisation } #Shaanxi; activate_targeted_decision = { target = 1072 decision = GXC_mass_collectivisation } #Shanxi; activate_targeted_decision = { target = 1059 decision = GXC_mass_collectivisation } #Henan; activate_targeted_decision = { target = 1048 decision = GXC_mass_collectivisation } #Hubei; activate_targeted_decision = { target = 608 decision = GXC_mass_collectivisation } #Zhili; activate_targeted_decision = { target = 621 decision = GXC_mass_collectivisation } #Suiyuan; activate_targeted_decision = { target = 612 decision = GXC_mass_collectivisation } #Chahar; activate_targeted_decision = { target = 610 decision = GXC_mass_collectivisation } #Jehol; activate_targeted_decision = { target = 716 decision = GXC_mass_collectivisation } #Fengtian; activate_targeted_decision = { target = 885 decision = GXC_mass_collectivisation } #Jilin; activate_targeted_decision = { target = 714 decision = GXC_mass_collectivisation } #Heilongjiang; activate_targeted_decision = { target = 597 decision = GXC_mass_collectivisation } #Shandong; activate_targeted_decision = { target = 613 decision = GXC_mass_collectivisation } #Jiangsu; activate_targeted_decision = { target = 606 decision = GXC_mass_collectivisation } #Anhui; activate_targeted_decision = { target = 596 decision = GXC_mass_collectivisation } #Zhejiang; activate_targeted_decision = { target = 595 decision = GXC_mass_collectivisation } #Fujian; activate_targeted_decision = { target = 600 decision = GXC_mass_collectivisation } #Jiangxi; activate_targeted_decision = { target = 322 decision = GXC_mass_collectivisation } #Tibet; activate_targeted_decision = { target = 330 decision = GXC_mass_collectivisation } #Mongolia; activate_targeted_decision = { target = 524 decision = GXC_mass_collectivisation } #Taiwan; activate_targeted_decision = { target = 601 decision = GXC_mass_collectivisation } #Xikiang |
| [GXC_protect_local_superstitions](GXC_focus_politics.md#gxc_protect_local_superstitions) | 7 | [GXC.endgame.264](GXC_events_endgame.md#gxcendgame264) | — |
| [GXC_longing_for_the_lost_golden_age](GXC_focus_politics.md#gxc_longing_for_the_lost_golden_age) | 7 | [GXC.endgame.265](GXC_events_endgame.md#gxcendgame265) | — |
| [GXC_the_peasant_soldier](GXC_focus_politics.md#gxc_the_peasant_soldier) | 7 | [GXC.endgame.262](GXC_events_endgame.md#gxcendgame262) | — |
| [GXC_the_necessary_vanguard_of_revolution](GXC_focus_politics.md#gxc_the_necessary_vanguard_of_revolution) | 7 | [GXC.endgame.263](GXC_events_endgame.md#gxcendgame263) | — |
| [GXC_liberation_under_peng_bodhisattva](GXC_focus_politics.md#gxc_liberation_under_peng_bodhisattva) | 7 | [GXC.endgame.266](GXC_events_endgame.md#gxcendgame266) | — |
| [GXC_towards_a_realistic_datong](GXC_focus_politics.md#gxc_towards_a_realistic_datong) | 7 | [GXC.endgame.223](GXC_events_endgame.md#gxcendgame223) | — |
| [GXC_proclaim_a_true_united_front](GXC_focus_politics.md#gxc_proclaim_a_true_united_front) | 7 | [GXC.endgame.222](GXC_events_endgame.md#gxcendgame222) | — |
| [GXC_pantheon_of_heroes](GXC_focus_politics.md#gxc_pantheon_of_heroes) | 7 | [GXC.endgame.224](GXC_events_endgame.md#gxcendgame224) | — |
| [GXC_the_peoples_revolutionary_army](GXC_focus_politics.md#gxc_the_peoples_revolutionary_army) | 7 | [GXC.endgame.227](GXC_events_endgame.md#gxcendgame227) | — |
| [GXC_the_lame_general_no_more](GXC_focus_politics.md#gxc_the_lame_general_no_more) | 7 | [GXC.endgame.226](GXC_events_endgame.md#gxcendgame226) | — |
| [GXC_courting_liberty](GXC_focus_later.md#gxc_courting_liberty) | 7 | [GXC.endgame.225](GXC_events_endgame.md#gxcendgame225) | — |
| [GXC_promoting_an_intellectual_revival](GXC_focus_later.md#gxc_promoting_an_intellectual_revival) | 6 | [GXC.lategame.720](GXC_events_lategame.md#gxclategame720) | — |
| [GXC_nationalising_socialism](GXC_focus_later.md#gxc_nationalising_socialism) | 6 | [GXC.lategame.721](GXC_events_lategame.md#gxclategame721) | — |
| [GXC_a_utopian_vision_for_china](GXC_focus_later.md#gxc_a_utopian_vision_for_china) | 6 | [GXC.lategame.730](GXC_events_lategame.md#gxclategame730) | — |
| [GXC_bringing_china_into_the_modern_age](GXC_focus_later.md#gxc_bringing_china_into_the_modern_age) | 6 | [GXC.lategame.731](GXC_events_lategame.md#gxclategame731) | — |
| [GXC_protecting_regional_autonomy](GXC_focus_later.md#gxc_protecting_regional_autonomy) | 6 | [GXC.lategame.740](GXC_events_lategame.md#gxclategame740) | — |
| [GXC_the_national_mobilisation](GXC_focus_later.md#gxc_the_national_mobilisation) | 6 | — | activate_targeted_decision = { target = ROOT decision = CHN_evacuate_military_industry }; activate_targeted_decision = { target = ROOT decision = CHN_evacuate_civilian_industry } |
| [GXC_reorganising_the_dsp](GXC_focus_later.md#gxc_reorganising_the_dsp) | 6 | [GXC.endgame.320](GXC_events_endgame.md#gxcendgame320), [GXC.endgame.330](GXC_events_endgame.md#gxcendgame330) | — |
| [GXC_the_groundwork_for_democracy](GXC_focus_later.md#gxc_the_groundwork_for_democracy) | 6 | [GXC.endgame.331](GXC_events_endgame.md#gxcendgame331) | — |
| [GXC_a_new_democratic_literati](GXC_focus_later.md#gxc_a_new_democratic_literati) | 6 | [GXC.endgame.332](GXC_events_endgame.md#gxcendgame332) | — |
| [GXC_the_unanimous_republic](GXC_focus_later.md#gxc_the_unanimous_republic) | 7 | [GXC.endgame.400](GXC_events_endgame.md#gxcendgame400) | — |
| [GXC_democracys_diarchy](GXC_focus_later.md#gxc_democracys_diarchy) | 7 | [GXC.endgame.401](GXC_events_endgame.md#gxcendgame401) | — |
| [GXC_chen_jiongming_legacy](GXC_focus_later.md#gxc_chen_jiongming_legacy) | 6 | [GXC.endgame.320](GXC_events_endgame.md#gxcendgame320), [GXC.endgame.360](GXC_events_endgame.md#gxcendgame360) | — |
| [GXC_peace_in_the_countryside](GXC_focus_later.md#gxc_peace_in_the_countryside) | 6 | [GXC.endgame.362](GXC_events_endgame.md#gxcendgame362) | — |
| [GXC_funding_for_the_arts](GXC_focus_later.md#gxc_funding_for_the_arts) | 6 | [GXC.endgame.361](GXC_events_endgame.md#gxcendgame361) | — |
| [GXC_yue_clique_democracy](GXC_focus_later.md#gxc_yue_clique_democracy) | 7 | [GXC.endgame.403](GXC_events_endgame.md#gxcendgame403) | — |
| [GXC_a_song_of_ice_and_fire](GXC_focus_later.md#gxc_a_song_of_ice_and_fire) | 7 | [GXC.endgame.402](GXC_events_endgame.md#gxcendgame402) | — |
| [GXC_the_yue_army_prerogatives](GXC_focus_later.md#gxc_the_yue_army_prerogatives) | 7 | [GXC.endgame.404](GXC_events_endgame.md#gxcendgame404) | — |
| [GXC_unification_and_reconstruction](GXC_focus_later.md#gxc_unification_and_reconstruction) | 7 | [GXC.endgame.530](GXC_events_endgame.md#gxcendgame530) | — |
| [GXC_reconcile_with_the_revolutionaries](GXC_focus_later.md#gxc_reconcile_with_the_revolutionaries) | 6 | [GXC.endgame.531](GXC_events_endgame.md#gxcendgame531) | — |
| [GXC_new_third_force_politics](GXC_focus_later.md#gxc_new_third_force_politics) | 6 | [GXC.endgame.532](GXC_events_endgame.md#gxcendgame532) | — |
| [GXC_tutelage_of_the_productive_peoples](GXC_focus_later.md#gxc_tutelage_of_the_productive_peoples) | 7 | [GXC.endgame.590](GXC_events_endgame.md#gxcendgame590) | — |
| [GXC_the_chinese_renaissance](GXC_focus_later.md#gxc_the_chinese_renaissance) | 7 | [GXC.endgame.591](GXC_events_endgame.md#gxcendgame591) | — |
| [GXC_reform_the_warlords](GXC_focus_later.md#gxc_reform_the_warlords) | 7 | [GXC.endgame.533](GXC_events_endgame.md#gxcendgame533) | — |
| [GXC_guiding_provincial_federalism](GXC_focus_later.md#gxc_guiding_provincial_federalism) | 7 | [GXC.endgame.560](GXC_events_endgame.md#gxcendgame560), [GXC.endgame.561](GXC_events_endgame.md#gxcendgame561) | — |
| [GXC_promoting_chinese_culture](GXC_focus_later.md#gxc_promoting_chinese_culture) | 6 | [GXC.endgame.562](GXC_events_endgame.md#gxcendgame562) | — |
| [GXC_fulfilling_our_social_promises](GXC_focus_later.md#gxc_fulfilling_our_social_promises) | 7 | [GXC.endgame.563](GXC_events_endgame.md#gxcendgame563) | — |
| [GXC_the_transitional_democracy](GXC_focus_later.md#gxc_the_transitional_democracy) | 7 | [GXC.endgame.592](GXC_events_endgame.md#gxcendgame592) | — |
| [GXC_democracys_last_line_of_defence](GXC_focus_later.md#gxc_democracys_last_line_of_defence) | 7 | [GXC.endgame.593](GXC_events_endgame.md#gxcendgame593) | — |
| [GXC_unity_on_our_terms](GXC_focus_later.md#gxc_unity_on_our_terms) | 6 | — | activate_targeted_decision = { target = ROOT decision = CHN_evacuate_military_industry }; activate_targeted_decision = { target = ROOT decision = CHN_evacuate_civilian_industry } |
| [GXC_reestablish_the_military_affairs_council](GXC_focus_later.md#gxc_reestablish_the_military_affairs_council) | 6 | [GXC.lategame.970](GXC_events_lategame.md#gxclategame970) | — |
| [GXC_enshrine_regional_autonomy](GXC_focus_later.md#gxc_enshrine_regional_autonomy) | 7 | [GXC.endgame.661](GXC_events_endgame.md#gxcendgame661) | — |
| [GXC_the_wealth_of_new_culture](GXC_focus_later.md#gxc_the_wealth_of_new_culture) | 8 | [GXC.endgame.631](GXC_events_endgame.md#gxcendgame631), [GXC.endgame.691](GXC_events_endgame.md#gxcendgame691) | — |
| [GXC_beiyang_of_the_south](GXC_focus_later.md#gxc_beiyang_of_the_south) | 8 | [GXC.endgame.690](GXC_events_endgame.md#gxcendgame690) | — |
| [GXC_adopting_the_merits_of_jinbao](GXC_focus_later.md#gxc_adopting_the_merits_of_jinbao) | 8 | [GXC.endgame.692](GXC_events_endgame.md#gxcendgame692) | — |
| [GXC_the_teacher_president](GXC_focus_later.md#gxc_the_teacher_president) | 7 | [GXC.endgame.724](GXC_events_endgame.md#gxcendgame724) | — |
| [GXC_old_guangxis_canton_comprador](GXC_focus_later.md#gxc_old_guangxis_canton_comprador) | 7 | [GXC.endgame.725](GXC_events_endgame.md#gxcendgame725) | — |
| [GXC_a_young_face_for_an_ancient_civilisation](GXC_focus_later.md#gxc_a_young_face_for_an_ancient_civilisation) | 8 | [GXC.endgame.630](GXC_events_endgame.md#gxcendgame630) | — |
| [GXC_cult_of_the_young_marshal](GXC_focus_later.md#gxc_cult_of_the_young_marshal) | 7 | [GXC.endgame.632](GXC_events_endgame.md#gxcendgame632) | — |
| [GXC_protector_of_tradition](GXC_focus_later.md#gxc_protector_of_tradition) | 7 | [GXC.endgame.721](GXC_events_endgame.md#gxcendgame721) | — |
| [GXC_the_progressive_general](GXC_focus_later.md#gxc_the_progressive_general) | 7 | [GXC.endgame.720](GXC_events_endgame.md#gxcendgame720) | — |
| [GXC_triumph_of_the_crisp_handshake](GXC_focus_later.md#gxc_triumph_of_the_crisp_handshake) | 8 | [GXC.endgame.660](GXC_events_endgame.md#gxcendgame660) | — |
| [GXC_looking_towards_the_whigs](GXC_focus_later.md#gxc_looking_towards_the_whigs) | 6 | [GXC.endgame.662](GXC_events_endgame.md#gxcendgame662) | — |
| [GXC_raising_the_chinese_plutocracy](GXC_focus_later.md#gxc_raising_the_chinese_plutocracy) | 7 | [GXC.endgame.722](GXC_events_endgame.md#gxcendgame722) | — |
| [GXC_the_democratic_ideal](GXC_focus_later.md#gxc_the_democratic_ideal) | 7 | [GXC.endgame.723](GXC_events_endgame.md#gxcendgame723) | — |
| [GXC_mobilisation_of_the_masses](GXC_focus_later.md#gxc_mobilisation_of_the_masses) | 6 | — | activate_targeted_decision = { target = ROOT decision = GXC_add_support_engineers } |
| [GXC_heart_of_the_soldier](GXC_focus_later.md#gxc_heart_of_the_soldier) | 6 | — | activate_targeted_decision = { target = ROOT decision = GXC_add_support_artillery } |
| [GXC_citizen_soldier_unification](GXC_focus_later.md#gxc_citizen_soldier_unification) | 6 | — | activate_targeted_decision = { target = ROOT decision = GXC_add_militia_to_template_decision } |
| [GXC_preparing_for_the_great_bloodletting](GXC_focus_later.md#gxc_preparing_for_the_great_bloodletting) | 7 | [GXC.lategame.052](GXC_events_lategame.md#gxclategame052) | — |
| [GXC_chinese_warfare_revitalised](GXC_focus_later.md#gxc_chinese_warfare_revitalised) | 7 | [GXC.lategame.030](GXC_events_lategame.md#gxclategame030) | — |
| [GXC_unity_of_industry_and_military](GXC_focus_later.md#gxc_unity_of_industry_and_military) | 7 | [GXC.earlygame.122](GXC_events_earlygame.md#gxcearlygame122) | — |
| [GXC_an_innovative_army_corps](GXC_focus_later.md#gxc_an_innovative_army_corps) | 7 | [GXC.lategame.020](GXC_events_lategame.md#gxclategame020) | — |
| [GXC_the_nation_as_a_frontline](GXC_focus_later.md#gxc_the_nation_as_a_frontline) | 5 | [GXC.lategame.021](GXC_events_lategame.md#gxclategame021) | — |
| [GXC_primacy_of_the_southern_school](GXC_focus_later.md#gxc_primacy_of_the_southern_school) | 7 | [GXC.lategame.022](GXC_events_lategame.md#gxclategame022) | — |
| [GXC_prussia_of_the_east](GXC_focus_later.md#gxc_prussia_of_the_east) | 6 | [GXC.lategame.023](GXC_events_lategame.md#gxclategame023) | — |
| [GXC_supremacy_of_the_new_model_army](GXC_focus_later.md#gxc_supremacy_of_the_new_model_army) | 6 | [GXC.lategame.024](GXC_events_lategame.md#gxclategame024) | — |
| [GXC_the_legion_of_the_republic](GXC_focus_later.md#gxc_the_legion_of_the_republic) | 6 | [GXC.lategame.025](GXC_events_lategame.md#gxclategame025) | — |
| [GXC_power_of_tenacity](GXC_focus_later.md#gxc_power_of_tenacity) | 6 | [GXC.lategame.053](GXC_events_lategame.md#gxclategame053) | — |
| [GXC_army_for_a_nation](GXC_focus_later.md#gxc_army_for_a_nation) | 7 | [GXC.lategame.040](GXC_events_lategame.md#gxclategame040) | — |
| [GXC_wartime_industry_relocation](GXC_focus_later.md#gxc_wartime_industry_relocation) | 6 | [GXC.lategame.001](GXC_events_lategame.md#gxclategame001) | — |
| [GXC_heroic_revolutionary_fighters](GXC_focus_later.md#gxc_heroic_revolutionary_fighters) | 5 | [GXC.lategame.000](GXC_events_lategame.md#gxclategame000) | — |
| [GXC_one_thousands_sons_one_thousand_soldiers](GXC_focus_later.md#gxc_one_thousands_sons_one_thousand_soldiers) | 6 | [GXC.lategame.051](GXC_events_lategame.md#gxclategame051) | — |
| [GXC_prepare_guerrila_cells](GXC_focus_later.md#gxc_prepare_guerrila_cells) | 6 | [GXC.lategame.050](GXC_events_lategame.md#gxclategame050) | — |
| [GXC_establish_a_central_aviation_academy](GXC_focus_later.md#gxc_establish_a_central_aviation_academy) | 6 | [GXC.lategame.003](GXC_events_lategame.md#gxclategame003) | — |
| [GXC_reorganise_the_republican_navy](GXC_focus_later.md#gxc_reorganise_the_republican_navy) | 7 | [GXC.lategame.002](GXC_events_lategame.md#gxclategame002) | — |
| [GXC_the_tutelage_softens](GXC_focus_later.md#gxc_the_tutelage_softens) | 7 | [GXC.endgame.100](GXC_events_endgame.md#gxcendgame100), [GXC.endgame.101](GXC_events_endgame.md#gxcendgame101), [GXC.endgame.102](GXC_events_endgame.md#gxcendgame102) | — |
| [GXC_victory_of_the_reconstruction_faction](GXC_focus_later.md#gxc_victory_of_the_reconstruction_faction) | 6 | [GXC.endgame.140](GXC_events_endgame.md#gxcendgame140) | — |
| [GXC_young_minds_for_a_new_age](GXC_focus_later.md#gxc_young_minds_for_a_new_age) | 6 | [GXC.endgame.143](GXC_events_endgame.md#gxcendgame143) | — |
| [GXC_de_caste_ifying_the_party](GXC_focus_later.md#gxc_de_caste_ifying_the_party) | 6 | [GXC.endgame.144](GXC_events_endgame.md#gxcendgame144) | — |
| [GXC_true_self_government](GXC_focus_later.md#gxc_true_self_government) | 7 | [GXC.endgame.145](GXC_events_endgame.md#gxcendgame145) | — |
| [GXC_the_first_step_to_democracy](GXC_focus_later.md#gxc_the_first_step_to_democracy) | 7 | [GXC.endgame.146](GXC_events_endgame.md#gxcendgame146) | — |
| [GXC_promote_youth_activism](GXC_focus_later.md#gxc_promote_youth_activism) | 6 | [GXC.endgame.142](GXC_events_endgame.md#gxcendgame142) | — |
| [GXC_political_consultative_conference](GXC_focus_later.md#gxc_political_consultative_conference) | 6 | [GXC.endgame.105](GXC_events_endgame.md#gxcendgame105) | — |
| [GXC_initiate_land_reform](GXC_focus_later.md#gxc_initiate_land_reform) | 6 | [GXC.endgame.121](GXC_events_endgame.md#gxcendgame121), [GXC.endgame.141](GXC_events_endgame.md#gxcendgame141) | — |
| [GXC_draft_a_provisional_constitution](GXC_focus_later.md#gxc_draft_a_provisional_constitution) | 6 | [GXC.endgame.106](GXC_events_endgame.md#gxcendgame106) | — |
| [GXC_the_five_yuan_government](GXC_focus_later.md#gxc_the_five_yuan_government) | 6, 150 | [GXC.endgame.103](GXC_events_endgame.md#gxcendgame103) | — |
| [GXC_valuing_the_pen_over_the_sword](GXC_focus_later.md#gxc_valuing_the_pen_over_the_sword) | 6 | [GXC.endgame.104](GXC_events_endgame.md#gxcendgame104) | — |
| [GXC_triumph_of_the_western_hills](GXC_focus_later.md#gxc_triumph_of_the_western_hills) | 6 | [GXC.endgame.120](GXC_events_endgame.md#gxcendgame120) | — |
| [GXC_reviving_the_pure_party](GXC_focus_later.md#gxc_reviving_the_pure_party) | 6 | [GXC.endgame.122](GXC_events_endgame.md#gxcendgame122) | — |
| [GXC_abolish_the_political_council](GXC_focus_later.md#gxc_abolish_the_political_council) | 6 | [GXC.endgame.125](GXC_events_endgame.md#gxcendgame125) | — |
| [GXC_restoration_of_self_confidence_in_chinese_culture](GXC_focus_later.md#gxc_restoration_of_self_confidence_in_chinese_culture) | 6 | [GXC.endgame.123](GXC_events_endgame.md#gxcendgame123) | — |
| [GXC_nation_building_from_the_root](GXC_focus_later.md#gxc_nation_building_from_the_root) | 6 | [GXC.endgame.124](GXC_events_endgame.md#gxcendgame124) | — |
| [GXC_datong_of_benevolence_and_love](GXC_focus_later.md#gxc_datong_of_benevolence_and_love) | 7 | [GXC.endgame.126](GXC_events_endgame.md#gxcendgame126) | — |
| [GXC_the_might_of_the_revolution](GXC_focus_later.md#gxc_the_might_of_the_revolution) | 7 | [GXC.endgame.001](GXC_events_endgame.md#gxcendgame001), [GXC.endgame.002](GXC_events_endgame.md#gxcendgame002), [GXC.endgame.003](GXC_events_endgame.md#gxcendgame003), [GXC.endgame.020](GXC_events_endgame.md#gxcendgame020), [GXC.endgame.040](GXC_events_endgame.md#gxcendgame040), [GXC.endgame.060](GXC_events_endgame.md#gxcendgame060) | — |
| [GXC_vision_of_the_elders_clique](GXC_focus_later.md#gxc_vision_of_the_elders_clique) | 7 | [GXC.endgame.022](GXC_events_endgame.md#gxcendgame022) | — |
| [GXC_training_of_the_four_rights](GXC_focus_later.md#gxc_training_of_the_four_rights) | 7 | [GXC.endgame.023](GXC_events_endgame.md#gxcendgame023) | — |
| [GXC_enforce_mass_demobilisation](GXC_focus_later.md#gxc_enforce_mass_demobilisation) | 7 | [GXC.endgame.024](GXC_events_endgame.md#gxcendgame024) | — |
| [GXC_compromise_on_an_organic_law](GXC_focus_later.md#gxc_compromise_on_an_organic_law) | 6 | [GXC.endgame.026](GXC_events_endgame.md#gxcendgame026) | — |
| [GXC_principled_man_in_an_unscrupulous_world](GXC_focus_later.md#gxc_principled_man_in_an_unscrupulous_world) | 6 | [GXC.endgame.027](GXC_events_endgame.md#gxcendgame027) | — |
| [GXC_dream_of_a_revolutionary_future](GXC_focus_later.md#gxc_dream_of_a_revolutionary_future) | 7 | [GXC.endgame.025](GXC_events_endgame.md#gxcendgame025) | — |
| [GXC_a_true_revolutionary_in_chinas_darkest_hour](GXC_focus_later.md#gxc_a_true_revolutionary_in_chinas_darkest_hour) | 6 | [GXC.endgame.028](GXC_events_endgame.md#gxcendgame028) | — |
| [GXC_the_exceptional_legislator](GXC_focus_later.md#gxc_the_exceptional_legislator) | 7 | [GXC.endgame.007](GXC_events_endgame.md#gxcendgame007) | — |
| [GXC_junmin_funzhi](GXC_focus_later.md#gxc_junmin_funzhi) | 7 | [GXC.endgame.044](GXC_events_endgame.md#gxcendgame044) | — |
| [GXC_guardians_of_the_guofus_legacy](GXC_focus_later.md#gxc_guardians_of_the_guofus_legacy) | 7 | [GXC.endgame.045](GXC_events_endgame.md#gxcendgame045) | — |
| [GXC_control_the_means_of_the_masses](GXC_focus_later.md#gxc_control_the_means_of_the_masses) | 7 | [GXC.endgame.042](GXC_events_endgame.md#gxcendgame042) | — |
| [GXC_the_revolutionary_diarchy_exalted](GXC_focus_later.md#gxc_the_revolutionary_diarchy_exalted) | 7 | [GXC.endgame.046](GXC_events_endgame.md#gxcendgame046) | — |
| [GXC_liangguang_piedmontism](GXC_focus_later.md#gxc_liangguang_piedmontism) | 7 | [GXC.endgame.006](GXC_events_endgame.md#gxcendgame006) | — |
| [GXC_replicate_the_qi_hegemony](GXC_focus_later.md#gxc_replicate_the_qi_hegemony) | 7 | [GXC.endgame.062](GXC_events_endgame.md#gxcendgame062) | — |
| [GXC_champion_local_democratic_initiatives](GXC_focus_later.md#gxc_champion_local_democratic_initiatives) | 7 | [GXC.endgame.064](GXC_events_endgame.md#gxcendgame064) | — |
| [GXC_a_chinese_wehrstaat](GXC_focus_later.md#gxc_a_chinese_wehrstaat) | 7 | [GXC.endgame.065](GXC_events_endgame.md#gxcendgame065) | activate_targeted_decision = { target = 594 decision = GXC_chinese_wehrstaat_decision } #Nanning; activate_targeted_decision = { target = 592 decision = GXC_chinese_wehrstaat_decision } #Guangzhou; activate_targeted_decision = { target = 325 decision = GXC_chinese_wehrstaat_decision } #Kunming; activate_targeted_decision = { target = 603 decision = GXC_chinese_wehrstaat_decision } #Guizhou; activate_targeted_decision = { target = 602 decision = GXC_chinese_wehrstaat_decision } #Hunan; activate_targeted_decision = { target = 605 decision = GXC_chinese_wehrstaat_decision } #Sichuan; activate_targeted_decision = { target = 283 decision = GXC_chinese_wehrstaat_decision } #Gansu; activate_targeted_decision = { target = 1045 decision = GXC_chinese_wehrstaat_decision } #Qinghai; activate_targeted_decision = { target = 348 decision = GXC_chinese_wehrstaat_decision } #Ningxia; activate_targeted_decision = { target = 617 decision = GXC_chinese_wehrstaat_decision } #Xinjiang; activate_targeted_decision = { target = 799 decision = GXC_chinese_wehrstaat_decision } #Shaanxi; activate_targeted_decision = { target = 1072 decision = GXC_chinese_wehrstaat_decision } #Shanxi; activate_targeted_decision = { target = 1059 decision = GXC_chinese_wehrstaat_decision } #Henan; activate_targeted_decision = { target = 1048 decision = GXC_chinese_wehrstaat_decision } #Hubei; activate_targeted_decision = { target = 608 decision = GXC_chinese_wehrstaat_decision } #Zhili; activate_targeted_decision = { target = 621 decision = GXC_chinese_wehrstaat_decision } #Suiyuan; activate_targeted_decision = { target = 612 decision = GXC_chinese_wehrstaat_decision } #Chahar; activate_targeted_decision = { target = 610 decision = GXC_chinese_wehrstaat_decision } #Jehol; activate_targeted_decision = { target = 716 decision = GXC_chinese_wehrstaat_decision } #Fengtian; activate_targeted_decision = { target = 885 decision = GXC_chinese_wehrstaat_decision } #Jilin; activate_targeted_decision = { target = 714 decision = GXC_chinese_wehrstaat_decision } #Heilongjiang; activate_targeted_decision = { target = 597 decision = GXC_chinese_wehrstaat_decision } #Shandong; activate_targeted_decision = { target = 613 decision = GXC_chinese_wehrstaat_decision } #Jiangsu; activate_targeted_decision = { target = 606 decision = GXC_chinese_wehrstaat_decision } #Anhui; activate_targeted_decision = { target = 596 decision = GXC_chinese_wehrstaat_decision } #Zhejiang; activate_targeted_decision = { target = 595 decision = GXC_chinese_wehrstaat_decision } #Fujian; activate_targeted_decision = { target = 600 decision = GXC_chinese_wehrstaat_decision } #Jiangxi; activate_targeted_decision = { target = 322 decision = GXC_chinese_wehrstaat_decision } #Tibet; activate_targeted_decision = { target = 330 decision = GXC_chinese_wehrstaat_decision } #Mongolia; activate_targeted_decision = { target = 524 decision = GXC_chinese_wehrstaat_decision } #Taiwan; activate_targeted_decision = { target = 601 decision = GXC_chinese_wehrstaat_decision } #Xikiang |
| [GXC_guangxi_citizen_stratocracy](GXC_focus_later.md#gxc_guangxi_citizen_stratocracy) | 7 | [GXC.endgame.066](GXC_events_endgame.md#gxcendgame066) | — |
| [GXC_fate_of_counter_revolutionaries](GXC_focus_later.md#gxc_fate_of_counter_revolutionaries) | 7 | [GXC.endgame.004](GXC_events_endgame.md#gxcendgame004) | — |
| [GXC_remnants_of_the_shattered_opposition](GXC_focus_later.md#gxc_remnants_of_the_shattered_opposition) | 7 | [GXC.endgame.005](GXC_events_endgame.md#gxcendgame005) | — |
| [GXC_initiate_national_land_reform](GXC_focus_later.md#gxc_initiate_national_land_reform) | 6 | [GXC.endgame.021](GXC_events_endgame.md#gxcendgame021), [GXC.endgame.041](GXC_events_endgame.md#gxcendgame041), [GXC.endgame.061](GXC_events_endgame.md#gxcendgame061) | — |
| [GXC_form_patriotic_youth_organisations](GXC_focus_later.md#gxc_form_patriotic_youth_organisations) | 6 | [GXC.endgame.063](GXC_events_endgame.md#gxcendgame063) | — |
| [GXC_rekindle_the_revolutionary_spirit](GXC_focus_later.md#gxc_rekindle_the_revolutionary_spirit) | 7 | [GXC.endgame.043](GXC_events_endgame.md#gxcendgame043) | — |
| [UPC_the_road_to_unification](UPC_focuss.md#upc_the_road_to_unification) | 5 | [UPC.unificationtree.001](UPC_events_unificationtree.md#upcunificationtree001) | activate_mission = UPC_building_the_unifying_army_mission; activate_targeted_decision = { target = THIS decision = UPC_build_the_case_for_unification }; activate_targeted_decision = { target = THIS decision = UPC_strongarm_the_warlords }; activate_targeted_decision = { target = THIS decision = UPC_silence_dissenters }; activate_targeted_decision = { target = THIS decision = UPC_reassure_the_moderates }; activate_targeted_decision = { target = THIS decision = UPC_sabotage_peace_talks }; activate_targeted_decision = { target = THIS decision = UPC_promise_a_new_era } |
| [UPC_the_march_to_war](UPC_focuss.md#upc_the_march_to_war) | 5 | — | activate_mission = UPC_the_march_of_war_mission |
| [UPC_a_warchest_for_national_unification](UPC_focuss.md#upc_a_warchest_for_national_unification) | 5 | [UPC.unificationtree.020](UPC_events_unificationtree.md#upcunificationtree020), [UPC.unificationtree.021](UPC_events_unificationtree.md#upcunificationtree021) | — |
| [UPC_the_path_of_negotiation](UPC_focuss.md#upc_the_path_of_negotiation) | 8 | — | activate_mission = UPC_exhaust_all_other_options_mission; activate_targeted_decision = { target = ROOT decision = UPC_manipulate_the_regionalists }; activate_targeted_decision = { target = ROOT decision = UPC_appeal_to_the_moderates }; activate_targeted_decision = { target = ROOT decision = UPC_intimidate_the_defeatists } |
| [UPC_a_model_for_all_to_see](UPC_focuss.md#upc_a_model_for_all_to_see) | 8 | [UPC.unificationtree.030](UPC_events_unificationtree.md#upcunificationtree030), [UPC.unificationtree.031](UPC_events_unificationtree.md#upcunificationtree031) | — |
| [UPC_fight_for_the_interior](UPC_focuss.md#upc_fight_for_the_interior) | 6 | — | activate_targeted_decision = { decision = china_demand_submission target = YUN }; activate_targeted_decision = { decision = china_demand_submission target = HNN }; activate_targeted_decision = { decision = china_demand_submission target = SZC }; activate_targeted_decision = { target = HNN decision = china_attack_decision }; activate_targeted_decision = { target = SZC decision = china_attack_decision }; activate_targeted_decision = { target = YUN decision = china_attack_decision } |
| [UPC_topple_beiyang](UPC_focuss.md#upc_topple_beiyang) | 6 | — | activate_targeted_decision = { decision = china_demand_submission target = SHD }; activate_targeted_decision = { decision = china_demand_submission target = SHX }; activate_targeted_decision = { target = SHX decision = china_attack_decision }; activate_targeted_decision = { target = SHD decision = china_attack_decision } |
| [UPC_smash_the_league](UPC_focuss.md#upc_smash_the_league) | 6 | — | activate_targeted_decision = { decision = china_demand_submission target = LEP }; activate_targeted_decision = { decision = china_demand_submission target = ANQ }; activate_targeted_decision = { decision = china_demand_submission target = CHI }; activate_targeted_decision = { decision = china_demand_submission target = SHD }; activate_targeted_decision = { target = CHI decision = china_attack_decision }; activate_targeted_decision = { target = ANQ decision = china_attack_decision }; activate_targeted_decision = { target = LEP decision = china_attack_decision }; activate_targeted_decision = { target = SHD decision = china_attack_decision } |
| [CHN_return_to_the_world_stage_focus](UPC_focuss.md#chn_return_to_the_world_stage_focus) | 7 | — | activate_targeted_decision = { decision = CHN_found_our_faction_decision target = ROOT } |
| [CHN_pursuing_the_1911_borders_focus](UPC_focuss.md#chn_pursuing_the_1911_borders_focus) | 3 | — | activate_targeted_decision = { target = 858.owner decision = himalaya_border_conflict_decision } #There is an option to ultimately have a war at the end of the border conflict; activate_targeted_decision = { target = 897.owner decision = himalaya_border_conflict_decision } #There is an option to ultimately have a war at the end of the border conflict |
| [CHN_forging_a_great_commercial_circle_focus](UPC_focuss.md#chn_forging_a_great_commercial_circle_focus) | 3 | — | activate_targeted_decision = { target = PREV decision = CHN_invite_into_east_asian_community }; activate_targeted_decision = { target = PREV decision = CHN_invite_into_east_asian_community }; activate_targeted_decision = { target = PREV decision = CHN_invite_into_east_asian_community } |
| [UPC_calls_for_a_constitutional_convention](UPC_focuss.md#upc_calls_for_a_constitutional_convention) | 5 | [UPC.federalelections.600](UPC_events_federalelections.md#upcfederalelections600) | — |
| [UPC_new_national_elections](UPC_focuss.md#upc_new_national_elections) | 5 | [GXC.endgame.304](GXC_events_endgame.md#gxcendgame304), [GXC.endgame.431](GXC_events_endgame.md#gxcendgame431), [UPC.federalelections.000](UPC_events_federalelections.md#upcfederalelections000) | — |
| [UPC_KMT_coalition_focus_final](UPC_focuss.md#upc_kmt_coalition_focus_final) | 7 | — | activate_targeted_decision = { target = ROOT decision = UPC_appease_the_KMT_repeatable_decision } |
| [UPC_CDL_coalition_focus_final](UPC_focuss.md#upc_cdl_coalition_focus_final) | 7 | — | activate_targeted_decision = { target = ROOT decision = UPC_appease_the_CDL_repeatable_decision } |
| [UPC_GRA_coalition_focus_final](UPC_focuss.md#upc_gra_coalition_focus_final) | 7 | — | activate_targeted_decision = { target = ROOT decision = UPC_appease_the_GRA_repeatable_decision } |
| [UPC_REP_coalition_focus_final](UPC_focuss.md#upc_rep_coalition_focus_final) | 7 | — | activate_targeted_decision = { target = ROOT decision = UPC_appease_the_REP_repeatable_decision } |
| [UPC_DCP_coalition_focus_final](UPC_focuss.md#upc_dcp_coalition_focus_final) | 7 | — | activate_targeted_decision = { target = ROOT decision = UPC_appease_the_DCP_repeatable_decision } |
| [UPC_STA_coalition_focus_final](UPC_focuss.md#upc_sta_coalition_focus_final) | 7 | — | activate_targeted_decision = { target = ROOT decision = UPC_appease_the_STA_repeatable_decision } |
| [UPC_REG_coalition_focus_final](UPC_focuss.md#upc_reg_coalition_focus_final) | 7 | — | activate_targeted_decision = { target = ROOT decision = UPC_appease_the_REG_repeatable_decision } |
| [UPC_YCP_coalition_focus_final](UPC_focuss.md#upc_ycp_coalition_focus_final) | 7 | — | activate_targeted_decision = { target = ROOT decision = UPC_appease_the_YCP_repeatable_decision } |

## All country-specific decisions: cost and duration

| Decision | Category | PP cost (raw) | days_remove | days_mission_timeout | days_re_enable | Civilian factory use | Direct event references |
|---|---|---|---:|---:|---:|---|---|
| [GXC_introminigame_secure_state_external_NPA_decision](GXC_decisions.md#gxc_introminigame_secure_state_external_npa_decision) | GXC_trouble_in_the_twin_provinces_external_decision_category | — | — | — | — | — | [GXC.introgame.077](GXC_events_introgame.md#gxcintrogame077) |
| [GXC_introminigame_secure_state_external_UPC_decision](GXC_decisions.md#gxc_introminigame_secure_state_external_upc_decision) | GXC_trouble_in_the_twin_provinces_external_decision_category | — | — | — | — | — | [GXC.introgame.076](GXC_events_introgame.md#gxcintrogame076) |
| [GXC_introminigame_secure_state_external_KMT_decision](GXC_decisions.md#gxc_introminigame_secure_state_external_kmt_decision) | GXC_trouble_in_the_twin_provinces_external_decision_category | — | — | — | — | — | [GXC.introgame.075](GXC_events_introgame.md#gxcintrogame075) |
| [GXC_frontlines_shift_in_liangguang_mission_timer](GXC_decisions.md#gxc_frontlines_shift_in_liangguang_mission_timer) | GXC_trouble_in_the_twin_provinces_decision_category | — | — | 30 | — | — | [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160), [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161), [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162), [GXC.introgame.163](GXC_events_introgame.md#gxcintrogame163), [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164), [GXC.introgame.165](GXC_events_introgame.md#gxcintrogame165), [GXC.introgame.166](GXC_events_introgame.md#gxcintrogame166), [GXC.introgame.167](GXC_events_introgame.md#gxcintrogame167), [GXC.introgame.200](GXC_events_introgame.md#gxcintrogame200), [GXC.introgame.210](GXC_events_introgame.md#gxcintrogame210), [GXC.introgame.220](GXC_events_introgame.md#gxcintrogame220) |
| [GXC_introminigame_KMT_make_their_move_mission](GXC_decisions.md#gxc_introminigame_kmt_make_their_move_mission) | GXC_trouble_in_the_twin_provinces_decision_category | — | — | 7 | — | — | — |
| [GXC_introminigame_UPC_make_their_move_mission](GXC_decisions.md#gxc_introminigame_upc_make_their_move_mission) | GXC_trouble_in_the_twin_provinces_decision_category | — | — | 7 | — | — | — |
| [GXC_introminigame_NPA_make_their_move_mission](GXC_decisions.md#gxc_introminigame_npa_make_their_move_mission) | GXC_trouble_in_the_twin_provinces_decision_category | — | — | 7 | — | — | — |
| [GXC_introminigame_secure_state_decision](GXC_decisions.md#gxc_introminigame_secure_state_decision) | GXC_trouble_in_the_twin_provinces_decision_category | — | — | — | — | — | — |
| [RKT_secure_overseas_donations_decision](GXC_decisions.md#rkt_secure_overseas_donations_decision) | RKT_zeal_decision_category | 10 | 100 | — | 180 | — | — |
| [RKT_encourage_intellectuals_decision](GXC_decisions.md#rkt_encourage_intellectuals_decision) | RKT_zeal_decision_category | 10 | 100 | — | 180 | — | — |
| [RKT_further_militarisation_decision](GXC_decisions.md#rkt_further_militarisation_decision) | RKT_zeal_decision_category | 10 | 100 | — | 180 | — | — |
| [RKT_foster_regionalist_tendencies_decision](GXC_decisions.md#rkt_foster_regionalist_tendencies_decision) | RKT_zeal_decision_category | 10 | 100 | — | 180 | — | — |
| [RKT_expand_national_reconstruction_decision](GXC_decisions.md#rkt_expand_national_reconstruction_decision) | RKT_zeal_decision_category | 10 | 100 | — | 180 | — | — |
| [GXC_coax_the_reluctant_decision](GXC_decisions.md#gxc_coax_the_reluctant_decision) | LKT_decision_category | 10 | 100 | — | 180 | — | — |
| [GXC_court_peasant_activists_decision](GXC_decisions.md#gxc_court_peasant_activists_decision) | LKT_decision_category | 10 | 100 | — | 180 | — | — |
| [GXC_bolster_iron_army_decision](GXC_decisions.md#gxc_bolster_iron_army_decision) | LKT_decision_category | 10 | 100 | — | 180 | — | — |
| [GXC_win_over_unions_decision](GXC_decisions.md#gxc_win_over_unions_decision) | LKT_decision_category | 10 | 100 | — | 180 | — | — |
| [GXC_reinvigorate_the_party_decision](GXC_decisions.md#gxc_reinvigorate_the_party_decision) | LKT_decision_category | 10 | 100 | — | 180 | — | — |
| [GXC_intellectual_reinvigoration_decision](GXC_decisions.md#gxc_intellectual_reinvigoration_decision) | UPC_enthusiasm_decision_category | 10 | 100 | — | 180 | — | — |
| [GXC_develop_a_civilian_apparatus_decision](GXC_decisions.md#gxc_develop_a_civilian_apparatus_decision) | UPC_enthusiasm_decision_category | 10 | 100 | — | 180 | — | — |
| [GXC_harness_the_pearl_river_deltas_wealth_decision](GXC_decisions.md#gxc_harness_the_pearl_river_deltas_wealth_decision) | UPC_enthusiasm_decision_category | 10 | 100 | — | 180 | — | — |
| [GXC_utilise_gentry_connections_decision](GXC_decisions.md#gxc_utilise_gentry_connections_decision) | UPC_enthusiasm_decision_category | 10 | 100 | — | 180 | — | — |
| [GXC_reward_the_armys_loyalty_decision](GXC_decisions.md#gxc_reward_the_armys_loyalty_decision) | UPC_enthusiasm_decision_category | 10 | 100 | — | 180 | — | — |
| [GXC_unleash_regionalist_brawn_decision](GXC_decisions.md#gxc_unleash_regionalist_brawn_decision) | UPC_enthusiasm_decision_category | 10 | 100 | — | 180 | — | — |
| [GXC_execute_leftist_coup_decision](GXC_decisions.md#gxc_execute_leftist_coup_decision) | GXC_KMT_clash_for_canton_decision_category | — | — | — | — | — | [GXC.earlygame.462](GXC_events_earlygame.md#gxcearlygame462) |
| [GXC_disseminate_leftist_agitprop](GXC_decisions.md#gxc_disseminate_leftist_agitprop) | GXC_KMT_clash_for_canton_decision_category | 10 | 30 | — | 30 | — | — |
| [GXC_spread_nationalist_message](GXC_decisions.md#gxc_spread_nationalist_message) | GXC_KMT_clash_for_canton_decision_category | 10 | 30 | — | 30 | — | — |
| [GXC_undermine_chen_jitang](GXC_decisions.md#gxc_undermine_chen_jitang) | GXC_KMT_clash_for_canton_decision_category | — | 30 | — | 30 | — | — |
| [GXC_sideline_chen_mingshu](GXC_decisions.md#gxc_sideline_chen_mingshu) | GXC_KMT_clash_for_canton_decision_category | — | 30 | — | 30 | — | — |
| [GXC_call_for_unity_with_nanjing](GXC_decisions.md#gxc_call_for_unity_with_nanjing) | GXC_KMT_clash_for_canton_decision_category | — | 30 | — | 30 | — | — |
| [GXC_crack_down_on_subversives](GXC_decisions.md#gxc_crack_down_on_subversives) | GXC_KMT_clash_for_canton_decision_category | — | 30 | — | 30 | — | — |
| [GXC_raid_guangdong_army_positions](GXC_decisions.md#gxc_raid_guangdong_army_positions) | GXC_KMT_clash_for_canton_decision_category | — | 30 | — | 30 | — | — |
| [GXC_skirmish_with_fourth_army](GXC_decisions.md#gxc_skirmish_with_fourth_army) | GXC_KMT_clash_for_canton_decision_category | — | 30 | — | 30 | — | — |
| [GXC_destabilise_chen_jitangs_grip](GXC_decisions.md#gxc_destabilise_chen_jitangs_grip) | GXC_KMT_clash_for_canton_decision_category | — | 30 | — | 30 | — | — |
| [GXC_suppress_socialist_insurgents](GXC_decisions.md#gxc_suppress_socialist_insurgents) | GXC_KMT_clash_for_canton_decision_category | — | 30 | — | 30 | — | — |
| [GXC_reaffirm_interprovincial_hegemony](GXC_decisions.md#gxc_reaffirm_interprovincial_hegemony) | GXC_NPA_intrigue_in_lingnan_decision_category | 20 | 100 | — | — | — | — |
| [GXC_attract_foreign_support](GXC_decisions.md#gxc_attract_foreign_support) | GXC_NPA_intrigue_in_lingnan_decision_category | 20 | 100 | — | — | — | — |
| [GXC_harmony_with_the_business_class](GXC_decisions.md#gxc_harmony_with_the_business_class) | GXC_NPA_intrigue_in_lingnan_decision_category | 20 | 100 | — | — | — | — |
| [GXC_rebuilding_a_southern_political_establishment](GXC_decisions.md#gxc_rebuilding_a_southern_political_establishment) | GXC_NPA_intrigue_in_lingnan_decision_category | 20 | 100 | — | — | — | — |
| [GXC_treading_the_lawful_path](GXC_decisions.md#gxc_treading_the_lawful_path) | GXC_NPA_intrigue_in_lingnan_decision_category | 20 | 100 | — | — | — | — |
| [GXC_pressure_liangguang_into_alignment](GXC_decisions.md#gxc_pressure_liangguang_into_alignment) | GXC_NPA_intrigue_in_lingnan_decision_category | 20 | — | — | — | — | [GXC.earlygame.870](GXC_events_earlygame.md#gxcearlygame870), [GXC.earlygame.871](GXC_events_earlygame.md#gxcearlygame871), [GXC.earlygame.872](GXC_events_earlygame.md#gxcearlygame872) |
| [GXC_allure_of_money_and_flattery](GXC_decisions.md#gxc_allure_of_money_and_flattery) | GXC_NPA_intrigue_in_lingnan_decision_category | 10 | 60 | — | — | — | [GXC.earlygame.861](GXC_events_earlygame.md#gxcearlygame861) |
| [GXC_bribing_the_disaffected](GXC_decisions.md#gxc_bribing_the_disaffected) | GXC_NPA_intrigue_in_lingnan_decision_category | — | 60 | — | — | — | [GXC.earlygame.862](GXC_events_earlygame.md#gxcearlygame862) |
| [GXC_issue_threats_to_liangguang](GXC_decisions.md#gxc_issue_threats_to_liangguang) | GXC_NPA_intrigue_in_lingnan_decision_category | — | 60 | — | — | — | [GXC.earlygame.863](GXC_events_earlygame.md#gxcearlygame863) |
| [GXC_accommodate_local_warlords](GXC_decisions.md#gxc_accommodate_local_warlords) | GXC_NPA_intrigue_in_lingnan_decision_category | — | 60 | — | — | — | [GXC.earlygame.864](GXC_events_earlygame.md#gxcearlygame864) |
| [GXC_send_out_peace_feelers](GXC_decisions.md#gxc_send_out_peace_feelers) | GXC_NPA_intrigue_in_lingnan_decision_category | — | 60 | — | — | — | [GXC.earlygame.865](GXC_events_earlygame.md#gxcearlygame865) |
| [GXC_recruit_militias](GXC_decisions.md#gxc_recruit_militias) | GXC_guangxi_army_category | 50 | — | — | — | — | — |
| [GXC_add_support_recon](GXC_decisions.md#gxc_add_support_recon) | GXC_guangxi_army_category | 50 | — | — | — | — | — |
| [GXC_add_support_artillery](GXC_decisions.md#gxc_add_support_artillery) | GXC_guangxi_army_category | 50 | — | — | — | — | — |
| [GXC_add_support_engineers](GXC_decisions.md#gxc_add_support_engineers) | GXC_guangxi_army_category | 50 | — | — | — | — | — |
| [GXC_add_militia_to_template_decision](GXC_decisions.md#gxc_add_militia_to_template_decision) | GXC_guangxi_army_category | 50 | — | — | — | — | — |
| [GXC_chinese_wehrstaat_decision](GXC_decisions.md#gxc_chinese_wehrstaat_decision) | GXC_guangxi_army_category | 40 | 60 | — | — | 3 | — |
| [GXC_agricultural_stabilisation_mission_timer](GXC_decisions.md#gxc_agricultural_stabilisation_mission_timer) | GXC_three_year_plan_decision_category | — | — | 720 | — | — | [GXC.earlygame.200](GXC_events_earlygame.md#gxcearlygame200) |
| [GXC_industrial_stabilisation_mission_timer](GXC_decisions.md#gxc_industrial_stabilisation_mission_timer) | GXC_three_year_plan_decision_category | — | — | 720 | — | — | [GXC.earlygame.201](GXC_events_earlygame.md#gxcearlygame201) |
| [GXC_wengjiang_hydroelectric_plant](GXC_decisions.md#gxc_wengjiang_hydroelectric_plant) | GXC_three_year_plan_decision_category | 40 | 120 | — | — | 1 | — |
| [GXC_guangdong_beverage_factory](GXC_decisions.md#gxc_guangdong_beverage_factory) | GXC_three_year_plan_decision_category | 40 | 120 | — | — | 1 | — |
| [GXC_guangdong_iron_and_steel_mill](GXC_decisions.md#gxc_guangdong_iron_and_steel_mill) | GXC_three_year_plan_decision_category | 50 | 120 | — | — | 1 | — |
| [GXC_guangdong_chemical_and_fertiliser_factory](GXC_decisions.md#gxc_guangdong_chemical_and_fertiliser_factory) | GXC_three_year_plan_decision_category | 50 | 120 | — | — | 1 | — |
| [GXC_mass_collectivisation](GXC_decisions.md#gxc_mass_collectivisation) | GXC_mass_collectivisation_category | 40 | 50 | — | — | 3 | — |
| [GXC_revolutionary_new_culture_decision](GXC_decisions.md#gxc_revolutionary_new_culture_decision) | GXC_revolutionary_new_culture_category | 35 | 40 | — | — | 2 | — |
| [CHN_found_our_faction_decision](UPC_decisions.md#chn_found_our_faction_decision) | foreign_politics | 50 | — | — | — | — | — |
| [CHN_invite_into_east_asian_community](UPC_decisions.md#chn_invite_into_east_asian_community) | foreign_politics | 40 | 50 | — | — | 3 | — |
| [UPC_upcoming_federal_elections_timer](UPC_decisions.md#upc_upcoming_federal_elections_timer) | UPC_elections_decision_category | — | — | 30 | — | — | [GXC.endgame.432](GXC_events_endgame.md#gxcendgame432), [UPC.federalelections.001](UPC_events_federalelections.md#upcfederalelections001) |
| [UPC_elections_swap_sides_decision](UPC_decisions.md#upc_elections_swap_sides_decision) | UPC_elections_decision_category | 0 | — | — | 30 | — | — |
| [UPC_expand_our_ground_game_decision](UPC_decisions.md#upc_expand_our_ground_game_decision) | UPC_elections_decision_category | 40 | 24 | — | 0 | — | — |
| [UPC_leverage_presidential_powers_decision](UPC_decisions.md#upc_leverage_presidential_powers_decision) | UPC_elections_decision_category | — | 24 | — | 0 | — | — |
| [UPC_lean_on_our_military_ties_decision](UPC_decisions.md#upc_lean_on_our_military_ties_decision) | UPC_elections_decision_category | — | 24 | — | 0 | — | — |
| [UPC_campaign_in_state_decision](UPC_decisions.md#upc_campaign_in_state_decision) | UPC_elections_decision_category | — | — | — | — | — | — |
| [UPC_perils_of_a_minority_government_mission](UPC_decisions.md#upc_perils_of_a_minority_government_mission) | UPC_elections_decision_category | — | — | 30 | — | — | — |
| [UPC_form_a_government_decision](UPC_decisions.md#upc_form_a_government_decision) | UPC_elections_decision_category | 0 | — | — | 0 | — | — |
| [UPC_annual_coalition_expectations_timer](UPC_decisions.md#upc_annual_coalition_expectations_timer) | UPC_elections_decision_category | — | — | 360 | — | — | — |
| [UPC_coalition_with_the_KMT_decision](UPC_decisions.md#upc_coalition_with_the_kmt_decision) | UPC_elections_decision_category | global.UPC_coalition_cost_var | — | — | 0 | — | — |
| [UPC_coalition_with_the_CDL_decision](UPC_decisions.md#upc_coalition_with_the_cdl_decision) | UPC_elections_decision_category | global.UPC_coalition_cost_var | — | — | 0 | — | — |
| [UPC_coalition_with_the_GRA_decision](UPC_decisions.md#upc_coalition_with_the_gra_decision) | UPC_elections_decision_category | global.UPC_coalition_cost_var | — | — | 0 | — | — |
| [UPC_coalition_with_the_REP_decision](UPC_decisions.md#upc_coalition_with_the_rep_decision) | UPC_elections_decision_category | global.UPC_coalition_cost_var | — | — | 0 | — | — |
| [UPC_coalition_with_the_DCP_decision](UPC_decisions.md#upc_coalition_with_the_dcp_decision) | UPC_elections_decision_category | global.UPC_coalition_cost_var | — | — | 0 | — | — |
| [UPC_coalition_with_the_STA_decision](UPC_decisions.md#upc_coalition_with_the_sta_decision) | UPC_elections_decision_category | global.UPC_coalition_cost_var | — | — | 0 | — | — |
| [UPC_coalition_with_the_REG_decision](UPC_decisions.md#upc_coalition_with_the_reg_decision) | UPC_elections_decision_category | global.UPC_coalition_cost_var | — | — | 0 | — | — |
| [UPC_coalition_with_the_YCP_decision](UPC_decisions.md#upc_coalition_with_the_ycp_decision) | UPC_elections_decision_category | global.UPC_coalition_cost_var | — | — | 0 | — | — |
| [UPC_appease_the_KMT_repeatable_decision](UPC_decisions.md#upc_appease_the_kmt_repeatable_decision) | UPC_elections_decision_category | 50 | — | — | 0 | — | — |
| [UPC_appease_the_CDL_repeatable_decision](UPC_decisions.md#upc_appease_the_cdl_repeatable_decision) | UPC_elections_decision_category | 50 | — | — | 0 | — | — |
| [UPC_appease_the_GRA_repeatable_decision](UPC_decisions.md#upc_appease_the_gra_repeatable_decision) | UPC_elections_decision_category | 50 | — | — | 0 | — | — |
| [UPC_appease_the_REP_repeatable_decision](UPC_decisions.md#upc_appease_the_rep_repeatable_decision) | UPC_elections_decision_category | 50 | — | — | 0 | — | — |
| [UPC_appease_the_DCP_repeatable_decision](UPC_decisions.md#upc_appease_the_dcp_repeatable_decision) | UPC_elections_decision_category | 50 | — | — | 0 | — | — |
| [UPC_appease_the_STA_repeatable_decision](UPC_decisions.md#upc_appease_the_sta_repeatable_decision) | UPC_elections_decision_category | 50 | — | — | 0 | — | — |
| [UPC_appease_the_REG_repeatable_decision](UPC_decisions.md#upc_appease_the_reg_repeatable_decision) | UPC_elections_decision_category | 50 | — | — | 0 | — | — |
| [UPC_appease_the_YCP_repeatable_decision](UPC_decisions.md#upc_appease_the_ycp_repeatable_decision) | UPC_elections_decision_category | 50 | — | — | 0 | — | — |
| [UPC_building_the_unifying_army_mission](UPC_decisions.md#upc_building_the_unifying_army_mission) | UPC_road_to_unification_decision_category | — | — | 360 | — | — | — |
| [UPC_the_march_of_war_mission](UPC_decisions.md#upc_the_march_of_war_mission) | UPC_road_to_unification_decision_category | — | — | 360 | — | — | — |
| [UPC_exhaust_all_other_options_mission](UPC_decisions.md#upc_exhaust_all_other_options_mission) | UPC_road_to_unification_decision_category | — | — | 365 | — | — | — |
| [UPC_manipulate_the_regionalists](UPC_decisions.md#upc_manipulate_the_regionalists) | UPC_road_to_unification_decision_category | — | 180 | — | — | — | — |
| [UPC_appeal_to_the_moderates](UPC_decisions.md#upc_appeal_to_the_moderates) | UPC_road_to_unification_decision_category | 30 | 180 | — | — | — | — |
| [UPC_intimidate_the_defeatists](UPC_decisions.md#upc_intimidate_the_defeatists) | UPC_road_to_unification_decision_category | — | 180 | — | — | — | — |
| [UPC_build_the_case_for_unification](UPC_decisions.md#upc_build_the_case_for_unification) | UPC_road_to_unification_decision_category | 30 | 180 | — | — | — | — |
| [UPC_strongarm_the_warlords](UPC_decisions.md#upc_strongarm_the_warlords) | UPC_road_to_unification_decision_category | — | 180 | — | — | — | — |
| [UPC_silence_dissenters](UPC_decisions.md#upc_silence_dissenters) | UPC_road_to_unification_decision_category | — | 180 | — | — | — | — |
| [UPC_reassure_the_moderates](UPC_decisions.md#upc_reassure_the_moderates) | UPC_road_to_unification_decision_category | — | 180 | — | — | — | — |
| [UPC_sabotage_peace_talks](UPC_decisions.md#upc_sabotage_peace_talks) | UPC_road_to_unification_decision_category | — | 180 | — | — | — | — |
| [UPC_promise_a_new_era](UPC_decisions.md#upc_promise_a_new_era) | UPC_road_to_unification_decision_category | — | 180 | — | — | — | — |
| [UPC_twin_dragons_united_by_chance](UPC_decisions.md#upc_twin_dragons_united_by_chance) | UPC_road_to_unification_decision_category | 100 | — | — | — | — | [UPC.twindragonevents.001](UPC_events_twindragonevents.md#upctwindragonevents001) |
| [UPC_challenge_the_UPC_decision](UPC_decisions.md#upc_challenge_the_upc_decision) | UPC_enthusiasm_decision_category | 100 | — | — | — | — | — |
| [UPC_eliminate_UPC_pretenders_decision](UPC_decisions.md#upc_eliminate_upc_pretenders_decision) | UPC_enthusiasm_decision_category | 50 | — | — | — | — | — |
| [UPC_bolster_provincial_security_decision](UPC_decisions.md#upc_bolster_provincial_security_decision) | UPC_enthusiasm_decision_category | — | 120 | — | — | — | [UPC.enthusiasmmechanic.001](UPC_events_enthusiasmmechanic.md#upcenthusiasmmechanic001) |
| [UPC_implement_democratic_reforms_decision](UPC_decisions.md#upc_implement_democratic_reforms_decision) | UPC_enthusiasm_decision_category | 10 | 120 | — | — | — | [UPC.enthusiasmmechanic.002](UPC_events_enthusiasmmechanic.md#upcenthusiasmmechanic002) |
| [UPC_protect_provincial_rights_decision](UPC_decisions.md#upc_protect_provincial_rights_decision) | UPC_enthusiasm_decision_category | — | 120 | — | — | — | [UPC.enthusiasmmechanic.003](UPC_events_enthusiasmmechanic.md#upcenthusiasmmechanic003) |
| [UPC_follow_federal_policies_decision](UPC_decisions.md#upc_follow_federal_policies_decision) | UPC_enthusiasm_decision_category | — | 120 | — | — | — | [UPC.enthusiasmmechanic.004](UPC_events_enthusiasmmechanic.md#upcenthusiasmmechanic004) |
| [UPC_stressing_our_neutrality_decision](UPC_decisions.md#upc_stressing_our_neutrality_decision) | UPC_enthusiasm_decision_category | — | 120 | — | — | — | [UPC.enthusiasmmechanic.005](UPC_events_enthusiasmmechanic.md#upcenthusiasmmechanic005) |
| [UPC_support_for_unification_efforts_decision](UPC_decisions.md#upc_support_for_unification_efforts_decision) | UPC_enthusiasm_decision_category | — | 120 | — | — | — | [UPC.enthusiasmmechanic.006](UPC_events_enthusiasmmechanic.md#upcenthusiasmmechanic006) |
| [UPC_warlord_supports_GRA_decision](UPC_decisions.md#upc_warlord_supports_gra_decision) | UPC_enthusiasm_decision_category | 50 | 120 | — | — | — | [UPC.federalelections.310](UPC_events_federalelections.md#upcfederalelections310) |
| [UPC_warlord_supports_CDL_decision](UPC_decisions.md#upc_warlord_supports_cdl_decision) | UPC_enthusiasm_decision_category | 50 | 120 | — | — | — | [UPC.federalelections.311](UPC_events_federalelections.md#upcfederalelections311) |
| [UPC_warlord_supports_liberals_decision](UPC_decisions.md#upc_warlord_supports_liberals_decision) | UPC_enthusiasm_decision_category | 50 | 120 | — | — | — | [UPC.federalelections.312](UPC_events_federalelections.md#upcfederalelections312) |
| [UPC_warlord_supports_regionalism_decision](UPC_decisions.md#upc_warlord_supports_regionalism_decision) | UPC_enthusiasm_decision_category | — | 120 | — | — | — | [UPC.federalelections.313](UPC_events_federalelections.md#upcfederalelections313) |
| [UPC_warlord_embrace_radicalism_decision](UPC_decisions.md#upc_warlord_embrace_radicalism_decision) | UPC_enthusiasm_decision_category | — | 120 | — | — | — | [UPC.federalelections.314](UPC_events_federalelections.md#upcfederalelections314) |
| [UPC_enter_negotiations_with_guangzhou](UPC_decisions.md#upc_enter_negotiations_with_guangzhou) | chinese_unification | 0 | — | — | — | — | [UPC.unificationtree.010](UPC_events_unificationtree.md#upcunificationtree010) |

## Event chains: literal scheduling lines

| Source event | Scheduled events and delays (raw code lines) |
|---|---|
| [GXC.introgame.001](GXC_events_introgame.md#gxcintrogame001) | country_event = { #Crumbling Hegemonies in China; country_event = { id = GXC.introgame.002 days = 7 } #Warring Factions in Eastern Guangdong |
| [GXC.introgame.002](GXC_events_introgame.md#gxcintrogame002) | country_event = { #Warring Factions in Eastern Guangdong |
| [GXC.introgame.003](GXC_events_introgame.md#gxcintrogame003) | country_event = { #Anti-Concessionist Violence in Canton; country_event = { id = GXC.introgame.004 days = 4 } #Shifting Loyalties in Southern Liangguang |
| [GXC.introgame.004](GXC_events_introgame.md#gxcintrogame004) | country_event = { #Shifting Loyalties in Southern Liangguang; country_event = { id = GXC.introgame.005 days = 4 } #The Baise Borderlands |
| [GXC.introgame.005](GXC_events_introgame.md#gxcintrogame005) | country_event = { #The Baise Borderlands |
| [GXC.introgame.006](GXC_events_introgame.md#gxcintrogame006) | country_event = { #The Young Guangxi War Council |
| [GXC.introgame.007](GXC_events_introgame.md#gxcintrogame007) | country_event = { #Black Monday Devastates Canton |
| [GXC.introgame.008](GXC_events_introgame.md#gxcintrogame008) | country_event = { #The Smiling Tiger Falls |
| [GXC.introgame.009](GXC_events_introgame.md#gxcintrogame009) | country_event = { #A War on Two Fronts; country_event = { id = GXC.introgame.010 days = 7 } #Turning Point in Guangzhou; country_event = { id = YUN.introgame.050 days = 14 } #The Guizhou Connection |
| [GXC.introgame.010](GXC_events_introgame.md#gxcintrogame010) | country_event = { #Turning Point in Guangzhou; country_event = { id = GXC.introgame.150 days = 1 } #Liangguang Devolves Into Civil War |
| [GXC.introgame.050](GXC_events_introgame.md#gxcintrogame050) | country_event = { #Our Interests in Guangzhou; GXC = { country_event = { id = GXC.introgame.051 days = 3 random_days = 4 } } #[FROM.GetNameDefCap] Supports Chen Lianbo |
| [GXC.introgame.051](GXC_events_introgame.md#gxcintrogame051) | country_event = { #[FROM.GetNameDefCap] Supports Chen Lianbo; FROM = { country_event = { id = GXC.introgame.080 days = 3 } } |
| [GXC.introgame.055](GXC_events_introgame.md#gxcintrogame055) | country_event = { #Shen Hongying, Governor of Guangdong?; GXC = { country_event = { id = GXC.introgame.056 days = 3 random_days = 4 } } #[FROM.GetNameDefCap] Supports Shen Hongying |
| [GXC.introgame.056](GXC_events_introgame.md#gxcintrogame056) | country_event = { #[FROM.GetNameDefCap] Supports Shen Hongying; FROM = { country_event = { id = GXC.introgame.080 days = 3 } } |
| [GXC.introgame.060](GXC_events_introgame.md#gxcintrogame060) | country_event = { #Yunnan's Ambitions in Guangxi; GXC = { country_event = { id = GXC.introgame.061 days = 3 random_days = 4 } } #Liu Zhenhuan’s Schemes in Guangxi; GXC = { country_event = { id = GXC.introgame.062 days = 3 random_days = 4 } } #Li Zongren Steps Up His Raids |
| [GXC.introgame.061](GXC_events_introgame.md#gxcintrogame061) | country_event = { #Liu Zhenhuan's Schemes in Guangxi; FROM = { country_event = { id = GXC.introgame.080 days = 3 } } |
| [GXC.introgame.062](GXC_events_introgame.md#gxcintrogame062) | country_event = { #Li Zongren Steps Up His Raids; FROM = { country_event = { id = GXC.introgame.080 days = 3 } } |
| [GXC.introgame.065](GXC_events_introgame.md#gxcintrogame065) | country_event = { #Our Southern Neighbours; GXC = { country_event = { id = GXC.introgame.066 days = 3 random_days = 4 } } #Hunan aids a Federalist Resurgence?; GXC = { country_event = { id = GXC.introgame.067 days = 3 random_days = 4 } } #Kuomintang Smuggling Operations In Hunan |
| [GXC.introgame.066](GXC_events_introgame.md#gxcintrogame066) | country_event = { #Hunan aids a Federalist Resurgence?; FROM = { country_event = { id = GXC.introgame.080 days = 3 } } |
| [GXC.introgame.067](GXC_events_introgame.md#gxcintrogame067) | country_event = { #Kuomintang Smuggling Operations in Hunan; FROM = { country_event = { id = GXC.introgame.080 days = 3 } } |
| [GXC.introgame.070](GXC_events_introgame.md#gxcintrogame070) | country_event = { #Chen Mingshu Requests Funds; GXC = { country_event = { id = GXC.introgame.071 days = 3 random_days = 4 } } #MinGan Reinforces Their Southern Flank |
| [GXC.introgame.071](GXC_events_introgame.md#gxcintrogame071) | country_event = { #MinGan Reinforces Their Southern Flank; FROM = { country_event = { id = GXC.introgame.080 days = 3 } } |
| [GXC.introgame.075](GXC_events_introgame.md#gxcintrogame075) | country_event = { #The Kuomintang Receive Reinforcements |
| [GXC.introgame.076](GXC_events_introgame.md#gxcintrogame076) | country_event = { #The Federalists Receive Reinforcements |
| [GXC.introgame.077](GXC_events_introgame.md#gxcintrogame077) | country_event = { #The Establishment Receives Reinforcements |
| [GXC.introgame.080](GXC_events_introgame.md#gxcintrogame080) | country_event = { #Our Efforts in Liangguang Quashed |
| [GXC.introgame.100](GXC_events_introgame.md#gxcintrogame100) | country_event = { #A Shared Future for the Two Guangs |
| [GXC.introgame.150](GXC_events_introgame.md#gxcintrogame150) | country_event = { #Liangguang Devolves Into Civil War; country_event = { id = YUN.introgame.006 days = 1 } #Tang Jiyao’s Gambit |
| [GXC.introgame.160](GXC_events_introgame.md#gxcintrogame160) | country_event = { #X March Out of Guangdong |
| [GXC.introgame.161](GXC_events_introgame.md#gxcintrogame161) | country_event = { #X Advance into Guangzhou |
| [GXC.introgame.162](GXC_events_introgame.md#gxcintrogame162) | country_event = { #X Move into the Guangdong Countryside |
| [GXC.introgame.163](GXC_events_introgame.md#gxcintrogame163) | country_event = { #X Make Random Gains in Guangdong |
| [GXC.introgame.164](GXC_events_introgame.md#gxcintrogame164) | country_event = { #X March Out of Guangxi |
| [GXC.introgame.165](GXC_events_introgame.md#gxcintrogame165) | country_event = { #X Advance into Nanning |
| [GXC.introgame.166](GXC_events_introgame.md#gxcintrogame166) | country_event = { #X Move into the Guangxi Countryside |
| [GXC.introgame.167](GXC_events_introgame.md#gxcintrogame167) | country_event = { #X Make Random Gains in Guangxi |
| [GXC.introgame.200](GXC_events_introgame.md#gxcintrogame200) | country_event = { #Liangguang’s Morale Begins to Waver |
| [GXC.introgame.210](GXC_events_introgame.md#gxcintrogame210) | country_event = { #X Forces Lose Momentum |
| [GXC.introgame.220](GXC_events_introgame.md#gxcintrogame220) | country_event = { #Rival Forces Melt Away |
| [GXC.introgame.400](GXC_events_introgame.md#gxcintrogame400) | country_event = { #The Liangguang Economic Outlook |
| [GXC.earlygame.000](GXC_events_earlygame.md#gxcearlygame000) | country_event = { #The issue of Military Consolidation |
| [GXC.earlygame.001](GXC_events_earlygame.md#gxcearlygame001) | country_event = { #Fate of the Old Guangxi Clans |
| [GXC.earlygame.002](GXC_events_earlygame.md#gxcearlygame002) | country_event = { #Fate of the Kuomintang Remnant |
| [GXC.earlygame.003](GXC_events_earlygame.md#gxcearlygame003) | country_event = { #Fate of the Yue Army |
| [GXC.earlygame.010](GXC_events_earlygame.md#gxcearlygame010) | country_event = { #To Unite the Peasants and the Army |
| [GXC.earlygame.011](GXC_events_earlygame.md#gxcearlygame011) | country_event = { #Clearing the Banditry |
| [GXC.earlygame.012](GXC_events_earlygame.md#gxcearlygame012) | country_event = { #The Cadet's new Curriculum |
| [GXC.earlygame.020](GXC_events_earlygame.md#gxcearlygame020) | country_event = { #The Influence of the Eagle |
| [GXC.earlygame.021](GXC_events_earlygame.md#gxcearlygame021) | country_event = { #Our Prospective Advisors |
| [GXC.earlygame.022](GXC_events_earlygame.md#gxcearlygame022) | country_event = { #Importing Equipment |
| [GXC.earlygame.030](GXC_events_earlygame.md#gxcearlygame030) | country_event = { #A New Academy Opens |
| [GXC.earlygame.031](GXC_events_earlygame.md#gxcearlygame031) | country_event = { #Political Commissars in the New Academy |
| [GXC.earlygame.032](GXC_events_earlygame.md#gxcearlygame032) | country_event = { #The Mobile Corps Dilemma |
| [GXC.earlygame.041](GXC_events_earlygame.md#gxcearlygame041) | country_event = { #Foreign Arms Licensing |
| [GXC.earlygame.042](GXC_events_earlygame.md#gxcearlygame042) | country_event = { #Our Domestic Daredevils |
| [GXC.earlygame.043](GXC_events_earlygame.md#gxcearlygame043) | country_event = { #Liangguang Air Force Program |
| [GXC.earlygame.044](GXC_events_earlygame.md#gxcearlygame044) | country_event = { #Patrolling the South China Sea |
| [GXC.earlygame.050](GXC_events_earlygame.md#gxcearlygame050) | country_event = { #The Liangguang Joint Military and Political Conference |
| [GXC.earlygame.051](GXC_events_earlygame.md#gxcearlygame051) | country_event = { #Two Military Systems |
| [GXC.earlygame.052](GXC_events_earlygame.md#gxcearlygame052) | country_event = { #Cadres of the National Revolution |
| [GXC.earlygame.053](GXC_events_earlygame.md#gxcearlygame053) | country_event = { #Adult Education Women's Units |
| [GXC.earlygame.054](GXC_events_earlygame.md#gxcearlygame054) | country_event = { #The Three Principles and Self Reliance |
| [GXC.earlygame.055](GXC_events_earlygame.md#gxcearlygame055) | country_event = { #The Hero of the 4th Army |
| [GXC.earlygame.070](GXC_events_earlygame.md#gxcearlygame070) | country_event = { #The New Headmaster; hidden_effect = { country_event = { id = GXC.earlygame.055 days = 14 } } |
| [GXC.earlygame.071](GXC_events_earlygame.md#gxcearlygame071) | country_event = { #The Headmaster's Legacy |
| [GXC.earlygame.072](GXC_events_earlygame.md#gxcearlygame072) | country_event = { #Russian Military Advisors |
| [GXC.earlygame.073](GXC_events_earlygame.md#gxcearlygame073) | country_event = { #Clashing Personalities of the Guard |
| [GXC.earlygame.074](GXC_events_earlygame.md#gxcearlygame074) | country_event = { #The Soul of Whampoa |
| [GXC.earlygame.090](GXC_events_earlygame.md#gxcearlygame090) | country_event = { #Power Games in the Fleet |
| [GXC.earlygame.100](GXC_events_earlygame.md#gxcearlygame100) | country_event = { #State of Affairs of the Naval Whampoa |
| [GXC.earlygame.101](GXC_events_earlygame.md#gxcearlygame101) | country_event = { #A Comprehensive Study of the Art of War |
| [GXC.earlygame.105](GXC_events_earlygame.md#gxcearlygame105) | country_event = { #Composition of the Yue Army |
| [GXC.earlygame.106](GXC_events_earlygame.md#gxcearlygame106) | country_event = { #National Reconstruction and the Military Arm |
| [GXC.earlygame.111](GXC_events_earlygame.md#gxcearlygame111) | country_event = { #Vestiges of the Past and the Success of an Institution |
| [GXC.earlygame.112](GXC_events_earlygame.md#gxcearlygame112) | country_event = { #Politicisation of the Army |
| [GXC.earlygame.113](GXC_events_earlygame.md#gxcearlygame113) | country_event = { #The Colourful Cast of the National Army. |
| [GXC.earlygame.116](GXC_events_earlygame.md#gxcearlygame116) | country_event = { #Role of the Zizhijun Model |
| [GXC.earlygame.117](GXC_events_earlygame.md#gxcearlygame117) | country_event = { #Autonomy at Home, Autonomy in the Army |
| [GXC.earlygame.121](GXC_events_earlygame.md#gxcearlygame121) | country_event = { #Reconstituting the German Military Mission |
| [GXC.earlygame.122](GXC_events_earlygame.md#gxcearlygame122) | country_event = { #Auftragstaktik, and Military-Industrial Victory |
| [GXC.earlygame.200](GXC_events_earlygame.md#gxcearlygame200) | country_event = { #Rice Glut |
| [GXC.earlygame.201](GXC_events_earlygame.md#gxcearlygame201) | country_event = { #The Strife of Guangzhou |
| [GXC.earlygame.202](GXC_events_earlygame.md#gxcearlygame202) | country_event = { #Youth Education Program |
| [GXC.earlygame.203](GXC_events_earlygame.md#gxcearlygame203) | country_event = { #The Tax Incentive |
| [GXC.earlygame.220](GXC_events_earlygame.md#gxcearlygame220) | country_event = { #Guangxi's Crossroads |
| [GXC.earlygame.221](GXC_events_earlygame.md#gxcearlygame221) | country_event = { #Road Building Competitions |
| [GXC.earlygame.222](GXC_events_earlygame.md#gxcearlygame222) | country_event = { #Granary System |
| [GXC.earlygame.223](GXC_events_earlygame.md#gxcearlygame223) | country_event = { #Sugar Industry Schemes |
| [GXC.earlygame.224](GXC_events_earlygame.md#gxcearlygame224) | country_event = { #Dealing with the Dealing with the King of Peasants |
| [GXC.earlygame.240](GXC_events_earlygame.md#gxcearlygame240) | country_event = { #Trade fair in Liuzhou |
| [GXC.earlygame.241](GXC_events_earlygame.md#gxcearlygame241) | country_event = { #Unions Mobilise |
| [GXC.earlygame.242](GXC_events_earlygame.md#gxcearlygame242) | country_event = { #Merchant Affairs |
| [GXC.earlygame.250](GXC_events_earlygame.md#gxcearlygame250) | country_event = { #Hall of Benevolence |
| [GXC.earlygame.251](GXC_events_earlygame.md#gxcearlygame251) | country_event = { #Sun Yat-sen University |
| [GXC.earlygame.270](GXC_events_earlygame.md#gxcearlygame270) | country_event = { #Guangdong Cooperative; country_event = { id = GXC.earlygame.271 days = 60 }; country_event = { id = GXC.earlygame.272 days = 60 } |
| [GXC.earlygame.271](GXC_events_earlygame.md#gxcearlygame271) | country_event = { #Transport Cooperatives; country_event = { id = GXC.earlygame.273 days = 60 } |
| [GXC.earlygame.272](GXC_events_earlygame.md#gxcearlygame272) | country_event = { #Cooperatives and Communism |
| [GXC.earlygame.273](GXC_events_earlygame.md#gxcearlygame273) | country_event = { #Bai Chongxi on agricultural reforms; country_event = { id = GXC.earlygame.274 days = 60 }; country_event = { id = GXC.earlygame.275 days = 60 } |
| [GXC.earlygame.274](GXC_events_earlygame.md#gxcearlygame274) | country_event = { #Cattle Industry and increased production |
| [GXC.earlygame.275](GXC_events_earlygame.md#gxcearlygame275) | country_event = { #Land Reclamation Efforts |
| [GXC.earlygame.290](GXC_events_earlygame.md#gxcearlygame290) | country_event = { #Common People's Palance |
| [GXC.earlygame.291](GXC_events_earlygame.md#gxcearlygame291) | country_event = { #Guangxi Tariff Plan |
| [GXC.earlygame.292](GXC_events_earlygame.md#gxcearlygame292) | country_event = { #Disagreements on Tariffs |
| [GXC.earlygame.300](GXC_events_earlygame.md#gxcearlygame300) | country_event = { #Rebuilding Finances |
| [GXC.earlygame.301](GXC_events_earlygame.md#gxcearlygame301) | country_event = { #Excising the King of Vices |
| [GXC.earlygame.302](GXC_events_earlygame.md#gxcearlygame302) | country_event = { #China's Plunge into Modernity |
| [GXC.earlygame.303](GXC_events_earlygame.md#gxcearlygame303) | country_event = { #Ending the Age of Anarchy |
| [GXC.earlygame.304](GXC_events_earlygame.md#gxcearlygame304) | country_event = { #Washington's Favour |
| [GXC.earlygame.305](GXC_events_earlygame.md#gxcearlygame305) | country_event = { #Collective Bargaining |
| [GXC.earlygame.306](GXC_events_earlygame.md#gxcearlygame306) | country_event = { #Kneecapping the Revolution's Engine |
| [GXC.earlygame.307](GXC_events_earlygame.md#gxcearlygame307) | country_event = { #Reform in the Paint of Revolution? |
| [GXC.earlygame.308](GXC_events_earlygame.md#gxcearlygame308) | country_event = { #Education by a Social Democrat; hidden_effect = { country_event = { id = GXC.earlygame.313 days = 3 } } #Educator of the South |
| [GXC.earlygame.309](GXC_events_earlygame.md#gxcearlygame309) | country_event = { #Free Business in a Free China |
| [GXC.earlygame.310](GXC_events_earlygame.md#gxcearlygame310) | country_event = { #March of a Tempered Radical; hidden_effect = { country_event = { id = GXC.earlygame.311 days = 12 } } #Zhang Dongsun's Theory of Socialism |
| [GXC.earlygame.311](GXC_events_earlygame.md#gxcearlygame311) | country_event = { #Zhang Dongsun’s Theory of Socialism; hidden_effect = { country_event = { id = GXC.earlygame.314 days = 3 } } #Socialism through the Handshake |
| [GXC.earlygame.312](GXC_events_earlygame.md#gxcearlygame312) | country_event = { #Socialist Theory Put in Action |
| [GXC.earlygame.313](GXC_events_earlygame.md#gxcearlygame313) | country_event = { #Education by a Social Democrat |
| [GXC.earlygame.314](GXC_events_earlygame.md#gxcearlygame314) | country_event = { #Socialism through the Handshake; hidden_effect = { country_event = { id = GXC.earlygame.312 days = 12 } } #Socialist Theory Put in Action |
| [GXC.earlygame.400](GXC_events_earlygame.md#gxcearlygame400) | GXC = { country_event = { id = GXC.earlygame.402 days = 3 } } #Tensions in Guangdong; CHI = { country_event = { id = GXC.earlygame.460 days = 7 } } #The Clash for Canton; news_event = GXC.earlygame.401 |
| [GXC.earlygame.401](GXC_events_earlygame.md#gxcearlygame401) | news_event = { #Kuomintang Revolution in Liangguang |
| [GXC.earlygame.402](GXC_events_earlygame.md#gxcearlygame402) | hidden_effect = { country_event = { id = GXC.earlygame.403 days = 45 } } #Rise of the New Guangxi Clique - Starts a Phase 2 Exclusive event chain. |
| [GXC.earlygame.403](GXC_events_earlygame.md#gxcearlygame403) | hidden_effect = { country_event = { id = GXC.earlygame.404 days = 45 } } #Socialists in Guangzhou |
| [GXC.earlygame.404](GXC_events_earlygame.md#gxcearlygame404) | hidden_effect = { country_event = { id = GXC.earlygame.405 days = 45 } } #Moscow’s Exiles |
| [GXC.earlygame.460](GXC_events_earlygame.md#gxcearlygame460) | 25 = { country_event = { id = GXC.earlygame.465 days = 3 } } #Peasants Organising in the Countryside; 25 = { country_event = { id = GXC.earlygame.466 days = 3 } } #Syndicalist Agitation in Canton; 25 = { country_event = { id = GXC.earlygame.467 days = 3 } } #Republican Intellectuals Protest; 25 = { country_event = { id = GXC.earlygame.468 days = 3 } } #Fourth Army Reinforcements |
| [GXC.earlygame.462](GXC_events_earlygame.md#gxcearlygame462) | CHI = { country_event = { id = GXC.earlygame.463 days = 1 } } #Chen Mingshu's Coup Fails; CHI = { country_event = { id = GXC.earlygame.464 days = 1 } } #Chen Mingshu's Coup Succeeds; GXC = { country_event = { id = GXC.midgame.540 days = 14 } } #The Organic Law of Guangdong |
| [GXC.earlygame.600](GXC_events_earlygame.md#gxcearlygame600) | news_event = { id = GXC.earlygame.601 days = 1 }; country_event = { id = GXC.earlygame.602 days = 45 } |
| [GXC.earlygame.601](GXC_events_earlygame.md#gxcearlygame601) | news_event = { #Federalist Revival in Liangguang |
| [GXC.earlygame.602](GXC_events_earlygame.md#gxcearlygame602) | country_event = { id = GXC.earlygame.603 days = 45 } |
| [GXC.earlygame.603](GXC_events_earlygame.md#gxcearlygame603) | country_event = { id = GXC.earlygame.604 days = 45 } |
| [GXC.earlygame.702](GXC_events_earlygame.md#gxcearlygame702) | hidden_effect = { country_event = { id = GXC.earlygame.703 days = 360 random_days = 360 } } #Liu Zhenhuan's Rule Over Guangxi; hidden_effect = { country_event = { id = GXC.earlygame.704 days = 360 random_days = 360 } } #Guangxi Drifts Away Under Lin Hu; hidden_effect = { country_event = { id = GXC.earlygame.705 days = 360 random_days = 360 } } #The Death of Governor Yin Ji |
| [GXC.earlygame.800](GXC_events_earlygame.md#gxcearlygame800) | news_event = { id = GXC.earlygame.801 days = 1 } #Regionalist Powers Hold Onto Liangguang; country_event = { id = GXC.earlygame.802 days = 3 } #North and South // Only 3 days because we need to explain the mechanic ASAP |
| [GXC.earlygame.801](GXC_events_earlygame.md#gxcearlygame801) | news_event = { #Regionalist Powers Hold Onto Liangguang |
| [GXC.earlygame.802](GXC_events_earlygame.md#gxcearlygame802) | country_event = { id = GXC.earlygame.803 days = 45 } #Politics of Southern China; country_event = { id = GXC.earlygame.860 days = 3 } #The Southern Struggle |
| [GXC.earlygame.803](GXC_events_earlygame.md#gxcearlygame803) | country_event = { id = GXC.earlygame.804 days = 45 } #The Lesser Factions of Liangguang |
| [GXC.earlygame.804](GXC_events_earlygame.md#gxcearlygame804) | country_event = { id = GXC.earlygame.805 days = 45 } #Ideology and the Regionalists |
| [GXC.earlygame.805](GXC_events_earlygame.md#gxcearlygame805) | country_event = { id = GXC.earlygame.900 days = 160 random_days = 40 } #Rise of the Young Guangxi Faction |
| [GXC.earlygame.830](GXC_events_earlygame.md#gxcearlygame830) | country_event = { #Minority Groups in Guangxi |
| [GXC.earlygame.831](GXC_events_earlygame.md#gxcearlygame831) | country_event = { #Halls of Jade, Lorded by Tigers |
| [GXC.earlygame.832](GXC_events_earlygame.md#gxcearlygame832) | country_event = { #Crushing the Kuomintang |
| [GXC.earlygame.833](GXC_events_earlygame.md#gxcearlygame833) | country_event = { #Dismantling the Yue Clique |
| [GXC.earlygame.834](GXC_events_earlygame.md#gxcearlygame834) | country_event = { #Cantonese Cinema |
| [GXC.earlygame.860](GXC_events_earlygame.md#gxcearlygame860) | 20 = { country_event = { id = GXC.earlygame.861 days = 3 } } #[FROM.Adjective] Aid and Praise; 20 = { country_event = { id = GXC.earlygame.862 days = 3 } } #Reports of Bribery by [FROM.Adjective] Agents; country_event = { id = GXC.earlygame.863 days = 3 } #Military Threats from [FROM.GetNameDefCap]; country_event = { id = GXC.earlygame.864 days = 3 } #[FROM.GetNameDefCap] Accommodates Local Warlords; country_event = { id = GXC.earlygame.865 days = 3 } #[FROM.GetNameDefCap] Offers Peace Feelers |
| [GXC.earlygame.861](GXC_events_earlygame.md#gxcearlygame861) | country_event = { #[FROM.Adjective] Aid and Praise; FROM = { country_event = GXC.earlygame.866 } |
| [GXC.earlygame.862](GXC_events_earlygame.md#gxcearlygame862) | country_event = { #Reports of Bribery by [FROM.Adjective] Agents; FROM = { country_event = GXC.earlygame.866 } |
| [GXC.earlygame.863](GXC_events_earlygame.md#gxcearlygame863) | country_event = { #Military Threats from [FROM.GetNameDefCap]; FROM = { country_event = GXC.earlygame.866 } |
| [GXC.earlygame.864](GXC_events_earlygame.md#gxcearlygame864) | country_event = { #[FROM.GetNameDefCap] Accommodates Local Warlords; FROM = { country_event = GXC.earlygame.866 } |
| [GXC.earlygame.865](GXC_events_earlygame.md#gxcearlygame865) | country_event = { #[FROM.GetNameDefCap] Offers Peace Feelers; FROM = { country_event = GXC.earlygame.866 } |
| [GXC.earlygame.866](GXC_events_earlygame.md#gxcearlygame866) | country_event = { #Liangguang Thwarts Our Efforts |
| [GXC.earlygame.870](GXC_events_earlygame.md#gxcearlygame870) | country_event = { #[FROM.GetNameDefCap] Pressures Us to Swear Loyalty (Zhili); FROM = { country_event = { id = GXC.earlygame.873 days = 1 } } #Liangguang Stands Defiant!; country_event = GXC.midgame.860 |
| [GXC.earlygame.871](GXC_events_earlygame.md#gxcearlygame871) | country_event = { #[FROM.GetNameDefCap] Pressures Us to Swear Loyalty (Fengtian); AGJ = { country_event = { id = GXC.earlygame.873 days = 1 } } #Liangguang Stands Defiant!; country_event = GXC.midgame.860 |
| [GXC.earlygame.872](GXC_events_earlygame.md#gxcearlygame872) | country_event = { #[FROM.GetNameDefCap] Pressures Us to Swear Loyalty (Generic Beijing); var:608.owner = { country_event = { id = GXC.earlygame.873 days = 1 } } #Liangguang Stands Defiant!; country_event = GXC.midgame.860 |
| [GXC.earlygame.873](GXC_events_earlygame.md#gxcearlygame873) | country_event = { #Liangguang Stands Defiant! |
| [GXC.earlygame.900](GXC_events_earlygame.md#gxcearlygame900) | country_event = { id = GXC.earlygame.901 days = 160 random_days = 40 } #The Shen Army in Shaoguan |
| [GXC.earlygame.901](GXC_events_earlygame.md#gxcearlygame901) | country_event = { id = GXC.earlygame.902 days = 160 random_days = 40 } #Politics of the Canton City-State |
| [GXC.earlygame.902](GXC_events_earlygame.md#gxcearlygame902) | country_event = { id = GXC.earlygame.903 days = 160 random_days = 40 } #Warlords, Democrats, and Socialists |
| [GXC.earlygame.903](GXC_events_earlygame.md#gxcearlygame903) | country_event = { id = GXC.earlygame.904 days = 160 random_days = 40 } #The Governor and the Assembly |
| [GXC.earlygame.904](GXC_events_earlygame.md#gxcearlygame904) | country_event = { id = GXC.earlygame.905 days = 160 random_days = 40 } #Power Struggle Over Old Guangxi |
| [GXC.earlygame.905](GXC_events_earlygame.md#gxcearlygame905) | country_event = { id = GXC.earlygame.906 days = 160 random_days = 40 } #Wealth and Power |
| [GXC.earlygame.906](GXC_events_earlygame.md#gxcearlygame906) | country_event = { id = GXC.earlygame.907 days = 160 random_days = 40 } #The Hainan Conflict |
| [GXC.earlygame.907](GXC_events_earlygame.md#gxcearlygame907) | country_event = { id = GXC.earlygame.908 days = 160 random_days = 40 } #Unity and Self-Rule |
| [GXC.earlygame.908](GXC_events_earlygame.md#gxcearlygame908) | country_event = { id = GXC.earlygame.909 days = 160 random_days = 40 } #November 4th and the Warlords |
| [GXC.midgame.400](GXC_events_midgame.md#gxcmidgame400) | immediate = { hidden_effect = { country_event = { id = GXC.midgame.401 days = 3 } } } #Imperialism vs Anti-Imperialism; country_event = { id = GXC.earlygame.251 days = 40 } #Alternative trigger; news_event = GXC.midgame.4000 #The Guangzhou Nationalist Government |
| [GXC.midgame.4000](GXC_events_midgame.md#gxcmidgame4000) | news_event = { #The Guangzhou Nationalist Government |
| [GXC.midgame.401](GXC_events_midgame.md#gxcmidgame401) | immediate = { hidden_effect = { country_event = { id = GXC.midgame.402 days = 3 } } } #Nationalism in the East vs West |
| [GXC.midgame.402](GXC_events_midgame.md#gxcmidgame402) | immediate = { hidden_effect = { country_event = { id = GXC.midgame.403 days = 3 } } } #Democracy and Anarchism |
| [GXC.midgame.403](GXC_events_midgame.md#gxcmidgame403) | immediate = { hidden_effect = { country_event = { id = GXC.midgame.404 days = 3 } } } #People's Welfare and Socialism |
| [GXC.midgame.404](GXC_events_midgame.md#gxcmidgame404) | immediate = { hidden_effect = { country_event = { id = GXC.midgame.405 days = 3 } } } #Development of the Revolution |
| [GXC.midgame.405](GXC_events_midgame.md#gxcmidgame405) | immediate = { hidden_effect = { country_event = { id = GXC.midgame.406 days = 3 } } } #The Revolutionary Future |
| [GXC.midgame.406](GXC_events_midgame.md#gxcmidgame406) | country_event = { id = GXC.midgame.410 days = 60 } #Hawaii's Prodigal Son; country_event = { id = GXC.midgame.407 days = 21 } #The Fate of the Fourth Army |
| [GXC.midgame.407](GXC_events_midgame.md#gxcmidgame407) | CHI = { country_event = { id = GXC.midgame.408 hours = 1 } } #The Fourth Army Retreats; CHI = { country_event = { id = GXC.midgame.409 days = 3 } } #The Fourth Army Defects |
| [GXC.midgame.430](GXC_events_midgame.md#gxcmidgame430) | country_event = { id = GXC.midgame.440 days = 180 random_days = 10 } #Cadres, Cooperatives and the Countryside; country_event = { id = GXC.midgame.431 days = 180 random_days = 10 } #Divided Revolution |
| [GXC.midgame.431](GXC_events_midgame.md#gxcmidgame431) | country_event = { id = GXC.midgame.432 days = 180 random_days = 10 } #Three-In-One System |
| [GXC.midgame.432](GXC_events_midgame.md#gxcmidgame432) | country_event = { id = GXC.midgame.431 days = 180 random_days = 10 } #The Divided Revolution; country_event = { id = GXC.midgame.433 days = 180 random_days = 10 } #The Government in Guangdong |
| [GXC.midgame.433](GXC_events_midgame.md#gxcmidgame433) | country_event = { id = GXC.midgame.432 days = 180 random_days = 10 } #Three-In-One System; country_event = { id = GXC.midgame.434 days = 180 random_days = 10 } #Unscrupulous Influences |
| [GXC.midgame.434](GXC_events_midgame.md#gxcmidgame434) | country_event = { id = GXC.midgame.433 days = 180 random_days = 10 } #The Government in Guangdong; country_event = { id = GXC.midgame.435 days = 180 random_days = 10 } #The Revolutionary Youth |
| [GXC.midgame.435](GXC_events_midgame.md#gxcmidgame435) | country_event = { id = GXC.midgame.434 days = 180 random_days = 10 } #Unscrupulous Influences; country_event = { id = GXC.midgame.436 days = 180 random_days = 10 } #The Sinews of War |
| [GXC.midgame.436](GXC_events_midgame.md#gxcmidgame436) | country_event = { id = GXC.midgame.435 days = 180 random_days = 10 } #The Revolutionary Youth; country_event = { id = GXC.midgame.437 days = 180 random_days = 10 } #Health of the People, Health of the Nation |
| [GXC.midgame.437](GXC_events_midgame.md#gxcmidgame437) | country_event = { id = GXC.midgame.436 days = 180 random_days = 10 } #The Sinews of War; country_event = { id = GXC.midgame.438 days = 180 random_days = 10 } #The Warlord's New Clothes |
| [GXC.midgame.438](GXC_events_midgame.md#gxcmidgame438) | country_event = { id = GXC.midgame.437 days = 180 random_days = 10 } #Health of the People, Health of the Nation; country_event = { id = GXC.midgame.439 days = 180 random_days = 10 } #Mencius and Socialism |
| [GXC.midgame.439](GXC_events_midgame.md#gxcmidgame439) | country_event = { id = GXC.midgame.438 days = 180 random_days = 10 } #Warlord's New Clothes; country_event = { id = GXC.midgame.440 days = 180 random_days = 10 } #Cadres and the Countryside |
| [GXC.midgame.440](GXC_events_midgame.md#gxcmidgame440) | country_event = { id = GXC.midgame.439 days = 180 random_days = 10 } #Mencius and Socialism |
| [GXC.midgame.461](GXC_events_midgame.md#gxcmidgame461) | country_event = GXC.midgame.4610 |
| [GXC.midgame.498](GXC_events_midgame.md#gxcmidgame498) | country_event = { id = GXC.midgame.500 days = 14 } |
| [GXC.midgame.499](GXC_events_midgame.md#gxcmidgame499) | country_event = { id = GXC.midgame.500 days = 14 } #The Second National Congress |
| [GXC.midgame.500](GXC_events_midgame.md#gxcmidgame500) | country_event = { id = GXC.midgame.501 days = 3 } #Draft Program of National Salvation; country_event = { id = GXC.midgame.510 days = 6 random_days = 2 } #Intrigues at the Second National Congress |
| [GXC.midgame.501](GXC_events_midgame.md#gxcmidgame501) | country_event = { id = GXC.midgame.502 days = 3 } #Guangxi Reconstruction Research Committee |
| [GXC.midgame.502](GXC_events_midgame.md#gxcmidgame502) | country_event = { id = GXC.midgame.503 days = 3 } #Fate of the United Front; country_event = { id = GXC.midgame.504 days = 3 } #The Headmaster's Ghost; country_event = { id = GXC.midgame.505 days = 3 } #The Chairman and the Heavenly King |
| [GXC.midgame.503](GXC_events_midgame.md#gxcmidgame503) | country_event = { id = GXC.midgame.504 days = 3 } #The Headmaster's Ghost; country_event = { id = GXC.midgame.505 days = 3 } #The Chairman and the Heavenly King |
| [GXC.midgame.504](GXC_events_midgame.md#gxcmidgame504) | country_event = { id = GXC.midgame.505 days = 3 } #The Chairman and the Heavenly King |
| [GXC.midgame.505](GXC_events_midgame.md#gxcmidgame505) | country_event = { id = GXC.midgame.506 days = 3 } #When the Hills Begin to Shake |
| [GXC.midgame.506](GXC_events_midgame.md#gxcmidgame506) | country_event = { id = GXC.midgame.507 days = 3 } #Showdown in the Central Committee |
| [GXC.midgame.507](GXC_events_midgame.md#gxcmidgame507) | country_event = { id = GXC.midgame.508 days = 3 } #The Chairman Prevails! - Unlocks the high zeal ending; country_event = { id = GXC.midgame.509 days = 3 } #The Chairman Falls! - Unlocks low zeal ending; country_event = { id = GXC.midgame.508 days = 3 } #The Chairman Prevails! - Unlocks the high zeal ending; country_event = { id = GXC.midgame.509 days = 3 } #The Chairman Falls! - Unlocks low zeal ending; country_event = { id = GXC.midgame.508 days = 3 } #The Chairman Prevails! - Unlocks the high zeal ending; country_event = { id = GXC.midgame.509 days = 3 } #The Chairman Falls! - Unlocks low zeal ending |
| [GXC.midgame.508](GXC_events_midgame.md#gxcmidgame508) | country_event = { id = GXC.lategame.400 days = 170 random_days = 20 } #The Divisions of 1911; country_event = { id = GXC.midgame.513 days = 1 } #Hu Hanmin Prevails |
| [GXC.midgame.509](GXC_events_midgame.md#gxcmidgame509) | country_event = { id = GXC.lategame.460 days = 170 random_days = 20 }; country_event = { id = GXC.midgame.514 days = 1 } #Hu Hanmin Falls |
| [GXC.midgame.510](GXC_events_midgame.md#gxcmidgame510) | GXC = { country_event = { id = GXC.midgame.511 hours = 3 random_hours = 3 } }; GXC = { country_event = { id = GXC.midgame.512 hours = 3 random_hours = 3 } } |
| [GXC.midgame.520](GXC_events_midgame.md#gxcmidgame520) | immediate = { hidden_effect = { country_event = { id = GXC.midgame.521 days = 3 } } } #The Reorganised Comrades Disintegrates |
| [GXC.midgame.521](GXC_events_midgame.md#gxcmidgame521) | immediate = { hidden_effect = { country_event = { id = GXC.midgame.522 days = 3 } } } #The Martyrs of MinGan |
| [GXC.midgame.522](GXC_events_midgame.md#gxcmidgame522) | immediate = { hidden_effect = { country_event = { id = GXC.midgame.523 days = 3 } } } #The World Society and the Anarchist Paradox |
| [GXC.midgame.523](GXC_events_midgame.md#gxcmidgame523) | immediate = { hidden_effect = { country_event = { id = GXC.midgame.524 days = 3 } } } #The Untameable Revolution |
| [GXC.midgame.524](GXC_events_midgame.md#gxcmidgame524) | country_event = { id = GXC.midgame.500 days = 14 } #Has an internal event trigger so it won't fire if you don't have Beijing or are at war with Japan. |
| [GXC.midgame.540](GXC_events_midgame.md#gxcmidgame540) | country_event = { id = GXC.midgame.570 days = 50 random_days = 20 } #Rioting in Hong Kong; country_event = { id = GXC.midgame.571 days = 200 random_days = 60 } #How the Iron Army Got Its Name; country_event = { id = GXC.midgame.577 days = 200 random_days = 60 } #The Reorganised Comrades of Guangdong |
| [GXC.midgame.541](GXC_events_midgame.md#gxcmidgame541) | CHI = { country_event = { id = GXC.midgame.542 days = 3 } } #Guangxi in Flames |
| [GXC.midgame.542](GXC_events_midgame.md#gxcmidgame542) | GXC = { country_event = { id = GXC.midgame.543 days = 1 } } #A Statement from [CHI.Capital.GetCapitalVictoryPointName] |
| [GXC.midgame.543](GXC_events_midgame.md#gxcmidgame543) | country_event = { id = GXC.midgame.544 days = 3 } #Chen Mingshu Rides Out; country_event = { id = GXC.midgame.551 days = 3 } #The Triumvirate Splinters |
| [GXC.midgame.544](GXC_events_midgame.md#gxcmidgame544) | country_event = { id = GXC.midgame.545 days = 3 } #Tan Pingshan's Pronouncement |
| [GXC.midgame.545](GXC_events_midgame.md#gxcmidgame545) | country_event = { id = GXC.midgame.546 days = 3 } #Peng Pai the King-Maker |
| [GXC.midgame.546](GXC_events_midgame.md#gxcmidgame546) | country_event = { id = GXC.midgame.547 days = 3 } #The War Council at Nanning |
| [GXC.midgame.548](GXC_events_midgame.md#gxcmidgame548) | country_event = { id = GXC.lategame.562 days = 320 random_days = 80 } #The Anarchists of Guangzhou; country_event = { id = GXC.midgame.558 days = 3 } #Filling the Gaps Left Behind |
| [GXC.midgame.549](GXC_events_midgame.md#gxcmidgame549) | country_event = { id = GXC.lategame.564 days = 320 random_days = 80 } #Mayor Gu Dacun and the Unruly City; country_event = { id = GXC.midgame.558 days = 3 } #Filling the Gaps Left Behind |
| [GXC.midgame.550](GXC_events_midgame.md#gxcmidgame550) | country_event = { id = GXC.lategame.560 days = 320 random_days = 80 } #Dongli Mountain House; country_event = { id = GXC.midgame.558 days = 3 } #Filling the Gaps Left Behind |
| [GXC.midgame.551](GXC_events_midgame.md#gxcmidgame551) | immediate = { hidden_effect = { CHI = { country_event = { id = GXC.midgame.552 days = 3 } } } } #The Cantonese Quarrel |
| [GXC.midgame.552](GXC_events_midgame.md#gxcmidgame552) | hidden_effect = { GXC = { country_event = { id = GXC.midgame.553 days = 1 } } } #Tan Pingshan is Appointed Governor; hidden_effect = { GXC = { country_event = { id = GXC.midgame.554 days = 1 } } } #Peng Pai, the Dark Horse Candidate; hidden_effect = { GXC = { country_event = { id = GXC.midgame.555 days = 1 } } } #Chen Mingshu Confirmed As Governor |
| [GXC.midgame.556](GXC_events_midgame.md#gxcmidgame556) | country_event = { id = GXC.midgame.558 days = 3 } #Filling the Gaps Left Behind |
| [GXC.midgame.557](GXC_events_midgame.md#gxcmidgame557) | country_event = { id = GXC.midgame.558 days = 3 } #Filling the Gaps Left Behind |
| [GXC.midgame.561](GXC_events_midgame.md#gxcmidgame561) | CHI = { country_event = { id = GXC.midgame.562 days = 3 } } #The Baise Betrayal |
| [GXC.midgame.563](GXC_events_midgame.md#gxcmidgame563) | country_event = { id = GXC.lategame.566 days = 320 } #The Southwest Political Affairs Council |
| [GXC.midgame.564](GXC_events_midgame.md#gxcmidgame564) | country_event = { id = GXC.lategame.566 days = 320 } #The Southwest Political Affairs Council |
| [GXC.midgame.571](GXC_events_midgame.md#gxcmidgame571) | country_event = { id = GXC.midgame.572 days = 150 random_days = 60 } #The Original Action Committee |
| [GXC.midgame.572](GXC_events_midgame.md#gxcmidgame572) | country_event = { id = GXC.midgame.571 days = 150 random_days = 60 } #How the Iron Army Got Its Name; country_event = { id = GXC.midgame.573 days = 150 random_days = 60 } #The Haifeng Soviet |
| [GXC.midgame.573](GXC_events_midgame.md#gxcmidgame573) | country_event = { id = GXC.midgame.572 days = 150 random_days = 60 } #The Original Action Committee; country_event = { id = GXC.midgame.574 days = 150 random_days = 60 } #The \"Good\" Warlord of Guangxi |
| [GXC.midgame.574](GXC_events_midgame.md#gxcmidgame574) | country_event = { id = GXC.midgame.573 days = 150 random_days = 60 } #The Haifeng Soviet; country_event = { id = GXC.midgame.575 days = 150 random_days = 60 } #The Crown Prince's Clique |
| [GXC.midgame.575](GXC_events_midgame.md#gxcmidgame575) | country_event = { id = GXC.midgame.574 days = 150 random_days = 60 } #The \"Good\" Warlord of Guangxi; country_event = { id = GXC.midgame.576 days = 150 random_days = 60 } #Politics of Guangdong Syndicalism |
| [GXC.midgame.576](GXC_events_midgame.md#gxcmidgame576) | country_event = { id = GXC.midgame.575 days = 150 random_days = 60 } #The Crown Prince's Clique; country_event = { id = GXC.midgame.577 days = 150 random_days = 60 } # |
| [GXC.midgame.577](GXC_events_midgame.md#gxcmidgame577) | country_event = { id = GXC.midgame.576 days = 150 random_days = 60 } #Politics of Guangdong Syndicalism |
| [GXC.midgame.600](GXC_events_midgame.md#gxcmidgame600) | country_event = { #The Guangzhou Federalist Conference; immediate = { hidden_effect = { country_event = { id = GXC.midgame.602 days = 7 } } } #Chen’s National Reconstruction Plan; news_event = GXC.midgame.601 #The Guangzhou Federalist Government [GLOBAL] |
| [GXC.midgame.601](GXC_events_midgame.md#gxcmidgame601) | news_event = { #The Guangzhou Federalist Government |
| [GXC.midgame.602](GXC_events_midgame.md#gxcmidgame602) | country_event = { #The Guangzhou Federalist Conference; immediate = { hidden_effect = { country_event = { id = GXC.midgame.603 days = 7 } } } #The DSP’s Ten Point Program |
| [GXC.midgame.603](GXC_events_midgame.md#gxcmidgame603) | country_event = { #The DSP’s Ten Point Program; immediate = { hidden_effect = { country_event = { id = GXC.midgame.604 days = 7 } } } #Federalist Flags and Symbols |
| [GXC.midgame.604](GXC_events_midgame.md#gxcmidgame604) | country_event = { #Federalist Flags and Symbols; immediate = { hidden_effect = { country_event = { id = GXC.midgame.605 days = 7 } } } #Constitutionalism Among the Federalists |
| [GXC.midgame.605](GXC_events_midgame.md#gxcmidgame605) | country_event = { #Constitutionalism Among the Federalists; immediate = { hidden_effect = { country_event = { id = GXC.midgame.606 days = 7 } } } #Warlords, Regionalists...and Federalists? |
| [GXC.midgame.606](GXC_events_midgame.md#gxcmidgame606) | country_event = { #Constitutionalism Among the Federalists; immediate = { hidden_effect = { country_event = { id = GXC.midgame.607 days = 7 } } } #The Conference Closes |
| [GXC.midgame.607](GXC_events_midgame.md#gxcmidgame607) | country_event = { #The Conference Closes; immediate = { hidden_effect = { country_event = { id = GXC.midgame.620 days = 60 random_days = 60 } } } #Chen Xiru Passes Into the Night |
| [GXC.midgame.620](GXC_events_midgame.md#gxcmidgame620) | country_event = { #Chen Xiru Passes Into the Night; immediate = { hidden_effect = { country_event = { id = GXC.midgame.621 days = 160 random_days = 40 } } } #Chen Jiongming’s Men |
| [GXC.midgame.621](GXC_events_midgame.md#gxcmidgame621) | country_event = { #Chen Jiongming’s Men; immediate = { hidden_effect = { country_event = { id = GXC.midgame.622 days = 160 random_days = 40 } } } #The Makeup of the DSP |
| [GXC.midgame.622](GXC_events_midgame.md#gxcmidgame622) | country_event = { #The Makeup of the DSP; immediate = { hidden_effect = { country_event = { id = GXC.midgame.623 days = 160 random_days = 40 } } } #Old vs New Federalists |
| [GXC.midgame.623](GXC_events_midgame.md#gxcmidgame623) | country_event = { #Old Vs New Federalists; immediate = { hidden_effect = { country_event = { id = GXC.midgame.624 days = 160 random_days = 40 } } } #Finding Funds for the DSP |
| [GXC.midgame.624](GXC_events_midgame.md#gxcmidgame624) | country_event = { #Finding Funding for the DSP; immediate = { hidden_effect = { country_event = { id = GXC.midgame.625 days = 160 random_days = 40 } } } #Labour Issues Linger in Liangguang |
| [GXC.midgame.625](GXC_events_midgame.md#gxcmidgame625) | country_event = { #Labour Issues Linger in Liangguang; immediate = { hidden_effect = { country_event = { id = GXC.midgame.626 days = 160 random_days = 40 } } } #Federalism in Practice |
| [GXC.midgame.626](GXC_events_midgame.md#gxcmidgame626) | country_event = { #Federalism in Practice; immediate = { hidden_effect = { country_event = { id = GXC.midgame.627 days = 160 random_days = 40 } } } #Four Diseases Plaguing China |
| [GXC.midgame.627](GXC_events_midgame.md#gxcmidgame627) | country_event = { #Four Diseases Plaguing China; immediate = { hidden_effect = { country_event = { id = GXC.midgame.628 days = 160 random_days = 40 } } } #The Federalist Civil Society |
| [GXC.midgame.628](GXC_events_midgame.md#gxcmidgame628) | country_event = { #The Federalist Civil Society; immediate = { hidden_effect = { country_event = { id = GXC.midgame.629 days = 160 random_days = 40 } } } #Nationalism and Federalism |
| [GXC.midgame.629](GXC_events_midgame.md#gxcmidgame629) | country_event = { #Nationalism and Federalism |
| [GXC.midgame.640](GXC_events_midgame.md#gxcmidgame640) | country_event = { #The Two Zhangs of the DSP |
| [GXC.midgame.641](GXC_events_midgame.md#gxcmidgame641) | country_event = { #Democracy Among Democratic Socialists? |
| [GXC.midgame.642](GXC_events_midgame.md#gxcmidgame642) | country_event = { #Chen Jiongming, the Reformer? |
| [GXC.midgame.643](GXC_events_midgame.md#gxcmidgame643) | country_event = { #The PIP Grows in Size |
| [GXC.midgame.644](GXC_events_midgame.md#gxcmidgame644) | country_event = { #Cantonese Liberalism in Government? |
| [GXC.midgame.645](GXC_events_midgame.md#gxcmidgame645) | country_event = { #The Governor and His Mayor |
| [GXC.midgame.646](GXC_events_midgame.md#gxcmidgame646) | country_event = { #Chen Jiongming and the Chens of Haifeng |
| [GXC.midgame.647](GXC_events_midgame.md#gxcmidgame647) | country_event = { #The GIMA Expands in Size!" |
| [GXC.midgame.648](GXC_events_midgame.md#gxcmidgame648) | country_event = { #Chen Jiongming, Defender of Order |
| [GXC.midgame.649](GXC_events_midgame.md#gxcmidgame649) | country_event = { #The Dominance of the Yue Army |
| [GXC.midgame.650](GXC_events_midgame.md#gxcmidgame650) | country_event = { #Deng Benyin, a Progressive Warlord? |
| [GXC.midgame.651](GXC_events_midgame.md#gxcmidgame651) | country_event = { #The Petty Warlords of Liangguang |
| [GXC.midgame.660](GXC_events_midgame.md#gxcmidgame660) | country_event = { #Bitter Realism Engulfs the Movement |
| [GXC.midgame.661](GXC_events_midgame.md#gxcmidgame661) | country_event = { #Infighting Devours the Reformists |
| [GXC.midgame.662](GXC_events_midgame.md#gxcmidgame662) | country_event = { #Gentry Abuses and the Yue Army |
| [GXC.midgame.663](GXC_events_midgame.md#gxcmidgame663) | country_event = { #The Ivory Tower and Mass Movements |
| [GXC.midgame.664](GXC_events_midgame.md#gxcmidgame664) | country_event = { #The Democratic Movement Energises |
| [GXC.midgame.665](GXC_events_midgame.md#gxcmidgame665) | country_event = { #Federalist Romanticism Fractures |
| [GXC.midgame.680](GXC_events_midgame.md#gxcmidgame680) | country_event = { #Li Jishen and KMT Defectors |
| [GXC.midgame.800](GXC_events_midgame.md#gxcmidgame800) | country_event = { #The Conference in Guangzhou; immediate = { hidden_effect = { country_event = { id = GXC.midgame.802 days = 7 } } } #Lu Yuguang Presses for Unification; news_event = GXC.midgame.801 #The China National Protection Government [GLOBAL] |
| [GXC.midgame.801](GXC_events_midgame.md#gxcmidgame801) | news_event = { #The China National Protection Government |
| [GXC.midgame.802](GXC_events_midgame.md#gxcmidgame802) | country_event = { #Lu Yuguang Presses for Unification; immediate = { hidden_effect = { country_event = { id = GXC.midgame.803 days = 7 } } } #Reluctance of the Regionalists |
| [GXC.midgame.803](GXC_events_midgame.md#gxcmidgame803) | country_event = { #Reluctance of the Regionalists; immediate = { hidden_effect = { country_event = { id = GXC.midgame.804 days = 7 } } } #Democrats and Unification |
| [GXC.midgame.804](GXC_events_midgame.md#gxcmidgame804) | country_event = { #Democrats and Unification; immediate = { hidden_effect = { country_event = { id = GXC.midgame.805 days = 7 } } } #Constitutionalism Among the Federalists |
| [GXC.midgame.805](GXC_events_midgame.md#gxcmidgame805) | country_event = { #The National Protection Government |
| [GXC.midgame.830](GXC_events_midgame.md#gxcmidgame830) | country_event = { #New Tricks for an Old Warlord |
| [GXC.midgame.831](GXC_events_midgame.md#gxcmidgame831) | country_event = { #Resurgence of the Yue Clique |
| [GXC.midgame.832](GXC_events_midgame.md#gxcmidgame832) | country_event = { #\"Rebellious Boy\"; the Guangxi Playboy |
| [GXC.midgame.833](GXC_events_midgame.md#gxcmidgame833) | country_event = { #Western Liberalism in Today's China? |
| [GXC.midgame.834](GXC_events_midgame.md#gxcmidgame834) | country_event = { #Chen Lianbo, the Merchant Prince |
| [GXC.midgame.835](GXC_events_midgame.md#gxcmidgame835) | country_event = { #The AACSG Entrenches Themselves |
| [GXC.midgame.836](GXC_events_midgame.md#gxcmidgame836) | country_event = { #The Young Marshal of the South |
| [GXC.midgame.837](GXC_events_midgame.md#gxcmidgame837) | country_event = { #Marshal Lu and the Triumvirs |
| [GXC.midgame.838](GXC_events_midgame.md#gxcmidgame838) | country_event = { #From a Bandit to a Warlord |
| [GXC.midgame.839](GXC_events_midgame.md#gxcmidgame839) | country_event = { #Zhu Jiahua, the Grey Eminence |
| [GXC.lategame.000](GXC_events_lategame.md#gxclategame000) | country_event = { #Guangxi Student Army |
| [GXC.lategame.001](GXC_events_lategame.md#gxclategame001) | country_event = { #Li Highlander Uprising |
| [GXC.lategame.002](GXC_events_lategame.md#gxclategame002) | country_event = { #Naval Cliques |
| [GXC.lategame.003](GXC_events_lategame.md#gxclategame003) | country_event = { #Headmaster of the Skies |
| [GXC.lategame.020](GXC_events_lategame.md#gxclategame020) | country_event = { #Changing with the Times |
| [GXC.lategame.021](GXC_events_lategame.md#gxclategame021) | country_event = { #Luring the Snake |
| [GXC.lategame.022](GXC_events_lategame.md#gxclategame022) | country_event = { #Lessons from West Point |
| [GXC.lategame.023](GXC_events_lategame.md#gxclategame023) | country_event = { #Eliteheer Achieved |
| [GXC.lategame.024](GXC_events_lategame.md#gxclategame024) | country_event = { #Surpassing Beiyang |
| [GXC.lategame.025](GXC_events_lategame.md#gxclategame025) | country_event = { #The Dragon and the Eagle |
| [GXC.lategame.030](GXC_events_lategame.md#gxclategame030) | country_event = { #A return to warfare of old |
| [GXC.lategame.040](GXC_events_lategame.md#gxclategame040) | country_event = { #Our Hearts and Souls |
| [GXC.lategame.050](GXC_events_lategame.md#gxclategame050) | country_event = { #Dongjiang River Column |
| [GXC.lategame.051](GXC_events_lategame.md#gxclategame051) | country_event = { #Money and Muscle |
| [GXC.lategame.052](GXC_events_lategame.md#gxclategame052) | country_event = { #The Reserves Issue |
| [GXC.lategame.053](GXC_events_lategame.md#gxclategame053) | country_event = { #Favouritism in Whampoa |
| [GXC.lategame.200](GXC_events_lategame.md#gxclategame200) | country_event = { #Liangguang Beyond Its Borders |
| [GXC.lategame.250](GXC_events_lategame.md#gxclategame250) | country_event = { #The True Meaning of the KMT |
| [GXC.lategame.251](GXC_events_lategame.md#gxclategame251) | country_event = { #National Finance Conference |
| [GXC.lategame.252](GXC_events_lategame.md#gxclategame252) | country_event = { #Surplus Squabbles |
| [GXC.lategame.253](GXC_events_lategame.md#gxclategame253) | country_event = { #Sun Fo Intrigues |
| [GXC.lategame.400](GXC_events_lategame.md#gxclategame400) | country_event = { #The Divisions of 1911; immediate = { hidden_effect = { country_event = { id = GXC.lategame.401 days = 170 random_days = 20 } } } #The Northern Kuomintang |
| [GXC.lategame.401](GXC_events_lategame.md#gxclategame401) | country_event = { #Northern Kuomintang; immediate = { hidden_effect = { country_event = { id = GXC.lategame.402 days = 170 random_days = 20 } } } #The Creditors Claim Their Due |
| [GXC.lategame.402](GXC_events_lategame.md#gxclategame402) | country_event = { #The Creditors Claim Their Due; immediate = { hidden_effect = { country_event = { id = GXC.lategame.403 days = 170 random_days = 20 } } } #White, Red, and Blue-Blooded |
| [GXC.lategame.403](GXC_events_lategame.md#gxclategame403) | country_event = { #White, Red, and Blue-Blooded; immediate = { hidden_effect = { country_event = { id = GXC.lategame.404 days = 170 random_days = 20 } } } #The Chairman and the Party-State |
| [GXC.lategame.404](GXC_events_lategame.md#gxclategame404) | country_event = { #The Chairman and the Party-State; immediate = { hidden_effect = { country_event = { id = GXC.lategame.405 days = 170 random_days = 20 } } } #Political Democracy and Economic Planning |
| [GXC.lategame.405](GXC_events_lategame.md#gxclategame405) | country_event = { #Political Democracy and Economic Planning |
| [GXC.lategame.430](GXC_events_lategame.md#gxclategame430) | country_event = { #The Third National Congress; country_event = { id = GXC.lategame.431 days = 7 } #The Constitutional Crusade; country_event = { id = GXC.lategame.435 days = 1 random_days = 2 } #Democracy in the Kuomintang? - Takes 1-3 days to fire, up to 10 days to respond (11-13), GXC has 10 days to click an option (11-23) which should be less than the 28 days it'll take to get the final event. |
| [GXC.lategame.431](GXC_events_lategame.md#gxclategame431) | country_event = { #The Constitutional Crusade; immediate = { hidden_effect = { country_event = { id = GXC.lategame.432 days = 7 } } } #Reconstructing a Nation |
| [GXC.lategame.432](GXC_events_lategame.md#gxclategame432) | country_event = { #Reconstructing a Nation; immediate = { hidden_effect = { country_event = { id = GXC.lategame.433 days = 7 } } } #The Other Republicans |
| [GXC.lategame.433](GXC_events_lategame.md#gxclategame433) | country_event = { #The Other Republicans; immediate = { hidden_effect = { country_event = { id = GXC.lategame.434 days = 7 } } } #The Democratic Awakening |
| [GXC.lategame.434](GXC_events_lategame.md#gxclategame434) | country_event = { #The Democratic Awakening; country_event = { id = GXC.lategame.444 days = 3 random_days = 4 } #A Party Democracy?; country_event = { id = GXC.lategame.441 days = 1 } #A New Mandate for an Old Chairman; country_event = { id = GXC.lategame.442 days = 1 } #Ju Zheng wins the vote; country_event = { id = GXC.lategame.443 days = 1 } #Sun Fo the Dark Horse Victor |
| [GXC.lategame.435](GXC_events_lategame.md#gxclategame435) | country_event = { #Democracy in the Kuomintang?; GXC = { country_event = { id = GXC.lategame.436 days = 1 } } #[FROM.GetNameDefCap] Reaffirms Their Loyalty; GXC = { country_event = { id = GXC.lategame.437 days = 1 } } #[FROM.GetNameDefCap] Realigns Towards Ju; GXC = { country_event = { id = GXC.lategame.438 days = 1 } } #[FROM.GetNameDefCap] Reorients Towards Sun; GXC = { country_event = { id = GXC.lategame.439 days = 1 } } #[FROM.GetNameDefCap] Stand For Themselves! |
| [GXC.lategame.436](GXC_events_lategame.md#gxclategame436) | country_event = { #[FROM.GetNameDefCap] Reaffirms Their Loyalty; hidden_effect = { FROM = { country_event = { id = GXC.lategame.440 days = 3 } } } #Our Votes Nullified |
| [GXC.lategame.437](GXC_events_lategame.md#gxclategame437) | country_event = { #[FROM.GetNameDefCap] Realigns Towards Ju; hidden_effect = { FROM = { country_event = { id = GXC.lategame.440 days = 3 } } } #Our Votes Nullified |
| [GXC.lategame.438](GXC_events_lategame.md#gxclategame438) | country_event = { #[FROM.GetNameDefCap] Reorients Towards Sun; hidden_effect = { FROM = { country_event = { id = GXC.lategame.440 days = 3 } } } #Our Votes Nullified |
| [GXC.lategame.439](GXC_events_lategame.md#gxclategame439) | country_event = { #[FROM.GetNameDefCap] Stand For Themselves! |
| [GXC.lategame.440](GXC_events_lategame.md#gxclategame440) | country_event = { #Our Vote Disrupted! |
| [GXC.lategame.441](GXC_events_lategame.md#gxclategame441) | country_event = { #A New Mandate for the Old Chairman |
| [GXC.lategame.442](GXC_events_lategame.md#gxclategame442) | country_event = { #Ju Zheng Wins the Vote |
| [GXC.lategame.443](GXC_events_lategame.md#gxclategame443) | country_event = { #Sun Fo the Dark Horse Victor |
| [GXC.lategame.444](GXC_events_lategame.md#gxclategame444) | country_event = { #A Party Democracy?; country_event = { id = YUN.lategame.550 days = 0 } #Advance of the National Protectors; country_event = { id = GXC.lategame.445 days = 1 } #[FROM.GetLeader] Contests the Election!; country_event = { id = china_events.18 days = 3 } #[FROM.Adjective] Nationalists Return to the Fold |
| [GXC.lategame.445](GXC_events_lategame.md#gxclategame445) | country_event = { #[FROM.GetLeader] Contests the Election! |
| [GXC.lategame.460](GXC_events_lategame.md#gxclategame460) | country_event = { #Battle Lines are Drawn; country_event = { id = GXC.lategame.461 days = 170 random_days = 20 } #The Yue-Gui Split |
| [GXC.lategame.461](GXC_events_lategame.md#gxclategame461) | country_event = { #The Yue-Gui Split; immediate = { hidden_effect = { country_event = { id = GXC.lategame.462 days = 170 random_days = 20 } } } #Madame Li Zongren |
| [GXC.lategame.462](GXC_events_lategame.md#gxclategame462) | country_event = { #Madame Li Zongren; immediate = { hidden_effect = { country_event = { id = GXC.lategame.463 days = 170 random_days = 20 } } } #Counter-Revolutionaries and Censorship |
| [GXC.lategame.463](GXC_events_lategame.md#gxclategame463) | country_event = { #Counter-Revolutionaries and Censorship; immediate = { hidden_effect = { country_event = { id = GXC.lategame.464 days = 170 random_days = 20 } } } #The Great Athletics Debate |
| [GXC.lategame.464](GXC_events_lategame.md#gxclategame464) | country_event = { #The Great Athletics Debate; immediate = { hidden_effect = { country_event = { id = GXC.lategame.465 days = 170 random_days = 20 } } } #The Four Great Calligraphers |
| [GXC.lategame.465](GXC_events_lategame.md#gxclategame465) | country_event = { #The Four Great Calligraphers; immediate = { hidden_effect = { country_event = { id = GXC.lategame.466 days = 170 random_days = 20 } } } #The Old Pillar of the Central Committee |
| [GXC.lategame.466](GXC_events_lategame.md#gxclategame466) | country_event = { #The Old Pillar of the Central Committee |
| [GXC.lategame.500](GXC_events_lategame.md#gxclategame500) | country_event = { #The Yue-Gui Showdown; country_event = { id = GXC.lategame.501 days = 7 } #The Generalisimo's New Clothes; country_event = { id = GXC.lategame.505 days = 1 random_days = 2 } #The Yue-Gui Face-off - Takes 1-3 days to fire, up to 10 days to respond (11-13), GXC has 10 days to click an option (11-23) which should be less than the 28 days it'll take to get the final event. |
| [GXC.lategame.501](GXC_events_lategame.md#gxclategame501) | country_event = { #The Generalissimo's New Clothes; immediate = { hidden_effect = { country_event = { id = GXC.lategame.502 days = 7 } } } #The Gambit of the Western Hills |
| [GXC.lategame.502](GXC_events_lategame.md#gxclategame502) | country_event = { #The Gambit of the Western Hills; immediate = { hidden_effect = { country_event = { id = GXC.lategame.503 days = 7 } } } #Throwing the Gauntlet |
| [GXC.lategame.503](GXC_events_lategame.md#gxclategame503) | country_event = { #Throwing the Gauntlet; immediate = { hidden_effect = { country_event = { id = GXC.lategame.504 days = 7 } } } #Faceoff in [ROOT.Capital.GetCapitalVictoryPointName] |
| [GXC.lategame.504](GXC_events_lategame.md#gxclategame504) | country_event = { #Faceoff in [ROOT.Capital.GetCapitalVictoryPointName]; country_event = { id = GXC.lategame.512 days = 14 } #New Guangdong Overthrows the Government; country_event = { id = GXC.lategame.511 days = 14 } #New Guangxi Smashes the Opposition; country_event = { id = GXC.lategame.512 days = 14 } #New Guangdong Overthrows the Government; country_event = { id = GXC.lategame.511 days = 14 } #New Guangxi Smashes the Opposition; country_event = { id = GXC.lategame.515 days = 1 random_days = 2 } #The Republic Teeters to the Brink; country_event = { id = GXC.lategame.514 days = 14 } #Revenge of the Cantonese; country_event = { id = GXC.lategame.514 days = 14 } #Revenge of the Cantonese; country_event = { id = GXC.lategame.513 days = 14 } #The Western Hills Strikes Back; country_event = { id = GXC.lategame.516 days = 1 random_days = 2 } #A Last Gasp of Civilian Rule |
| [GXC.lategame.505](GXC_events_lategame.md#gxclategame505) | country_event = { #The Yue-Gui Face-off; GXC = { country_event = { id = GXC.lategame.506 days = 1 } } #[FROM.GetNLameDefCap] Supports Li Zongren; GXC = { country_event = { id = GXC.lategame.507 days = 1 } } #[FROM.GetNameDefCap] Endorses Ju Zheng; GXC = { country_event = { id = GXC.lategame.508 days = 1 } } #[FROM.GetName] Recognises Hu Hanmin; GXC = { country_event = { id = GXC.lategame.509 days = 1 } } #[FROM.GetNameDefCap] Stand For Themselves! |
| [GXC.lategame.506](GXC_events_lategame.md#gxclategame506) | country_event = { #[FROM.GetNLameDefCap] Supports Li Zongren; hidden_effect = { FROM = { country_event = { id = GXC.lategame.510 days = 3 } } } #Our Votes Nullified |
| [GXC.lategame.507](GXC_events_lategame.md#gxclategame507) | country_event = { #[FROM.GetNameDefCap] Endorses Ju Zheng; hidden_effect = { FROM = { country_event = { id = GXC.lategame.510 days = 3 } } } #Our Votes Nullified |
| [GXC.lategame.508](GXC_events_lategame.md#gxclategame508) | country_event = { #[FROM.GetName] Recognises Hu Hanmin; hidden_effect = { FROM = { country_event = { id = GXC.lategame.510 days = 3 } } } #Our Votes Nullified |
| [GXC.lategame.509](GXC_events_lategame.md#gxclategame509) | country_event = { #[FROM.GetName] Denounces Yue-Gui |
| [GXC.lategame.510](GXC_events_lategame.md#gxclategame510) | country_event = { #The Kuomintang Rebuff Our Efforts! |
| [GXC.lategame.511](GXC_events_lategame.md#gxclategame511) | country_event = { #New Guangxi Smashes the Opposition |
| [GXC.lategame.512](GXC_events_lategame.md#gxclategame512) | country_event = { #Ju Zheng Wins the Vote |
| [GXC.lategame.513](GXC_events_lategame.md#gxclategame513) | country_event = { #The Western Hills Strikes Back |
| [GXC.lategame.514](GXC_events_lategame.md#gxclategame514) | country_event = { #Revenge of the Cantonese |
| [GXC.lategame.515](GXC_events_lategame.md#gxclategame515) | country_event = { #The Republic Teeters to the Brink; country_event = { id = YUN.lategame.550 days = 0 } #Advance of the National Protectors; country_event = { id = GXC.lategame.445 days = 1 } #[FROM.GetLeader] Contests the Election!; country_event = { id = china_events.18 days = 3 } #[FROM.Adjective] Nationalists Return to the Fold |
| [GXC.lategame.516](GXC_events_lategame.md#gxclategame516) | country_event = { #A Last Gasp of Civilian Rule; country_event = { id = YUN.lategame.550 days = 0 } #Advance of the National Protectors; country_event = { id = GXC.lategame.445 days = 1 } #[FROM.GetLeader] Contests the Election!; country_event = { id = china_events.18 days = 3 } #[FROM.Adjective] Nationalists Return to the Fold |
| [GXC.lategame.530](GXC_events_lategame.md#gxclategame530) | country_event = { #Unification of China |
| [GXC.lategame.531](GXC_events_lategame.md#gxclategame531) | country_event = { #The Fourth Central Executive Committee |
| [GXC.lategame.532](GXC_events_lategame.md#gxclategame532) | country_event = { #The Public Security Bureau |
| [GXC.lategame.533](GXC_events_lategame.md#gxclategame533) | country_event = { #The New Civil Service |
| [GXC.lategame.534](GXC_events_lategame.md#gxclategame534) | country_event = { #A Free Legislature? |
| [GXC.lategame.535](GXC_events_lategame.md#gxclategame535) | country_event = { #The Female Patriot |
| [GXC.lategame.536](GXC_events_lategame.md#gxclategame536) | country_event = { #Capturing the National Revolution |
| [GXC.lategame.560](GXC_events_lategame.md#gxclategame560) | country_event = { #Dongli Mountain House; hidden_effect = { country_event = { id = GXC.lategame.561 days = 320 random_days = 80 } } #Speech against Imperialism |
| [GXC.lategame.561](GXC_events_lategame.md#gxclategame561) | country_event = { #Speech against Imperialism |
| [GXC.lategame.562](GXC_events_lategame.md#gxclategame562) | country_event = { #The Anarchists of Guangzhou; hidden_effect = { country_event = { id = GXC.lategame.563 days = 320 random_days = 80 } } #Tan Pingshan, Statesman of the Hour |
| [GXC.lategame.563](GXC_events_lategame.md#gxclategame563) | country_event = { #Tan Pingshan, Statesman of the Hour |
| [GXC.lategame.564](GXC_events_lategame.md#gxclategame564) | country_event = { #Mayor Gu Dacun and the Unruly City; hidden_effect = { country_event = { id = GXC.lategame.565 days = 320 } } #The Taming of Guangxi |
| [GXC.lategame.565](GXC_events_lategame.md#gxclategame565) | country_event = { #The Taming of Guangxi |
| [GXC.lategame.566](GXC_events_lategame.md#gxclategame566) | country_event = { #The Southwest Political Affairs Council; hidden_effect = { country_event = { id = GXC.lategame.567 days = 320 random_days = 80 } } #The Fissures Remain |
| [GXC.lategame.567](GXC_events_lategame.md#gxclategame567) | country_event = { #The Fissues Remain |
| [GXC.lategame.570](GXC_events_lategame.md#gxclategame570) | country_event = { #The 2nd Repatriated Congress |
| [GXC.lategame.571](GXC_events_lategame.md#gxclategame571) | country_event = { #Academia Sinica |
| [GXC.lategame.572](GXC_events_lategame.md#gxclategame572) | country_event = { #Authorise Special Services |
| [GXC.lategame.573](GXC_events_lategame.md#gxclategame573) | country_event = { #Institute for Revolutionary Practice |
| [GXC.lategame.574](GXC_events_lategame.md#gxclategame574) | country_event = { #Prepare for the Long War |
| [GXC.lategame.590](GXC_events_lategame.md#gxclategame590) | country_event = { #The Liangguang Incident |
| [GXC.lategame.591](GXC_events_lategame.md#gxclategame591) | country_event = { #Canton Reclaims Its Leadership; news_event = GXC.lategame.5910 |
| [GXC.lategame.5910](GXC_events_lategame.md#gxclategame5910) | news_event = { #A New Canton Government |
| [GXC.lategame.592](GXC_events_lategame.md#gxclategame592) | country_event = { #A Challenger Appears |
| [GXC.lategame.593](GXC_events_lategame.md#gxclategame593) | country_event = { #Dawn of the Third Party |
| [GXC.lategame.594](GXC_events_lategame.md#gxclategame594) | country_event = { #The Liangguang Tiger Leaps |
| [GXC.lategame.595](GXC_events_lategame.md#gxclategame595) | country_event = { #Changing the Narrative |
| [GXC.lategame.600](GXC_events_lategame.md#gxclategame600) | country_event = { id = GXC.lategame.601 days = 14 } #The Second Federalist Conference |
| [GXC.lategame.601](GXC_events_lategame.md#gxclategame601) | country_event = { id = GXC.lategame.602 days = 3 } #The Spirit of Great Patriotism |
| [GXC.lategame.602](GXC_events_lategame.md#gxclategame602) | country_event = { id = GXC.lategame.603 days = 3 } #The China Democratic League |
| [GXC.lategame.603](GXC_events_lategame.md#gxclategame603) | country_event = { id = GXC.lategame.604 days = 3 } #The Northerners Respond; news_event = UPC.chinademocraticleague.100 #The China Democratic League (Global) |
| [GXC.lategame.604](GXC_events_lategame.md#gxclategame604) | country_event = { id = GXC.lategame.605 days = 3 } #Guangzhou at the Crossroads |
| [GXC.lategame.605](GXC_events_lategame.md#gxclategame605) | country_event = { id = GXC.lategame.630 days = 1 } #The [GetYear] Chinese Federal Elections; country_event = { id = GXC.lategame.606 days = 14 } #A Wartime Political Truce; country_event = { id = GXC.lategame.660 days = 3 } #The National Unity Cabinet |
| [GXC.lategame.630](GXC_events_lategame.md#gxclategame630) | country_event = { id = GXC.lategame.640 days = 7 random_days = 7 } #[UPC.Capital.GetCapitalVictoryPointName] Holds Federal Elections; country_event = UPC.federalelections.000 #Election Campaigning Begins; country_event = { id = GXC.lategame.631 days = 3 } #Two Chens, Two Zhangs, Many Allies |
| [GXC.lategame.631](GXC_events_lategame.md#gxclategame631) | country_event = { id = GXC.lategame.632 days = 3 } #The Other Parties Sidelined // If china was already united, would have gotten Changing Politics in China Event Chain; country_event = { id = GXC.lategame.633 days = 6 } #Battle Lines Drawn |
| [GXC.lategame.633](GXC_events_lategame.md#gxclategame633) | country_event = { id = GXC.lategame.634 days = 40 } #The Chaotic League |
| [GXC.lategame.634](GXC_events_lategame.md#gxclategame634) | country_event = { id = GXC.lategame.635 days = 40 } #The Grand Republican Strategy |
| [GXC.lategame.640](GXC_events_lategame.md#gxclategame640) | GXC = { country_event = { id = GXC.lategame.641 days = 3 random_days = 4 } } #[FROM.Capital.GetCapitalVictoryPointName] Endorses the GRA; GXC = { country_event = { id = GXC.lategame.642 days = 3 random_days = 4 } } #[FROM.Capital.GetCapitalVictoryPointName] Endorses the CDL; GXC = { country_event = { id = GXC.lategame.643 days = 1 } } #[FROM.Capital.GetCapitalVictoryPointName] Criticises Elections |
| [GXC.lategame.641](GXC_events_lategame.md#gxclategame641) | hidden_effect = { FROM = { country_event = { id = GXC.lategame.644 days = 3 } } } #[FROM.Capital.GetCapitalVictoryPointName] Deploys Election Monitors |
| [GXC.lategame.642](GXC_events_lategame.md#gxclategame642) | hidden_effect = { FROM = { country_event = { id = GXC.lategame.644 days = 3 } } } #[FROM.Capital.GetCapitalVictoryPointName] Deploys Election Monitors |
| [GXC.lategame.650](GXC_events_lategame.md#gxclategame650) | hidden_effect = { country_event = { id = GXC.lategame.660 days = 3 } } #The National Unity Cabinet |
| [GXC.lategame.660](GXC_events_lategame.md#gxclategame660) | hidden_effect = { country_event = { id = GXC.lategame.661 days = 3 } } #The National Unity Cabinet |
| [GXC.lategame.661](GXC_events_lategame.md#gxclategame661) | hidden_effect = { country_event = { id = GXC.lategame.662 days = 3 } } #The Resistance Forms |
| [GXC.lategame.662](GXC_events_lategame.md#gxclategame662) | country_event = { id = GXC.lategame.690 days = 160 random_days = 40 } #The Third Type of Government; country_event = { id = GXC.lategame.670 days = 3 } #The Federalist Resistance |
| [GXC.lategame.670](GXC_events_lategame.md#gxclategame670) | country_event = { #The Federalist Resistance; hidden_effect = { UPC = { country_event = { id = GXC.lategame.671 days = 1 random_days = 6 } } } #[FROM.GetAdjectiveCap] Backs the Central Government!; hidden_effect = { UPC = { country_event = { id = GXC.lategame.672 days = 1 random_days = 6 } } } #[FROM.GetAdjectiveCap] Backs the National Resistance!; hidden_effect = { UPC = { country_event = { id = GXC.lategame.673 days = 1 random_days = 6 } } } #[FROM.GetAdjectiveCap] Entrenches Themselves |
| [GXC.lategame.671](GXC_events_lategame.md#gxclategame671) | country_event = { #[FROM.GetAdjectiveCap] Backs the Central Government!; hidden_effect = { FROM = { country_event = { id = GXC.lategame.674 days = 3 } } } #Our Efforts Spurned |
| [GXC.lategame.672](GXC_events_lategame.md#gxclategame672) | country_event = { #[FROM.GetAdjectiveCap] Backs the National Resistance!; hidden_effect = { FROM = { country_event = { id = GXC.lategame.674 days = 3 } } } #Our Efforts Spurned |
| [GXC.lategame.673](GXC_events_lategame.md#gxclategame673) | country_event = { #[FROM.GetAdjectiveCap] Entrenches Themselves |
| [GXC.lategame.674](GXC_events_lategame.md#gxclategame674) | country_event = { #Our Efforts Spurned |
| [GXC.lategame.690](GXC_events_lategame.md#gxclategame690) | country_event = { #The Third Type of Government; country_event = { id = GXC.lategame.691 days = 160 random_days = 40 } #The Struggle to Govern |
| [GXC.lategame.691](GXC_events_lategame.md#gxclategame691) | country_event = { #The Struggle to Govern |
| [GXC.lategame.692](GXC_events_lategame.md#gxclategame692) | country_event = { #The 36 Points |
| [GXC.lategame.800](GXC_events_lategame.md#gxclategame800) | country_event = { id = GXC.lategame.801 days = 14 } #Dealing with Beiyang |
| [GXC.lategame.801](GXC_events_lategame.md#gxclategame801) | country_event = { id = GXC.lategame.802 days = 3 } #The FCDP Reforms |
| [GXC.lategame.802](GXC_events_lategame.md#gxclategame802) | country_event = { id = GXC.lategame.803 days = 3 } #Sidelining Our Rivals |
| [GXC.lategame.803](GXC_events_lategame.md#gxclategame803) | country_event = { id = GXC.lategame.830 days = 320 random_days = 80 } #Administering the Local Provinces |
| [GXC.lategame.830](GXC_events_lategame.md#gxclategame830) | country_event = { id = GXC.lategame.831 days = 320 random_days = 80 } #Cantonese Opera |
| [GXC.lategame.900](GXC_events_lategame.md#gxclategame900) | overlord = { country_event = { id = GXC.lategame.901 days = 3 } } #Telegram from Guangzhou |
| [GXC.lategame.901](GXC_events_lategame.md#gxclategame901) | GXC = { country_event = { id = GXC.lategame.902 days = 3 } } #The Guangdong Coup |
| [GXC.lategame.902](GXC_events_lategame.md#gxclategame902) | news_event = { id = GXC.lategame.904 days = 1 } #Shen Hongying's Coup in Guangdong; country_event = { id = GXC.lategame.940 days = 320 random_days = 80 } #The Rise of Zhu Jiahua; news_event = { id = GXC.lategame.903 days = 1 } #Chen Lianbo's Coup in Guangdong; country_event = { id = GXC.lategame.930 days = 320 random_days = 80 } #Liu Zhenhuan Seizes Guangxi; news_event = { id = GXC.lategame.905 days = 1 } #Marshal Lu Fends off the Guangdong Coup; country_event = { id = GXC.lategame.950 days = 320 random_days = 80 } #The Marshal and His Men |
| [GXC.lategame.903](GXC_events_lategame.md#gxclategame903) | news_event = { #Chen Lianbo’s Coup |
| [GXC.lategame.904](GXC_events_lategame.md#gxclategame904) | news_event = { #Shen Hongying’s Coup |
| [GXC.lategame.905](GXC_events_lategame.md#gxclategame905) | news_event = { #Lu Yuguang survives coup |
| [GXC.lategame.910](GXC_events_lategame.md#gxclategame910) | #news_event = { id = GXC.lategame.905 days = 1 } #Marshal Lu Fends off the Guangdong Coup; country_event = { id = GXC.lategame.950 days = 320 random_days = 80 } #The Marshal and His Men; #news_event = { id = GXC.lategame.904 days = 1 } #Shen Hongying's Coup in Guangdong; country_event = { id = GXC.lategame.940 days = 320 random_days = 80 } #The Rise of Zhu Jiahua; #news_event = { id = GXC.lategame.903 days = 1 } #Chen Lianbo's Coup in Guangdong; country_event = { id = GXC.lategame.930 days = 320 random_days = 80 } #Liu Zhenhuan Seizes Guangxi |
| [GXC.lategame.911](GXC_events_lategame.md#gxclategame911) | #news_event = { id = GXC.lategame.905 days = 1 } #Marshal Lu Fends off the Guangdong Coup; country_event = { id = GXC.lategame.950 days = 320 random_days = 80 } #The Marshal and His Men; #news_event = { id = GXC.lategame.904 days = 1 } #Shen Hongying's Coup in Guangdong; country_event = { id = GXC.lategame.940 days = 320 random_days = 80 } #The Rise of Zhu Jiahua; #news_event = { id = GXC.lategame.903 days = 1 } #Chen Lianbo's Coup in Guangdong; country_event = { id = GXC.lategame.930 days = 320 random_days = 80 } #Liu Zhenhuan Seizes Guangxi |
| [GXC.lategame.930](GXC_events_lategame.md#gxclategame930) | country_event = { #Liu Zhenhuan Seizes Guangxi; country_event = { id = GXC.lategame.931 days = 320 random_days = 80 } #The Merchant Alternative |
| [GXC.lategame.931](GXC_events_lategame.md#gxclategame931) | country_event = { #The Merchant Alternative |
| [GXC.lategame.940](GXC_events_lategame.md#gxclategame940) | country_event = { #The Rise of Zhu Jiahua; country_event = { id = GXC.lategame.941 days = 320 random_days = 80 } #Liangguang Hums to Life |
| [GXC.lategame.941](GXC_events_lategame.md#gxclategame941) | country_event = { #Liangguang Hums to Life |
| [GXC.lategame.950](GXC_events_lategame.md#gxclategame950) | country_event = { #The Marshal and His Men; country_event = { id = GXC.lategame.951 days = 320 random_days = 80 } #The Young Marshal’s Ambition |
| [GXC.lategame.951](GXC_events_lategame.md#gxclategame951) | country_event = { #The Young Marshal’s Ambition |
| [GXC.lategame.960](GXC_events_lategame.md#gxclategame960) | country_event = { #Civil War Breaks Out |
| [GXC.lategame.970](GXC_events_lategame.md#gxclategame970) | country_event = { #Liangguang Reclaims Its leadership; news_event = GXC.lategame.971 #[GXC.GetLeader] Claims Leadership |
| [GXC.lategame.971](GXC_events_lategame.md#gxclategame971) | news_event = { #[GXC.GetLeader] Claims Leadership |
| [GXC.endgame.001](GXC_events_endgame.md#gxcendgame001) | country_event = { #The Illusion Shatters |
| [GXC.endgame.002](GXC_events_endgame.md#gxcendgame002) | country_event = { #The Grand Disenchantment |
| [GXC.endgame.003](GXC_events_endgame.md#gxcendgame003) | country_event = { #A Revolutionary Social Contract |
| [GXC.endgame.004](GXC_events_endgame.md#gxcendgame004) | country_event = { #Fate of the Counter-Revolutionaries |
| [GXC.endgame.005](GXC_events_endgame.md#gxcendgame005) | country_event = { #The Shattered Remnant |
| [GXC.endgame.006](GXC_events_endgame.md#gxcendgame006) | country_event = { #The Chinese Piedmont |
| [GXC.endgame.007](GXC_events_endgame.md#gxcendgame007) | country_event = { #An Exceptional Man in Extraordinary Times |
| [GXC.endgame.020](GXC_events_endgame.md#gxcendgame020) | country_event = { #Hu Hanmin and the Dawn of a New Era |
| [GXC.endgame.021](GXC_events_endgame.md#gxcendgame021) | country_event = { #The Revolution and the Land |
| [GXC.endgame.022](GXC_events_endgame.md#gxcendgame022) | country_event = { #Chinese Philosophy and the Materialist Lens |
| [GXC.endgame.023](GXC_events_endgame.md#gxcendgame023) | country_event = { #From May to November |
| [GXC.endgame.024](GXC_events_endgame.md#gxcendgame024) | country_event = { #The Army of the National Revolution |
| [GXC.endgame.025](GXC_events_endgame.md#gxcendgame025) | country_event = { #Labour Day and the Chinese Revolution |
| [GXC.endgame.026](GXC_events_endgame.md#gxcendgame026) | country_event = { #Democratic Centralism and Consensus |
| [GXC.endgame.027](GXC_events_endgame.md#gxcendgame027) | country_event = { #Remembering the Double Fifth |
| [GXC.endgame.028](GXC_events_endgame.md#gxcendgame028) | country_event = { #Remembering the Eternal Premier |
| [GXC.endgame.029](GXC_events_endgame.md#gxcendgame029) | country_event = { #End of the Six Years of Necessary Tutelage? |
| [GXC.endgame.040](GXC_events_endgame.md#gxcendgame040) | country_event = { #Guangdong Countercurrent |
| [GXC.endgame.041](GXC_events_endgame.md#gxcendgame041) | country_event = { #The Continuing Cooperative Movement |
| [GXC.endgame.042](GXC_events_endgame.md#gxcendgame042) | country_event = { #Chen Jitang and the New Life Movement |
| [GXC.endgame.043](GXC_events_endgame.md#gxcendgame043) | country_event = { #Honing Our Revolutionary Strength |
| [GXC.endgame.044](GXC_events_endgame.md#gxcendgame044) | country_event = { #The Decline of the Yue Coalition |
| [GXC.endgame.045](GXC_events_endgame.md#gxcendgame045) | country_event = { #The Plot Against Chen Jitang |
| [GXC.endgame.046](GXC_events_endgame.md#gxcendgame046) | country_event = { #The Revolutionary Diarchy Exalted! |
| [GXC.endgame.060](GXC_events_endgame.md#gxcendgame060) | country_event = { #A New President in the Palace |
| [GXC.endgame.061](GXC_events_endgame.md#gxcendgame061) | country_event = { #Guangxi and the Rural Reconstruction |
| [GXC.endgame.062](GXC_events_endgame.md#gxcendgame062) | country_event = { #The Basic Program of National Reconstruction |
| [GXC.endgame.063](GXC_events_endgame.md#gxcendgame063) | country_event = { #Puritanism in Education |
| [GXC.endgame.064](GXC_events_endgame.md#gxcendgame064) | country_event = { #Theory of Democracy |
| [GXC.endgame.065](GXC_events_endgame.md#gxcendgame065) | country_event = { #For Whom the Bells Toll |
| [GXC.endgame.066](GXC_events_endgame.md#gxcendgame066) | country_event = { #Reconstruct Guangxi, Revive China! |
| [GXC.endgame.100](GXC_events_endgame.md#gxcendgame100) | country_event = { #The Spirit of Reform |
| [GXC.endgame.101](GXC_events_endgame.md#gxcendgame101) | country_event = { #The Disease of the Heart |
| [GXC.endgame.102](GXC_events_endgame.md#gxcendgame102) | country_event = { #The Call for Change |
| [GXC.endgame.103](GXC_events_endgame.md#gxcendgame103) | country_event = { #The [ROOT.Capital.GetCapitalVictoryPointName] Horsetrade |
| [GXC.endgame.104](GXC_events_endgame.md#gxcendgame104) | country_event = { #The National Salvation Conference |
| [GXC.endgame.105](GXC_events_endgame.md#gxcendgame105) | country_event = { #The Political Consultative Council |
| [GXC.endgame.106](GXC_events_endgame.md#gxcendgame106) | country_event = { #Rights and Duties of the People; hidden_effect = { country_event = { id = GXC.endgame.107 days = 12 } } #The role of the National Assembly |
| [GXC.endgame.107](GXC_events_endgame.md#gxcendgame107) | country_event = { #The role of the National Assembly; hidden_effect = { country_event = { id = GXC.endgame.108 days = 12 } } #Extent of the Chinese President |
| [GXC.endgame.108](GXC_events_endgame.md#gxcendgame108) | country_event = { #Extent of the Chinese President; hidden_effect = { country_event = { id = GXC.endgame.109 days = 12 } } #Matters of the Vice Presidency |
| [GXC.endgame.109](GXC_events_endgame.md#gxcendgame109) | country_event = { #Matters of the Vice Presidency; hidden_effect = { country_event = { id = GXC.endgame.110 days = 12 } } #Fate of the Executive Yuan |
| [GXC.endgame.110](GXC_events_endgame.md#gxcendgame110) | country_event = { #Fate of the Executive Yuan; hidden_effect = { country_event = { id = GXC.endgame.111 days = 12 } } #Deciding the Fate of the Premier |
| [GXC.endgame.111](GXC_events_endgame.md#gxcendgame111) | country_event = { #Deciding the fate of the Premier; hidden_effect = { country_event = { id = GXC.endgame.112 days = 12 } } #Affairs of Local Governance |
| [GXC.endgame.112](GXC_events_endgame.md#gxcendgame112) | country_event = { #Affairs of Local Governance; hidden_effect = { country_event = { id = GXC.endgame.113 days = 12 } } #Our FUndamental National Policies |
| [GXC.endgame.113](GXC_events_endgame.md#gxcendgame113) | country_event = { #Our Fundamental National Policies |
| [GXC.endgame.120](GXC_events_endgame.md#gxcendgame120) | country_event = { #Western Hills at the Helm |
| [GXC.endgame.121](GXC_events_endgame.md#gxcendgame121) | country_event = { #Land Reform WHC |
| [GXC.endgame.122](GXC_events_endgame.md#gxcendgame122) | country_event = { #Remembering the First Republic |
| [GXC.endgame.123](GXC_events_endgame.md#gxcendgame123) | country_event = { #The Traditionalist Revival |
| [GXC.endgame.124](GXC_events_endgame.md#gxcendgame124) | country_event = { #Zou Lu and the Arts |
| [GXC.endgame.125](GXC_events_endgame.md#gxcendgame125) | country_event = { #Remembering Song Jiaoren |
| [GXC.endgame.126](GXC_events_endgame.md#gxcendgame126) | country_event = { #To Descend from the Hills |
| [GXC.endgame.140](GXC_events_endgame.md#gxcendgame140) | country_event = { #The Crown Prince and his Party |
| [GXC.endgame.141](GXC_events_endgame.md#gxcendgame141) | country_event = { #Land Reform RCF |
| [GXC.endgame.142](GXC_events_endgame.md#gxcendgame142) | country_event = { #The Salvation Daily Incident |
| [GXC.endgame.143](GXC_events_endgame.md#gxcendgame143) | country_event = { #Revolution and the Masses |
| [GXC.endgame.144](GXC_events_endgame.md#gxcendgame144) | country_event = { #Democratising the Party |
| [GXC.endgame.145](GXC_events_endgame.md#gxcendgame145) | country_event = { #The Gentry and The Revolution |
| [GXC.endgame.146](GXC_events_endgame.md#gxcendgame146) | country_event = { #The Father of a Nation |
| [GXC.endgame.200](GXC_events_endgame.md#gxcendgame200) | country_event = { #The Red Piedmont |
| [GXC.endgame.201](GXC_events_endgame.md#gxcendgame201) | country_event = { #Revolutionary Upstarts |
| [GXC.endgame.202](GXC_events_endgame.md#gxcendgame202) | country_event = { #Collapse of the Red Army |
| [GXC.endgame.203](GXC_events_endgame.md#gxcendgame203) | country_event = { #Chaos of the economy |
| [GXC.endgame.204](GXC_events_endgame.md#gxcendgame204) | country_event = { #State of the Radical Opposition |
| [GXC.endgame.205](GXC_events_endgame.md#gxcendgame205) | country_event = { #Fate of our revolutionary siblings |
| [GXC.endgame.206](GXC_events_endgame.md#gxcendgame206) | country_event = { #Labor Through Reform |
| [GXC.endgame.220](GXC_events_endgame.md#gxcendgame220) | country_event = { #Government for Producing People |
| [GXC.endgame.221](GXC_events_endgame.md#gxcendgame221) | country_event = { #Harmonious Land Distribution |
| [GXC.endgame.222](GXC_events_endgame.md#gxcendgame222) | country_event = { #The United Front |
| [GXC.endgame.223](GXC_events_endgame.md#gxcendgame223) | country_event = { #The End of the Reorganisation? |
| [GXC.endgame.224](GXC_events_endgame.md#gxcendgame224) | country_event = { #Honouring our Military Heroes |
| [GXC.endgame.225](GXC_events_endgame.md#gxcendgame225) | country_event = { #The Democratic Inclination |
| [GXC.endgame.226](GXC_events_endgame.md#gxcendgame226) | country_event = { #The Revolution Saved |
| [GXC.endgame.227](GXC_events_endgame.md#gxcendgame227) | country_event = { #Healing the Divisions of the 4th Army |
| [GXC.endgame.240](GXC_events_endgame.md#gxcendgame240) | country_event = { #A Third Way in Red China |
| [GXC.endgame.241](GXC_events_endgame.md#gxcendgame241) | country_event = { #Land Reform in the New China |
| [GXC.endgame.242](GXC_events_endgame.md#gxcendgame242) | country_event = { #Redefining Chinese Syndicalism |
| [GXC.endgame.243](GXC_events_endgame.md#gxcendgame243) | country_event = { #Spectre of Provisional Action |
| [GXC.endgame.244](GXC_events_endgame.md#gxcendgame244) | country_event = { #True Revolutionary Means in the New Era |
| [GXC.endgame.245](GXC_events_endgame.md#gxcendgame245) | country_event = { #The New Culture |
| [GXC.endgame.246](GXC_events_endgame.md#gxcendgame246) | country_event = { #Land Reduction Taxes |
| [GXC.endgame.260](GXC_events_endgame.md#gxcendgame260) | country_event = { #The Peasant Revolution |
| [GXC.endgame.261](GXC_events_endgame.md#gxcendgame261) | country_event = { #The Land Revolution |
| [GXC.endgame.262](GXC_events_endgame.md#gxcendgame262) | country_event = { #The Innocence of the Peasant |
| [GXC.endgame.263](GXC_events_endgame.md#gxcendgame263) | country_event = { #The Necessity of a Revolutionary Vanguard |
| [GXC.endgame.264](GXC_events_endgame.md#gxcendgame264) | country_event = { #Cult of the King of Peasants |
| [GXC.endgame.265](GXC_events_endgame.md#gxcendgame265) | country_event = { #The Rural-Urban Divide |
| [GXC.endgame.266](GXC_events_endgame.md#gxcendgame266) | country_event = { #The Village Unshackled |
| [GXC.endgame.300](GXC_events_endgame.md#gxcendgame300) | country_event = { #The Hour of Federal Democracy?; country_event = { id = GXC.endgame.301 days = 3 }; country_event = { id = GXC.endgame.310 days = 5 } #Dawn of a Federal Democracy?; news_event = china_events.358 #Guangdong's Federalists Unite China |
| [GXC.endgame.301](GXC_events_endgame.md#gxcendgame301) | country_event = { #The Nationalisations of the Military; country_event = { id = GXC.endgame.302 days = 3 } |
| [GXC.endgame.302](GXC_events_endgame.md#gxcendgame302) | country_event = { #Rebuilding from Devastation; country_event = { id = GXC.endgame.303 days = 3 }; country_event = { id = GXC.endgame.502 days = 3 } |
| [GXC.endgame.303](GXC_events_endgame.md#gxcendgame303) | country_event = { #Our Founding Father's Failing Health |
| [GXC.endgame.304](GXC_events_endgame.md#gxcendgame304) | country_event = { #Calling New Elections?; country_event = UPC.federalelections.000 #Election Campaigning Begins; hidden_effect = { country_event = { id = UPC.federalelections.000 days = 547 } } #Election Campaigning Begins // A year and a half later, meaning term will end in two years after a half year campaign cycle. |
| [GXC.endgame.310](GXC_events_endgame.md#gxcendgame310) | country_event = { #Dawn of a Federal Democracy?; country_event = { id = YUN.lategame.760 days = 0 } #The Nation's Call; country_event = { id = GXC.endgame.311 days = 1 } #The [FROM.Adjective] Rebellion; country_event = { id = china_events.190 days = 3 } #[FROM.Adjective] Federalists Join Our Government |
| [GXC.endgame.311](GXC_events_endgame.md#gxcendgame311) | country_event = { #The [FROM.Adjective] Rebellion |
| [GXC.endgame.320](GXC_events_endgame.md#gxcendgame320) | country_event = { #Chen Jiongming Retires; country_event = { id = GXC.endgame.321 days = 360 random_days = 720 } #Chen Jiongming Passes Away |
| [GXC.endgame.321](GXC_events_endgame.md#gxcendgame321) | country_event = { #Chen Jiongming Passes Away |
| [GXC.endgame.330](GXC_events_endgame.md#gxcendgame330) | country_event = { #A Look at the First Family of the DSP |
| [GXC.endgame.331](GXC_events_endgame.md#gxcendgame331) | country_event = { #The Prime Minister's Musings |
| [GXC.endgame.332](GXC_events_endgame.md#gxcendgame332) | country_event = { #New Thoughts for an Ancient Nation |
| [GXC.endgame.360](GXC_events_endgame.md#gxcendgame360) | country_event = { #The Rise of the Yue Clique |
| [GXC.endgame.361](GXC_events_endgame.md#gxcendgame361) | country_event = { #Art and Athletics in China |
| [GXC.endgame.362](GXC_events_endgame.md#gxcendgame362) | country_event = { #The Life of Huang Qiang |
| [GXC.endgame.400](GXC_events_endgame.md#gxcendgame400) | country_event = { #DSP Ending - True Democracy |
| [GXC.endgame.401](GXC_events_endgame.md#gxcendgame401) | country_event = { #Winds of Compromise |
| [GXC.endgame.402](GXC_events_endgame.md#gxcendgame402) | country_event = { #Building a Better Future |
| [GXC.endgame.403](GXC_events_endgame.md#gxcendgame403) | country_event = { #The Party of Washington |
| [GXC.endgame.404](GXC_events_endgame.md#gxcendgame404) | country_event = { #The Cantonese Beiyang |
| [GXC.endgame.430](GXC_events_endgame.md#gxcendgame430) | country_event = { #The Fall of the Chen/Zhang Government |
| [GXC.endgame.431](GXC_events_endgame.md#gxcendgame431) | country_event = { #The Yue Parliament; country_event = { id = UPC.federalelections.060 days = 180 } #The [GETYear] Federal Elections |
| [GXC.endgame.432](GXC_events_endgame.md#gxcendgame432) | country_event = { #The Democratic Disappointment |
| [GXC.endgame.500](GXC_events_endgame.md#gxcendgame500) | country_event = { #Triumph of the Yue Army; country_event = { id = GXC.endgame.501 days = 3 }; news_event = china_events.359 #Chen Jiongming Unites China |
| [GXC.endgame.501](GXC_events_endgame.md#gxcendgame501) | country_event = { #Fading Light; country_event = { id = GXC.endgame.302 days = 3 } |
| [GXC.endgame.502](GXC_events_endgame.md#gxcendgame502) | country_event = { #Resistance Swells Nation-Wide; country_event = { id = GXC.endgame.503 days = 3 } |
| [GXC.endgame.503](GXC_events_endgame.md#gxcendgame503) | country_event = { #An Urgent Appeal; country_event = { id = GXC.endgame.504 days = 3 }; country_event = { id = GXC.endgame.504 days = 3 } |
| [GXC.endgame.504](GXC_events_endgame.md#gxcendgame504) | country_event = { #Crisis in Nanning; country_event = { id = GXC.endgame.510 days = 3 } #The nanning Incident; country_event = { id = GXC.endgame.515 days = 14 } #The Nanning Negotiations; country_event = { id = GXC.endgame.510 days = 3 } #The nanning Incident; country_event = { id = GXC.endgame.515 days = 14 } #The Nanning Negotiations; country_event = { id = GXC.endgame.520 days = 5 }; country_event = { id = GXC.endgame.510 days = 3 } #The nanning Incident; country_event = { id = GXC.endgame.515 days = 14 } #The Nanning Negotiations; country_event = { id = GXC.endgame.510 days = 3 } #The Nanning Incident; country_event = { id = GXC.endgame.515 days = 14 } #The Nanning Negotiations; country_event = { id = GXC.endgame.520 days = 5 } |
| [GXC.endgame.510](GXC_events_endgame.md#gxcendgame510) | country_event = { #The Nanning Incident; country_event = { id = GXC.endgame.511 days = 3 } #Li Jishen's Coup; country_event = { id = GXC.endgame.512 days = 3 } #The Yue Army Declares Martial Law; country_event = { id = GXC.endgame.511 days = 3 } #Li Jishen's Coup; country_event = { id = GXC.endgame.512 days = 3 } #The Yue Army Declares Martial Law |
| [GXC.endgame.511](GXC_events_endgame.md#gxcendgame511) | country_event = { #Li Jishen's Coup |
| [GXC.endgame.512](GXC_events_endgame.md#gxcendgame512) | country_event = { #The Yue Army Declares Martial Law |
| [GXC.endgame.515](GXC_events_endgame.md#gxcendgame515) | country_event = { #The Nanning Negotiations |
| [GXC.endgame.520](GXC_events_endgame.md#gxcendgame520) | country_event = { #The Nanning Insurrection; country_event = { id = china_events.190 days = 3 } #[FROM.Adjective] Federalists Join Our Government; country_event = { id = YUN.lategame.760 days = 0 } #The Nation's Call; country_event = { id = GXC.endgame.311 days = 1 } #The [FROM.Adjective] Rebellion |
| [GXC.endgame.530](GXC_events_endgame.md#gxcendgame530) | country_event = { #Chen Jiongming Dies At Home |
| [GXC.endgame.531](GXC_events_endgame.md#gxcendgame531) | country_event = { #Building a United Government |
| [GXC.endgame.532](GXC_events_endgame.md#gxcendgame532) | country_event = { #Regarding the Present Situation |
| [GXC.endgame.533](GXC_events_endgame.md#gxcendgame533) | country_event = { #A Look at the Li Jishen Clique |
| [GXC.endgame.560](GXC_events_endgame.md#gxcendgame560) | country_event = { #The Death of Chen Jiongming; country_event = { id = GXC.endgame.561 days = 3 } #Remembering Our Founder |
| [GXC.endgame.561](GXC_events_endgame.md#gxcendgame561) | country_event = { #Remembering Our Founder |
| [GXC.endgame.562](GXC_events_endgame.md#gxcendgame562) | country_event = { #Athletics and Martial Arts |
| [GXC.endgame.563](GXC_events_endgame.md#gxcendgame563) | country_event = { #Polarisation of the Hongmen |
| [GXC.endgame.590](GXC_events_endgame.md#gxcendgame590) | country_event = { #The New Napoleon |
| [GXC.endgame.591](GXC_events_endgame.md#gxcendgame591) | country_event = { #Rule of the Renaissance Men |
| [GXC.endgame.592](GXC_events_endgame.md#gxcendgame592) | country_event = { #The Democratic Transition |
| [GXC.endgame.593](GXC_events_endgame.md#gxcendgame593) | country_event = { #The Rock of the Republic |
| [GXC.endgame.600](GXC_events_endgame.md#gxcendgame600) | country_event = { #A New Age Under Liangguang; country_event = { id = GXC.endgame.601 days = 3 }; country_event = { id = GXC.endgame.610 days = 5 } #The NPA Dissolves; news_event = china_events.362 #Cantonese Merchants Unite China; news_event = china_events.361 #Guangxi Warlords Unite China; news_event = china_events.3610 #Guangxi Warlords Unite China (Shen) |
| [GXC.endgame.601](GXC_events_endgame.md#gxcendgame601) | country_event = { #National Military Woes; country_event = { id = GXC.endgame.602 days = 3 } #Struggling National Economy |
| [GXC.endgame.602](GXC_events_endgame.md#gxcendgame602) | country_event = { #Struggling National Economy; country_event = { id = GXC.endgame.603 days = 3 } #A Developing Democracy |
| [GXC.endgame.603](GXC_events_endgame.md#gxcendgame603) | country_event = { #A Developing Democracy |
| [GXC.endgame.610](GXC_events_endgame.md#gxcendgame610) | country_event = { #The NPA dissolves; country_event = { id = GXC.endgame.611 days = 1 } #An Alliance in Tatters |
| [GXC.endgame.611](GXC_events_endgame.md#gxcendgame611) | country_event = { #Alliance in Tatters |
| [GXC.endgame.630](GXC_events_endgame.md#gxcendgame630) | country_event = { #To Rule a Nation |
| [GXC.endgame.631](GXC_events_endgame.md#gxcendgame631) | country_event = { #Guangzhou Conservatory of Music |
| [GXC.endgame.632](GXC_events_endgame.md#gxcendgame632) | country_event = { #The Marshal and the FCDP |
| [GXC.endgame.660](GXC_events_endgame.md#gxcendgame660) | country_event = { #Last Outing For Democracy |
| [GXC.endgame.661](GXC_events_endgame.md#gxcendgame661) | country_event = { #The Life of Jiang Kongyin |
| [GXC.endgame.662](GXC_events_endgame.md#gxcendgame662) | country_event = { #Inspiring the Chinese Democracy |
| [GXC.endgame.690](GXC_events_endgame.md#gxcendgame690) | country_event = { #The Death of Shen Hongying |
| [GXC.endgame.691](GXC_events_endgame.md#gxcendgame691) | country_event = { #Music and Culture in Guangxi |
| [GXC.endgame.692](GXC_events_endgame.md#gxcendgame692) | country_event = { #A World Turned Upside Down |
| [GXC.endgame.720](GXC_events_endgame.md#gxcendgame720) | country_event = { #The Sword of Progress |
| [GXC.endgame.721](GXC_events_endgame.md#gxcendgame721) | country_event = { #Zhili’s Natural Successors |
| [GXC.endgame.722](GXC_events_endgame.md#gxcendgame722) | country_event = { #1000 Years of Commerce |
| [GXC.endgame.723](GXC_events_endgame.md#gxcendgame723) | country_event = { #From a Revolutionary to a Statesman |
| [GXC.endgame.724](GXC_events_endgame.md#gxcendgame724) | country_event = { #The Reich of the East |
| [GXC.endgame.725](GXC_events_endgame.md#gxcendgame725) | country_event = { #A Republic Helmed by Iron Will |
| [GXC.endgame.900](GXC_events_endgame.md#gxcendgame900) | country_event = { #The White Sun in Kuala Lumpur |
| [UPC.chinademocraticleague.001](UPC_events_chinademocraticleague.md#upcchinademocraticleague001) | country_event = { id = UPC.chinademocraticleague.002 days = 30 } #The China Democratic Socialist Party; QIE = { country_event = { id = UPC.chinademocraticleague.003 days = 120 } } #Trial of the Seven Gentlemen |
| [UPC.chinademocraticleague.100](UPC_events_chinademocraticleague.md#upcchinademocraticleague100) | news_event = { #The China Democratic League (Global) - Zhang Junmai Variant |
| [UPC.chinademocraticleague.200](UPC_events_chinademocraticleague.md#upcchinademocraticleague200) | news_event = { #The China Democratic League (Global) - Luo Longji Variant |
| [UPC.digestionevents.001](UPC_events_digestionevents.md#upcdigestionevents001) | country_event = { #The Zhejiang Federalists |
| [UPC.digestionevents.002](UPC_events_digestionevents.md#upcdigestionevents002) | country_event = { #The Democratic Stronghold |
| [UPC.digestionevents.003](UPC_events_digestionevents.md#upcdigestionevents003) | country_event = { #Entering the King's Domain |
| [UPC.digestionevents.004](UPC_events_digestionevents.md#upcdigestionevents004) | country_event = { #Breaking Qian from Dian |
| [UPC.digestionevents.005](UPC_events_digestionevents.md#upcdigestionevents005) | country_event = { #Federalism's Cadres in the Red River Basin |
| [UPC.digestionevents.006](UPC_events_digestionevents.md#upcdigestionevents006) | country_event = { #In the Land of Rivers and Valleys |
| [UPC.digestionevents.007](UPC_events_digestionevents.md#upcdigestionevents007) | country_event = { #Old Allies and the Crown Jewel |
| [UPC.federalelections.000](UPC_events_federalelections.md#upcfederalelections000) | country_event = { #Election Campaigning Begins; country_event = { id = UPC.federalelections.000 days = 1460 } #Election Campaigning Begins |
| [UPC.federalelections.001](UPC_events_federalelections.md#upcfederalelections001) | country_event = { #The National Assembly Inaugurated; country_event = { id = UPC.federalelections.003 days = 1278 } #Assembly Elections Postponed Indefinitely; country_event = UPC.federalelections.002 #The [GetYear] Presidential Elections |
| [UPC.federalelections.002](UPC_events_federalelections.md#upcfederalelections002) | country_event = { #The [GetYear] Presidential Elections |
| [UPC.federalelections.003](UPC_events_federalelections.md#upcfederalelections003) | country_event = { #Assembly Elections Postponed Indefinitely |
| [UPC.federalelections.030](UPC_events_federalelections.md#upcfederalelections030) | country_event = { #Changing Politics in China; country_event = { id = UPC.federalelections.031 days = 3 } |
| [UPC.federalelections.031](UPC_events_federalelections.md#upcfederalelections031) | country_event = { #The Left Reorganises; country_event = { id = UPC.federalelections.032 days = 3 } |
| [UPC.federalelections.032](UPC_events_federalelections.md#upcfederalelections032) | country_event = { #The Heirs of Liang Qichao; country_event = { id = UPC.federalelections.033 days = 3 } |
| [UPC.federalelections.033](UPC_events_federalelections.md#upcfederalelections033) | country_event = { #20th Century Chinese Liberalism; country_event = { id = UPC.federalelections.034 days = 3 } |
| [UPC.federalelections.034](UPC_events_federalelections.md#upcfederalelections034) | country_event = { #A New Age in the Provinces |
| [UPC.federalelections.060](UPC_events_federalelections.md#upcfederalelections060) | country_event = { #The [GETYear] Elections |
| [UPC.federalelections.200](UPC_events_federalelections.md#upcfederalelections200) | country_event = { #The Campaign Touches Down in Sichuan |
| [UPC.federalelections.201](UPC_events_federalelections.md#upcfederalelections201) | country_event = { #Peninsular Politics in Shandong |
| [UPC.federalelections.202](UPC_events_federalelections.md#upcfederalelections202) | country_event = { #In the Home of the Zhili |
| [UPC.federalelections.203](UPC_events_federalelections.md#upcfederalelections203) | country_event = { #Henan and the Jade Marshal's Court |
| [UPC.federalelections.204](UPC_events_federalelections.md#upcfederalelections204) | country_event = { #Elections in the Guangdong Thunderdome |
| [UPC.federalelections.205](UPC_events_federalelections.md#upcfederalelections205) | country_event = { #Jiangsu: The Tiger's Den |
| [UPC.federalelections.210](UPC_events_federalelections.md#upcfederalelections210) | country_event = { #Hunan and the Federal Example |
| [UPC.federalelections.211](UPC_events_federalelections.md#upcfederalelections211) | country_event = { #Challenge to the King of Hubei |
| [UPC.federalelections.212](UPC_events_federalelections.md#upcfederalelections212) | country_event = { #Anhui and the Affairs of Two Cliques |
| [UPC.federalelections.213](UPC_events_federalelections.md#upcfederalelections213) | country_event = { #Zhejiang and the Clash of Kingmakers |
| [UPC.federalelections.214](UPC_events_federalelections.md#upcfederalelections214) | country_event = { #Ashes of the Fengtian Clique |
| [UPC.federalelections.215](UPC_events_federalelections.md#upcfederalelections215) | country_event = { #Jiangxi and the Radical Remnant |
| [UPC.federalelections.220](UPC_events_federalelections.md#upcfederalelections220) | country_event = { #Guangxi and the Federal Ideal |
| [UPC.federalelections.221](UPC_events_federalelections.md#upcfederalelections221) | country_event = { #Yunnan and the Federalist Sword |
| [UPC.federalelections.222](UPC_events_federalelections.md#upcfederalelections222) | country_event = { #Passing on the Guardianship of Jilin |
| [UPC.federalelections.223](UPC_events_federalelections.md#upcfederalelections223) | country_event = { #Fujian and the Road to Federalism |
| [UPC.federalelections.224](UPC_events_federalelections.md#upcfederalelections224) | country_event = { #Shanxi: The Model Province |
| [UPC.federalelections.225](UPC_events_federalelections.md#upcfederalelections225) | country_event = { #Guizhou's Family Feud |
| [UPC.federalelections.230](UPC_events_federalelections.md#upcfederalelections230) | country_event = { #Shaanxi: Political Science's Fiefdom |
| [UPC.federalelections.231](UPC_events_federalelections.md#upcfederalelections231) | country_event = { #Democracy in Xibei? |
| [UPC.federalelections.232](UPC_events_federalelections.md#upcfederalelections232) | country_event = { #Inner Mongolian Nationalism and the Federal Project |
| [UPC.federalelections.233](UPC_events_federalelections.md#upcfederalelections233) | country_event = { #Heilongjiang: The Icy Frontier |
| [UPC.federalelections.234](UPC_events_federalelections.md#upcfederalelections234) | country_event = { #Political Duels and the Future of Taiwan |
| [UPC.federalelections.235](UPC_events_federalelections.md#upcfederalelections235) | country_event = { #Shanghai: China's Urban Hotspot |
| [UPC.federalelections.240](UPC_events_federalelections.md#upcfederalelections240) | country_event = { #Knives Out in Xinjiang |
| [UPC.federalelections.241](UPC_events_federalelections.md#upcfederalelections241) | country_event = { #Future of the Tibetan Sangha |
| [UPC.federalelections.242](UPC_events_federalelections.md#upcfederalelections242) | country_event = { #Sundering of the Great Mongolian State |
| [UPC.federalelections.243](UPC_events_federalelections.md#upcfederalelections243) | country_event = { #Elections in Outer Manchuria |
| [UPC.federalelections.244](UPC_events_federalelections.md#upcfederalelections244) | country_event = { #Singapore: The Broken Safe Haven |
| [UPC.federalelections.245](UPC_events_federalelections.md#upcfederalelections245) | country_event = { # Shifting Arena of the Diaspora |
| [UPC.federalelections.250](UPC_events_federalelections.md#upcfederalelections250) | country_event = { #The Working Man in a New China |
| [UPC.federalelections.251](UPC_events_federalelections.md#upcfederalelections251) | country_event = { #Disharmony in the Countryside |
| [UPC.federalelections.252](UPC_events_federalelections.md#upcfederalelections252) | country_event = { #Contours of a Bureaucrat |
| [UPC.federalelections.260](UPC_events_federalelections.md#upcfederalelections260) | country_event = { #China's Student Whirlwind |
| [UPC.federalelections.261](UPC_events_federalelections.md#upcfederalelections261) | country_event = { #Compradors, Merchants, and Business Elite |
| [UPC.federalelections.262](UPC_events_federalelections.md#upcfederalelections262) | country_event = { #Servicemen in Politics |
| [UPC.federalelections.263](UPC_events_federalelections.md#upcfederalelections263) | country_event = { #Strongmen Surge in the Polls! |
| [UPC.federalelections.270](UPC_events_federalelections.md#upcfederalelections270) | country_event = { #Future of the Fairer Side |
| [UPC.federalelections.271](UPC_events_federalelections.md#upcfederalelections271) | country_event = { #Single Issues and Particularists |
| [UPC.federalelections.272](UPC_events_federalelections.md#upcfederalelections272) | country_event = { #Five Races Under One Union? |
| [UPC.federalelections.280](UPC_events_federalelections.md#upcfederalelections280) | country_event = { #Rotten Boroughs |
| [UPC.federalelections.281](UPC_events_federalelections.md#upcfederalelections281) | country_event = { #Death Throes of a Revolution |
| [UPC.federalelections.282](UPC_events_federalelections.md#upcfederalelections282) | country_event = { #Institution of the Political Machines |
| [UPC.federalelections.290](UPC_events_federalelections.md#upcfederalelections290) | country_event = { #Lacking Literacy, and Few Democratic Traditions |
| [UPC.federalelections.291](UPC_events_federalelections.md#upcfederalelections291) | country_event = { #Paramilities and the Political Game |
| [UPC.federalelections.292](UPC_events_federalelections.md#upcfederalelections292) | country_event = { #Corruption Scandals Rock Elections |
| [UPC.federalelections.293](UPC_events_federalelections.md#upcfederalelections293) | country_event = { #Disenfranchisement and Disillusionment |
| [UPC.federalelections.300](UPC_events_federalelections.md#upcfederalelections300) | country_event = { #Mudslinging and Propaganda |
| [UPC.federalelections.301](UPC_events_federalelections.md#upcfederalelections301) | country_event = { #Election Lawsuits Filed |
| [UPC.federalelections.302](UPC_events_federalelections.md#upcfederalelections302) | country_event = { #Dirty Tricks |
| [UPC.federalelections.310](UPC_events_federalelections.md#upcfederalelections310) | FROM = { country_event = { id = UPC.federalelections.315 days = 3 } } #[UPC.GetDefNameCap] Denies Our Advances! |
| [UPC.federalelections.311](UPC_events_federalelections.md#upcfederalelections311) | FROM = { country_event = { id = UPC.federalelections.315 days = 3 } } #[UPC.GetDefNameCap] Denies Our Advances! |
| [UPC.federalelections.312](UPC_events_federalelections.md#upcfederalelections312) | FROM = { country_event = { id = UPC.federalelections.315 days = 3 } } #[UPC.GetDefNameCap] Denies Our Advances! |
| [UPC.federalelections.313](UPC_events_federalelections.md#upcfederalelections313) | FROM = { country_event = { id = UPC.federalelections.315 days = 3 } } #[UPC.GetDefNameCap] Denies Our Advances! |
| [UPC.federalelections.314](UPC_events_federalelections.md#upcfederalelections314) | FROM = { country_event = { id = UPC.federalelections.315 days = 3 } } #[UPC.GetDefNameCap] Denies Our Advances! |
| [UPC.federalelections.600](UPC_events_federalelections.md#upcfederalelections600) | country_event = { id = UPC.federalelections.601 days = 5 } |
| [UPC.federalelections.601](UPC_events_federalelections.md#upcfederalelections601) | country_event = { id = UPC.federalelections.602 days = 5 } |
| [UPC.federalelections.602](UPC_events_federalelections.md#upcfederalelections602) | country_event = { id = UPC.federalelections.603 days = 5 } |
| [UPC.federalelections.603](UPC_events_federalelections.md#upcfederalelections603) | country_event = { id = UPC.federalelections.604 days = 5 } |
| [UPC.federalelections.604](UPC_events_federalelections.md#upcfederalelections604) | country_event = { id = UPC.federalelections.605 days = 5 } |
| [UPC.federalelections.605](UPC_events_federalelections.md#upcfederalelections605) | country_event = { id = UPC.federalelections.606 days = 5 } |
| [UPC.twindragonevents.001](UPC_events_twindragonevents.md#upctwindragonevents001) | country_event = { #An Offer From a Marshal; FROM = { country_event = { id = UPC.twindragonevents.002 days = 3 } }; country_event = { id = UPC.twindragonevents.004 days = 3 }; FROM = { hidden_effect = { country_event = { id = UPC.twindragonevents.003 days = 3 } } } |
| [UPC.twindragonevents.002](UPC_events_twindragonevents.md#upctwindragonevents002) | country_event = { #[FROM.GetLeader] Accepts Alliance! |
| [UPC.twindragonevents.003](UPC_events_twindragonevents.md#upctwindragonevents003) | country_event = { #[FROM.GetLeader] Declines Alliance! |
| [UPC.twindragonevents.004](UPC_events_twindragonevents.md#upctwindragonevents004) | country_event = { #[FROM.GetLeader] Submits to [FROM.FROM.Capital.GetCapitalVictoryPointName] |
| [UPC.twindragonevents.005](UPC_events_twindragonevents.md#upctwindragonevents005) | country_event = { #Unification On Equal Terms; country_event = { id = UPC.twindragonevents.006 days = 1 } #The [FROM.Adjective] Revolt; FNG = { country_event = { id = UPC.twindragonevents.007 days = 3 } } #The Federalist Compromise; FNG = { country_event = { id = china_events.191 days = 3 } } #[FROM.Adjective] Joins Our Government |
| [UPC.twindragonevents.006](UPC_events_twindragonevents.md#upctwindragonevents006) | country_event = { #The [FROM.Adjective] Revolt |
| [UPC.twindragonevents.007](UPC_events_twindragonevents.md#upctwindragonevents007) | country_event = { #The Federalist Compromise |
