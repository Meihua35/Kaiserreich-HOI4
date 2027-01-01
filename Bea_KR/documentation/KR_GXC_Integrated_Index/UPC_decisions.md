# UPC decisions — 54 definitions

Stock KR snapshot. Full original relevant localisation and script blocks. Links are static references, not a proof of runtime reachability. Scope and branches must be read in the actual code. [Contents](README.md).

| ID | Localised title | Line |
|---|---|---:|
| [CHN_found_our_faction_decision](#chn_found_our_faction_decision) | Claiming Our Place in the World | 2 |
| [CHN_invite_into_east_asian_community](#chn_invite_into_east_asian_community) | Invite [FROM.GetNameDef] into the East Asian Community | 77 |
| [UPC_upcoming_federal_elections_timer](#upc_upcoming_federal_elections_timer) | Upcoming Federal Elections in [?UPC.campaign_timer_var/0] Months | 136 |
| [UPC_elections_swap_sides_decision](#upc_elections_swap_sides_decision) | Swap Sides | 436 |
| [UPC_expand_our_ground_game_decision](#upc_expand_our_ground_game_decision) | Expand Our Ground Game | 465 |
| [UPC_leverage_presidential_powers_decision](#upc_leverage_presidential_powers_decision) | Leverage Presidential Powers | 488 |
| [UPC_lean_on_our_military_ties_decision](#upc_lean_on_our_military_ties_decision) | Lean on Our Military Ties | 528 |
| [UPC_campaign_in_state_decision](#upc_campaign_in_state_decision) | Campaign in [UPC_election_region_scripted_loc] | 575 |
| [UPC_perils_of_a_minority_government_mission](#upc_perils_of_a_minority_government_mission) | Perils of a Minority Government | 674 |
| [UPC_form_a_government_decision](#upc_form_a_government_decision) | Form a Government | 702 |
| [UPC_annual_coalition_expectations_timer](#upc_annual_coalition_expectations_timer) | Coalition Expectations | 725 |
| [UPC_coalition_with_the_KMT_decision](#upc_coalition_with_the_kmt_decision) | Coalition with the §RKuomintang§! | 960 |
| [UPC_coalition_with_the_CDL_decision](#upc_coalition_with_the_cdl_decision) | Form a [UPC_GetGRAPartyName_nosub]-[UPC_GetCDLPartyName_nosub] Grand Coalition | 987 |
| [UPC_coalition_with_the_GRA_decision](#upc_coalition_with_the_gra_decision) | Form a [UPC_GetCDLPartyName_nosub]-[UPC_GetGRAPartyName_nosub] Grand Coalition | 1014 |
| [UPC_coalition_with_the_REP_decision](#upc_coalition_with_the_rep_decision) | Herd the [UPC_GetREPPartyName] | 1041 |
| [UPC_coalition_with_the_DCP_decision](#upc_coalition_with_the_dcp_decision) | Coalition with the [UPC_GetDCPPartyName_long] | 1067 |
| [UPC_coalition_with_the_STA_decision](#upc_coalition_with_the_sta_decision) | Coalition with the §g[UPC_GetSTAPartyName_long]§! | 1093 |
| [UPC_coalition_with_the_REG_decision](#upc_coalition_with_the_reg_decision) | Deals with the §PIndependent Regionalists§! | 1119 |
| [UPC_coalition_with_the_YCP_decision](#upc_coalition_with_the_ycp_decision) | Coalition with the §nYoung China Party§! | 1146 |
| [UPC_appease_the_KMT_repeatable_decision](#upc_appease_the_kmt_repeatable_decision) | Appease the §RKuomintang§! | 1173 |
| [UPC_appease_the_CDL_repeatable_decision](#upc_appease_the_cdl_repeatable_decision) | Appease the [UPC_GetCDLPartyName_nosub] | 1197 |
| [UPC_appease_the_GRA_repeatable_decision](#upc_appease_the_gra_repeatable_decision) | Appease the [UPC_GetGRAPartyName_nosub] | 1221 |
| [UPC_appease_the_REP_repeatable_decision](#upc_appease_the_rep_repeatable_decision) | Appease the [UPC_GetREPPartyName] | 1245 |
| [UPC_appease_the_DCP_repeatable_decision](#upc_appease_the_dcp_repeatable_decision) | Appease the [UPC_GetDCPPartyName_long] | 1269 |
| [UPC_appease_the_STA_repeatable_decision](#upc_appease_the_sta_repeatable_decision) | Appease the §g[UPC_GetSTAPartyName_long]§! | 1293 |
| [UPC_appease_the_REG_repeatable_decision](#upc_appease_the_reg_repeatable_decision) | Appease the §PIndependent Regionalists§! | 1317 |
| [UPC_appease_the_YCP_repeatable_decision](#upc_appease_the_ycp_repeatable_decision) | Appease the §nYoung China Party§! | 1341 |
| [UPC_building_the_unifying_army_mission](#upc_building_the_unifying_army_mission) | Building the Unifying Army | 1368 |
| [UPC_the_march_of_war_mission](#upc_the_march_of_war_mission) | The March to War | 1388 |
| [UPC_exhaust_all_other_options_mission](#upc_exhaust_all_other_options_mission) | Exhaust All Other Options | 1408 |
| [UPC_manipulate_the_regionalists](#upc_manipulate_the_regionalists) | Manipulate the Regionalists | 1428 |
| [UPC_appeal_to_the_moderates](#upc_appeal_to_the_moderates) | Appeal to the Moderates | 1468 |
| [UPC_intimidate_the_defeatists](#upc_intimidate_the_defeatists) | Intimidate the Defeatists | 1501 |
| [UPC_build_the_case_for_unification](#upc_build_the_case_for_unification) | Build the Case for Unification | 1540 |
| [UPC_strongarm_the_warlords](#upc_strongarm_the_warlords) | Strongarm the Warlords | 1564 |
| [UPC_silence_dissenters](#upc_silence_dissenters) | Silence Dissenters | 1592 |
| [UPC_reassure_the_moderates](#upc_reassure_the_moderates) | Reassure the Moderates | 1619 |
| [UPC_sabotage_peace_talks](#upc_sabotage_peace_talks) | Sabotage Peace Talks | 1646 |
| [UPC_promise_a_new_era](#upc_promise_a_new_era) | Promise a New Era | 1680 |
| [UPC_twin_dragons_united_by_chance](#upc_twin_dragons_united_by_chance) | Twin Dragons, United By Chance | 1720 |
| [UPC_challenge_the_UPC_decision](#upc_challenge_the_upc_decision) | Challenge [UPC.GetLeader]'s Leadership | 1768 |
| [UPC_eliminate_UPC_pretenders_decision](#upc_eliminate_upc_pretenders_decision) | Eliminate the [UPC.GetNonIdeologyAdjective] Pretenders | 1785 |
| [UPC_bolster_provincial_security_decision](#upc_bolster_provincial_security_decision) | Bolster Provincial Security | 1880 |
| [UPC_implement_democratic_reforms_decision](#upc_implement_democratic_reforms_decision) | Implement Democratic Reforms | 1914 |
| [UPC_protect_provincial_rights_decision](#upc_protect_provincial_rights_decision) | Protect Provincial Rights | 1945 |
| [UPC_follow_federal_policies_decision](#upc_follow_federal_policies_decision) | Follow Federal Policies | 1977 |
| [UPC_stressing_our_neutrality_decision](#upc_stressing_our_neutrality_decision) | Stressing Our Neutrality | 2009 |
| [UPC_support_for_unification_efforts_decision](#upc_support_for_unification_efforts_decision) | Support for Unification Efforts | 2040 |
| [UPC_warlord_supports_GRA_decision](#upc_warlord_supports_gra_decision) | Support the Grand Republican Alliance | 2073 |
| [UPC_warlord_supports_CDL_decision](#upc_warlord_supports_cdl_decision) | Support the China Democratic League | 2109 |
| [UPC_warlord_supports_liberals_decision](#upc_warlord_supports_liberals_decision) | Support the Independents and Liberals | 2145 |
| [UPC_warlord_supports_regionalism_decision](#upc_warlord_supports_regionalism_decision) | Support Local Regionalism | 2181 |
| [UPC_warlord_embrace_radicalism_decision](#upc_warlord_embrace_radicalism_decision) | Revel in Radicalism | 2223 |
| [UPC_enter_negotiations_with_guangzhou](#upc_enter_negotiations_with_guangzhou) | Enter Negotiations with Guangzhou | 2260 |

---

<a id="chn_found_our_faction_decision"></a>
## Claiming Our Place in the World — `CHN_found_our_faction_decision`

`common/decisions/UPC decisions (Federalist China).txt:2–75` · category `foreign_politics`

**`CHN_found_our_faction_decision`** (03 China l_english.yml:30)

Claiming Our Place in the World

**`CHN_found_our_faction_decision_desc`** (03 China l_english.yml:31)

With our victory against the Japanese, it is now time for China to take her rightful place in East Asia and the world, utilising her mighty resources and peoples to foster international goodwill and cooperation. With the completion of our campaigns of national unification, it is only logical that the next step should be to reassert our influence so that China will never again fall victim to imperialism.

**Incoming references (0)**


**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
CHN_found_our_faction_decision = {
		icon = GFX_decision_chinese_flag
		allowed = { always = no } #FNG, QIE, SHX, fed unifiers
		visible = {
			is_in_faction = no
		}
		available = {
			surrender_progress < 0.1
			china_is_the_unifier_of_china_trigger = yes
		}
		fire_only_once = yes
		priority = 150
		cost = 50
		ai_will_do = { factor = 100 }
		complete_effect = {
			log = "[GetLogRoot]: Decision complete CHN_found_our_faction_decision"
			if = {
				limit = { tag = FNG }
				create_faction_from_template = { template = faction_template_china_generic name = faction_FNG_wuxing_protocol } #Wuxing Means 5-Star
			}
			else_if = {
				limit = {
					OR = {
						tag = QIE
						tag = LEP
					}
				}
				create_faction_from_template = { template = faction_template_china_generic name = faction_QIE_league_of_free_asian_states }
			}
			else_if = {
				limit = { has_country_leader = { character = SHX_feng_yuxiang } }
				create_faction_from_template = { template = faction_template_china_generic name = faction_SHX_feng }
				country_event = shanxi_endgame_events.20 #Towards Global Revolution
			}
			else_if = {
				limit = { has_country_leader = { character = SHX_yan_xishan } }
				create_faction_from_template = { template = faction_template_china_generic name = faction_SHX_yan }
				country_event = shanxi_endgame_events.19 #Towards Non-Alignment
			}
			else_if = {
				limit = { CHN_asia_pacific_treaty_organisation_leaders_trigger = yes }
				create_faction_from_template = faction_template_china_federalists #Asia-Pacific Treaty Organisation
			}
			else_if = {
				limit = { CHN_asia_federation_leaders_trigger = yes }
				create_faction_from_template = { template = faction_template_china_federalists name = faction_UPC_the_asian_federation }
			}
			else = {
				create_faction_from_template = faction_template_china_generic #Asia-Pacific Security Pact
			}

			hidden_effect = {
				ROOT = { news_event = CHN.foreignpolicy.200 } #Foundation of X Faction
			}

			#Organize this based on location for ease of reference
			activate_targeted_decision = { target = KOR decision = china_invite_countries_to_faction }
			activate_targeted_decision = { target = JAP decision = china_invite_countries_to_faction }

			#Continental SEA (West to East)
			activate_targeted_decision = { target = BRM decision = china_invite_countries_to_faction }
			activate_targeted_decision = { target = SIA decision = china_invite_countries_to_faction }
			activate_targeted_decision = { target = VIN decision = china_invite_countries_to_faction }
			activate_targeted_decision = { target = LAO decision = china_invite_countries_to_faction }
			activate_targeted_decision = { target = CAM decision = china_invite_countries_to_faction }

			#Overseas SEA (North to South - yeah I know Malaysia is continental but close enough)
			activate_targeted_decision = { target = PHI decision = china_invite_countries_to_faction }
			activate_targeted_decision = { target = MAL decision = china_invite_countries_to_faction }
			activate_targeted_decision = { target = SAR decision = china_invite_countries_to_faction }
			activate_targeted_decision = { target = INS decision = china_invite_countries_to_faction } #Frill noted most INS leaders would be initially pro-Japanese so only join China if they are the stronger/ascendent
		}
		fixed_random_seed = no
	}
```


---

<a id="chn_invite_into_east_asian_community"></a>
## Invite [FROM.GetNameDef] into the East Asian Community — `CHN_invite_into_east_asian_community`

`common/decisions/UPC decisions (Federalist China).txt:77–132` · category `foreign_politics`

**`CHN_invite_into_east_asian_community`** (03 China l_english.yml:767)

Invite [FROM.GetNameDef] into the East Asian Community

**`CHN_invite_into_east_asian_community_desc`** (03 China l_english.yml:768)

We have recently celebrated the entry of [FROM.GetNameDef] into [ROOT.GetFactionName], and with our expanded partnership it would be wise to propose expanding our ties to include additional joint economic projects that will bring the entire continent closer together.

**Incoming references (0)**


**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
CHN_invite_into_east_asian_community = {
		icon = GFX_decision_hol_attract_foreign_investors

		allowed = { always = no }
		available = {
			num_of_civilian_factories_available_for_projects > 2
		}
		visible = {
			FROM = {
				exists = yes
				is_ally_with = ROOT
				NOT = {
					has_country_flag = CHN_refuse_foreign_investment_flag
					has_idea = CHN_east_asian_community_member_idea
				}
				num_of_controlled_factories < 31
			}
		}

		cost = 40
		days_remove = 50
		fire_only_once = yes
		ai_will_do = { base = 30 }
		cancel_if_not_visible = yes
		target_non_existing = yes

		modifier = {
			civilian_factory_use = 3
		}

		complete_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision complete CHN_invite_into_east_asian_community"
			FROM = {
				country_event = CHN.foreignpolicy.201 #China Offers Investment
			}
		}

		remove_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision remove CHN_invite_into_east_asian_community"
			FROM = {
				add_ideas = CHN_east_asian_community_member_idea
				add_opinion_modifier = {
					target = ROOT
					modifier = KR_approves_of_govt
				}
			}
		}

		cancel_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision cancel CHN_invite_into_east_asian_community"
			ROOT = {
				add_political_power = 35
			}
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_upcoming_federal_elections_timer"></a>
## Upcoming Federal Elections in [?UPC.campaign_timer_var|0] Months — `UPC_upcoming_federal_elections_timer`

`common/decisions/UPC decisions (Federalist China).txt:136–435` · category `UPC_elections_decision_category`

**`UPC_upcoming_federal_elections_timer`** (03 Federalist China l_english.yml:714)

Upcoming Federal Elections in [?UPC.campaign_timer_var|0] Months

**`UPC_upcoming_federal_elections_timer_desc`** (03 Federalist China l_english.yml:715)

Federal elections have been scheduled to be held within a few months. During this time, we will be able to campaign in the various provinces and also engage in other electioneering activities. Our opponents in this election will not be passive either - the only way to stay in place is to keep moving!

**Incoming references (8)**

- [UPC.federalelections.000](UPC_events_federalelections.md#upcfederalelections000) · `events/UPC events (Federalist China).txt:1164` — `activate_mission = UPC_upcoming_federal_elections_timer`
- [UPC_end_elections_effect](UPC_effects.md#upc_end_elections_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:846` — `limit = { has_active_mission = UPC_upcoming_federal_elections_timer }`
- [UPC_end_elections_effect](UPC_effects.md#upc_end_elections_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:847` — `remove_mission = UPC_upcoming_federal_elections_timer`
- [UPC_elections_swap_sides_decision](UPC_decisions.md#upc_elections_swap_sides_decision) · `common/decisions/UPC decisions (Federalist China).txt:441` — `has_active_mission = UPC_upcoming_federal_elections_timer`
- [UPC_expand_our_ground_game_decision](UPC_decisions.md#upc_expand_our_ground_game_decision) · `common/decisions/UPC decisions (Federalist China).txt:470` — `has_active_mission = UPC_upcoming_federal_elections_timer`
- [UPC_leverage_presidential_powers_decision](UPC_decisions.md#upc_leverage_presidential_powers_decision) · `common/decisions/UPC decisions (Federalist China).txt:493` — `has_active_mission = UPC_upcoming_federal_elections_timer`
- [UPC_lean_on_our_military_ties_decision](UPC_decisions.md#upc_lean_on_our_military_ties_decision) · `common/decisions/UPC decisions (Federalist China).txt:533` — `has_active_mission = UPC_upcoming_federal_elections_timer`
- [UPC_campaign_in_state_decision](UPC_decisions.md#upc_campaign_in_state_decision) · `common/decisions/UPC decisions (Federalist China).txt:582` — `has_active_mission = UPC_upcoming_federal_elections_timer`

**Outgoing indexed references:** [GXC.endgame.432](GXC_events_endgame.md#gxcendgame432), [UPC.federalelections.001](UPC_events_federalelections.md#upcfederalelections001), [UPC_CDL_large_effect](UPC_effects.md#upc_cdl_large_effect), [UPC_CDL_medium_effect](UPC_effects.md#upc_cdl_medium_effect), [UPC_CSP_small_effect](UPC_effects.md#upc_csp_small_effect), [UPC_DCP_medium_effect](UPC_effects.md#upc_dcp_medium_effect), [UPC_DCP_small_effect](UPC_effects.md#upc_dcp_small_effect), [UPC_GRA_large_effect](UPC_effects.md#upc_gra_large_effect), [UPC_GRA_medium_effect](UPC_effects.md#upc_gra_medium_effect), [UPC_KMT_medium_effect](UPC_effects.md#upc_kmt_medium_effect), [UPC_KMT_small_effect](UPC_effects.md#upc_kmt_small_effect), [UPC_RAD_small_effect](UPC_effects.md#upc_rad_small_effect), [UPC_REG_large_effect](UPC_effects.md#upc_reg_large_effect), [UPC_REG_medium_effect](UPC_effects.md#upc_reg_medium_effect), [UPC_REG_small_effect](UPC_effects.md#upc_reg_small_effect), [UPC_REP_medium_effect](UPC_effects.md#upc_rep_medium_effect), [UPC_REP_small_effect](UPC_effects.md#upc_rep_small_effect), [UPC_STA_medium_effect](UPC_effects.md#upc_sta_medium_effect), [UPC_STA_small_effect](UPC_effects.md#upc_sta_small_effect), [UPC_YCP_medium_effect](UPC_effects.md#upc_ycp_medium_effect), [UPC_YCP_small_effect](UPC_effects.md#upc_ycp_small_effect), [UPC_add_one_campaign_action_effect](UPC_effects.md#upc_add_one_campaign_action_effect), [UPC_sub_enthusiasm_medium_effect](UPC_effects.md#upc_sub_enthusiasm_medium_effect)

**Original script (complete definition)**

```text
UPC_upcoming_federal_elections_timer = {
		allowed = {
			always = no
		}
		available = {
			hidden_trigger = { always = no }
		}
		cancel_trigger = {
			NOT = { has_country_flag = UPC_actively_holding_elections_flag }
		}
		icon = GFX_decision_government_up
		is_good = yes
		priority = 100 #Should be at the top
		days_mission_timeout = 30
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_upcoming_federal_elections_timer"
		}
		timeout_effect = {
			log = "[GetLogRoot]: Decision timeout UPC_upcoming_federal_elections_timer"
			UPC_add_one_campaign_action_effect = yes
			mark_focus_tree_layout_dirty = yes
			#The side you aren't campaigning as gains 3% popularity and you lose 3% Dem Enthusiasm. This becomes 5% popularity if you stabilised the democratic system.
			if = {
				limit = { has_country_flag = UPC_stabilise_the_democratic_system_flag }
				if = {
					limit = { has_country_flag = UPC_is_campaigning_as_CDL }
					UPC_GRA_large_effect = yes
				}
				else = {
					UPC_CDL_large_effect = yes
				}
				custom_effect_tooltip = UPC_democratic_system_stabilised_tt
			}
			else = {
				UPC_sub_enthusiasm_medium_effect = yes
				if = {
					limit = { has_country_flag = UPC_is_campaigning_as_CDL }
					UPC_GRA_medium_effect = yes
				}
				else = {
					UPC_CDL_medium_effect = yes
				}
				custom_effect_tooltip = UPC_democratic_system_non_stabilised_tt
			}

			#Impact of Our Mobilisation Law
			#Being at peace empowers the moderates, significant militarisation angers and empowers the workers
			custom_effect_tooltip = UPC_election_mobilisation_law_impact_tt
			if = {
				limit = {
					has_idea = civilian_economy
				}
				UPC_DCP_medium_effect = yes
			}
			else_if = {
				limit = {
					has_idea = low_economic_mobilisation
				}
				UPC_DCP_small_effect = yes
			}
			else_if = {
				limit = {
					has_idea = partial_economic_mobilisation
				}
				UPC_KMT_small_effect = yes
			}
			else_if = {
				limit = {
					has_idea = war_economy
				}
				UPC_KMT_medium_effect = yes
			}
			else_if = {
				limit = {
					has_idea = tot_economic_mobilisation
				}
				UPC_KMT_medium_effect = yes
				UPC_CSP_small_effect = yes
				UPC_RAD_small_effect = yes
			}

			#Impact of Our Trade Law
			#Freer Trade = More Libs because commercial class and exposure to foreign ideas; closed economy empowers the nationalists
			custom_effect_tooltip = UPC_election_trade_law_impact_tt
			if = {
				limit = {
					OR = {
						has_idea = unequal_treaties
						has_idea = unequal_treaties_lesser
					}
				}
				#Empowers both the commercial class (which like libs) and the nationalists
				UPC_REP_medium_effect = yes
				UPC_YCP_medium_effect = yes
			}
			else_if = {
				limit = {
					has_idea = free_trade
				}
				UPC_REP_medium_effect = yes
			}
			else_if = {
				limit = {
					has_idea = export_focus
				}
				UPC_REP_small_effect = yes
			}
			else_if = {
				limit = {
					has_idea = limited_exports
				}
				UPC_YCP_small_effect = yes
			}
			else_if = {
				limit = {
					has_idea = closed_economy
				}
				UPC_YCP_medium_effect = yes
			}

			#Impact of Our Conscription
			#Lower conscription = more control of the central army. Higher conscription = forced to rely on local recruits more.
			custom_effect_tooltip = UPC_election_conscription_impact_tt
			if = {
				limit = {
					has_idea = disarmed_nation
				}
				#Well, you don't want to be too disarmed.
				UPC_STA_medium_effect = yes
				UPC_REG_medium_effect = yes
			}
			else_if = {
				limit = {
					has_idea = volunteer_only
				}
				UPC_STA_medium_effect = yes
			}
			else_if = {
				limit = {
					has_idea = limited_conscription
				}
				UPC_STA_small_effect = yes
			}
			else_if = {
				limit = {
					has_idea = extensive_conscription
				}
				UPC_REG_small_effect = yes
			}
			else_if = {
				limit = {
					has_idea = service_by_requirement
				}
				UPC_REG_medium_effect = yes
			}
			else_if = {
				limit = {
					has_idea = all_adults_serve
				}
				UPC_REG_medium_effect = yes
				UPC_KMT_small_effect = yes
				UPC_YCP_small_effect = yes
			}
			else_if = {
				limit = {
					has_idea = scraping_the_barrel
				}
				#We are hugely fucked at this point so gonna meme
				UPC_REG_large_effect = yes
				UPC_KMT_medium_effect = yes
				UPC_YCP_medium_effect = yes
			}

			#Now add to the month counter variable. This timer counts down backwards - starting with 6 and going down to 1.
			if = {
				limit = { check_variable = { UPC.campaign_timer_var > 1 } }
				#Keep repeating this for half a year (counting backwards from 6).
				activate_mission = UPC_upcoming_federal_elections_timer
			}
			else = {
				if = {
					limit = {
						tag = GXC
						#This can only happen after the first elections (pre first elections Chen Jiongming will take over if you hit Dem backsliding and it leads to the auth ending) - if somehow you managed to dodge the initial trigger for being in developing or bitter realism, this will ensure it eventually bites you.
						OR = {
							has_country_flag = UPC_GRA_won_first_elections_flag
							has_country_flag = UPC_CDL_won_first_elections_flag
						}
						#Needs to be above a certain threshold
						OR = {
							AND = {
								is_ai = yes
								has_game_rule = { rule = GXC_UPC_path option = GXC_UPC_PATH_YE_JU_AUTDEM }
							}
							AND = {
								NOT = { has_country_flag = UPC_depoliticise_the_military_flag }
								is_power_balance_in_range = {
									id = UPC_power_balance
									range = UPC_bop_developing_realism
								}
							}
							is_power_balance_in_range = {
								id = UPC_power_balance
								range = UPC_bop_bitter_realism
							}
						}
						#Don't let this happen if you have game rules
						NOT = {
							is_ai = yes
							has_game_rule = { rule = GXC_UPC_path option = GXC_UPC_PATH_FIRST_SOCDEM }
							has_game_rule = { rule = GXC_UPC_path option = GXC_UPC_PATH_SECOND_SOCDEM }
							has_game_rule = { rule = GXC_UPC_path option = GXC_UPC_PATH_SECOND_SOCLIB }
							has_game_rule = { rule = GXC_UPC_path option = GXC_UPC_PATH_FIRST_SOCLIB }
						}
					}
					country_event = GXC.endgame.432 #The Democratic Disappointment
				}
				else_if = {
					limit = {
						tag = YUN
						#This can only happen during the first election
						NOT = {
							has_country_flag = UPC_GRA_won_first_elections_flag
							has_country_flag = UPC_CDL_won_first_elections_flag
						}
						#Needs to be above a certain threshold
						OR = {
							AND = {
								is_ai = yes
								OR = {
									has_game_rule = { rule = YUN_UPC_path option = YUN_UPC_XIAOYING_AUTDEM }
									has_game_rule = { rule = YUN_UPC_path option = YUN_UPC_PATH_JIYAO_AUTDEM }
								}
							}
							AND = {
								NOT = { has_country_flag = UPC_depoliticise_the_military_flag }
								is_power_balance_in_range = {
									id = UPC_power_balance
									range = UPC_bop_developing_realism
								}
							}
							is_power_balance_in_range = {
								id = UPC_power_balance
								range = UPC_bop_bitter_realism
							}
						}
					}
					country_event = YUN.endgame.320 #Widely contested elections
				}
				else_if = {
					limit = {
						tag = SZC
						#This can only happen during the first election
						NOT = {
							has_country_flag = UPC_GRA_won_first_elections_flag
							has_country_flag = UPC_CDL_won_first_elections_flag
						}
						#Needs to be above a certain threshold - gotta be emerging -30 -> +30
						OR = {
							AND = {
								is_ai = yes
								has_game_rule = { rule = SZC_UPC_path option = SZC_UPC_PATH_AUTDEM }
							}
							AND = {
								NOT = { has_country_flag = UPC_depoliticise_the_military_flag }
								OR = {
									is_power_balance_in_range = {
										id = UPC_power_balance
										range = UPC_bop_developing_realism
									}
									is_power_balance_in_range = {
										id = UPC_power_balance
										range = UPC_bop_growing_idealism
									}
								}
							}
							#If you depoliticise the military, you gain a lot of leeway
							is_power_balance_in_range = {
								id = UPC_power_balance
								range = UPC_bop_bitter_realism
							}
							is_power_balance_in_range = {
								id = UPC_power_balance
								range = UPC_bop_romantic_idealism
							}
						}
					}
					country_event = sichuan_events.620 #Last Light of Chinese Democracy
				}
				else = {
					country_event = UPC.federalelections.001 #The National Assembly is Elected
				}
			}
			add_to_variable = { UPC.campaign_timer_var = -1 }
		}
		cancel_effect = {
			log = "[GetLogRoot]: Decision cancel UPC_upcoming_federal_elections_timer"
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_elections_swap_sides_decision"></a>
## Swap Sides — `UPC_elections_swap_sides_decision`

`common/decisions/UPC decisions (Federalist China).txt:436–464` · category `UPC_elections_decision_category`

**`UPC_elections_swap_sides_decision`** (03 Federalist China l_english.yml:717)

Swap Sides

**`UPC_elections_swap_sides_decision_desc`** (03 Federalist China l_english.yml:718)

We all make mistakes sometimes. And during those times, wise politicians may choose to pivot and back a stronger horse.

**Incoming references (0)**


**Outgoing indexed references:** [UPC_is_potential_UPC_tag_trigger](UPC_triggers.md#upc_is_potential_upc_tag_trigger), [UPC_upcoming_federal_elections_timer](UPC_decisions.md#upc_upcoming_federal_elections_timer)

**Original script (complete definition)**

```text
UPC_elections_swap_sides_decision = {
		allowed = {
			UPC_is_potential_UPC_tag_trigger = yes
		}
		visible = {
			has_active_mission = UPC_upcoming_federal_elections_timer
		}
		icon = GFX_decision_government_down
		priority = 90 #Should be at the top
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 30 #Prevent the AI from spamming this.
		cost = 0 #You can do this as soon as the requirements are met.
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_elections_swap_sides_decision"
			if = {
				limit = {
					has_country_flag = UPC_is_campaigning_as_CDL
				}
				clr_country_flag = UPC_is_campaigning_as_CDL
				custom_effect_tooltip = UPC_will_campaign_as_GRA_tt
			}
			else = {
				set_country_flag = UPC_is_campaigning_as_CDL
				custom_effect_tooltip = UPC_will_campaign_as_CDL_tt
			}
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_expand_our_ground_game_decision"></a>
## Expand Our Ground Game — `UPC_expand_our_ground_game_decision`

`common/decisions/UPC decisions (Federalist China).txt:465–487` · category `UPC_elections_decision_category`

**`UPC_expand_our_ground_game_decision`** (03 Federalist China l_english.yml:720)

Expand Our Ground Game

**`UPC_expand_our_ground_game_decision_desc`** (03 Federalist China l_english.yml:721)

Traditional Chinese elections have been an elitist affair, with minimal campaigning by leading politicians - the dirty work left in the hands of various fixers and other agents. Times are changing however. If we are to win this election, we will need to pour further resources on the campaign trail - adding more stops, more stump speeches, more activists - anything to gain an advantage.

**Incoming references (0)**


**Outgoing indexed references:** [UPC_add_one_campaign_action_effect](UPC_effects.md#upc_add_one_campaign_action_effect), [UPC_is_potential_UPC_tag_trigger](UPC_triggers.md#upc_is_potential_upc_tag_trigger), [UPC_upcoming_federal_elections_timer](UPC_decisions.md#upc_upcoming_federal_elections_timer)

**Original script (complete definition)**

```text
UPC_expand_our_ground_game_decision = {
		allowed = {
			UPC_is_potential_UPC_tag_trigger = yes
		}
		visible = {
			has_active_mission = UPC_upcoming_federal_elections_timer
		}
		icon = GFX_decision_generic_political_rally
		priority = 75
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 0
		days_remove = 24 #Slightly shorter so if you miss it the first few days it'll still synch up to campaign but no meta-game advantage to timing it perfectly (6 months x 4 = 24 days).
		cost = 40
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_expand_our_ground_game_decision"
			UPC_add_one_campaign_action_effect = yes
		}
		remove_effect = {
			log = "[GetLogRoot]: Decision remove UPC_expand_our_ground_game_decision"
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_leverage_presidential_powers_decision"></a>
## Leverage Presidential Powers — `UPC_leverage_presidential_powers_decision`

`common/decisions/UPC decisions (Federalist China).txt:488–527` · category `UPC_elections_decision_category`

**`UPC_leverage_presidential_powers_decision`** (03 Federalist China l_english.yml:723)

Leverage Presidential Powers

**`UPC_leverage_presidential_powers_decision_desc`** (03 Federalist China l_english.yml:724)

The President is a powerful man, no matter how much the various legislatures have sought to limit executive prerogatives. Some may call it abuse or populism - but the people elect their President to act. A few last minute decrees to improve the people's quality of life and ensure they have a few more coins in their pockets, hire a few more select individuals in valuable sinecures, and sideline a few pesky rivals is not corruption - it's just politics.

**Incoming references (0)**


**Outgoing indexed references:** [UPC_CDL_large_effect](UPC_effects.md#upc_cdl_large_effect), [UPC_GRA_large_effect](UPC_effects.md#upc_gra_large_effect), [UPC_incumbent_is_CDL_trigger](UPC_triggers.md#upc_incumbent_is_cdl_trigger), [UPC_is_potential_UPC_tag_trigger](UPC_triggers.md#upc_is_potential_upc_tag_trigger), [UPC_sub_enthusiasm_large_effect](UPC_effects.md#upc_sub_enthusiasm_large_effect), [UPC_upcoming_federal_elections_timer](UPC_decisions.md#upc_upcoming_federal_elections_timer)

**Original script (complete definition)**

```text
UPC_leverage_presidential_powers_decision = {
		allowed = {
			UPC_is_potential_UPC_tag_trigger = yes
		}
		visible = {
			has_active_mission = UPC_upcoming_federal_elections_timer
		}
		available = {
			NOT = { has_country_flag = UPC_crackdown_on_electoral_fraud_flag }
		}
		icon = GFX_decision_generic_political_address
		priority = 75
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 0
		days_remove = 24 #Slightly shorter so if you miss it the first few days it'll still synch up to campaign but no meta-game advantage to timing it perfectly (6 months x 4 = 24 days).
		custom_cost_text = UPC_5_enthusiasm_cost
		custom_cost_trigger = {
			check_variable = { global.UPC_democratic_enthusiasm_var > 0.04 }
		}
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_leverage_presidential_powers_decision"
			hidden_effect = {
				UPC_sub_enthusiasm_large_effect = yes
			}
			if = {
				limit = {
					UPC_incumbent_is_CDL_trigger = yes
				}
				UPC_CDL_large_effect = yes
			}
			else = {
				UPC_GRA_large_effect = yes
			}
		}
		remove_effect = {
			log = "[GetLogRoot]: Decision remove UPC_leverage_presidential_powers_decision"
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_lean_on_our_military_ties_decision"></a>
## Lean on Our Military Ties — `UPC_lean_on_our_military_ties_decision`

`common/decisions/UPC decisions (Federalist China).txt:528–574` · category `UPC_elections_decision_category`

**`UPC_lean_on_our_military_ties_decision`** (03 Federalist China l_english.yml:726)

Lean on Our Military Ties

**`UPC_lean_on_our_military_ties_decision_desc`** (03 Federalist China l_english.yml:727)

Our President has a uniquely close relationship with the military, having recruited, trained, and led it to victory. Though ostensibly having moved onto a more civilian role and having given up day to day control over operations, he still retains extensive personal friendships with leading military officers who would be more than happy to be of service "influencing" the upcoming vote.

**Incoming references (0)**


**Outgoing indexed references:** [UPC_CDL_large_effect](UPC_effects.md#upc_cdl_large_effect), [UPC_GRA_large_effect](UPC_effects.md#upc_gra_large_effect), [UPC_STA_large_effect](UPC_effects.md#upc_sta_large_effect), [UPC_incumbent_is_CDL_trigger](UPC_triggers.md#upc_incumbent_is_cdl_trigger), [UPC_is_potential_UPC_tag_trigger](UPC_triggers.md#upc_is_potential_upc_tag_trigger), [UPC_sub_enthusiasm_medium_effect](UPC_effects.md#upc_sub_enthusiasm_medium_effect), [UPC_upcoming_federal_elections_timer](UPC_decisions.md#upc_upcoming_federal_elections_timer)

**Original script (complete definition)**

```text
UPC_lean_on_our_military_ties_decision = {
		allowed = {
			UPC_is_potential_UPC_tag_trigger = yes
		}
		visible = {
			has_active_mission = UPC_upcoming_federal_elections_timer
		}
		available = {
			NOT = { has_country_flag = UPC_depoliticise_the_military_flag }
			OR = {
				has_country_leader = { character = GXC_chen_jiongming }
				has_country_leader = { character = YUN_tang_jiyao }
				has_country_leader = { character = HNN_zhao_hengti }
			}
		}
		icon = GFX_decision_generic_military
		priority = 75
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 0
		days_remove = 24 #Slightly shorter so if you miss it the first few days it'll still synch up to campaign but no meta-game advantage to timing it perfectly (6 months x 4 = 24 days).
		custom_cost_trigger = {
			NOT = { command_power < 20 }
		}
		custom_cost_text = CP_20
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_lean_on_our_military_ties_decision"
			hidden_effect = {
				add_command_power = -20
			}
			if = {
				limit = {
					UPC_incumbent_is_CDL_trigger = yes
				}
				UPC_CDL_large_effect = yes
			}
			else = {
				UPC_GRA_large_effect = yes
			}
			UPC_STA_large_effect = yes
			UPC_sub_enthusiasm_medium_effect = yes
		}
		remove_effect = {
			log = "[GetLogRoot]: Decision remove UPC_lean_on_our_military_ties_decision"
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_campaign_in_state_decision"></a>
## Campaign in [UPC_election_region_scripted_loc] — `UPC_campaign_in_state_decision`

`common/decisions/UPC decisions (Federalist China).txt:575–671` · category `UPC_elections_decision_category`

**`UPC_campaign_in_state_decision`** (03 Federalist China l_english.yml:729)

Campaign in [UPC_election_region_scripted_loc]

**`UPC_campaign_in_state_decision_desc`** (03 Federalist China l_english.yml:730)

With our time and resources limited, we must be strategic about where we focus our campaign efforts. We will likely maximise our impact by campaigning in provinces with high population density like Sichuan, Shandong, Zhili, Henan, Guangdong, and Jiangsu, however we might also benefit from campaigning in smaller but more traditional support-bases like Zhejiang, Hunan and Shanghai for the CDL and Yunnan, Jiangxi, and the Diaspora for the GRA.

**Incoming references (2)**

- [UPC.federalelections.000](UPC_events_federalelections.md#upcfederalelections000) · `events/UPC events (Federalist China).txt:1169` — `UPC = { activate_targeted_decision = { decision = UPC_campaign_in_state_decision target = PREV } }`
- [UPC_end_elections_effect](UPC_effects.md#upc_end_elections_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:843` — `UPC = { remove_targeted_decision = { decision = UPC_campaign_in_state_decision target = PREV } }`

**Outgoing indexed references:** [UPC_CDL_large_effect](UPC_effects.md#upc_cdl_large_effect), [UPC_CDL_medium_effect](UPC_effects.md#upc_cdl_medium_effect), [UPC_GRA_large_effect](UPC_effects.md#upc_gra_large_effect), [UPC_GRA_medium_effect](UPC_effects.md#upc_gra_medium_effect), [UPC_elections_fire_election_challenges_event_effect](UPC_effects.md#upc_elections_fire_election_challenges_event_effect), [UPC_elections_fire_interest_group_event_effect](UPC_effects.md#upc_elections_fire_interest_group_event_effect), [UPC_elections_fire_province_based_event_effect](UPC_effects.md#upc_elections_fire_province_based_event_effect), [UPC_upcoming_federal_elections_timer](UPC_decisions.md#upc_upcoming_federal_elections_timer)

**Original script (complete definition)**

```text
UPC_campaign_in_state_decision = {
		allowed = { always = no } #activated by effect
		visible = {
			OR = {
				owns_state = FROM #Do not count states owned by puppets just so we don't have to take into account their politics
				FROM = { state = 326 } #Hong Kong, represents the diaspora
			}
			has_active_mission = UPC_upcoming_federal_elections_timer
		}
		available = {
			if = {
				limit = {
					FROM = { NOT = { state = 326 } }
				}
				controls_state = FROM
			}
		}
		highlight_states = {
			highlight_state_targets = { state = FROM }
		}
		state_target = yes
		fire_only_once = yes #You can only campaign in a state once per cycle.
		icon = GFX_decision_hand_out
		priority = 50
		ai_will_do = { factor = 100 } #AI will just campaign randomly
		custom_cost_trigger = {
			check_variable = { UPC.campaign_actions_var > 0 }
		}
		custom_cost_text = UPC_01_campaign_action
		complete_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision complete UPC_campaign_in_state_decision"
			hidden_effect = {
				subtract_from_variable = { UPC.campaign_actions_var = 1 }
			}
			if = {
				limit = {
					has_country_flag = UPC_direct_presidential_elections_flag
				}
				custom_effect_tooltip = UPC_direct_presidential_elections_impact_tt
				if = {
					limit = {
						has_country_flag = UPC_is_campaigning_as_CDL
					}
					UPC_CDL_large_effect = yes
				}
				else = {
					UPC_GRA_large_effect = yes
				}
			}
			else = {
				if = {
					limit = {
						has_country_flag = UPC_is_campaigning_as_CDL
					}
					UPC_CDL_medium_effect = yes
				}
				else = {
					UPC_GRA_medium_effect = yes
				}
			}
			random_list = {
				40 = {
					custom_effect_tooltip = UPC_elections_fire_province_based_event_effect_tt
					hidden_effect = {
						UPC_elections_fire_province_based_event_effect = yes
					}
				}
				20 = {
					modifier = {
						factor = 2
						has_country_flag = UPC_crackdown_on_electoral_fraud_flag
					}
					custom_effect_tooltip = UPC_elections_fire_interest_group_event_effect_tt
					hidden_effect = {
						UPC_elections_fire_interest_group_event_effect = yes
					}
				}
				40 = {
					modifier = {
						factor = 0.5
						has_country_flag = UPC_crackdown_on_electoral_fraud_flag
					}
					if = {
						limit = { has_country_flag = UPC_crackdown_on_electoral_fraud_flag }
						custom_effect_tooltip = UPC_elections_fire_election_challenges_event_reduced_tt
					}
					else = {
						custom_effect_tooltip = UPC_elections_fire_election_challenges_event_tt
					}
					hidden_effect = {
						UPC_elections_fire_election_challenges_event_effect = yes
					}
				}
			}
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_perils_of_a_minority_government_mission"></a>
## Perils of a Minority Government — `UPC_perils_of_a_minority_government_mission`

`common/decisions/UPC decisions (Federalist China).txt:674–701` · category `UPC_elections_decision_category`

**`UPC_perils_of_a_minority_government_mission`** (03 Federalist China l_english.yml:784)

Perils of a Minority Government

**`UPC_perils_of_a_minority_government_mission_desc`** (03 Federalist China l_english.yml:785)

[ROOT.GetLeader] may have won the Presidency, but that does not mean he can rule by fiat (at least as long as our democracy lives). Even if the [ROOT.GetRulingParty] has won an outright majority of seats (an achievement on its own right), we will need to demonstrate our ability to command a governing majority by forming a cabinet. Until then, a caretaker government with limited powers will have to govern, coalition talks will continue, and concerns about instability will endure.

**Incoming references (4)**

- [UPC_unlock_coalition_mechanic_effect](UPC_effects.md#upc_unlock_coalition_mechanic_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:1634` — `activate_mission = UPC_perils_of_a_minority_government_mission`
- [UPC_lock_coalition_mechanic_effect](UPC_effects.md#upc_lock_coalition_mechanic_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:1645` — `limit = { has_active_mission = UPC_perils_of_a_minority_government_mission }`
- [UPC_lock_coalition_mechanic_effect](UPC_effects.md#upc_lock_coalition_mechanic_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:1646` — `remove_mission = UPC_perils_of_a_minority_government_mission`
- [UPC_reset_majority_government_effect](UPC_effects.md#upc_reset_majority_government_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:1663` — `activate_mission = UPC_perils_of_a_minority_government_mission`

**Outgoing indexed references:** [UPC_add_enthusiasm_mega_effect](UPC_effects.md#upc_add_enthusiasm_mega_effect), [UPC_sub_enthusiasm_mega_effect](UPC_effects.md#upc_sub_enthusiasm_mega_effect)

**Original script (complete definition)**

```text
UPC_perils_of_a_minority_government_mission = {
		allowed = {
			always = no
		}
		available = {
			has_country_flag = UPC_has_a_majority_government_flag
		}
		cancel_trigger = {
			NOT = { has_country_flag = UPC_has_federalist_democracy_flag }
		}
		icon = GFX_decision_generic_speech
		is_good = yes
		priority = 60
		days_mission_timeout = 30
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_perils_of_a_minority_government_mission"
			UPC_add_enthusiasm_mega_effect = yes
		}
		timeout_effect = {
			log = "[GetLogRoot]: Decision timeout UPC_perils_of_a_minority_government_mission"
			UPC_sub_enthusiasm_mega_effect = yes
			activate_mission = UPC_perils_of_a_minority_government_mission
		}
		cancel_effect = {
			log = "[GetLogRoot]: Decision cancel UPC_perils_of_a_minority_government_mission"
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_form_a_government_decision"></a>
## Form a Government — `UPC_form_a_government_decision`

`common/decisions/UPC decisions (Federalist China).txt:702–724` · category `UPC_elections_decision_category`

**`UPC_form_a_government_decision`** (03 Federalist China l_english.yml:787)

Form a Government

**`UPC_form_a_government_decision_desc`** (03 Federalist China l_english.yml:788)

Having secured the votes we need for a working majority, we can now confidently form a government without having to worry about key votes being blocked in legislature. This will go a long way to stabilising our rule.

**Incoming references (0)**


**Outgoing indexed references:** [UPC_has_governing_majority_trigger](UPC_triggers.md#upc_has_governing_majority_trigger), [UPC_is_potential_UPC_tag_trigger](UPC_triggers.md#upc_is_potential_upc_tag_trigger)

**Original script (complete definition)**

```text
UPC_form_a_government_decision = {
		allowed = {
			UPC_is_potential_UPC_tag_trigger = yes
		}
		visible = {
			has_country_flag = UPC_coalition_mechanic_unlock_flag
			NOT = { has_country_flag = UPC_has_a_majority_government_flag }
		}
		available = {
			UPC_has_governing_majority_trigger = yes
		}
		icon = GFX_decision_generic_flags
		priority = 60
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 0
		cost = 0
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_form_a_government_decision"
			set_country_flag = UPC_has_a_majority_government_flag
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_annual_coalition_expectations_timer"></a>
## Coalition Expectations — `UPC_annual_coalition_expectations_timer`

`common/decisions/UPC decisions (Federalist China).txt:725–959` · category `UPC_elections_decision_category`

**`UPC_annual_coalition_expectations_timer`** (03 Federalist China l_english.yml:790)

Coalition Expectations

**`UPC_annual_coalition_expectations_timer_desc`** (03 Federalist China l_english.yml:791)

Every year, our coalition partners will expect some progress on the promises we made. This will require us to spend time passing legislation favourable to them, even if they are half-baked. Succeeding will reinforce faith in our democracy, failing may imperil not only our government but our republic!

**Incoming references (3)**

- [UPC.federalelections.002](UPC_events_federalelections.md#upcfederalelections002) · `events/UPC events (Federalist China).txt:1595` — `activate_mission = UPC_annual_coalition_expectations_timer`
- [UPC_end_federalist_democracy_effect](UPC_effects.md#upc_end_federalist_democracy_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:869` — `limit = { has_active_mission = UPC_annual_coalition_expectations_timer }`
- [UPC_end_federalist_democracy_effect](UPC_effects.md#upc_end_federalist_democracy_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:870` — `remove_mission = UPC_annual_coalition_expectations_timer`

**Outgoing indexed references:** [UPC_CDL_leaves_governing_coalition_effect](UPC_effects.md#upc_cdl_leaves_governing_coalition_effect), [UPC_DCP_leaves_governing_coalition_effect](UPC_effects.md#upc_dcp_leaves_governing_coalition_effect), [UPC_GRA_leaves_governing_coalition_effect](UPC_effects.md#upc_gra_leaves_governing_coalition_effect), [UPC_KMT_leaves_governing_coalition_effect](UPC_effects.md#upc_kmt_leaves_governing_coalition_effect), [UPC_REG_leaves_governing_coalition_effect](UPC_effects.md#upc_reg_leaves_governing_coalition_effect), [UPC_REP_leaves_governing_coalition_effect](UPC_effects.md#upc_rep_leaves_governing_coalition_effect), [UPC_STA_leaves_governing_coalition_effect](UPC_effects.md#upc_sta_leaves_governing_coalition_effect), [UPC_YCP_leaves_governing_coalition_effect](UPC_effects.md#upc_ycp_leaves_governing_coalition_effect), [UPC_add_enthusiasm_medium_effect](UPC_effects.md#upc_add_enthusiasm_medium_effect), [UPC_has_governing_majority_trigger](UPC_triggers.md#upc_has_governing_majority_trigger), [UPC_reset_majority_government_effect](UPC_effects.md#upc_reset_majority_government_effect), [UPC_sub_enthusiasm_medium_effect](UPC_effects.md#upc_sub_enthusiasm_medium_effect), [UPC_sub_enthusiasm_mega_effect](UPC_effects.md#upc_sub_enthusiasm_mega_effect)

**Original script (complete definition)**

```text
UPC_annual_coalition_expectations_timer = {
		allowed = {
			always = no
		}
		available = {
			hidden_trigger = { always = no }
		}
		cancel_trigger = {
			NOT = { has_country_flag = UPC_has_federalist_democracy_flag }
		}
		icon = GFX_decision_generic_political_discourse
		is_good = yes
		priority = 100 #Should be at the top
		days_mission_timeout = 360 #Deliberately under a year so will complete by reelections.
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_annual_coalition_expectations_timer"
		}
		timeout_effect = {
			log = "[GetLogRoot]: Decision timeout UPC_annual_coalition_expectations_timer"
			#Check Coalition Partner, if they have at least one promise, they will expect one per year.
			custom_effect_tooltip = UPC_annual_coalition_expectations_timer_tt
			#KMT
			if = {
				limit = { has_country_flag = UPC_KMT_in_governing_coalition_flag }
				custom_effect_tooltip = tooltip_white_line
				custom_effect_tooltip = {
					localization_key = UPC_party_coalition_year_effect_tt
					PARTY = UPC_KMT_party
				}
				if = {
					limit = {
						check_variable = { global.UPC_KMT_promises_var > 0 }
						NOT = { has_country_flag = UPC_KMT_coalition_progress_flag }
					}
					UPC_sub_enthusiasm_medium_effect = yes
					UPC_KMT_leaves_governing_coalition_effect = yes
				}
				else = {
					if = {
						limit = { has_country_flag = UPC_KMT_coalition_progress_flag }
						clr_country_flag = UPC_KMT_coalition_progress_flag
					}
					UPC_add_enthusiasm_medium_effect = yes
				}
			}
			#CDL
			if = {
				limit = { has_country_flag = UPC_CDL_in_governing_coalition_flag }
				custom_effect_tooltip = tooltip_white_line
				custom_effect_tooltip = {
					localization_key = UPC_party_coalition_year_effect_tt
					PARTY = UPC_CDL_party
				}
				if = {
					limit = {
						check_variable = { global.UPC_CDL_promises_var > 0 }
						NOT = { has_country_flag = UPC_CDL_coalition_progress_flag }
					}
					UPC_sub_enthusiasm_medium_effect = yes
					UPC_CDL_leaves_governing_coalition_effect = yes
				}
				else = {
					if = {
						limit = { has_country_flag = UPC_CDL_coalition_progress_flag }
						clr_country_flag = UPC_CDL_coalition_progress_flag
					}
					UPC_add_enthusiasm_medium_effect = yes
				}
			}
			#GRA
			if = {
				limit = { has_country_flag = UPC_GRA_in_governing_coalition_flag }
				custom_effect_tooltip = tooltip_white_line
				custom_effect_tooltip = {
					localization_key = UPC_party_coalition_year_effect_tt
					PARTY = UPC_GRA_party
				}
				if = {
					limit = {
						check_variable = { global.UPC_GRA_promises_var > 0 }
						NOT = { has_country_flag = UPC_GRA_coalition_progress_flag }
					}
					UPC_sub_enthusiasm_medium_effect = yes
					UPC_GRA_leaves_governing_coalition_effect = yes
				}
				else = {
					if = {
						limit = { has_country_flag = UPC_GRA_coalition_progress_flag }
						clr_country_flag = UPC_GRA_coalition_progress_flag
					}
					UPC_add_enthusiasm_medium_effect = yes
				}
			}
			#REP
			if = {
				limit = { has_country_flag = UPC_REP_in_governing_coalition_flag }
				custom_effect_tooltip = tooltip_white_line
				custom_effect_tooltip = {
					localization_key = UPC_party_coalition_year_effect_tt
					PARTY = UPC_REP_party
				}
				if = {
					limit = {
						check_variable = { global.UPC_REP_promises_var > 0 }
						NOT = { has_country_flag = UPC_REP_coalition_progress_flag }
					}
					UPC_sub_enthusiasm_medium_effect = yes
					UPC_REP_leaves_governing_coalition_effect = yes
				}
				else = {
					if = {
						limit = { has_country_flag = UPC_REP_coalition_progress_flag }
						clr_country_flag = UPC_REP_coalition_progress_flag
					}
					UPC_add_enthusiasm_medium_effect = yes
				}
			}
			#DCP
			if = {
				limit = { has_country_flag = UPC_DCP_in_governing_coalition_flag }
				custom_effect_tooltip = tooltip_white_line
				custom_effect_tooltip = {
					localization_key = UPC_party_coalition_year_effect_tt
					PARTY = UPC_DCP_party
				}
				if = {
					limit = {
						check_variable = { global.UPC_DCP_promises_var > 0 }
						NOT = { has_country_flag = UPC_DCP_coalition_progress_flag }
					}
					UPC_sub_enthusiasm_medium_effect = yes
					UPC_DCP_leaves_governing_coalition_effect = yes
				}
				else = {
					if = {
						limit = { has_country_flag = UPC_DCP_coalition_progress_flag }
						clr_country_flag = UPC_DCP_coalition_progress_flag
					}
					UPC_add_enthusiasm_medium_effect = yes
				}
			}
			#STA
			if = {
				limit = { has_country_flag = UPC_STA_in_governing_coalition_flag }
				custom_effect_tooltip = tooltip_white_line
				custom_effect_tooltip = {
					localization_key = UPC_party_coalition_year_effect_tt
					PARTY = UPC_STA_party
				}
				if = {
					limit = {
						check_variable = { global.UPC_STA_promises_var > 0 }
						NOT = { has_country_flag = UPC_STA_coalition_progress_flag }
					}
					UPC_sub_enthusiasm_medium_effect = yes
					UPC_STA_leaves_governing_coalition_effect = yes
				}
				else = {
					if = {
						limit = { has_country_flag = UPC_STA_coalition_progress_flag }
						clr_country_flag = UPC_STA_coalition_progress_flag
					}
					UPC_add_enthusiasm_medium_effect = yes
				}
			}
			#REG
			if = {
				limit = { has_country_flag = UPC_REG_in_governing_coalition_flag }
				custom_effect_tooltip = tooltip_white_line
				custom_effect_tooltip = {
					localization_key = UPC_party_coalition_year_effect_tt
					PARTY = UPC_REG_party
				}
				if = {
					limit = {
						check_variable = { global.UPC_REG_promises_var > 0 }
						NOT = { has_country_flag = UPC_REG_coalition_progress_flag }
					}
					UPC_sub_enthusiasm_medium_effect = yes
					UPC_REG_leaves_governing_coalition_effect = yes
				}
				else = {
					if = {
						limit = { has_country_flag = UPC_REG_coalition_progress_flag }
						clr_country_flag = UPC_REG_coalition_progress_flag
					}
					UPC_add_enthusiasm_medium_effect = yes
				}
			}
			#YCP
			if = {
				limit = { has_country_flag = UPC_YCP_in_governing_coalition_flag }
				custom_effect_tooltip = tooltip_white_line
				custom_effect_tooltip = {
					localization_key = UPC_party_coalition_year_effect_tt
					PARTY = UPC_YCP_party
				}
				if = {
					limit = {
						check_variable = { global.UPC_YCP_promises_var > 0 }
						NOT = { has_country_flag = UPC_YCP_coalition_progress_flag }
					}
					UPC_sub_enthusiasm_medium_effect = yes
					UPC_YCP_leaves_governing_coalition_effect = yes
				}
				else = {
					if = {
						limit = { has_country_flag = UPC_YCP_coalition_progress_flag }
						clr_country_flag = UPC_YCP_coalition_progress_flag
					}
					UPC_add_enthusiasm_medium_effect = yes
				}
			}

			#Next check, if you lack a governing majority, will have problems.
			if = {
				limit = { NOT = { UPC_has_governing_majority_trigger = yes } }
				UPC_sub_enthusiasm_mega_effect = yes
				UPC_reset_majority_government_effect = yes
			}

			#NOTE: This time counts up - starting with 1 and going down to 4
			#Now add to the month counter variable
			if = {
				limit = { check_variable = { UPC.term_year_timer < 4 } }
				#Keep repeating this for 4 years
				activate_mission = UPC_annual_coalition_expectations_timer
			}
			add_to_variable = { UPC.term_year_timer = 1 }
		}
		cancel_effect = {
			log = "[GetLogRoot]: Decision cancel UPC_annual_coalition_expectations_timer"
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_coalition_with_the_kmt_decision"></a>
## Coalition with the §RKuomintang§! — `UPC_coalition_with_the_KMT_decision`

`common/decisions/UPC decisions (Federalist China).txt:960–986` · category `UPC_elections_decision_category`

**`UPC_coalition_with_the_KMT_decision`** (03 Federalist China l_english.yml:793)

Coalition with the §RKuomintang§!

**`UPC_coalition_with_the_KMT_decision_desc`** (03 Federalist China l_english.yml:794)

The Kuomintang, also known as the Chinese Nationalist Party, is a revolutionary vanguardist party founded by the late Sun Yat-sen. It's core ideology is built around Dr. Sun's Three Principles of the People, his Three Stage Revolution, and his National Reconstruction Plan. The failure of their revolution has brought certain factions of their party to the bargaining table, but make no mistake - even the "moderates" of this movement at the very fringe of Chinese politics.

**Incoming references (0)**


**Outgoing indexed references:** [UPC_KMT_joins_governing_coalition_effect](UPC_effects.md#upc_kmt_joins_governing_coalition_effect), [UPC_is_potential_UPC_tag_trigger](UPC_triggers.md#upc_is_potential_upc_tag_trigger)

**Original script (complete definition)**

```text
UPC_coalition_with_the_KMT_decision = {
		allowed = {
			UPC_is_potential_UPC_tag_trigger = yes
		}
		visible = {
			has_country_flag = UPC_coalition_mechanic_unlock_flag
			NOT = {
				has_country_flag = UPC_election_ban_KMT_flag
				has_country_flag = UPC_KMT_in_governing_coalition_flag
				has_country_flag = UPC_has_a_majority_government_flag
			}
		}
		available = {

		}
		icon = GFX_decision_generic_agreement
		priority = 50
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 0
		cost = global.UPC_coalition_cost_var
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_coalition_with_the_KMT_decision"
			UPC_KMT_joins_governing_coalition_effect = yes
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_coalition_with_the_cdl_decision"></a>
## Form a [UPC_GetGRAPartyName_nosub]-[UPC_GetCDLPartyName_nosub] Grand Coalition — `UPC_coalition_with_the_CDL_decision`

`common/decisions/UPC decisions (Federalist China).txt:987–1013` · category `UPC_elections_decision_category`

**`UPC_coalition_with_the_CDL_decision`** (03 Federalist China l_english.yml:796)

Form a [UPC_GetGRAPartyName_nosub]-[UPC_GetCDLPartyName_nosub] Grand Coalition

**`UPC_coalition_with_the_CDL_decision_desc`** (03 Federalist China l_english.yml:797)

The China Democratic League is the successor of the older United National Construction League and Federation of Chinese Democratic Parties, a mostly centre-left alliance of generally progressive liberal and intellectual dominated parties. The CDL claims to be one party on its own right, but remains in practice multiple smaller parties operating as one electoral bloc. A grand coalition between the GRA and CDL would probably be the natural choice.

**Incoming references (0)**


**Outgoing indexed references:** [UPC_CDL_joins_governing_coalition_effect](UPC_effects.md#upc_cdl_joins_governing_coalition_effect), [UPC_incumbent_is_CDL_trigger](UPC_triggers.md#upc_incumbent_is_cdl_trigger), [UPC_is_potential_UPC_tag_trigger](UPC_triggers.md#upc_is_potential_upc_tag_trigger)

**Original script (complete definition)**

```text
UPC_coalition_with_the_CDL_decision = {
		allowed = {
			UPC_is_potential_UPC_tag_trigger = yes
		}
		visible = {
			has_country_flag = UPC_coalition_mechanic_unlock_flag
			NOT = {
				has_country_flag = UPC_CDL_in_governing_coalition_flag
				UPC_incumbent_is_CDL_trigger = yes
				has_country_flag = UPC_has_a_majority_government_flag
			}
		}
		available = {

		}
		icon = GFX_decision_generic_agreement
		priority = 50
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 0
		cost = global.UPC_coalition_cost_var
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_coalition_with_the_CDL_decision"
			UPC_CDL_joins_governing_coalition_effect = yes
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_coalition_with_the_gra_decision"></a>
## Form a [UPC_GetCDLPartyName_nosub]-[UPC_GetGRAPartyName_nosub] Grand Coalition — `UPC_coalition_with_the_GRA_decision`

`common/decisions/UPC decisions (Federalist China).txt:1014–1040` · category `UPC_elections_decision_category`

**`UPC_coalition_with_the_GRA_decision`** (03 Federalist China l_english.yml:799)

Form a [UPC_GetCDLPartyName_nosub]-[UPC_GetGRAPartyName_nosub] Grand Coalition

**`UPC_coalition_with_the_GRA_decision_desc`** (03 Federalist China l_english.yml:800)

The Grand Republican League was founded as an alliance between Chen Jiongming and Duan Qirui while in exile, however it has since evolved into a larger coalition of generally liberal and conservative Federalists around the country. The GRA is often tied to establishment institutions, whether it be warlord Governors or provincial assemblies particularly in the South and also Hongmen groups among the diaspora. A grand coalition between the GRA and CDL would probably be the natural choice.

**Incoming references (0)**


**Outgoing indexed references:** [UPC_GRA_joins_governing_coalition_effect](UPC_effects.md#upc_gra_joins_governing_coalition_effect), [UPC_incumbent_is_GRA_trigger](UPC_triggers.md#upc_incumbent_is_gra_trigger), [UPC_is_potential_UPC_tag_trigger](UPC_triggers.md#upc_is_potential_upc_tag_trigger)

**Original script (complete definition)**

```text
UPC_coalition_with_the_GRA_decision = {
		allowed = {
			UPC_is_potential_UPC_tag_trigger = yes
		}
		visible = {
			has_country_flag = UPC_coalition_mechanic_unlock_flag
			NOT = {
				has_country_flag = UPC_GRA_in_governing_coalition_flag
				UPC_incumbent_is_GRA_trigger = yes
				has_country_flag = UPC_has_a_majority_government_flag
			}
		}
		available = {

		}
		icon = GFX_decision_generic_agreement
		priority = 50
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 0
		cost = global.UPC_coalition_cost_var
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_coalition_with_the_GRA_decision"
			UPC_GRA_joins_governing_coalition_effect = yes
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_coalition_with_the_rep_decision"></a>
## Herd the [UPC_GetREPPartyName] — `UPC_coalition_with_the_REP_decision`

`common/decisions/UPC decisions (Federalist China).txt:1041–1066` · category `UPC_elections_decision_category`

**`UPC_coalition_with_the_REP_decision`** (03 Federalist China l_english.yml:802)

Herd the [UPC_GetREPPartyName]

**`UPC_coalition_with_the_REP_decision_desc`** (03 Federalist China l_english.yml:803)

The traditional Beiyang System included many Independents, who often prided themselves on their free spirit. That has not prevented them from assembling into clubs of their own or even forming small parties, though many are reluctant to abandon their political autonomy. Times are changing however, and the days of informal associations dominating politics have been coming to a close for some time. Most of these independents have already vowed to work with whatever government is formed (GRA or CDL), and we can easily coax the rest into voting with us.

**Incoming references (0)**


**Outgoing indexed references:** [UPC_REP_joins_governing_coalition_effect](UPC_effects.md#upc_rep_joins_governing_coalition_effect), [UPC_is_potential_UPC_tag_trigger](UPC_triggers.md#upc_is_potential_upc_tag_trigger)

**Original script (complete definition)**

```text
UPC_coalition_with_the_REP_decision = {
		allowed = {
			UPC_is_potential_UPC_tag_trigger = yes
		}
		visible = {
			has_country_flag = UPC_coalition_mechanic_unlock_flag
			NOT = {
				has_country_flag = UPC_REP_in_governing_coalition_flag
				has_country_flag = UPC_has_a_majority_government_flag
			}
		}
		available = {

		}
		icon = GFX_decision_generic_agreement
		priority = 50
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 0
		cost = global.UPC_coalition_cost_var
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_coalition_with_the_REP_decision"
			UPC_REP_joins_governing_coalition_effect = yes
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_coalition_with_the_dcp_decision"></a>
## Coalition with the [UPC_GetDCPPartyName_long] — `UPC_coalition_with_the_DCP_decision`

`common/decisions/UPC decisions (Federalist China).txt:1067–1092` · category `UPC_elections_decision_category`

**`UPC_coalition_with_the_DCP_decision`** (03 Federalist China l_english.yml:805)

Coalition with the [UPC_GetDCPPartyName_long]

**`UPC_coalition_with_the_DCP_decision_desc`** (03 Federalist China l_english.yml:806)

The [UPC_GetDCPPartyName_nocolour_long] is the largest descendant of Liang Qichao's Reformist movement. If Sun was the father of the Guangzhou government, Liang in many ways was the founding father of the Beiyang Republic, with his ideas continuing to influence people across the political spectrum. His Constitutionalists are particularly concerned with the creation and enforcement of their namesake cause, at times placing it above democracy itself. A generally more conservative party (and arguably China's oldest surviving one), it has a particular fondness for the rural village.

**Incoming references (0)**


**Outgoing indexed references:** [UPC_DCP_joins_governing_coalition_effect](UPC_effects.md#upc_dcp_joins_governing_coalition_effect), [UPC_is_potential_UPC_tag_trigger](UPC_triggers.md#upc_is_potential_upc_tag_trigger)

**Original script (complete definition)**

```text
UPC_coalition_with_the_DCP_decision = {
		allowed = {
			UPC_is_potential_UPC_tag_trigger = yes
		}
		visible = {
			has_country_flag = UPC_coalition_mechanic_unlock_flag
			NOT = {
				has_country_flag = UPC_DCP_in_governing_coalition_flag
				has_country_flag = UPC_has_a_majority_government_flag
			}
		}
		available = {

		}
		icon = GFX_decision_generic_agreement
		priority = 50
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 0
		cost = global.UPC_coalition_cost_var
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_coalition_with_the_DCP_decision"
			UPC_DCP_joins_governing_coalition_effect = yes
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_coalition_with_the_sta_decision"></a>
## Coalition with the §g[UPC_GetSTAPartyName_long]§! — `UPC_coalition_with_the_STA_decision`

`common/decisions/UPC decisions (Federalist China).txt:1093–1118` · category `UPC_elections_decision_category`

**`UPC_coalition_with_the_STA_decision`** (03 Federalist China l_english.yml:808)

Coalition with the §g[UPC_GetSTAPartyName_long]§!

**`UPC_coalition_with_the_STA_decision_desc`** (03 Federalist China l_english.yml:809)

The Army and Bureaucracy are the two mighty arms of the Central Government and sometimes manifest as a political force of their own. Though the Federalist movement has sought to neuter Central Government tyranny, they never fully could stop this centralism from emerging from their own government on their way to national reunification. Some leaders are naturally ingrained with these forces, others will need to beg and plead with them. All of them will have to be wary when dealing with them, lest the government rule the President rather than the other way around.

**Incoming references (0)**


**Outgoing indexed references:** [UPC_STA_joins_governing_coalition_effect](UPC_effects.md#upc_sta_joins_governing_coalition_effect), [UPC_is_potential_UPC_tag_trigger](UPC_triggers.md#upc_is_potential_upc_tag_trigger)

**Original script (complete definition)**

```text
UPC_coalition_with_the_STA_decision = {
		allowed = {
			UPC_is_potential_UPC_tag_trigger = yes
		}
		visible = {
			has_country_flag = UPC_coalition_mechanic_unlock_flag
			NOT = {
				has_country_flag = UPC_STA_in_governing_coalition_flag
				has_country_flag = UPC_has_a_majority_government_flag
			}
		}
		available = {

		}
		icon = GFX_decision_generic_agreement
		priority = 50
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 0
		cost = global.UPC_coalition_cost_var
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_coalition_with_the_STA_decision"
			UPC_STA_joins_governing_coalition_effect = yes
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_coalition_with_the_reg_decision"></a>
## Deals with the §PIndependent Regionalists§! — `UPC_coalition_with_the_REG_decision`

`common/decisions/UPC decisions (Federalist China).txt:1119–1145` · category `UPC_elections_decision_category`

**`UPC_coalition_with_the_REG_decision`** (03 Federalist China l_english.yml:811)

Deals with the §PIndependent Regionalists§!

**`UPC_coalition_with_the_REG_decision_desc`** (03 Federalist China l_english.yml:812)

Though the Warlord Era is coming to a close, the warlords themselves have proven smart enough to adapt rather than die out. Exploiting new opportunities and leveraging their influence over local politics, these men continue to find ways to remain relevant. Some are former members of the great warlord cliques like the Zhili, Fengtian, and Anhui, while others are the clients of local political machines if not strongmen themselves. It would be a mistake to assume they are all ignorant and hated local tyrants however. Many of them have a populist flair and well educated, and some have even founded small parties of their own to cater to local interests. While some do have ideologies of their own, most will gravitate towards our centre of power.

**Incoming references (0)**


**Outgoing indexed references:** [UPC_REG_joins_governing_coalition_effect](UPC_effects.md#upc_reg_joins_governing_coalition_effect), [UPC_is_potential_UPC_tag_trigger](UPC_triggers.md#upc_is_potential_upc_tag_trigger)

**Original script (complete definition)**

```text
UPC_coalition_with_the_REG_decision = {
		allowed = {
			UPC_is_potential_UPC_tag_trigger = yes
		}
		visible = {
			has_country_flag = UPC_coalition_mechanic_unlock_flag
			NOT = {
				has_country_flag = UPC_election_ban_REG_flag
				has_country_flag = UPC_REG_in_governing_coalition_flag
				has_country_flag = UPC_has_a_majority_government_flag
			}
		}
		available = {

		}
		icon = GFX_decision_generic_agreement
		priority = 50
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 0
		cost = global.UPC_coalition_cost_var
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_coalition_with_the_REG_decision"
			UPC_REG_joins_governing_coalition_effect = yes
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_coalition_with_the_ycp_decision"></a>
## Coalition with the §nYoung China Party§! — `UPC_coalition_with_the_YCP_decision`

`common/decisions/UPC decisions (Federalist China).txt:1146–1172` · category `UPC_elections_decision_category`

**`UPC_coalition_with_the_YCP_decision`** (03 Federalist China l_english.yml:814)

Coalition with the §nYoung China Party§!

**`UPC_coalition_with_the_YCP_decision_desc`** (03 Federalist China l_english.yml:815)

The Young China Party was founded by Chinese students studying abroad. Inspired by the Young Turks and the teachings of Liang Qichao, they have morphed into an ultra-nationalistic, militaristic organisation that tended to graft onto existing warlord structures - offering them an easy, submissive ideological programme that could be used to inspire the masses. Despite this, their actual membership tend to be students, intellectuals, and businessmen - and they have a moderate side to them willing to work with the Federalist movement. Still, a coalition with them may be a dangerous prospect for the future of our young democracy.

**Incoming references (0)**


**Outgoing indexed references:** [UPC_YCP_joins_governing_coalition_effect](UPC_effects.md#upc_ycp_joins_governing_coalition_effect), [UPC_is_potential_UPC_tag_trigger](UPC_triggers.md#upc_is_potential_upc_tag_trigger)

**Original script (complete definition)**

```text
UPC_coalition_with_the_YCP_decision = {
		allowed = {
			UPC_is_potential_UPC_tag_trigger = yes
		}
		visible = {
			has_country_flag = UPC_coalition_mechanic_unlock_flag
			NOT = {
				has_country_flag = UPC_election_ban_YCP_flag
				has_country_flag = UPC_YCP_in_governing_coalition_flag
				has_country_flag = UPC_has_a_majority_government_flag
			}
		}
		available = {

		}
		icon = GFX_decision_generic_agreement
		priority = 50
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 0
		cost = global.UPC_coalition_cost_var
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_coalition_with_the_YCP_decision"
			UPC_YCP_joins_governing_coalition_effect = yes
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_appease_the_kmt_repeatable_decision"></a>
## Appease the §RKuomintang§! — `UPC_appease_the_KMT_repeatable_decision`

`common/decisions/UPC decisions (Federalist China).txt:1173–1196` · category `UPC_elections_decision_category`

**`UPC_appease_the_KMT_repeatable_decision`** (03 Federalist China l_english.yml:817)

Appease the §RKuomintang§!

**`UPC_appease_the_KMT_repeatable_decision_desc`** (03 Federalist China l_english.yml:818)

With the Kuomintang's main political agenda having been exhausted by years of participation in coalition governments, they have become a fixture in our Republic. Their platform is now baked into the very foundation of Federal Chinese politics, and continuing to appease them will require a mixture of patronage jobs for their senior leaders, funding for various local programs they propose, and support for their rhetoric nation-wide.

**Incoming references (1)**

- [UPC_KMT_coalition_focus_final](UPC_focuss.md#upc_kmt_coalition_focus_final) · `common/national_focus/UPC focus (Federalist China).txt:2782` — `activate_targeted_decision = { target = ROOT decision = UPC_appease_the_KMT_repeatable_decision }`

**Outgoing indexed references:** [UPC_KMT_fulfill_coalition_promises_effect](UPC_effects.md#upc_kmt_fulfill_coalition_promises_effect), [UPC_KMT_large_effect](UPC_effects.md#upc_kmt_large_effect)

**Original script (complete definition)**

```text
UPC_appease_the_KMT_repeatable_decision = {
		allowed = {
			always = no #Activated by Effect
		}
		visible = {
			has_country_flag = UPC_KMT_in_governing_coalition_flag
			has_country_flag = UPC_has_a_majority_government_flag
		}
		available = {

		}
		icon = GFX_decision_generic_agreement
		priority = 50
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 0
		cost = 50 #Pricey but cheaper than a 70 day focus
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_appease_the_KMT_repeatable_decision"
			UPC_KMT_large_effect = yes
			UPC_KMT_fulfill_coalition_promises_effect = yes
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_appease_the_cdl_repeatable_decision"></a>
## Appease the [UPC_GetCDLPartyName_nosub] — `UPC_appease_the_CDL_repeatable_decision`

`common/decisions/UPC decisions (Federalist China).txt:1197–1220` · category `UPC_elections_decision_category`

**`UPC_appease_the_CDL_repeatable_decision`** (03 Federalist China l_english.yml:820)

Appease the [UPC_GetCDLPartyName_nosub]

**`UPC_appease_the_CDL_repeatable_decision_desc`** (03 Federalist China l_english.yml:821)

With the China Democratic League's main political agenda having been exhausted by years of participation in coalition governments, they have become a fixture in our Republic. Their platform is now baked into the very foundation of Federal Chinese politics, and continuing to appease them will require a mixture of patronage jobs for their senior leaders, funding for various local programs they propose, and support for their rhetoric nation-wide.

**Incoming references (1)**

- [UPC_CDL_coalition_focus_final](UPC_focuss.md#upc_cdl_coalition_focus_final) · `common/national_focus/UPC focus (Federalist China).txt:3233` — `activate_targeted_decision = { target = ROOT decision = UPC_appease_the_CDL_repeatable_decision }`

**Outgoing indexed references:** [UPC_CDL_fulfill_coalition_promises_effect](UPC_effects.md#upc_cdl_fulfill_coalition_promises_effect), [UPC_CDL_large_effect](UPC_effects.md#upc_cdl_large_effect)

**Original script (complete definition)**

```text
UPC_appease_the_CDL_repeatable_decision = {
		allowed = {
			always = no #Activated by Effect
		}
		visible = {
			has_country_flag = UPC_CDL_in_governing_coalition_flag
			has_country_flag = UPC_has_a_majority_government_flag
		}
		available = {

		}
		icon = GFX_decision_generic_agreement
		priority = 50
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 0
		cost = 50 #Pricey but cheaper than a 70 day focus
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_appease_the_CDL_repeatable_decision"
			UPC_CDL_large_effect = yes
			UPC_CDL_fulfill_coalition_promises_effect = yes
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_appease_the_gra_repeatable_decision"></a>
## Appease the [UPC_GetGRAPartyName_nosub] — `UPC_appease_the_GRA_repeatable_decision`

`common/decisions/UPC decisions (Federalist China).txt:1221–1244` · category `UPC_elections_decision_category`

**`UPC_appease_the_GRA_repeatable_decision`** (03 Federalist China l_english.yml:823)

Appease the [UPC_GetGRAPartyName_nosub]

**`UPC_appease_the_GRA_repeatable_decision_desc`** (03 Federalist China l_english.yml:824)

With the Grand Republican League's main political agenda having been exhausted by years of participation in coalition governments, they have become a fixture in our Republic. Their platform is now baked into the very foundation of Federal Chinese politics, and continuing to appease them will require a mixture of patronage jobs for their senior leaders, funding for various local programs they propose, and support for their rhetoric nation-wide.

**Incoming references (1)**

- [UPC_GRA_coalition_focus_final](UPC_focuss.md#upc_gra_coalition_focus_final) · `common/national_focus/UPC focus (Federalist China).txt:3684` — `activate_targeted_decision = { target = ROOT decision = UPC_appease_the_GRA_repeatable_decision }`

**Outgoing indexed references:** [UPC_GRA_fulfill_coalition_promises_effect](UPC_effects.md#upc_gra_fulfill_coalition_promises_effect), [UPC_GRA_large_effect](UPC_effects.md#upc_gra_large_effect)

**Original script (complete definition)**

```text
UPC_appease_the_GRA_repeatable_decision = {
		allowed = {
			always = no #Activated by Effect
		}
		visible = {
			has_country_flag = UPC_GRA_in_governing_coalition_flag
			has_country_flag = UPC_has_a_majority_government_flag
		}
		available = {

		}
		icon = GFX_decision_generic_agreement
		priority = 50
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 0
		cost = 50 #Pricey but cheaper than a 70 day focus
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_appease_the_GRA_repeatable_decision"
			UPC_GRA_large_effect = yes
			UPC_GRA_fulfill_coalition_promises_effect = yes
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_appease_the_rep_repeatable_decision"></a>
## Appease the [UPC_GetREPPartyName] — `UPC_appease_the_REP_repeatable_decision`

`common/decisions/UPC decisions (Federalist China).txt:1245–1268` · category `UPC_elections_decision_category`

**`UPC_appease_the_REP_repeatable_decision`** (03 Federalist China l_english.yml:826)

Appease the [UPC_GetREPPartyName]

**`UPC_appease_the_REP_repeatable_decision_desc`** (03 Federalist China l_english.yml:827)

With the Independent Republicans's main political agenda having been exhausted by years of participation in coalition governments, they have become a fixture in our Republic. Their platform is now baked into the very foundation of Federal Chinese politics, and continuing to appease them will require a mixture of patronage jobs for their senior leaders, funding for various local programs they propose, and support for their rhetoric nation-wide.

**Incoming references (1)**

- [UPC_REP_coalition_focus_final](UPC_focuss.md#upc_rep_coalition_focus_final) · `common/national_focus/UPC focus (Federalist China).txt:4110` — `activate_targeted_decision = { target = ROOT decision = UPC_appease_the_REP_repeatable_decision }`

**Outgoing indexed references:** [UPC_REP_fulfill_coalition_promises_effect](UPC_effects.md#upc_rep_fulfill_coalition_promises_effect), [UPC_REP_large_effect](UPC_effects.md#upc_rep_large_effect)

**Original script (complete definition)**

```text
UPC_appease_the_REP_repeatable_decision = {
		allowed = {
			always = no #Activated by Effect
		}
		visible = {
			has_country_flag = UPC_REP_in_governing_coalition_flag
			has_country_flag = UPC_has_a_majority_government_flag
		}
		available = {

		}
		icon = GFX_decision_generic_agreement
		priority = 50
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 0
		cost = 50 #Pricey but cheaper than a 70 day focus
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_appease_the_REP_repeatable_decision"
			UPC_REP_large_effect = yes
			UPC_REP_fulfill_coalition_promises_effect = yes
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_appease_the_dcp_repeatable_decision"></a>
## Appease the [UPC_GetDCPPartyName_long] — `UPC_appease_the_DCP_repeatable_decision`

`common/decisions/UPC decisions (Federalist China).txt:1269–1292` · category `UPC_elections_decision_category`

**`UPC_appease_the_DCP_repeatable_decision`** (03 Federalist China l_english.yml:829)

Appease the [UPC_GetDCPPartyName_long]

**`UPC_appease_the_DCP_repeatable_decision_desc`** (03 Federalist China l_english.yml:830)

With the [UPC_GetDCPPartyName_nocolour_long]'s main political agenda having been exhausted by years of participation in coalition governments, they have become a fixture in our Republic. Their platform is now baked into the very foundation of Federal Chinese politics, and continuing to appease them will require a mixture of patronage jobs for their senior leaders, funding for various local programs they propose, and support for their rhetoric nation-wide.

**Incoming references (1)**

- [UPC_DCP_coalition_focus_final](UPC_focuss.md#upc_dcp_coalition_focus_final) · `common/national_focus/UPC focus (Federalist China).txt:4573` — `activate_targeted_decision = { target = ROOT decision = UPC_appease_the_DCP_repeatable_decision }`

**Outgoing indexed references:** [UPC_DCP_fulfill_coalition_promises_effect](UPC_effects.md#upc_dcp_fulfill_coalition_promises_effect), [UPC_DCP_large_effect](UPC_effects.md#upc_dcp_large_effect)

**Original script (complete definition)**

```text
UPC_appease_the_DCP_repeatable_decision = {
		allowed = {
			always = no #Activated by Effect
		}
		visible = {
			has_country_flag = UPC_DCP_in_governing_coalition_flag
			has_country_flag = UPC_has_a_majority_government_flag
		}
		available = {

		}
		icon = GFX_decision_generic_agreement
		priority = 50
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 0
		cost = 50 #Pricey but cheaper than a 70 day focus
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_appease_the_DCP_repeatable_decision"
			UPC_DCP_large_effect = yes
			UPC_DCP_fulfill_coalition_promises_effect = yes
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_appease_the_sta_repeatable_decision"></a>
## Appease the §g[UPC_GetSTAPartyName_long]§! — `UPC_appease_the_STA_repeatable_decision`

`common/decisions/UPC decisions (Federalist China).txt:1293–1316` · category `UPC_elections_decision_category`

**`UPC_appease_the_STA_repeatable_decision`** (03 Federalist China l_english.yml:832)

Appease the §g[UPC_GetSTAPartyName_long]§!

**`UPC_appease_the_STA_repeatable_decision_desc`** (03 Federalist China l_english.yml:833)

With the [UPC_GetSTAPartyName_long]'s main political agenda having been exhausted by years of participation in coalition governments, they have become a fixture in our Republic. Their platform is now baked into the very foundation of Federal Chinese politics, and continuing to appease them will require a mixture of patronage jobs for their senior leaders, funding for various local programs they propose, and support for their rhetoric nation-wide.

**Incoming references (1)**

- [UPC_STA_coalition_focus_final](UPC_focuss.md#upc_sta_coalition_focus_final) · `common/national_focus/UPC focus (Federalist China).txt:5042` — `activate_targeted_decision = { target = ROOT decision = UPC_appease_the_STA_repeatable_decision }`

**Outgoing indexed references:** [UPC_STA_fulfill_coalition_promises_effect](UPC_effects.md#upc_sta_fulfill_coalition_promises_effect), [UPC_STA_large_effect](UPC_effects.md#upc_sta_large_effect)

**Original script (complete definition)**

```text
UPC_appease_the_STA_repeatable_decision = {
		allowed = {
			always = no #Activated by Effect
		}
		visible = {
			has_country_flag = UPC_STA_in_governing_coalition_flag
			has_country_flag = UPC_has_a_majority_government_flag
		}
		available = {

		}
		icon = GFX_decision_generic_agreement
		priority = 50
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 0
		cost = 50 #Pricey but cheaper than a 70 day focus
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_appease_the_STA_repeatable_decision"
			UPC_STA_large_effect = yes
			UPC_STA_fulfill_coalition_promises_effect = yes
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_appease_the_reg_repeatable_decision"></a>
## Appease the §PIndependent Regionalists§! — `UPC_appease_the_REG_repeatable_decision`

`common/decisions/UPC decisions (Federalist China).txt:1317–1340` · category `UPC_elections_decision_category`

**`UPC_appease_the_REG_repeatable_decision`** (03 Federalist China l_english.yml:835)

Appease the §PIndependent Regionalists§!

**`UPC_appease_the_REG_repeatable_decision_desc`** (03 Federalist China l_english.yml:836)

With the Independent Regionalists's main political agenda having been exhausted by years of participation in coalition governments, they have become a fixture in our Republic. Their platform is now baked into the very foundation of Federal Chinese politics, and continuing to appease them will require a mixture of patronage jobs for their senior leaders, funding for various local programs they propose, and support for their rhetoric nation-wide.

**Incoming references (1)**

- [UPC_REG_coalition_focus_final](UPC_focuss.md#upc_reg_coalition_focus_final) · `common/national_focus/UPC focus (Federalist China).txt:5484` — `activate_targeted_decision = { target = ROOT decision = UPC_appease_the_REG_repeatable_decision }`

**Outgoing indexed references:** [UPC_REG_fulfill_coalition_promises_effect](UPC_effects.md#upc_reg_fulfill_coalition_promises_effect), [UPC_REG_large_effect](UPC_effects.md#upc_reg_large_effect)

**Original script (complete definition)**

```text
UPC_appease_the_REG_repeatable_decision = {
		allowed = {
			always = no #Activated by Effect
		}
		visible = {
			has_country_flag = UPC_REG_in_governing_coalition_flag
			has_country_flag = UPC_has_a_majority_government_flag
		}
		available = {

		}
		icon = GFX_decision_generic_agreement
		priority = 50
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 0
		cost = 50 #Pricey but cheaper than a 70 day focus
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_appease_the_REG_repeatable_decision"
			UPC_REG_large_effect = yes
			UPC_REG_fulfill_coalition_promises_effect = yes
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_appease_the_ycp_repeatable_decision"></a>
## Appease the §nYoung China Party§! — `UPC_appease_the_YCP_repeatable_decision`

`common/decisions/UPC decisions (Federalist China).txt:1341–1364` · category `UPC_elections_decision_category`

**`UPC_appease_the_YCP_repeatable_decision`** (03 Federalist China l_english.yml:838)

Appease the §nYoung China Party§!

**`UPC_appease_the_YCP_repeatable_decision_desc`** (03 Federalist China l_english.yml:839)

With the Young China Party's main political agenda having been exhausted by years of participation in coalition governments, they have become a fixture in our Republic. Their platform is now baked into the very foundation of Federal Chinese politics, and continuing to appease them will require a mixture of patronage jobs for their senior leaders, funding for various local programs they propose, and support for their rhetoric nation-wide.

**Incoming references (1)**

- [UPC_YCP_coalition_focus_final](UPC_focuss.md#upc_ycp_coalition_focus_final) · `common/national_focus/UPC focus (Federalist China).txt:5934` — `activate_targeted_decision = { target = ROOT decision = UPC_appease_the_YCP_repeatable_decision }`

**Outgoing indexed references:** [UPC_YCP_fulfill_coalition_promises_effect](UPC_effects.md#upc_ycp_fulfill_coalition_promises_effect), [UPC_YCP_large_effect](UPC_effects.md#upc_ycp_large_effect)

**Original script (complete definition)**

```text
UPC_appease_the_YCP_repeatable_decision = {
		allowed = {
			always = no #Activated by Effect
		}
		visible = {
			has_country_flag = UPC_YCP_in_governing_coalition_flag
			has_country_flag = UPC_has_a_majority_government_flag
		}
		available = {

		}
		icon = GFX_decision_generic_agreement
		priority = 50
		ai_will_do = { base = 0 }
		fire_only_once = no
		days_re_enable = 0
		cost = 50 #Pricey but cheaper than a 70 day focus
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_appease_the_YCP_repeatable_decision"
			UPC_YCP_large_effect = yes
			UPC_YCP_fulfill_coalition_promises_effect = yes
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_building_the_unifying_army_mission"></a>
## Building the Unifying Army — `UPC_building_the_unifying_army_mission`

`common/decisions/UPC decisions (Federalist China).txt:1368–1386` · category `UPC_road_to_unification_decision_category`

**`UPC_building_the_unifying_army_mission`** (03 Federalist China l_english.yml:481)

Building the Unifying Army

**`UPC_building_the_unifying_army_mission_desc`** (03 Federalist China l_english.yml:482)

National unification can only be brought forward by cold steel, steady bayonets, and sheer tenacity. To muster such an army is a herculean task, and no mere conscript will be able to fight against the Central Army's finest, or even the Japanese war machine on the horizon. However, should [ROOT.GetLeader] be able to procure a sizeable enough force, the people and government alike will feel assured that their path is the righteous one, vindicated by history. Should the nation be united by subjugation or negotiation, a large army is imperative both for defensive posturing and the path of war.

**Incoming references (1)**

- [UPC_the_road_to_unification](UPC_focuss.md#upc_the_road_to_unification) · `common/national_focus/UPC focus (Federalist China).txt:102` — `activate_mission = UPC_building_the_unifying_army_mission`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_building_the_unifying_army_mission = { #Timer to amass 250,000 troops
		allowed = { always = no }
		available = {
			ROOT = { has_army_manpower = { size > 249999 } }
		}
		fire_only_once = yes
		icon = GFX_decision_eng_blackshirt_march
		is_good = yes
		priority = 60
		days_mission_timeout = 360
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_building_the_unifying_army_mission"
			add_war_support = 0.15
		}
		timeout_effect = {
			log = "[GetLogRoot]: Decision timeout UPC_building_the_unifying_army_mission"
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_the_march_of_war_mission"></a>
## The March to War — `UPC_the_march_of_war_mission`

`common/decisions/UPC decisions (Federalist China).txt:1388–1406` · category `UPC_road_to_unification_decision_category`

**`UPC_the_march_of_war_mission`** (03 Federalist China l_english.yml:484)

The March to War

**`UPC_the_march_of_war_mission_desc`** (03 Federalist China l_english.yml:485)

Negotiation has been proven to be an idealist's folly! Consecutive peace talks have led to nowhere, and history has proven that decisive action is the only avenue to enforce drastic change within the nation. It was proven in Xinhai, in the National Protection War, Constitutional Protection Movement, and even in the Northern Expedition - with the Zhili's subsequent unification of the nation. All other pretence of peaceful unification is ultimately a fool's game, and it is necessary to mobilise the national industry onto the warpath, no matter what the cost may extract upon the nation.

**Incoming references (1)**

- [UPC_the_march_to_war](UPC_focuss.md#upc_the_march_to_war) · `common/national_focus/UPC focus (Federalist China).txt:146` — `activate_mission = UPC_the_march_of_war_mission`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_the_march_of_war_mission = { #Timer to amass > 9 mil factories
		allowed = { always = no }
		available = {
			ROOT = { num_of_military_factories > 9 }
		}
		fire_only_once = yes
		icon = GFX_decision_generic_agriculture
		is_good = yes
		priority = 50
		days_mission_timeout = 360
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_the_march_of_war_mission"
			add_war_support = 0.10
		}
		timeout_effect = {
			log = "[GetLogRoot]: Decision timeout UPC_the_march_of_war_mission"
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_exhaust_all_other_options_mission"></a>
## Exhaust All Other Options — `UPC_exhaust_all_other_options_mission`

`common/decisions/UPC decisions (Federalist China).txt:1408–1426` · category `UPC_road_to_unification_decision_category`

**`UPC_exhaust_all_other_options_mission`** (03 Federalist China l_english.yml:487)

Exhaust All Other Options

**`UPC_exhaust_all_other_options_mission_desc`** (03 Federalist China l_english.yml:488)

Whilst we aspire for the virtue of a nation unified through the signing of paper, and careful negotiation of promises and guarantees, there can be no assurance that either side of the table can see the light. If that is the case, the people, administration, and military will surely deliberate that war must be the only way to national unification. If we should find ourselves under siege by Beijing however, then it will become clear that peace was never an option, and people will respond in tide.

**Incoming references (2)**

- [UPC_sabotage_peace_talks](UPC_decisions.md#upc_sabotage_peace_talks) · `common/decisions/UPC decisions (Federalist China).txt:1670` — `mission = UPC_exhaust_all_other_options_mission`
- [UPC_the_path_of_negotiation](UPC_focuss.md#upc_the_path_of_negotiation) · `common/national_focus/UPC focus (Federalist China).txt:260` — `activate_mission = UPC_exhaust_all_other_options_mission`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_exhaust_all_other_options_mission = { #Timer to exist/enter defensive war with Beijing
		allowed = { always = no }
		available = {
			ROOT = { has_defensive_war_with = var:608.owner }
		}
		fire_only_once = yes
		icon = GFX_decision_eng_trade_unions_support
		is_good = yes
		priority = 50
		days_mission_timeout = 365
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_exhaust_all_other_options_mission"
			add_war_support = 0.20
		}
		timeout_effect = {
			log = "[GetLogRoot]: Decision timeout UPC_exhaust_all_other_options_mission"
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_manipulate_the_regionalists"></a>
## Manipulate the Regionalists — `UPC_manipulate_the_regionalists`

`common/decisions/UPC decisions (Federalist China).txt:1428–1466` · category `UPC_road_to_unification_decision_category`

**`UPC_manipulate_the_regionalists`** (03 Federalist China l_english.yml:493)

Manipulate the Regionalists

**`UPC_manipulate_the_regionalists_desc`** (03 Federalist China l_english.yml:494)

Such rowdy upstarts have begun to gain the notion that they can challenge the authority of the Central Government and feasibly get away with it. Ultimately, they should understand that national unification is not a "rice eating southerner's" game to play. Underneath their veneer of stability and unity lies a patchwork network of "supporting" warlords. Either out of fear or their own volition, they have pragmatically aligned with their local authority. However, this perhaps presents itself as a boon. Through bribery, threat, or merely enabling them to their fullest, we can sow discord in the Southern Governments and bring them to heel.

**Incoming references (4)**

- external · `common/on_actions/on_actions_China.txt:2246` — `activate_targeted_decision = { target = NPA decision = UPC_manipulate_the_regionalists }`
- external · `common/on_actions/on_actions_China.txt:2253` — `activate_targeted_decision = { target = UPC decision = UPC_manipulate_the_regionalists }`
- [UPC_enter_negotiations_with_guangzhou](UPC_decisions.md#upc_enter_negotiations_with_guangzhou) · `common/decisions/UPC decisions (Federalist China).txt:2291` — `activate_targeted_decision = { target = FROM decision = UPC_manipulate_the_regionalists }`
- [UPC_the_path_of_negotiation](UPC_focuss.md#upc_the_path_of_negotiation) · `common/national_focus/UPC focus (Federalist China).txt:263` — `activate_targeted_decision = { target = ROOT decision = UPC_manipulate_the_regionalists }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_manipulate_the_regionalists = {
		allowed = { always = no }
		icon = GFX_decision_generic_prepare_civil_war
		ai_will_do = {
			base = 0
			modifier = {
				add = 50
				has_equipment = { infantry_equipment > 20000 }
			}
		}
		visible = {
			if = {
				limit = { original_tag = FNG }
				FROM = {
					is_ally_of_ROOT = yes
					NOT = { is_subject_of = FNG }
				}
			}
		}
		fire_only_once = no
		days_remove = 180
		custom_cost_text = 300_guns
		custom_cost_trigger = {
			NOT = { has_equipment = { infantry_equipment < 300 } }
		}
		complete_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision complete UPC_manipulate_the_regionalists"
			FROM = { add_war_support = -0.05 }
			add_equipment_to_stockpile = {
				type = infantry_equipment
				amount = -300
			}
		}
		remove_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision remove UPC_manipulate_the_regionalists"
			#Mainly just have this so the player can more easily see when they can retake this decision.
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_appeal_to_the_moderates"></a>
## Appeal to the Moderates — `UPC_appeal_to_the_moderates`

`common/decisions/UPC decisions (Federalist China).txt:1468–1499` · category `UPC_road_to_unification_decision_category`

**`UPC_appeal_to_the_moderates`** (03 Federalist China l_english.yml:496)

Appeal to the Moderates

**`UPC_appeal_to_the_moderates_desc`** (03 Federalist China l_english.yml:497)

Various local moderate and conservative intellectuals, gentry, and merchant elite within the south share similar sentiments of general antipathy, or even outright opposition, to the path of war that their governments pursue. Largely due to the mass disruption to trade, finance, and banking, alongside the general disorder enacted upon society, agriculture, and stability of the nation, large masses of interest groups thoroughly oppose a major war. An added reinforcement of such a concept is largely that the financiers, and the ones who ultimately pay the price for war, are said gentry and merchants. Through the careful angling of the possibility of peaceful unification over these groups, it will perhaps result in their loss of faith in the war path.

**Incoming references (4)**

- external · `common/on_actions/on_actions_China.txt:2247` — `activate_targeted_decision = { target = NPA decision = UPC_appeal_to_the_moderates }`
- external · `common/on_actions/on_actions_China.txt:2254` — `activate_targeted_decision = { target = UPC decision = UPC_appeal_to_the_moderates }`
- [UPC_enter_negotiations_with_guangzhou](UPC_decisions.md#upc_enter_negotiations_with_guangzhou) · `common/decisions/UPC decisions (Federalist China).txt:2292` — `activate_targeted_decision = { target = FROM decision = UPC_appeal_to_the_moderates }`
- [UPC_the_path_of_negotiation](UPC_focuss.md#upc_the_path_of_negotiation) · `common/national_focus/UPC focus (Federalist China).txt:264` — `activate_targeted_decision = { target = ROOT decision = UPC_appeal_to_the_moderates }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_appeal_to_the_moderates = {
		allowed = { always = no }
		icon = GFX_decision_generic_political_discourse
		ai_will_do = {
			base = 0
			modifier = {
				add = 50
				has_political_power > 199
			}
		}
		visible = {
			if = {
				limit = { original_tag = FNG }
				FROM = {
					is_ally_of_ROOT = yes
					NOT = { is_subject_of = FNG }
				}
			}
		}
		fire_only_once = no
		days_remove = 180
		cost = 30
		complete_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision complete UPC_appeal_to_the_moderates"
			FROM = { add_war_support = -0.05 }
		}
		remove_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision remove UPC_appeal_to_the_moderates"
			#Mainly just have this so the player can more easily see when they can retake this decision.
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_intimidate_the_defeatists"></a>
## Intimidate the Defeatists — `UPC_intimidate_the_defeatists`

`common/decisions/UPC decisions (Federalist China).txt:1501–1538` · category `UPC_road_to_unification_decision_category`

**`UPC_intimidate_the_defeatists`** (03 Federalist China l_english.yml:499)

Intimidate the Defeatists

**`UPC_intimidate_the_defeatists_desc`** (03 Federalist China l_english.yml:500)

The original Northern Expedition of 1922 resulted in failure, with Sun Yat-sen's ejection from Guangdong. Furthermore, the Northern Expedition of 1925 saw the nigh extinction of his movement, and the scattering of his followers into desolate guerrilla movements championing some sky-high dream of a National Revolution. Layabouts in exile languishing in Moscow and Paris, alongside glorified bandits. That is the fate of all those who pursue a forced unification of the country from the south. It would appear that any display of our own strength would easily press the pessimists within the South to think twice about another Northern Expedition.

**Incoming references (4)**

- external · `common/on_actions/on_actions_China.txt:2248` — `activate_targeted_decision = { target = NPA decision = UPC_intimidate_the_defeatists }`
- external · `common/on_actions/on_actions_China.txt:2255` — `activate_targeted_decision = { target = UPC decision = UPC_intimidate_the_defeatists }`
- [UPC_enter_negotiations_with_guangzhou](UPC_decisions.md#upc_enter_negotiations_with_guangzhou) · `common/decisions/UPC decisions (Federalist China).txt:2293` — `activate_targeted_decision = { target = FROM decision = UPC_intimidate_the_defeatists }`
- [UPC_the_path_of_negotiation](UPC_focuss.md#upc_the_path_of_negotiation) · `common/national_focus/UPC focus (Federalist China).txt:265` — `activate_targeted_decision = { target = ROOT decision = UPC_intimidate_the_defeatists }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_intimidate_the_defeatists = {
		allowed = { always = no }
		icon = GFX_decision_oppression
		ai_will_do = {
			base = 0
			modifier = {
				add = 50
				command_power > 80
			}
		}
		visible = {
			if = {
				limit = { original_tag = FNG }
				FROM = {
					is_ally_of_ROOT = yes
					NOT = { is_subject_of = FNG }
				}
			}
		}
		fire_only_once = no
		days_remove = 180
		custom_cost_text = CP_30
		custom_cost_trigger = {
			NOT = { command_power < 30 }
		}
		complete_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision complete UPC_intimidate_the_defeatists"
			FROM = { add_war_support = -0.05 }
			hidden_effect = {
				add_command_power = -30
			}
		}
		remove_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision remove UPC_intimidate_the_defeatists"
			#Mainly just have this so the player can more easily see when they can retake this decision.
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_build_the_case_for_unification"></a>
## Build the Case for Unification — `UPC_build_the_case_for_unification`

`common/decisions/UPC decisions (Federalist China).txt:1540–1562` · category `UPC_road_to_unification_decision_category`

**`UPC_build_the_case_for_unification`** (03 Federalist China l_english.yml:502)

Build the Case for Unification

**`UPC_build_the_case_for_unification_desc`** (03 Federalist China l_english.yml:503)

Most warlords in the Warlord Era have necessitated the traversal of the careful tightrope of Regionalism and Nationalism. A province ruled by its provincial people, whilst a part of the broader National Chinese whole. Anything else is unpatriotic, and perhaps paramount to secessionism. Nonetheless, a nation of disparate provinces cannot constitute a whole unless it is brought together by some centripetal force. And of course, such a force should be led by [ROOT.GetLeader]. Just as Tang Jiyao, Li Liejun, Liang Qichao, Cai E, and others attempted in the National Protection War. Just as Sun Yat-sen, Tang Jiyao, Lu Rongting, Cen Chunxuan, Li Liejun, and others, again tried in the Constitutional Protection War. We must similarly follow such a path for unification.

**Incoming references (1)**

- [UPC_the_road_to_unification](UPC_focuss.md#upc_the_road_to_unification) · `common/national_focus/UPC focus (Federalist China).txt:103` — `activate_targeted_decision = { target = THIS decision = UPC_build_the_case_for_unification }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_build_the_case_for_unification = {
		allowed = { always = no }
		icon = GFX_decision_chinese_flag
		ai_will_do = {
			base = 0
			modifier = {
				add = 50
				has_political_power > 150
			}
		}
		fire_only_once = no
		days_remove = 180
		cost = 30
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_build_the_case_for_unification"
			add_war_support = 0.03
		}
		remove_effect = {
			log = "[GetLogRoot]: Decision remove UPC_build_the_case_for_unification"
			#Mainly just have this so the player can more easily see when they can retake this decision.
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_strongarm_the_warlords"></a>
## Strongarm the Warlords — `UPC_strongarm_the_warlords`

`common/decisions/UPC decisions (Federalist China).txt:1564–1590` · category `UPC_road_to_unification_decision_category`

**`UPC_strongarm_the_warlords`** (03 Federalist China l_english.yml:505)

Strongarm the Warlords

**`UPC_strongarm_the_warlords_desc`** (03 Federalist China l_english.yml:506)

Every coalition within China has had some element of warlord essence. Such is the nature of the Warlord Era were civilians have consistently been forced into the back seat due to the power of the gun. Nonetheless, being the standard state of affairs does not mean that the warlords flanking our left and right are entirely dedicated to the cause or government. Of course, we can fight fire with fire, and with "cautious" pressure we can force them to stop withholding their forces.

**Incoming references (1)**

- [UPC_the_road_to_unification](UPC_focuss.md#upc_the_road_to_unification) · `common/national_focus/UPC focus (Federalist China).txt:104` — `activate_targeted_decision = { target = THIS decision = UPC_strongarm_the_warlords }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_strongarm_the_warlords = {
		allowed = { always = no }
		icon = GFX_decision_eng_trade_unions_demand
		ai_will_do = {
			base = 0
			modifier = {
				add = 50
				command_power > 80
			}
		}
		fire_only_once = no
		days_remove = 180
		custom_cost_text = CP_30
		custom_cost_trigger = {
			NOT = { command_power < 30 }
		}
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_strongarm_the_warlords"
			add_war_support = 0.03
			hidden_effect = { add_command_power = -30 }
		}
		remove_effect = {
			log = "[GetLogRoot]: Decision remove UPC_strongarm_the_warlords"
			#Mainly just have this so the player can more easily see when they can retake this decision.
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_silence_dissenters"></a>
## Silence Dissenters — `UPC_silence_dissenters`

`common/decisions/UPC decisions (Federalist China).txt:1592–1618` · category `UPC_road_to_unification_decision_category`

**`UPC_silence_dissenters`** (03 Federalist China l_english.yml:508)

Silence Dissenters

**`UPC_silence_dissenters_desc`** (03 Federalist China l_english.yml:509)

There are many within the government and populace that thoroughly opposed pursued by the government. Simply, such a state of affairs shall not do. For the nation cannot be united by pessimists and naysayers who prioritise their own selfish ideals over that of the nation state's whole. Some may decry such action as unnecessary, but in times of drastic change, we cannot sincerely tolerate any form of dissent.

**Incoming references (1)**

- [UPC_the_road_to_unification](UPC_focuss.md#upc_the_road_to_unification) · `common/national_focus/UPC focus (Federalist China).txt:105` — `activate_targeted_decision = { target = THIS decision = UPC_silence_dissenters }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_silence_dissenters = {
		allowed = { always = no }
		icon = GFX_decision_generic_arrest
		ai_will_do = {
			base = 0
			modifier = {
				add = 50
				has_stability > 0.90
			}
		}
		fire_only_once = no
		days_remove = 180
		custom_cost_text = stability3
		custom_cost_trigger = {
			has_stability > 0.03
		}
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_silence_dissenters"
			add_war_support = 0.03
			hidden_effect = { add_stability = -0.03 }
		}
		remove_effect = {
			log = "[GetLogRoot]: Decision remove UPC_silence_dissenters"
			#Mainly just have this so the player can more easily see when they can retake this decision.
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_reassure_the_moderates"></a>
## Reassure the Moderates — `UPC_reassure_the_moderates`

`common/decisions/UPC decisions (Federalist China).txt:1619–1645` · category `UPC_road_to_unification_decision_category`

**`UPC_reassure_the_moderates`** (03 Federalist China l_english.yml:511)

Reassure the Moderates

**`UPC_reassure_the_moderates_desc`** (03 Federalist China l_english.yml:512)

Various members of the gentry, intellectual, and merchant class have voiced their concerns and opposition to embarking upon a potentially costly war for national unification. Understandably, their concerns represent the financial interests of the nation, and any form of warfare would undoubtedly result in a downturn in commerce, alongside higher taxes in order to pay for wartime conditions. Heeding their concerns, we cannot avoid the ultimate clash of war on the horizon. However, we can present a compromise. All sons of gentry, merchants, and other influential members of society shall be sent demobilised and sent home, subsequently being granted amnesty from conscription. Hopefully this will tide them over.

**Incoming references (1)**

- [UPC_the_road_to_unification](UPC_focuss.md#upc_the_road_to_unification) · `common/national_focus/UPC focus (Federalist China).txt:106` — `activate_targeted_decision = { target = THIS decision = UPC_reassure_the_moderates }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_reassure_the_moderates = {
		allowed = { always = no }
		icon = GFX_decision_generic_speech
		ai_will_do = {
			base = 0
			modifier = {
				add = 50
				has_manpower > 50000
			}
		}
		fire_only_once = no
		days_remove = 180
		custom_cost_text = UPC_spend_30000_manpower
		custom_cost_trigger = {
			NOT = { has_manpower < 30000 }
		}
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_reassure_the_moderates"
			add_war_support = 0.03
			hidden_effect = { add_manpower = -30000 }
		}
		remove_effect = {
			log = "[GetLogRoot]: Decision remove UPC_reassure_the_moderates"
			#Mainly just have this so the player can more easily see when they can retake this decision.
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_sabotage_peace_talks"></a>
## Sabotage Peace Talks — `UPC_sabotage_peace_talks`

`common/decisions/UPC decisions (Federalist China).txt:1646–1679` · category `UPC_road_to_unification_decision_category`

**`UPC_sabotage_peace_talks`** (03 Federalist China l_english.yml:514)

Sabotage Peace Talks

**`UPC_sabotage_peace_talks_desc`** (03 Federalist China l_english.yml:515)

It has become evidently clear that the peace talks with the North are mere attempts to stall for time, at least on their part. No longer shall it be a concern of the southern government to negotiate with a disingenuous northern government. We have been fooled before, and perhaps we were fools to believe in their goodwill once again. Under such conditions, perhaps it is possible to push peace talks down the path of unreconcilable negotiations, highlight the north's folly and forcing the issue to be solved on the battlefield.

**Incoming references (1)**

- [UPC_the_road_to_unification](UPC_focuss.md#upc_the_road_to_unification) · `common/national_focus/UPC focus (Federalist China).txt:107` — `activate_targeted_decision = { target = THIS decision = UPC_sabotage_peace_talks }`

**Outgoing indexed references:** [UPC_exhaust_all_other_options_mission](UPC_decisions.md#upc_exhaust_all_other_options_mission), [UPC_sub_enthusiasm_medium_effect](UPC_effects.md#upc_sub_enthusiasm_medium_effect)

**Original script (complete definition)**

```text
UPC_sabotage_peace_talks = {
		allowed = { always = no }
		visible = {
			china_is_aligned_with_federalists = yes
		}
		icon = GFX_decision_generic_break_treaty
		ai_will_do = {
			base = 0
			modifier = {
				add = 50
				check_variable = { global.UPC_democratic_enthusiasm_var > 0.55 }
			}
		}
		fire_only_once = no
		days_remove = 180
		custom_cost_text = UPC_3_enthusiasm_cost
		custom_cost_trigger = {
			check_variable = { global.UPC_democratic_enthusiasm_var > 0.02 }
		}
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_sabotage_peace_talks"
			add_war_support = 0.03
			UPC_sub_enthusiasm_medium_effect = yes
			add_days_mission_timeout = {
				mission = UPC_exhaust_all_other_options_mission
				days = -30
			}
		}
		remove_effect = {
			log = "[GetLogRoot]: Decision remove UPC_sabotage_peace_talks"
			#Mainly just have this so the player can more easily see when they can retake this decision.
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_promise_a_new_era"></a>
## Promise a New Era — `UPC_promise_a_new_era`

`common/decisions/UPC decisions (Federalist China).txt:1680–1718` · category `UPC_road_to_unification_decision_category`

**`UPC_promise_a_new_era`** (03 Federalist China l_english.yml:517)

Promise a New Era

**`UPC_promise_a_new_era_desc`** (03 Federalist China l_english.yml:518)

The people cannot be motivated through vague aspects of "national unification", for what does that mean on the individual level? Does it result in better freedoms, proliferation of a new system, a betterment of their daily lives? For many who have lived through the Warlord Era, various grand men with even grander ambitions have preached the cause of national unification. And once their cards have been laid out, it proved to merely be an abject power grab, or a failed endeavour. Nonetheless, [ROOT.GetLeader] brings real, genuine change. A New Era, a New Republic, one of democracy, one diametrically opposed to the autocratic north.

**Incoming references (1)**

- [UPC_the_road_to_unification](UPC_focuss.md#upc_the_road_to_unification) · `common/national_focus/UPC focus (Federalist China).txt:108` — `activate_targeted_decision = { target = THIS decision = UPC_promise_a_new_era }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_promise_a_new_era = {
		allowed = { always = no }
		visible = {
			NOT = { china_is_aligned_with_federalists = yes }
		}
		icon = GFX_decision_generic_political_address
		ai_will_do = {
			base = 0
			modifier = {
				add = 50
				NOT = { check_variable = { party_popularity@ruling_party < 0.03 } }
			}
		}
		fire_only_once = no
		days_remove = 180
		custom_cost_text = ruling_party_3
		custom_cost_trigger = {
			NOT = { check_variable = { party_popularity@ruling_party < 0.03 } }
		}
		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_promise_a_new_era"
			add_war_support = 0.03
			set_temp_variable = { ideology_change_var = -0.03 }
			change_ruling_party_popularity = yes
			add_popularity = {
				ideology = social_democrat
				popularity = 0.01
			}
			add_popularity = {
				ideology = social_liberal
				popularity = 0.01
			}
		}
		remove_effect = {
			log = "[GetLogRoot]: Decision remove UPC_promise_a_new_era"
			#Mainly just have this so the player can more easily see when they can retake this decision.
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_twin_dragons_united_by_chance"></a>
## Twin Dragons, United By Chance — `UPC_twin_dragons_united_by_chance`

`common/decisions/UPC decisions (Federalist China).txt:1720–1764` · category `UPC_road_to_unification_decision_category`

**`UPC_twin_dragons_united_by_chance`** (03 Federalist China l_english.yml:523)

Twin Dragons, United By Chance

**`UPC_twin_dragons_united_by_chance_desc`** (03 Federalist China l_english.yml:524)

China is no stranger to odd arrangements of chance and even weirder bedfellows, and thus with the current political realities of the nation, an all-too interesting arrangement has reared itself. Tacit allies due to greater difficulties with foreign imperialists, the Dongbei and Southern governments have somewhat come to terms with their differences, and through various conferences and cooperation agreements, have proven to be somewhat capable of putting aside differences for the greater good of the nation. Brought together by circumstance, perhaps it may be possible to further cement this working relationship into something more?

**Incoming references (2)**

- external · `common/on_actions/on_actions_China.txt:2245` — `activate_targeted_decision = { target = NPA decision = UPC_twin_dragons_united_by_chance }`
- external · `common/on_actions/on_actions_China.txt:2252` — `activate_targeted_decision = { target = UPC decision = UPC_twin_dragons_united_by_chance }`

**Outgoing indexed references:** [UPC.twindragonevents.001](UPC_events_twindragonevents.md#upctwindragonevents001)

**Original script (complete definition)**

```text
UPC_twin_dragons_united_by_chance = {
		icon = generic_civil_support
		allowed = { always = no }

		visible = {
			OR = {
				country_exists = UPC
				country_exists = NPA
			}
		}
		available = {
			ROOT = {
				owns_state = 608 #Beijing
			}
			FROM = {
				has_war_support < 0.6
				is_ally_of_ROOT = yes #This should mean that they're in the CUF together.
			}
		}
		fire_only_once = yes

		cost = 100

		cancel_if_not_visible = yes
		ai_will_do = {
			base = 30
			modifier = {
				factor = 2
				strength_ratio = {
					tag = FROM
					ratio < 1.25
				}
			}
			modifier = {
				factor = 100
				has_game_rule = { rule = FNG_path option = FNG_PATH_TWIN_DRAGONS_AUTDEM }
			}
		}

		complete_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision complete UPC_twin_dragons_united_by_chance"
			FROM = { country_event = { id = UPC.twindragonevents.001 days = 3 } } #An Offer From a Marshal
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_challenge_the_upc_decision"></a>
## Challenge [UPC.GetLeader]'s Leadership — `UPC_challenge_the_UPC_decision`

`common/decisions/UPC decisions (Federalist China).txt:1768–1784` · category `UPC_enthusiasm_decision_category`

**`UPC_challenge_the_UPC_decision`** (03 Federalist China l_english.yml:587)

Challenge [UPC.GetLeader]'s Leadership

**`UPC_challenge_the_UPC_decision_desc`** (03 Federalist China l_english.yml:588)

The Federalist movement has been misled on [UPC.GetLeader]'s capability to lead the movement. As faithful believers of constitutionalism and democracy, we have demonstrated a more genuine commitment as torchbearers of the Federalist cause. Thus, we must wrestle back control and steer the movement back from its strayed path.

**Incoming references (0)**


**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_challenge_the_UPC_decision = {
		allowed = { is_chinese_or_potential_chinese_tag = yes }
		icon = GFX_decision_UPC_PIP_flag
		visible = {
			is_subject_of = UPC
			china_is_aligned_with_federalists = yes #Both LKMT and RKMT should be able to access this decision.
		}
		fire_only_once = yes
		ai_will_do = { factor = 0 }
		cost = 100

		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_challenge_the_UPC_decision"
			CHN_add_to_civil_war_preparation_effect = yes
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_eliminate_upc_pretenders_decision"></a>
## Eliminate the [UPC.GetNonIdeologyAdjective] Pretenders — `UPC_eliminate_UPC_pretenders_decision`

`common/decisions/UPC decisions (Federalist China).txt:1785–1879` · category `UPC_enthusiasm_decision_category`

**`UPC_eliminate_UPC_pretenders_decision`** (03 Federalist China l_english.yml:590)

Eliminate the [UPC.GetNonIdeologyAdjective] Pretenders

**`UPC_eliminate_UPC_pretenders_decision_desc`** (03 Federalist China l_english.yml:591)

The bastion of Federalism has fallen and in its place, a perverted alternative has arisen demanding loyalty to their cause. An action amounting nothing more than the theft of the Federalist movement's name for their warlordist ambitions, we must restore the true pillars of Federalism and rescue not just our movement, but our entire nation.

**Incoming references (1)**

- external · `common/scripted_effects/YUN effects (Yunnan).txt:315` — `unlock_decision_tooltip = UPC_eliminate_UPC_pretenders_decision`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
UPC_eliminate_UPC_pretenders_decision = {
		allowed = { is_chinese_or_potential_chinese_tag = yes }
		available = {
			has_war = no
			if = {
				limit = { country_exists = UPC }
				#Format it this way to these checks dont throw a bunch of errors searching for a tag that doesn't exist
				OR = {
					is_neighbor_of = UPC
					UPC = { any_neighbor_country = { is_subject_of = ROOT } }
					UPC = { any_subject_country = { is_neighbor_of = ROOT } }
				}
			}
			if = {
				limit = { tag = YUN }
				has_completed_focus = YUN_a_new_national_protection_war
			}
		}
		icon = GFX_decision_UPC_PIP_flag
		visible = {
			if = {
				limit = { country_exists = UPC }
				can_declare_war_on = UPC
			}
			is_subject = no
			country_exists = UPC
			china_alignment_federalists = yes
		}
		cancel_if_not_visible = yes
		fire_only_once = no
		ai_will_do = {
			factor = 0
			modifier = {
				add = 100
				tag = YUN
				has_game_rule = { rule = YUN_forpol option = YUN_FORPOL_YUN }
			}
			modifier = {
				factor = 0
				tag = YUN
				has_game_rule = { rule = CHN_south_china_war option = CHN_SOUTH_CHINA_WAR_GXC_HNN }
			}
		}

		cost = 50

		cancel_effect = {
			log = "[GetLogRoot]: Decision cancel UPC_eliminate_UPC_pretenders_decision"
			clear_decision_attack_AI = yes
		}

		complete_effect = {
			log = "[GetLogRoot]: Decision complete UPC_eliminate_UPC_pretenders_decision"
			setup_decision_attack_ai = yes
			if = {
				limit = {
					OR = {
						UPC = { decryption_progress = { target = ROOT value > 0.5 } }
						UPC = { intel_level_over = { target = ROOT army_intel > 0.5 } }
						AND = {
							NOT = { has_tech = basic_encryption }
							UPC = { has_tech = basic_decryption }
						}
						AND = {
							NOT = { has_tech = improved_encryption }
							UPC = { has_tech = improved_decryption }
						}
						AND = {
							NOT = { has_tech = advanced_encryption }
							UPC = { has_tech = advanced_decryption }
						}
					}
				}
				UPC = { country_event = { id = china_events.0 days = 7 } }    #warning event
			}
			else = {
				UPC = { country_event = { id = china_events.0 days = 13 } }   #warning event
			}
		}
		remove_effect = {
			log = "[GetLogRoot]: Decision remove UPC_eliminate_UPC_pretenders_decision"
			clear_decision_attack_AI = yes
			UPC = {
				ROOT = {
					create_wargoal = {
						target = PREV
						type = annex_everything
					}
				}
			}
			add_stability = -0.20
			add_war_support = -0.20
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_bolster_provincial_security_decision"></a>
## Bolster Provincial Security — `UPC_bolster_provincial_security_decision`

`common/decisions/UPC decisions (Federalist China).txt:1880–1912` · category `UPC_enthusiasm_decision_category`

**`UPC_bolster_provincial_security_decision`** (03 Federalist China l_english.yml:593)

Bolster Provincial Security

**`UPC_bolster_provincial_security_decision_desc`** (03 Federalist China l_english.yml:594)

Stability in our province is a flux, as an unsafe atmosphere lingers both in the cities and the countryside. Whether it be rampant banditry extorting those who were unfortunate enough to fall victim, or extensive criminal networks conducting illegal businesses within the dark underbellies of our cities, we cannot stand idle any longer lest we fall into total anarchy. Contrary to the constitutionalist and democratic trends within the movement, a stronger hand is necessary for us to preserve harmony within our own borders.

**Incoming references (0)**


**Outgoing indexed references:** [UPC.enthusiasmmechanic.001](UPC_events_enthusiasmmechanic.md#upcenthusiasmmechanic001)

**Original script (complete definition)**

```text
UPC_bolster_provincial_security_decision = {
		allowed = { is_chinese_or_potential_chinese_tag = yes }
		icon = GFX_decision_generic_police_action
		visible = {
			is_subject_of = UPC
		}
		available = {
			NOT = { has_country_flag = UPC_is_interacting_with_enthusiasm_flag }
		}
		fire_only_once = no
		ai_will_do = { factor = 0 }
		custom_cost_trigger = {
			check_variable = { global.UPC_democratic_enthusiasm_var > 0.03 }
		}
		custom_cost_text = UPC_3_enthusiasm_cost
		days_remove = 120

		modifier = {
			political_power_gain = 0.25
		}

		complete_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision complete UPC_bolster_provincial_security_decision"
			set_country_flag = UPC_is_interacting_with_enthusiasm_flag
		}
		remove_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision remove UPC_bolster_provincial_security_decision"
			clr_country_flag = UPC_is_interacting_with_enthusiasm_flag
			UPC = { country_event = UPC.enthusiasmmechanic.001 } #Rising Authoritarianism in [FROM.GetNameDef]!
			custom_effect_tooltip = UPC_enthusiasm_bank_withdrawl_tt
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_implement_democratic_reforms_decision"></a>
## Implement Democratic Reforms — `UPC_implement_democratic_reforms_decision`

`common/decisions/UPC decisions (Federalist China).txt:1914–1943` · category `UPC_enthusiasm_decision_category`

**`UPC_implement_democratic_reforms_decision`** (03 Federalist China l_english.yml:596)

Implement Democratic Reforms

**`UPC_implement_democratic_reforms_decision_desc`** (03 Federalist China l_english.yml:597)

As a movement that seeks to steer the nation towards a decentralised future where each provinces have the ability to govern themselves according to local needs, naturally constitutionalism and democracy had become major pillars of Federalism. By safeguarding the rights of the people through upholding the constitution, and allowing mass participation in deciding how things ought to be ran, we will shine across the entire nation as an example of a "Model Province" and realise the dreams of a Federalist China.

**Incoming references (0)**


**Outgoing indexed references:** [UPC.enthusiasmmechanic.002](UPC_events_enthusiasmmechanic.md#upcenthusiasmmechanic002)

**Original script (complete definition)**

```text
UPC_implement_democratic_reforms_decision = {
		allowed = { is_chinese_or_potential_chinese_tag = yes }
		icon = GFX_decision_SWI_swiss_democratic_tradition_campaign
		visible = {
			is_subject_of = UPC
		}
		available = {
			NOT = { has_country_flag = UPC_is_interacting_with_enthusiasm_flag }
		}
		fire_only_once = no
		ai_will_do = { factor = 0 }
		cost = 10
		days_remove = 120

		modifier = {
			political_power_cost = 0.25
		}

		complete_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision complete UPC_implement_democratic_reforms_decision"
			set_country_flag = UPC_is_interacting_with_enthusiasm_flag
		}
		remove_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision remove UPC_implement_democratic_reforms_decision"
			clr_country_flag = UPC_is_interacting_with_enthusiasm_flag
			UPC = { country_event = UPC.enthusiasmmechanic.002 } #Democratic Implementation in [FROM.GetNameDef]
			custom_effect_tooltip = UPC_enthusiasm_bank_deposit_tt
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_protect_provincial_rights_decision"></a>
## Protect Provincial Rights — `UPC_protect_provincial_rights_decision`

`common/decisions/UPC decisions (Federalist China).txt:1945–1975` · category `UPC_enthusiasm_decision_category`

**`UPC_protect_provincial_rights_decision`** (03 Federalist China l_english.yml:599)

Protect Provincial Rights

**`UPC_protect_provincial_rights_decision_desc`** (03 Federalist China l_english.yml:600)

Provincial autonomy has always been a major pillar of the Federalist movement, which promised to enshrine a province's right to self-governance, irrespective of what the Central Government wished. However, this aspect of the movement has slowly but surely declined in favour of implementing democracy and constitutionalism, as provincial autonomy became synonymous with regionalism. However they may feel, we must assert our autonomy and remind the Federal Government that [ROOT.GetNameDef] still reserves the right to govern itself in whatever way it deems fit.

**Incoming references (0)**


**Outgoing indexed references:** [UPC.enthusiasmmechanic.003](UPC_events_enthusiasmmechanic.md#upcenthusiasmmechanic003)

**Original script (complete definition)**

```text
UPC_protect_provincial_rights_decision = {
		allowed = { is_chinese_or_potential_chinese_tag = yes }
		icon = GFX_decision_eng_trade_unions_demand
		visible = {
			is_subject_of = UPC
		}
		available = {
			NOT = { has_country_flag = UPC_is_interacting_with_enthusiasm_flag }
		}
		fire_only_once = no
		ai_will_do = { factor = 0 }
		custom_cost_trigger = {
			check_variable = { global.UPC_democratic_enthusiasm_var > 0.03 }
		}
		custom_cost_text = UPC_3_enthusiasm_cost
		days_remove = 120

		complete_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision complete UPC_protect_provincial_rights_decision"
			set_country_flag = UPC_is_interacting_with_enthusiasm_flag
			add_stability = 0.03
		}
		remove_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision remove UPC_protect_provincial_rights_decision"
			clr_country_flag = UPC_is_interacting_with_enthusiasm_flag
			UPC = { country_event = UPC.enthusiasmmechanic.003 } #[FROM.GetNameDef] Affirms Provincial Rights!
			custom_effect_tooltip = UPC_enthusiasm_bank_withdrawl_tt
		}

		fixed_random_seed = no
	}
```


---

<a id="upc_follow_federal_policies_decision"></a>
## Follow Federal Policies — `UPC_follow_federal_policies_decision`

`common/decisions/UPC decisions (Federalist China).txt:1977–2007` · category `UPC_enthusiasm_decision_category`

**`UPC_follow_federal_policies_decision`** (03 Federalist China l_english.yml:602)

Follow Federal Policies

**`UPC_follow_federal_policies_decision_desc`** (03 Federalist China l_english.yml:603)

It is important at times to stand in line with the Federal Government's policies, especially so when both governments agree on the same thing. In spite of our right to self-governance and provincial autonomy, we should show solidarity with [UPC.Capital.GetCapitalVictoryPointName] in these tumultuous times when political uncertainty has become the status quo, so that cooperation between our two governments deepen whilst increasing both governments' legitimacy across the nation.

**Incoming references (0)**


**Outgoing indexed references:** [UPC.enthusiasmmechanic.004](UPC_events_enthusiasmmechanic.md#upcenthusiasmmechanic004)

**Original script (complete definition)**

```text
UPC_follow_federal_policies_decision = {
		allowed = { is_chinese_or_potential_chinese_tag = yes }
		icon = GFX_decision_eng_trade_unions_support
		visible = {
			is_subject_of = UPC
		}
		available = {
			NOT = { has_country_flag = UPC_is_interacting_with_enthusiasm_flag }
		}
		fire_only_once = no
		ai_will_do = { factor = 0 }
		custom_cost_trigger = {
			has_stability > 0.05
		}
		custom_cost_text = RKT_decision_cost_stb_05

		days_remove = 120

		complete_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision complete UPC_follow_federal_policies_decision"
			set_country_flag = UPC_is_interacting_with_enthusiasm_flag
			hidden_effect = { add_stability = -0.05 }
		}
		remove_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision remove UPC_follow_federal_policies_decision"
			clr_country_flag = UPC_is_interacting_with_enthusiasm_flag
			UPC = { country_event = UPC.enthusiasmmechanic.004 } #[FROM.GetAdjective] Support for the Federal Government!
			custom_effect_tooltip = UPC_enthusiasm_bank_deposit_tt
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_stressing_our_neutrality_decision"></a>
## Stressing Our Neutrality — `UPC_stressing_our_neutrality_decision`

`common/decisions/UPC decisions (Federalist China).txt:2009–2038` · category `UPC_enthusiasm_decision_category`

**`UPC_stressing_our_neutrality_decision`** (03 Federalist China l_english.yml:605)

Stressing Our Neutrality

**`UPC_stressing_our_neutrality_decision_desc`** (03 Federalist China l_english.yml:606)

War has taken its toll on China, leaving many destitute and turning centres of prosperity into nought but rubble. Even as we pick up the pieces and attempt to recover whatever is left, threats of invasion still haunt many in [ROOT.GetNameDef]. When others seek to involve us in pointless conflicts that do not benefit the people of [ROOT.GetNameDef], we must find our courage to say "no more" and ask them to respect our provincial neutrality.

**Incoming references (0)**


**Outgoing indexed references:** [UPC.enthusiasmmechanic.005](UPC_events_enthusiasmmechanic.md#upcenthusiasmmechanic005)

**Original script (complete definition)**

```text
UPC_stressing_our_neutrality_decision = {
		allowed = { is_chinese_or_potential_chinese_tag = yes }
		icon = GFX_decision_scales
		visible = {
			is_subject_of = UPC
		}
		available = {
			NOT = { has_country_flag = UPC_is_interacting_with_enthusiasm_flag }
		}
		fire_only_once = no
		ai_will_do = { factor = 0 }
		custom_cost_trigger = {
			check_variable = { global.UPC_democratic_enthusiasm_var > 0.03 }
		}
		custom_cost_text = UPC_3_enthusiasm_cost
		days_remove = 120

		complete_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision complete UPC_stressing_our_neutrality_decision"
			set_country_flag = UPC_is_interacting_with_enthusiasm_flag
			add_war_support = 0.03
		}
		remove_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision remove UPC_stressing_our_neutrality_decision"
			clr_country_flag = UPC_is_interacting_with_enthusiasm_flag
			UPC = { country_event = UPC.enthusiasmmechanic.005 } #Growing Pacifism in [FROM.GetNameDef]!
			custom_effect_tooltip = UPC_enthusiasm_bank_withdrawl_tt
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_support_for_unification_efforts_decision"></a>
## Support for Unification Efforts — `UPC_support_for_unification_efforts_decision`

`common/decisions/UPC decisions (Federalist China).txt:2040–2070` · category `UPC_enthusiasm_decision_category`

**`UPC_support_for_unification_efforts_decision`** (03 Federalist China l_english.yml:608)

Support for Unification Efforts

**`UPC_support_for_unification_efforts_decision_desc`** (03 Federalist China l_english.yml:609)

Fragmentation has plagued our nation for too long. Many times have attempts to unite China failed, as opportunists carve up personal fiefdoms to satiate their greed. Now, our Federal Government asks for our aid in their efforts to bring China back together again, through whatever means possible, whether through diplomacy or through war. We shall answer with resounding support and are ready to stand side-by-side in the name of nation unification!

**Incoming references (0)**


**Outgoing indexed references:** [UPC.enthusiasmmechanic.006](UPC_events_enthusiasmmechanic.md#upcenthusiasmmechanic006)

**Original script (complete definition)**

```text
UPC_support_for_unification_efforts_decision = {
		allowed = { is_chinese_or_potential_chinese_tag = yes }
		icon = GFX_decision_UPC_PIP_flag
		visible = {
			is_subject_of = UPC
		}
		available = {
			NOT = { has_country_flag = UPC_is_interacting_with_enthusiasm_flag }
		}
		fire_only_once = no
		ai_will_do = { factor = 0 }
		custom_cost_trigger = {
			has_war_support > 0.05
		}
		custom_cost_text = RKT_decision_cost_ws_05

		days_remove = 120

		complete_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision complete UPC_support_for_unification_efforts_decision"
			set_country_flag = UPC_is_interacting_with_enthusiasm_flag
			hidden_effect = { add_war_support = -0.05 }
		}
		remove_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision remove UPC_support_for_unification_efforts_decision"
			clr_country_flag = UPC_is_interacting_with_enthusiasm_flag
			UPC = { country_event = UPC.enthusiasmmechanic.006 } #[FROM.GetNameDef] Calls for National Unification!
			custom_effect_tooltip = UPC_enthusiasm_bank_deposit_tt
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_warlord_supports_gra_decision"></a>
## Support the Grand Republican Alliance — `UPC_warlord_supports_GRA_decision`

`common/decisions/UPC decisions (Federalist China).txt:2073–2108` · category `UPC_enthusiasm_decision_category`

**`UPC_warlord_supports_GRA_decision`** (03 Federalist China l_english.yml:768)

Support the Grand Republican Alliance

**`UPC_warlord_supports_GRA_decision_desc`** (03 Federalist China l_english.yml:769)

It would be... perhaps prudent, to somewhat influence the national election campaign in our favour. After all, our position is only as strong as our political convictions, and alliances. By throwing our support behind [UPC_GetGRAPartyLeader] and the Grand Republican Alliance, we can both ensure our position within the nation and government whilst maintaining a political course that is most satisfiable for [ROOT.GetLeader].

**Incoming references (1)**

- [UPC_end_elections_effect](UPC_effects.md#upc_end_elections_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:850` — `remove_targeted_decision = { target = UPC decision = UPC_warlord_supports_GRA_decision }`

**Outgoing indexed references:** [UPC.federalelections.310](UPC_events_federalelections.md#upcfederalelections310), [UPC_incumbent_is_GRA_trigger](UPC_triggers.md#upc_incumbent_is_gra_trigger)

**Original script (complete definition)**

```text
UPC_warlord_supports_GRA_decision = {
		allowed = { is_chinese_or_potential_chinese_tag = yes }
		icon = GFX_decision_UPC_PIP_flag
		visible = {
			is_subject_of = UPC
			UPC = { has_country_flag = UPC_actively_holding_elections_flag }
		}
		available = {
			NOT = { has_country_flag = UPC_is_interacting_with_campaign_flag }
		}
		fire_only_once = no
		ai_will_do = {
			factor = 0

			modifier = {
				add = 100
				UPC_incumbent_is_GRA_trigger = yes
				has_political_power > 99
			}
		}
		cost = 50

		days_remove = 120

		complete_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision complete UPC_warlord_supports_GRA_decision"
			set_country_flag = UPC_is_interacting_with_campaign_flag
		}
		remove_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision remove UPC_warlord_supports_GRA_decision"
			clr_country_flag = UPC_is_interacting_with_campaign_flag
			UPC = { country_event = UPC.federalelections.310 } #[FROM.GetNameDefCap] Supports the GRA!
			custom_effect_tooltip = UPC_campaign_denial_tt
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_warlord_supports_cdl_decision"></a>
## Support the China Democratic League — `UPC_warlord_supports_CDL_decision`

`common/decisions/UPC decisions (Federalist China).txt:2109–2144` · category `UPC_enthusiasm_decision_category`

**`UPC_warlord_supports_CDL_decision`** (03 Federalist China l_english.yml:771)

Support the China Democratic League

**`UPC_warlord_supports_CDL_decision_desc`** (03 Federalist China l_english.yml:772)

The Grand Republican Alliance do not have the security of the nation, or of its nascent democracy, in mind. They would see their own national project sundered for some allusions of grandeur based around the golden egg of Federalism. Only the opposition, the China Democratic League, the long lasting legacy of democratic reformism within the nation, can see China's democracy maintained, protected, and advanced onto a brighter future.

**Incoming references (1)**

- [UPC_end_elections_effect](UPC_effects.md#upc_end_elections_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:851` — `remove_targeted_decision = { target = UPC decision = UPC_warlord_supports_CDL_decision }`

**Outgoing indexed references:** [UPC.federalelections.311](UPC_events_federalelections.md#upcfederalelections311), [UPC_incumbent_is_CDL_trigger](UPC_triggers.md#upc_incumbent_is_cdl_trigger)

**Original script (complete definition)**

```text
UPC_warlord_supports_CDL_decision = {
		allowed = { is_chinese_or_potential_chinese_tag = yes }
		icon = GFX_decision_generic_political_rally
		visible = {
			is_subject_of = UPC
			UPC = { has_country_flag = UPC_actively_holding_elections_flag }
		}
		available = {
			NOT = { has_country_flag = UPC_is_interacting_with_campaign_flag }
		}
		fire_only_once = no
		ai_will_do = {
			factor = 0

			modifier = {
				add = 100
				UPC_incumbent_is_CDL_trigger = yes
				has_political_power > 99
			}
		}
		cost = 50

		days_remove = 120

		complete_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision complete UPC_warlord_supports_CDL_decision"
			set_country_flag = UPC_is_interacting_with_campaign_flag
		}
		remove_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision remove UPC_warlord_supports_CDL_decision"
			clr_country_flag = UPC_is_interacting_with_campaign_flag
			UPC = { country_event = UPC.federalelections.311 } #[FROM.GetNameDefCap] Supports the CDL!
			custom_effect_tooltip = UPC_campaign_denial_tt
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_warlord_supports_liberals_decision"></a>
## Support the Independents and Liberals — `UPC_warlord_supports_liberals_decision`

`common/decisions/UPC decisions (Federalist China).txt:2145–2180` · category `UPC_enthusiasm_decision_category`

**`UPC_warlord_supports_liberals_decision`** (03 Federalist China l_english.yml:774)

Support the Independents and Liberals

**`UPC_warlord_supports_liberals_decision_desc`** (03 Federalist China l_english.yml:775)

Neither major contender in the national election have the true interests of the nation at heart. The China Democratic League would see the nation sundered to radicalism, a perversion and distortion of Liang Qichao's ideals circulating around the folly of socialism. The Grand Republican Alliance are nothing but a Southerner's substitution for the corruption of Beiyang. Vultures circulating around the false idol of Federalism as the solution to all means. Only the true Independents, those true civil servants and those true democrats who refuse the tribalism of politics can bring forward a new future for China.

**Incoming references (1)**

- [UPC_end_elections_effect](UPC_effects.md#upc_end_elections_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:852` — `remove_targeted_decision = { target = UPC decision = UPC_warlord_supports_liberals_decision }`

**Outgoing indexed references:** [UPC.federalelections.312](UPC_events_federalelections.md#upcfederalelections312)

**Original script (complete definition)**

```text
UPC_warlord_supports_liberals_decision = {
		allowed = { is_chinese_or_potential_chinese_tag = yes }
		icon = GFX_decision_chinese_flag
		visible = {
			is_subject_of = UPC
			UPC = { has_country_flag = UPC_actively_holding_elections_flag }
		}
		available = {
			NOT = { has_country_flag = UPC_is_interacting_with_campaign_flag }
		}
		fire_only_once = no
		ai_will_do = {
			factor = 0

			modifier = {
				add = 100
				china_alignment_chinese_southern_republican = yes
				has_political_power > 99
			}
		}
		cost = 50

		days_remove = 120

		complete_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision complete UPC_warlord_supports_liberals_decision"
			set_country_flag = UPC_is_interacting_with_campaign_flag
		}
		remove_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision remove UPC_warlord_supports_liberals_decision"
			clr_country_flag = UPC_is_interacting_with_campaign_flag
			UPC = { country_event = UPC.federalelections.312 } #[FROM.GetNameDefCap] Supports the Liberals!
			custom_effect_tooltip = UPC_campaign_denial_tt
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_warlord_supports_regionalism_decision"></a>
## Support Local Regionalism — `UPC_warlord_supports_regionalism_decision`

`common/decisions/UPC decisions (Federalist China).txt:2181–2222` · category `UPC_enthusiasm_decision_category`

**`UPC_warlord_supports_regionalism_decision`** (03 Federalist China l_english.yml:777)

Support Local Regionalism

**`UPC_warlord_supports_regionalism_decision_desc`** (03 Federalist China l_english.yml:778)

Cast it all away! That's what the Central Government will do to the nation's Federalist project should they have their way! They view [ROOT.GetLeader] as nothing but a "warlord", in the most inglorious sense. Not a statesmen, no, but a denial of China's progress and advancement. And yet their lies are as clear as day. Without [ROOT.GetLeader], there would be no future for his people, his province, it would have to answer to some perfidious men in the capital and cabinet. Only through [ROOT.GetLeader] may we protect our independence, and the nation should know this fact.

**Incoming references (1)**

- [UPC_end_elections_effect](UPC_effects.md#upc_end_elections_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:853` — `remove_targeted_decision = { target = UPC decision = UPC_warlord_supports_regionalism_decision }`

**Outgoing indexed references:** [UPC.federalelections.313](UPC_events_federalelections.md#upcfederalelections313)

**Original script (complete definition)**

```text
UPC_warlord_supports_regionalism_decision = {
		allowed = { is_chinese_or_potential_chinese_tag = yes }
		icon = GFX_decision_generic_independence
		visible = {
			is_subject_of = UPC
			UPC = { has_country_flag = UPC_actively_holding_elections_flag }
		}
		available = {
			NOT = { has_country_flag = UPC_is_interacting_with_campaign_flag }
		}
		fire_only_once = no
		ai_will_do = {
			factor = 0

			modifier = {
				add = 100
				china_is_unaligned = yes
				has_political_power > 99
			}
		}
		custom_cost_trigger = {
			NOT = { command_power < 50 }
		}
		custom_cost_text = CP_50

		days_remove = 120

		complete_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision complete UPC_warlord_supports_regionalism_decision"
			set_country_flag = UPC_is_interacting_with_campaign_flag
			hidden_effect = {
				add_command_power = -50
			}
		}
		remove_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision remove UPC_warlord_supports_regionalism_decision"
			clr_country_flag = UPC_is_interacting_with_campaign_flag
			UPC = { country_event = UPC.federalelections.313 } #[FROM.GetNameDefCap] Supports Regionalism!
			custom_effect_tooltip = UPC_campaign_denial_tt
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_warlord_embrace_radicalism_decision"></a>
## Revel in Radicalism — `UPC_warlord_embrace_radicalism_decision`

`common/decisions/UPC decisions (Federalist China).txt:2223–2256` · category `UPC_enthusiasm_decision_category`

**`UPC_warlord_embrace_radicalism_decision`** (03 Federalist China l_english.yml:780)

Revel in Radicalism

**`UPC_warlord_embrace_radicalism_decision_desc`** (03 Federalist China l_english.yml:781)

The nation can only be redeemed through its own self-sacrifice and bloodshed. The reformists, their "democracy", it is neither ready nor the right application of the system. Under their ideal, the nation would fall onto its own sword as it did in 1912, in 1913, in 1917, and from 1920 onwards to 1933. If we are to be better than Beiyang, then a revolution, and only a revolution, can carry forward the nation beyond the ashes. The Young China Party, and Kuomintang, whilst perhaps opposed in some sense of the word, are the only true flag-bearers of China's prosperity.

**Incoming references (1)**

- [UPC_end_elections_effect](UPC_effects.md#upc_end_elections_effect) · `common/scripted_effects/UPC effects (Federalist China).txt:854` — `remove_targeted_decision = { target = UPC decision = UPC_warlord_embrace_radicalism_decision }`

**Outgoing indexed references:** [UPC.federalelections.314](UPC_events_federalelections.md#upcfederalelections314)

**Original script (complete definition)**

```text
UPC_warlord_embrace_radicalism_decision = {
		allowed = { is_chinese_or_potential_chinese_tag = yes }
		icon = GFX_decision_lkmt_flag
		visible = {
			is_subject_of = UPC
			UPC = { has_country_flag = UPC_actively_holding_elections_flag }
		}
		available = {
			NOT = { has_country_flag = UPC_is_interacting_with_campaign_flag }
		}
		fire_only_once = no
		ai_will_do = { factor = 0 } #Would never
		custom_cost_trigger = {
			NOT = { command_power < 50 }
		}
		custom_cost_text = CP_50

		days_remove = 120

		complete_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision complete UPC_warlord_embrace_radicalism_decision"
			set_country_flag = UPC_is_interacting_with_campaign_flag
			hidden_effect = {
				add_command_power = -50
			}
		}
		remove_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision remove UPC_warlord_embrace_radicalism_decision"
			clr_country_flag = UPC_is_interacting_with_campaign_flag
			UPC = { country_event = UPC.federalelections.314 } #[FROM.GetNameDefCap] Supports the Radicals!
			custom_effect_tooltip = UPC_campaign_denial_tt
		}
		fixed_random_seed = no
	}
```


---

<a id="upc_enter_negotiations_with_guangzhou"></a>
## Enter Negotiations with Guangzhou — `UPC_enter_negotiations_with_guangzhou`

`common/decisions/UPC decisions (Federalist China).txt:2260–2298` · category `chinese_unification`

**`UPC_enter_negotiations_with_guangzhou`** (03 Federalist China l_english.yml:490)

Enter Negotiations with Guangzhou

**`UPC_enter_negotiations_with_guangzhou_desc`** (03 Federalist China l_english.yml:491)

Guangzhou has recently announced its intention to unite the nation not through force, but through negotiation. With the prospect of peaceful unification possibly in reach, we should oblige their offer in good faith and enter into negotiations with the southerners. In spite of their diplomatic stance however, we must remain vigilant to the possiblity of another Northern Expedition from the south, for some still believe the war path to be the only way to realise national unification.

**Incoming references (0)**


**Outgoing indexed references:** [UPC.unificationtree.010](UPC_events_unificationtree.md#upcunificationtree010), [UPC_appeal_to_the_moderates](UPC_decisions.md#upc_appeal_to_the_moderates), [UPC_intimidate_the_defeatists](UPC_decisions.md#upc_intimidate_the_defeatists), [UPC_manipulate_the_regionalists](UPC_decisions.md#upc_manipulate_the_regionalists), [UPC_the_path_of_negotiation](UPC_focuss.md#upc_the_path_of_negotiation)

**Original script (complete definition)**

```text
UPC_enter_negotiations_with_guangzhou = {
		icon = generic_civil_support
		priority = 80

		allowed = {
			is_chinese_or_potential_chinese_tag = yes
		}

		visible = {
			NOT = {
				tag = UPC
				tag = NPA
			}
			owns_state = 608
		}
		targets = { UPC NPA }
		target_trigger = {
			FROM = {
				exists = yes
				has_completed_focus = UPC_the_path_of_negotiation
				has_country_flag = china_is_potential_government
				NOT = { has_war_with = ROOT }
			}
		}
		cost = 0
		fire_only_once = yes

		ai_will_do = { factor = 100 } #If available, will take this

		complete_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision complete UPC_enter_negotiations_with_guangzhou"
			activate_targeted_decision = { target = FROM decision = UPC_manipulate_the_regionalists }
			activate_targeted_decision = { target = FROM decision = UPC_appeal_to_the_moderates }
			activate_targeted_decision = { target = FROM decision = UPC_intimidate_the_defeatists }
			custom_effect_tooltip = tooltip_white_line
			country_event = { id = UPC.unificationtree.010 days = 1 } #Guangzhou Delegates Arrive
		}
		fixed_random_seed = no
	}
```

