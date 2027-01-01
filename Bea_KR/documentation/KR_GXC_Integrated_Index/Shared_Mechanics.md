# Shared mechanics and auxiliary source excerpts

[Contents](README.md). Source paths and line ranges refer to the supplied snapshot. The common China files are selected excerpts, not exhaustive indexes. The category definitions and BOP are included because a decision can be valid yet not visible, and BOP activation dispatches events independently of focus completion.

## `common/decisions/categories/GXC decision_cats (Liangguang).txt:1–95`

```text
#### Liangguang decision category

GXC_trouble_in_the_twin_provinces_decision_category = {
	icon = GFX_decision_category_GXC_trouble_in_twin_provinces_category
	priority = 200
	allowed = {
		tag = GXC
	}
	visible = { GXC = { GXC_is_phase_1_trigger = yes } }
	visible_when_empty = yes #This panel basically tells the player how strong everyone is.
	scripted_gui = china_liangguang_gui
}

GXC_trouble_in_the_twin_provinces_external_decision_category = {
	icon = GGFX_decision_category_GXC_trouble_in_twin_provinces_category
	priority = 200
	allowed = { always = no }
}

GXC_KMT_clash_for_canton_decision_category = {
	icon = GFX_decision_category_GXC_trouble_in_twin_provinces_category
	priority = 100
	allowed = {
		OR = {
			tag = CHI
			tag = GXC
		}
	}
	visible = {
		GXC = {
			exists = yes
			GXC_is_phase_2_trigger = yes
			china_is_aligned_with_kmt = yes
			NOT = { has_war_with = CHI }
		}
	}
	scripted_gui = china_liangguang_KMT_gui
}

GXC_NPA_intrigue_in_lingnan_decision_category = {
	icon = GFX_decision_category_GXC_trouble_in_twin_provinces_category
	priority = 100
	allowed = {
		OR = {
			tag = GXC
			tag = LEP #Nanjing
			tag = ANQ #Nanjing
			tag = SHD #Nanjing
			tag = QIE #Beijing
			tag = SHX #Beijing
			tag = FNG #Fengtian
		}
	}
	visible = {
		GXC = {
			exists = yes
			OR = {
				GXC_is_phase_2_trigger = yes
				AND = {
					GXC_is_phase_3_trigger = yes
					OR = {
						ROOT = { tag = GXC }
						is_subject_of = ROOT
					}
				}
			}
			has_country_leader = { character = GXC_lu_yuguang }
		}
		NOT = {
			china_is_aligned_with_manchu = yes
		}
	}
	scripted_gui = china_liangguang_NPA_gui
}

GXC_three_year_plan_decision_category = {
	icon = GFX_decision_category_gre_paying_ifc_debt
	priority = 80
	allowed = { tag = GXC }
}
GXC_guangxi_army_category = {
	icon = infiltration
	priority = 100
	picture = GFX_decision_cat_picture_chinese_troops
	allowed = { always = no }
}
GXC_mass_collectivisation_category = {
	icon = GFX_decision_category_generic_agriculture
	picture = GFX_decision_cat_chinese_mass_exodus
	allowed = { always = no }
}
GXC_revolutionary_new_culture_category = {
	icon = GFX_decision_category_spr_the_seeds_of_revolution
	allowed = { always = no }
}
```

## `common/bop/UPC.txt:1–444`

```text

UPC_power_balance = {
	initial_value = -0.20
	left_side = UPC_low_enthusiasm_side
	right_side = UPC_high_enthusiasm_side

	### Lower Zeal
	side = {
		id = UPC_low_enthusiasm_side
		icon = GFX_idea_GXC_model_province

		range = {
			id = UPC_bop_emerging_realism
			min = -0.30
			max = 0.00
			modifier = {
				high_command_cost_factor = -0.05
				political_advisor_cost_factor = 0.05
			}
			on_activate = {
				if = {
					limit = {
						has_country_flag = UPC_BOP_first_spawned_flag #prevents the warning effect from firing immediately.
					}
					if = {
						limit = { tag = GXC }
						country_event = { id = GXC.midgame.662 days = 3 } #Gentry Abuses and the Yue Army
					}
					else_if = {
						limit = { tag = YUN }
						country_event = { id = YUN.midgame.192 days = 3 } #An Ancient Vice
					}
				}
				else = {
					set_country_flag = UPC_BOP_first_spawned_flag
				}
			}
			on_deactivate = {
			}
		}

		range = {
			id = UPC_bop_developing_realism
			min = -0.70
			max = -0.30
			modifier = {
				high_command_cost_factor = -0.10
				political_advisor_cost_factor = 0.10
				production_speed_arms_factory_factor = 0.05
				production_speed_industrial_complex_factor = 0.05
				war_support_factor = -0.10
			}
			on_activate = {
				if = {
					limit = {
						has_country_flag = UPC_BOP_first_spawned_flag #prevents the warning effect from firing immediately.
					}
					if = {
						limit = { tag = GXC }
						country_event = { id = GXC.midgame.661 days = 3 } #Infighting Devours the Reformists
					}
					else_if = {
						limit = { tag = YUN }
						country_event = { id = YUN.midgame.191 days = 3 } #Warlords and Philosophers
					}
				}
				else = {
					set_country_flag = UPC_BOP_first_spawned_flag
				}

				#Democratic Backsliding Mechanics
				if = {
					limit = {
						has_country_flag = UPC_has_federalist_democracy_flag
						NOT = { has_country_flag = UPC_depoliticise_the_military_flag }
					}
					if = {
						limit = { tag = GXC }
						#Rig it if you have game rules.
						if = {
							limit = {
								is_ai = yes
								OR = {
									has_game_rule = { rule = GXC_UPC_path option = GXC_UPC_PATH_FIRST_SOCDEM }
									has_game_rule = { rule = GXC_UPC_path option = GXC_UPC_PATH_SECOND_SOCDEM }
									has_game_rule = { rule = GXC_UPC_path option = GXC_UPC_PATH_SECOND_SOCLIB }
									has_game_rule = { rule = GXC_UPC_path option = GXC_UPC_PATH_FIRST_SOCLIB }
								}
							}
							log = "[GetLogRoot]: BoP UPC_bop_developing_realism is active - Democratic Backsliding Mechanics skipped"
							#Do nothing - functionally disable.
						}
						#Normal
						else_if = {
							limit = {
								NOT = {
									has_country_flag = UPC_GRA_won_first_elections_flag
									has_country_flag = UPC_CDL_won_first_elections_flag
								}
							}
							country_event = GXC.lategame.650 #The Yue Army Suspends Elections
						}
						else_if = {
							limit = {
								NOT = { has_country_leader = { character = GXC_chen_jiongming } }
							}
							country_event = GXC.endgame.430 #Democratic Backsliding Coup
						}
					}
					else_if = {
						limit = {
							tag = YUN
							#YUN won't backslide until after elections are over
							OR = {
								has_country_flag = UPC_GRA_won_first_elections_flag
								has_country_flag = UPC_CDL_won_first_elections_flag
							}
						}
						#Rig it if you have game rules.
						if = {
							limit = {
								is_ai = yes
								OR = {
									has_game_rule = { rule = YUN_UPC_path option = YUN_UPC_PATH_SOCDEM }
									has_game_rule = { rule = YUN_UPC_path option = YUN_UPC_PATH_MARLIB }
									has_game_rule = { rule = YUN_UPC_path option = YUN_UPC_PATH_SOCLIB }
									has_game_rule = { rule = YUN_UPC_path option = YUN_UPC_PATH_SOCCON }
								}
							}
							log = "[GetLogRoot]: BoP UPC_bop_bitter_realism is active - Democratic Backsliding Mechanics skipped"
							#Do nothing - functionally disable.
						}
						#Normal
						else_if = {
							limit = {
								UPC_incumbent_is_GRA_trigger = yes
							}
							country_event = YUN.endgame.321 #A Presidential Self Coup
						}
						else = {
							country_event = YUN.endgame.322 #Fall of the CDL Government
						}
					}
					#else_if = {
					#	limit = { tag = HNN }
					#}
					#else_if = {
					#	limit = { tag = SZC }
					#}
				}
				else_if = {
					limit = {
						#This can be blocked by taking the focuses that set UPC_democratic_backsliding_blocked_flag
						tag = SZC
						has_country_flag = UPC_has_federalist_democracy_flag
						NOT = { has_country_flag = UPC_depoliticise_the_military_flag }
						#SZC won't backslide until after elections are over
						OR = {
							has_country_flag = UPC_GRA_won_first_elections_flag
							has_country_flag = UPC_CDL_won_first_elections_flag
						}
						#SZC Won't backslide if game rules are set
						NOT = {
							has_game_rule = { rule = SZC_UPC_path option = SZC_UPC_PATH_SOCDEM }
							has_game_rule = { rule = SZC_UPC_path option = SZC_UPC_PATH_SOCLIB }
						}
					}
					country_event = sichuan_events.621 #Hammer Striking the Anvil
				}
			}
			on_deactivate = {
			}
		}

		range = {
			id = UPC_bop_bitter_realism
			min = -1.00
			max = -0.70
			modifier = {
				high_command_cost_factor = -0.15
				political_advisor_cost_factor = 0.15
				production_speed_arms_factory_factor = 0.10
				production_speed_industrial_complex_factor = 0.10
				war_support_factor = -0.20
			}
			on_activate = {
				if = {
					limit = {
						has_country_flag = UPC_BOP_first_spawned_flag #prevents the warning effect from firing immediately.
					}
					if = {
						limit = { tag = GXC }
						country_event = { id = GXC.midgame.660 days = 3 } #Bitter Realism Engulfs the Movement
					}
					else_if = {
						limit = { tag = YUN }
						country_event = { id = YUN.midgame.190 days = 3 } #Banditry and Warlordism
					}
				}
				else = {
					set_country_flag = UPC_BOP_first_spawned_flag
				}

				#Democratic Backsliding Mechanics
				if = {
					limit = { has_country_flag = UPC_has_federalist_democracy_flag }
					if = {
						limit = { tag = GXC }
						#Rig it if you have game rules.
						if = {
							limit = {
								OR = {
									has_game_rule = { rule = GXC_UPC_path option = GXC_UPC_PATH_FIRST_SOCDEM }
									has_game_rule = { rule = GXC_UPC_path option = GXC_UPC_PATH_SECOND_SOCDEM }
									has_game_rule = { rule = GXC_UPC_path option = GXC_UPC_PATH_SECOND_SOCLIB }
									has_game_rule = { rule = GXC_UPC_path option = GXC_UPC_PATH_FIRST_SOCLIB }
								}
							}
							log = "[GetLogRoot]: BoP UPC_bop_bitter_realism is active - Democratic Backsliding Mechanics skipped"
							#Do nothing - functionally disable.
						}
						#Normal
						else_if = {
							limit = {
								NOT = {
									has_country_flag = UPC_GRA_won_first_elections_flag
									has_country_flag = UPC_CDL_won_first_elections_flag
								}
							}
							country_event = GXC.lategame.650 #The Yue Army Suspends Elections
						}
						else_if = {
							limit = {
								NOT = { has_country_leader = { character = GXC_chen_jiongming } }
							}
							country_event = GXC.endgame.430 #Democratic Backsliding Coup
						}
					}
					else_if = {
						limit = {
							tag = YUN
							#YUN won't backslide until after elections are over
							OR = {
								has_country_flag = UPC_GRA_won_first_elections_flag
								has_country_flag = UPC_CDL_won_first_elections_flag
							}
						}
						#Rig it if you have game rules.
						if = {
							limit = {
								is_ai = yes
								OR = {
									has_game_rule = { rule = YUN_UPC_path option = YUN_UPC_PATH_SOCDEM }
									has_game_rule = { rule = YUN_UPC_path option = YUN_UPC_PATH_MARLIB }
									has_game_rule = { rule = YUN_UPC_path option = YUN_UPC_PATH_SOCLIB }
									has_game_rule = { rule = YUN_UPC_path option = YUN_UPC_PATH_SOCCON }
								}
							}
							log = "[GetLogRoot]: BoP UPC_bop_bitter_realism is active - Democratic Backsliding Mechanics skipped"
							#Do nothing - functionally disable.
						}
						#Normal
						else_if = {
							limit = {
								UPC_incumbent_is_GRA_trigger = yes
							}
							country_event = YUN.endgame.321 #A Presidential Self Coup
						}
						else = {
							country_event = YUN.endgame.322 #Fall of the CDL Government
						}
					}
					#else_if = {
					#	limit = { tag = HNN }
					#}
					#else_if = {
					#	limit = { tag = SZC }
					#}
				}
				else_if = {
					limit = {
						#This can be blocked by taking the focuses that set UPC_democratic_backsliding_blocked_flag
						tag = SZC
						has_country_flag = UPC_has_federalist_democracy_flag
						has_country_flag = UPC_depoliticise_the_military_flag
						#SZC won't backslide until after elections are over
						OR = {
							has_country_flag = UPC_GRA_won_first_elections_flag
							has_country_flag = UPC_CDL_won_first_elections_flag
						}
						#SZC Won't backslide if game rules are set
						NOT = {
							has_game_rule = { rule = SZC_UPC_path option = SZC_UPC_PATH_SOCDEM }
							has_game_rule = { rule = SZC_UPC_path option = SZC_UPC_PATH_SOCLIB }
						}
					}
					country_event = sichuan_events.621 #Hammer Striking the Anvil
				}
			}
			on_deactivate = {
			}
		}
	}

	### Higher Zeal - Idealism has its price
	side = {
		id = UPC_high_enthusiasm_side
		icon = GFX_idea_war_of_words

		range = {
			id = UPC_bop_emerging_idealism
			min = 0.00
			max = 0.30
			modifier = {
				high_command_cost_factor = 0.05
				political_advisor_cost_factor = -0.05
			}
			on_activate = {
				if = {
					limit = {
						has_country_flag = UPC_BOP_first_spawned_flag #prevents the warning effect from firing immediately.
					}
					if = {
						limit = { tag = GXC }
						country_event = { id = GXC.midgame.663 days = 3 } #The Ivory Tower and Mass Movements
					}
					else_if = {
						limit = { tag = YUN }
						country_event = { id = YUN.midgame.193 days = 3 } #Nationalism and the Federalist Movement
					}
				}
				else = {
					set_country_flag = UPC_BOP_first_spawned_flag
				}
			}
			on_deactivate = {
			}
		}

		range = {
			id = UPC_bop_growing_idealism
			min = 0.30
			max = 0.70
			modifier = {
				high_command_cost_factor = 0.10
				political_advisor_cost_factor = -0.10
				production_speed_arms_factory_factor = 0.05
				production_speed_industrial_complex_factor = 0.05
				stability_factor = -0.10
			}
			on_activate = {
				if = {
					limit = {
						has_country_flag = UPC_BOP_first_spawned_flag #prevents the warning effect from firing immediately.
					}
					if = {
						limit = { tag = GXC }
						country_event = { id = GXC.midgame.664 days = 3 } #The Democratic Movement Energises
					}
					else_if = {
						limit = { tag = YUN }
						country_event = { id = YUN.midgame.194 days = 3 } #Breaking the Elitist Mold
					}
				}
				else = {
					set_country_flag = UPC_BOP_first_spawned_flag
				}
				if = {
					limit = {
						#This can be blocked by taking the focuses that set UPC_democratic_backsliding_blocked_flag
						tag = SZC
						has_country_flag = UPC_has_federalist_democracy_flag
						NOT = { has_country_flag = UPC_depoliticise_the_military_flag }
						#SZC won't backslide until after elections are over
						OR = {
							has_country_flag = UPC_GRA_won_first_elections_flag
							has_country_flag = UPC_CDL_won_first_elections_flag
						}
						#SZC Won't backslide if game rules are set
						NOT = {
							has_game_rule = { rule = SZC_UPC_path option = SZC_UPC_PATH_SOCDEM }
							has_game_rule = { rule = SZC_UPC_path option = SZC_UPC_PATH_SOCLIB }
						}
					}
					country_event = sichuan_events.621 #Hammer Striking the Anvil
				}
			}
			on_deactivate = {
			}
		}

		range = {
			id = UPC_bop_romantic_idealism
			min = 0.70
			max = 1.00
			modifier = {
				high_command_cost_factor = 0.15
				political_advisor_cost_factor = -0.15
				production_speed_arms_factory_factor = 0.10
				production_speed_industrial_complex_factor = 0.10
				stability_factor = -0.20
			}
			on_activate = {
				if = {
					limit = {
						has_country_flag = UPC_BOP_first_spawned_flag #prevents the warning effect from firing immediately.
					}
					if = {
						limit = { tag = GXC }
						country_event = { id = GXC.midgame.665 days = 3 } #Federalist Romanticism Fractures
					}
					else_if = {
						limit = { tag = YUN }
						country_event = { id = YUN.midgame.195 days = 3 } #What am I Working For
					}
				}
				else = {
					set_country_flag = UPC_BOP_first_spawned_flag
				}
				if = {
					limit = {
						#This can be blocked by taking the focuses that set UPC_democratic_backsliding_blocked_flag
						tag = SZC
						has_country_flag = UPC_has_federalist_democracy_flag
						has_country_flag = UPC_depoliticise_the_military_flag
						#SZC won't backslide until after elections are over
						OR = {
							has_country_flag = UPC_GRA_won_first_elections_flag
							has_country_flag = UPC_CDL_won_first_elections_flag
						}
						#SZC Won't backslide if game rules are set
						NOT = {
							has_game_rule = { rule = SZC_UPC_path option = SZC_UPC_PATH_SOCDEM }
							has_game_rule = { rule = SZC_UPC_path option = SZC_UPC_PATH_SOCLIB }
						}
					}
					country_event = sichuan_events.621 #Hammer Striking the Anvil
				}
			}
			on_deactivate = {
			}
		}
	}
}
```

## `common/scripted_effects/01_China effects.txt:31–164`

```text
	#Set Up the alliances
	add_to_array = { china_possible_allies_array = SZC }
	add_to_array = { china_possible_allies_array = YUN }
	add_to_array = { china_possible_allies_array = HNN }
	add_to_array = { china_possible_allies_array = GXC }
	add_to_array = { china_possible_allies_array = SHX }
	add_to_array = { china_possible_allies_array_northwest = XSM }
	add_to_array = { china_possible_allies_array_northwest = SIK }

	#This is super annoying because set_power_balance doesnt accept variables for the set_value = <decimal>.
	hidden_effect = {
		if = { #PLACEHOLDER FOR FUTURE DEVELOPERS - Hunan and Sichuan Non-Exiles don't have UPC content thus they should not see or have the power balance
			limit = {
				NOT = {
					tag = HNN
					AND = {
						tag = SZC
						SZC_federalists_in_exile = no
					}
				}
			}
			if = {
				limit = { check_variable = { global.UPC_democratic_enthusiasm_var = 1.0 } }
				set_variable = { global.UPC_democratic_enthusiasm_var = 1.0 }
				set_power_balance = {
					id = UPC_power_balance
					set_value = 1.0
					left_side = UPC_low_enthusiasm_side
					right_side = UPC_high_enthusiasm_side
				}
			}
			else_if = {
				limit = { check_variable = { global.UPC_democratic_enthusiasm_var > 0.89 } }
				set_variable = { global.UPC_democratic_enthusiasm_var = 0.9 }
				set_power_balance = {
					id = UPC_power_balance
					set_value = 0.8
					left_side = UPC_low_enthusiasm_side
					right_side = UPC_high_enthusiasm_side
				}
			}
			else_if = {
				limit = { check_variable = { global.UPC_democratic_enthusiasm_var > 0.79 } }
				set_variable = { global.UPC_democratic_enthusiasm_var = 0.8 }
				set_power_balance = {
					id = UPC_power_balance
					set_value = 0.6
					left_side = UPC_low_enthusiasm_side
					right_side = UPC_high_enthusiasm_side
				}
			}
			else_if = {
				limit = { check_variable = { global.UPC_democratic_enthusiasm_var > 0.69 } }
				set_variable = { global.UPC_democratic_enthusiasm_var = 0.7 }
				set_power_balance = {
					id = UPC_power_balance
					set_value = 0.4
					left_side = UPC_low_enthusiasm_side
					right_side = UPC_high_enthusiasm_side
				}
			}
			else_if = {
				limit = { check_variable = { global.UPC_democratic_enthusiasm_var > 0.59 } }
				set_variable = { global.UPC_democratic_enthusiasm_var = 0.6 }
				set_power_balance = {
					id = UPC_power_balance
					set_value = 0.2
					left_side = UPC_low_enthusiasm_side
					right_side = UPC_high_enthusiasm_side
				}
			}
			else_if = {
				limit = { check_variable = { global.UPC_democratic_enthusiasm_var > 0.49 } }
				set_variable = { global.UPC_democratic_enthusiasm_var = 0.5 }
				set_power_balance = {
					id = UPC_power_balance
					set_value = 0.0
					left_side = UPC_low_enthusiasm_side
					right_side = UPC_high_enthusiasm_side
				}
			}
			else_if = {
				limit = { check_variable = { global.UPC_democratic_enthusiasm_var > 0.39 } }
				set_variable = { global.UPC_democratic_enthusiasm_var = 0.4 }
				set_power_balance = {
					id = UPC_power_balance
					set_value = -0.2
					left_side = UPC_low_enthusiasm_side
					right_side = UPC_high_enthusiasm_side
				}
			}
			else_if = {
				limit = { check_variable = { global.UPC_democratic_enthusiasm_var > 0.29 } }
				set_variable = { global.UPC_democratic_enthusiasm_var = 0.3 }
				set_power_balance = {
					id = UPC_power_balance
					set_value = -0.4
					left_side = UPC_low_enthusiasm_side
					right_side = UPC_high_enthusiasm_side
				}
			}
			else_if = {
				limit = { check_variable = { global.UPC_democratic_enthusiasm_var > 0.19 } }
				set_variable = { global.UPC_democratic_enthusiasm_var = 0.2 }
				set_power_balance = {
					id = UPC_power_balance
					set_value = -0.6
					left_side = UPC_low_enthusiasm_side
					right_side = UPC_high_enthusiasm_side
				}
			}
			else_if = {
				limit = { check_variable = { global.UPC_democratic_enthusiasm_var > 0.09 } }
				set_variable = { global.UPC_democratic_enthusiasm_var = 0.1 }
				set_power_balance = {
					id = UPC_power_balance
					set_value = -0.8
					left_side = UPC_low_enthusiasm_side
					right_side = UPC_high_enthusiasm_side
				}
			}
			else = {
				set_variable = { global.UPC_democratic_enthusiasm_var = 0.05 }
				set_power_balance = {
					id = UPC_power_balance
					set_value = -0.9
					left_side = UPC_low_enthusiasm_side
					right_side = UPC_high_enthusiasm_side
				}
			}
		}
	}
}

```

## `common/scripted_effects/01_China effects.txt:309–400`

```text
set_potential_national_government = {
	#DEV NOTE - MAKE SURE YOU DO NOT USE THIS EFFECT WITHOUT CHECKING IF CHN_no_aligned_unifier_exists_trigger is TRUE FIRST, OTHERWISE WILL DOUBLE UP TAG ALIASES

	if = {
		limit = { NOT = { has_country_flag = china_is_potential_government } }
		set_country_flag = china_is_potential_government

		if = {
			limit = {
				china_alignment_northern_zhili = yes
				NOT = { has_country_leader = { character = SHD_zhang_tianran } } #Zhang Tianran will not be zhili aligned if they are able to make a government
			}
			NZH_set_leader_effect = yes
		}
		else_if = {
			limit = {
				china_alignment_southern_zhili = yes
			}
			SZH_set_leader_effect = yes
		}
		else_if = {
			limit = {
				OR = {
					china_alignment_manchu_qing = yes
					has_country_leader = { character = SHD_zhang_tianran } #This is here to show a player if they make a government as Zhang Tianran they will be the Manchu leader
				}
			}
			MCU_set_leader_effect = yes
		}
		else_if = {
			limit = { china_alignment_fengtian = yes }
			AGJ_set_leader_effect = yes
		}
		else_if = {
			limit = { china_alignment_federalists = yes }
			UPC_set_leader_effect = yes
		}
		else_if = {
			limit = { china_alignment_right_kuomintang = yes }
			RKT_set_leader_effect = yes
		}
		else_if = {
			limit = { china_alignment_left_kuomintang = yes }
			LKT_set_leader_effect = yes
		}

		if = {
			limit = {
				NOT = { tag = NPA } #NPA already has a government name
				#is_subject = yes # For releasing a puppet china - deactivating this back again since we're releasing puppets now as provisional govs
			}
			china_set_government_tag_specific_scripted_effect = yes
		}

		every_state = {
			limit = {
				is_core_china = yes
				NOT = {
					owner = {
						is_subject_of = PREV.PREV
						china_is_governorate = yes
					}
				}
			}
			if = {
				limit = { is_claim_or_core_of_PREV = no }
				add_to_array = { PREV.china_government_claims = THIS }
				add_claim_by = PREV
			}
			if = {
				limit = { NOT = { has_variable = ambition_area_@PREV } }
				add_to_array = { PREV.china_government_ambitions = THIS }
				set_variable = { ambition_area_@PREV = 1 }
			}
		}
		hidden_effect = {
			every_state = {
				limit = {
					is_china_claim_area = yes
					is_claim_or_core_of_PREV = no
					NOT = { has_variable = ambition_area_@PREV }
				}
				add_to_array = { PREV.china_government_ambitions = THIS }
				set_variable = { ambition_area_@PREV = 1 }
			}
			CHI_warn_of_rkmt_government_effect = yes #If its a RKMT leader, effect will fire an event for CHI
			if = {
				limit = {
					OR = {
						tag = GXC
						tag = YUN
						tag = HNN
```

## `common/scripted_effects/01_China effects.txt:3015–3034`

```text
china_generic_land_reform_setup = {
	set_variable = { China_land_reform_var = 100 }
	every_state = {
		limit = {
			OR = {
				is_china_claim_area = yes
				is_core_of = MON
			}
			OR = {
				has_state_category = one
				has_state_category = two
				has_state_category = three
			}
		}
		ROOT = {
			activate_targeted_decision = { target = PREV decision = china_generic_land_reform_decision }
		}
	}
}

```

## `common/decisions/01 China decisions.txt:10680–10940`

```text
china_land_reform_decisions = {
	china_generic_land_reform_decision = {
		icon = GFX_decision_generic_agriculture

		allowed = { always = no } #activated by effect

		visible = {
			FROM = {
				is_owned_and_controlled_by = ROOT
				non_damaged_building_level = {
					building = infrastructure
					level > 2
				}
			}
		}
		available = {
			num_of_civilian_factories_available_for_projects > 0
		}

		fire_only_once = yes
		state_target = yes
		cancel_if_not_visible = yes
		cost = China_land_reform_var
		days_remove = 200

		highlight_states = {
			highlight_state_targets = { state = FROM }
		}

		ai_will_do = {
			base = 1
			modifier = {
				factor = 0
				has_political_power < 200
			}
		}

		modifier = {
			civilian_factory_use = 1
		}

		cancel_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision cancel china_generic_land_reform_decision"
		}

		complete_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision complete china_generic_land_reform_decision"
			if = {
				limit = {
					FROM = {
						OR = {
							is_core_of = SIK
							is_core_of = TIB
							is_core_of = MON
						}
					}
				}
				add_stability = -0.025
				#add_compliance = 10 - idk if adding compliance after doing land reform would be too OP but it's an option
			}
		}
		remove_effect = {
			log = "[GetLogRoot][GetLogFrom]: Decision remove china_generic_land_reform_decision"
			FROM = {
				if = {
					limit = { ROOT = { has_country_flag = KMT_conservative_land_reform_flag } }
					#Represents RKMT thinkers who believe redistribution is pointless, only real solution is increase productivity to reduce number of people needed working on farms via investments in capital goods.
					increase_state_category_by_one_level = yes
					ROOT = {
						#Kinda defaults ideologically to WHC/Soc Cons regardless of path
						if = {
							limit = { ROOT = { has_government = social_conservative } }
							set_temp_variable = { ideology_change_var = 0.025 }
							change_ruling_party_popularity = yes
						}
						else = {
							add_popularity = {
								ideology = social_conservative
								popularity = 0.010
							}
							set_temp_variable = { ideology_change_var = 0.015 }
							change_ruling_party_popularity = yes
						}
					}
				}
				else_if = {
					limit = { ROOT = { has_country_flag = KMT_set_moderate_land_reform_flag } }
					#Taiwan style land reform - aka land to the tiller, compulsatory purchases, 37.5% Rent Cap Reform, contract reforms, supervision.
					increase_state_category_by_one_level = yes
					ROOT = {
						#In most circumstances boosts soc dems, except for RKMT GXC where it boosts Soc Libs instead.
						if = {
							limit = {
								ROOT = { tag = GXC }
								china_alignment_right_kuomintang = yes
							}
							if = {
								limit = { has_government = social_liberal }
								set_temp_variable = { ideology_change_var = 0.025 }
								change_ruling_party_popularity = yes
							}
							else = {
								add_popularity = {
									ideology = social_liberal
									popularity = 0.010
								}
								set_temp_variable = { ideology_change_var = 0.015 }
								change_ruling_party_popularity = yes
							}
						}
						else = {
							if = {
								limit = { ROOT = { has_government = social_democrat } }
								set_temp_variable = { ideology_change_var = 0.025 }
								change_ruling_party_popularity = yes
							}
							else = {
								add_popularity = {
									ideology = social_democrat
									popularity = 0.010
								}
								set_temp_variable = { ideology_change_var = 0.015 }
								change_ruling_party_popularity = yes
							}
						}

						#Chen Cheng being based here
						if = {
							limit = { ROOT = { has_country_flag = YUN_chen_cheng_land_reform_begins_flag } }
							add_to_variable = { YUN_chen_cheng_land_reform_progress_var = 1 }
							if = {
								limit = { check_variable = { YUN_chen_cheng_land_reform_progress_var = 5 } }
								country_event = YUN.endgame.007 #Chen Cheng’s Land Reform
							}
						}
					}
				}
				else_if = {
					limit = { ROOT = { has_country_flag = KMT_radical_land_reform_flag } }
					#PRC style land expropriation, collectivisation, yada yada socialist stuff or other radical government inventions.
					increase_state_category_by_one_level = yes
					add_building_construction = {
						type = infrastructure
						level = 1
						instant_build = yes
					}
					ROOT = {
						#Defaults to boosting Rad Socs, except for Hu Hanmin's and I guess the Nat Pops paths.
						if = {
							limit = {
								ROOT = {
									OR = {
										has_country_leader = { character = GXC_hu_hanmin }
										has_country_leader = { character = YUN_dai_jitao }
										has_country_leader = { character = YUN_chen_lifu }
										has_country_leader = { character = YUN_he_yingqin }
									}
								}
							}
							if = {
								limit = { NOT = { has_government = authoritarian_democrat } }
								add_popularity = {
									ideology = authoritarian_democrat
									popularity = 0.010
								}
								set_temp_variable = { ideology_change_var = 0.015 }
								change_ruling_party_popularity = yes
							}
							else = {
								add_popularity = {
									ideology = authoritarian_democrat
									popularity = 0.025
								}
							}
						}
						else_if = {
							limit = {
								ROOT = {
									has_country_leader = { character = YUN_teng_jie }
								}
							}
							if = {
								limit = { ROOT = { NOT = { has_government = national_populist } } }
								add_popularity = {
									ideology = national_populist
									popularity = 0.010
								}
								set_temp_variable = { ideology_change_var = 0.015 }
								change_ruling_party_popularity = yes
							}
							else = {
								add_popularity = {
									ideology = national_populist
									popularity = 0.025
								}
							}
						}
						else = {
							if = {
								limit = { ROOT = { NOT = { has_government = radical_socialist } } }
								add_popularity = {
									ideology = radical_socialist
									popularity = 0.010
								}
								set_temp_variable = { ideology_change_var = 0.015 }
								change_ruling_party_popularity = yes
							}
							else = {
								add_popularity = {
									ideology = radical_socialist
									popularity = 0.025
								}
							}
						}
					}
				}
				else_if = {
					limit = { ROOT = { has_country_flag = KMT_total_land_reform_flag } }
					#Totalitarian treatment of the country-side, everything gets nationalised.
					increase_state_category_by_one_level = yes
					add_extra_state_shared_building_slots = 1
					add_building_construction = {
						type = infrastructure
						level = 1
						instant_build = yes
					}
					ROOT = {
						#Defaults to totalist.
						if = {
							limit = { NOT = { has_government = totalist } }
							add_popularity = {
								ideology = totalist
								popularity = 0.01
							}
							set_temp_variable = { ideology_change_var = 0.015 }
							change_ruling_party_popularity = yes
						}
						else = {
							add_popularity = {
								ideology = totalist
								popularity = 0.025
							}
						}
						add_stability = -0.03
					}
				}
				else_if = {
					limit = { ROOT = { has_country_flag = CHI_chinese_devolution_flag } }
					#Silly Silly Anarchists
					increase_state_category_by_one_level = yes
					add_extra_state_shared_building_slots = 1
					if = {
						limit = { has_resistance = yes }
						add_compliance = 20
					}
					ROOT = {
						add_popularity = {
							ideology = social_conservative
							popularity = 0.003
						}
						add_popularity = {
```

## `common/scripted_effects/KMT effects (Kuomintang Shared).txt:65–110`

```text
KMT_NRC_trade_and_autarky_effect = {
	set_country_flag = KMT_NRC_trade_and_autarky_flag
	custom_effect_tooltip = KMT_NRC_autarky_decisions_tt
}

KMT_NRC_setup_resource_effect = {
	set_country_flag = KMT_NRC_resource_flag
	custom_effect_tooltip = KMT_NRC_resource_decisions_tt
}

KMT_NRC_railroad_effect = {
	set_country_flag = KMT_NRC_railroad_flag
	custom_effect_tooltip = KMT_NRC_railroad_decisions_flag
}

KMT_set_conservative_land_reform_effect = {
	#Represents RKMT thinkers who believe redistribution is pointless, only real solution is increase productivity to reduce number of people needed working on farms via investments in capital goods.
	custom_effect_tooltip = KMT_set_conservative_land_reform_tt
	set_country_flag = KMT_conservative_land_reform_flag
	set_variable = { China_land_reform_var = 35 }
}
KMT_set_moderate_land_reform_effect = {
	#Taiwan style land reform - aka land to the tiller, compulsatory purchases, 37.5% Rent Cap Reform, contract reforms, supervision.
	custom_effect_tooltip = KMT_set_moderate_land_reform_tt
	set_country_flag = KMT_set_moderate_land_reform_flag
	set_variable = { China_land_reform_var = 75 }
}
KMT_set_radical_land_reform_effect = {
	#PRC style land expropriation, collectivisation, yada yada socialist stuff or other radical government inventions.
	custom_effect_tooltip = KMT_set_radical_land_reform_tt
	set_country_flag = KMT_radical_land_reform_flag
	set_variable = { China_land_reform_var = 50 }
}
KMT_set_total_land_reform_effect = {
	#Totalitarian treatment of the country-side, everything gets nationalised.
	custom_effect_tooltip = KMT_set_total_land_reform_tt
	set_country_flag = KMT_total_land_reform_flag
	set_variable = { China_land_reform_var = 100 }
}

#Zeal Effects
RKT_add_zeal_small_effect = {
	add_to_variable = {
		global.RKT_revolutionary_zeal_var = {
			value = 0.01
			clamp = { min = { value = global.RKT_revolutionary_zeal_var multiply = -1 } max = { value = 1 subtract = global.RKT_revolutionary_zeal_var } }
```

## `common/on_actions/on_actions_Federalist_China.txt:1–159`

```text
on_actions = {
	on_peaceconference_ended = {
		effect = {
			if = {
				limit = {
					tag = GXC
					china_is_aligned_with_federalists = yes
				}
				#Li Jishen and KMT Defectors
				if = {
					limit = {
						owns_state = 613 #Nanjing
						owns_state = 1046 #Longyan (For MinGan significance - Fujian)
						owns_state = 1044 #Nanchang (For MinGan significance - Jiangxi)
						ANQ = { exists = no }
						LEP = { exists = no }
						CHI = { exists = no }
					}
					country_event = { id = GXC.midgame.680 days = 7 } #Li Jishen and the KMT Defectors
				}
			}
			if = {
				limit = {
					tag = UPC
				}
				if = {
					limit = {
						OR = {
							GXC_is_phase_3_trigger = yes
							GXC_is_phase_4_trigger = yes
							GXC_is_phase_5_trigger = yes
							YUN_is_phase_3_trigger = yes
							YUN_is_phase_4_trigger = yes
							YUN_is_phase_5_trigger = yes
							SZC_federalists_in_exile = yes
						}
					}
					#Zhejiang Federalists
					if = {
						limit = {
							owns_state = 613 #Nanjing
							owns_state = 596 #Hangzhou (Zhejiang)
							ANQ = { exists = no }
							LEP = { exists = no }
							CHI = { exists = no }
						}
						country_event = { id = UPC.digestionevents.001 days = 3 } #The Zhejiang Federalists
					}
					#Hunan Federalists
					if = {
						limit = {
							owns_state = 602 #Changsha
							HNN = {
								OR = {
									exists = no
									AND = {
										exists = yes
										china_is_aligned_with_federalists = no
									}
								}
							}
						}
						country_event = { id = UPC.digestionevents.002 days = 3 } #The Hunan Federalists
					}
					#Yunnan Federalists
					if = {
						limit = {
							owns_state = 325 #Kunming
							YUN = {
								OR = {
									exists = no
									AND = {
										exists = yes
										china_alignment_federalists = no
									}
								}
							}
						}
						country_event = { id = UPC.digestionevents.003 days = 3 } #Entering the King's Domain
					}
					#Guizhou Federalists
					if = {
						limit = {
							NOT = { tag = YUN } #Yunnan already backs Liu Xianqian
							owns_state = 603 #Guiyang
							HNN = {
								OR = {
									exists = no
									AND = {
										exists = yes
										china_alignment_federalists = no
									}
								}
							}
							YUN = {
								OR = {
									exists = no
									AND = {
										exists = yes
										china_alignment_federalists = no
									}
								}
							}
						}
						country_event = { id = UPC.digestionevents.004 days = 3 } #Breaking Qian from Dian
					}
					#Sichuan Federalists
					if = {
						limit = {
							owns_state = 650 #Chongqing
							SZC = {
								OR = {
									exists = no
									AND = {
										exists = yes
										china_is_aligned_with_federalists = no
									}
								}
							}
						}
						country_event = { id = UPC.digestionevents.005 days = 3 } #Federalism's Cadres in the Red River Basin
					}
					#Guangxi Federalists
					if = {
						limit = {
							owns_state = 594 #Nanning
							GXC = {
								OR = {
									exists = no
									AND = {
										exists = yes
										china_is_aligned_with_federalists = no
									}
								}
							}
						}
						country_event = { id = UPC.digestionevents.006 days = 3 } #In the Land of Rivers and Valleys
					}
					#Guangdong Federalists
					if = {
						limit = {
							owns_state = 592 #Guangzhou
							GXC = {
								OR = {
									exists = no
									AND = {
										exists = yes
										china_alignment_federalists = no
									}
								}
							}
						}
						country_event = { id = UPC.digestionevents.007 days = 3 } #Old Allies and the Crown Jewel
					}
				}
			}
		}
	}
}
```

## `common/characters/GXC characters.txt:1800–1880`

```text
			}
			visible = {
				if = {
					limit = { ROOT = { original_tag = GXC } }
					has_country_flag = GXC_zhang_tailei_advisor_flag
				}
			}
			traits = { KR_social_revolutionary }
			on_add = {
				if = {
					limit = { ROOT = { original_tag = CHI } }
					custom_effect_tooltip = CHI_add_lcs_aligned_advisor_tt
					hidden_effect = { CHI_LCS_small_effect = yes }
				}
				else_if = {
					limit = { ROOT = { tag = GXC } }
					custom_effect_tooltip = GXC_add_spr_aligned_advisor_tt
					hidden_effect = { GXC_SPR_small_effect = yes }
				}
			}
		}
	}
###- GFA -###
	#彭湃
	GXC_peng_pai = {
		name = GXC_peng_pai
		portraits = {
			civilian = {
				small = GFX_portrait_GXC_peng_pai_civilian_small
				large = GFX_portrait_GXC_peng_pai_civilian_large
			}
		}
		country_leader = {
			desc = GXC_peng_pai_leader_desc
			ideology = radical_socialist_subtype
			traits = { CHN_left_kuomintang_aligned }
		}
		advisor = {
			slot = political_advisor
			idea_token = GXC_peng_pai_advisor
			available = {
				is_country_leader = no
			}
			visible = {
				if = {
					limit = { ROOT = { original_tag = GXC } }
					has_country_flag = GXC_LKMT_satellite_narrative_flag
				}
			}
			traits = { KR_peasant_populist_3 }
			on_add = {
				if = {
					limit = { ROOT = { tag = GXC } }
					custom_effect_tooltip = GXC_add_gfa_aligned_advisor_tt
					hidden_effect = { GXC_GPA_medium_effect = yes }
				}
			}
		}
	}
	GXC_yang_yin = {
		name = GXC_yang_yin
		portraits = {
			civilian = {
				small = GFX_portrait_GXC_yang_yin_civilian_small
			}
		}
		advisor = {
			slot = second_in_command
			idea_token = GXC_yang_yin_sic
			traits = { KR_syndicalist_visionary_sic }
			cost = 0
			can_be_fired = no
		}
	}
	#古大存
	GXC_gu_dacun = {
		name = GXC_gu_dacun
		portraits = {
			army = {
				small = GFX_portrait_GXC_gu_dacun_army_small
				large = GFX_portrait_GXC_gu_dacun_army_large
```

## `history/countries/GXC - Liangguang.txt:390–445`

```text
recruit_character = GXC_deng_zhongxia
GXC_deng_zhongxia = {
	china_set_character_alignment_left_kuomintang = yes
	set_character_flag = GXC_SPO_character_flag
}
recruit_character = GXC_yan_hanzhang
GXC_yan_hanzhang = {
	set_character_flag = GXC_SPO_character_flag
	set_character_flag = CHN_original_unit_leader
	retire = yes #Retire at start, comes in focus
}
recruit_character = GXC_zeng_sheng
GXC_zeng_sheng = {
	set_character_flag = GXC_SPO_character_flag
	set_character_flag = CHN_original_unit_leader
	retire = yes #Retire at start, comes in focus
}
recruit_character = GXC_zhang_tailei
GXC_zhang_tailei = {
	china_set_character_alignment_left_kuomintang = yes
	set_character_flag = GXC_SPR_character_flag
}

#Guangdong Farmer's Association
recruit_character = GXC_peng_pai
GXC_peng_pai = {
	china_set_character_alignment_left_kuomintang = yes
	set_character_flag = GXC_GFA_character_flag
}
recruit_character = GXC_yang_yin
GXC_yang_yin = {
	china_set_character_alignment_left_kuomintang = yes
	set_character_flag = GXC_GFA_character_flag
	retire = yes #Recruited in Narrative
}
recruit_character = GXC_gu_dacun
GXC_gu_dacun = {
	set_character_flag = GXC_GFA_character_flag
	set_character_flag = CHN_original_unit_leader
	retire = yes #Recruited in Narrative
}
recruit_character = GXC_tan_furen
GXC_tan_furen = {
	set_character_flag = GXC_GFA_character_flag
	set_character_flag = CHN_original_unit_leader
	retire = yes #Recruited in Narrative
}
recruit_character = GXC_shen_dingyi
GXC_shen_dingyi = {
	set_character_flag = GXC_GFA_character_flag
	retire = yes #Recruited in Narrative
}
recruit_character = GXC_wei_baqun
GXC_wei_baqun = {
	set_character_flag = GXC_GFA_character_flag
	set_character_flag = CHN_original_unit_leader
```

## `common/ideas/GXC ideas (Liangguang).txt:690–825`

```text
			picture = DEI_solid_foodsystem
			allowed = { always = no }
			allowed_civil_war = { always = yes }
			modifier = {
				monthly_population = -0.2
				stability_factor = -0.05
				war_support_factor = -0.1
			}
		}
		GXC_agricultural_reform_idea2 = {
			on_add = { log = "[GetLogRoot]: add idea GXC_agricultural_reform_idea2" }
			picture = DEI_solid_foodsystem
			allowed = { always = no }
			modifier = {
				consumer_goods_factor = 0.1
				monthly_population = -0.3
				stability_factor = -0.15
				war_support_factor = -0.2
			}
		}
		GXC_agricultural_reform_idea3 = {
			on_add = { log = "[GetLogRoot]: add idea GXC_agricultural_reform_idea3" }
			picture = DEI_solid_foodsystem
			allowed = { always = no }
			modifier = {
				consumer_goods_factor = 0.1
				monthly_population = -0.15
				stability_factor = -0.05
				war_support_factor = -0.1
			}
		}
		GXC_agricultural_reform_idea4a = {
			on_add = { log = "[GetLogRoot]: add idea GXC_agricultural_reform_idea4a" }
			picture = DEI_solid_foodsystem
			allowed = { always = no }
			modifier = {
				consumer_goods_factor = -0.05
				stability_factor = 0.05
				global_building_slots_factor = 0.05
			}
		}
		GXC_agricultural_reform_idea4b = {
			on_add = { log = "[GetLogRoot]: add idea GXC_agricultural_reform_idea4b" }
			picture = DEI_solid_foodsystem
			allowed = { always = no }
			modifier = {
				monthly_population = -0.05
				stability_factor = 0.05
				production_speed_infrastructure_factor = 0.05
			}
		}
		GXC_agricultural_reform_idea5a = {
			on_add = { log = "[GetLogRoot]: add idea GXC_agricultural_reform_idea5a" }
			picture = DEI_solid_foodsystem
			allowed = { always = no }
			modifier = {
				consumer_goods_factor = -0.15
				monthly_population = 0.2
				stability_factor = 0.1
				war_support_factor = 0.1
				global_building_slots_factor = 0.05
			}
		}
		GXC_agricultural_reform_idea5b = {
			on_add = { log = "[GetLogRoot]: add idea GXC_agricultural_reform_idea5b" }
			picture = DEI_solid_foodsystem
			allowed = { always = no }
			modifier = {
				consumer_goods_factor = -0.15
				monthly_population = 0.1
				stability_factor = 0.15
				war_support_factor = 0.15
				production_speed_buildings_factor = 0.05
			}
		}
		GXC_guangdong_cooperative_idea = {
			on_add = { log = "[GetLogRoot]: add idea GXC_guangdong_cooperative_idea" }
			picture = generic_syndicalist_worker
			allowed = { always = no }
			modifier = {
				production_factory_efficiency_gain_factor = 0.15
			}
		}
		GXC_corvee_labour_system_idea = {
			on_add = { log = "[GetLogRoot]: add idea GXC_corvee_labour_system_idea" }
			picture = generic_production_bonus
			allowed = { always = no }
			modifier = {
				production_speed_buildings_factor = 0.15
				war_support_weekly = -0.005
				production_factory_max_efficiency_factor = 0.1
			}
		}
		GXC_peasant_and_autarkic_reform = {
			on_add = { log = "[GetLogRoot]: add idea GXC_peasant_and_autarkic_reform" }
			picture = POL_successful_four_year_plan
			allowed = { always = no }
			cancel = {
				china_is_the_unifier_of_china_trigger = yes
			}
			on_remove = {
				country_event = { id = GXC.lategame.200 days = 3 } #Liangguang Beyond Its Borders
			}
			modifier = {
				consumer_goods_factor = -0.2
				monthly_population = 0.25
				stability_factor = 0.15
				war_support_factor = 0.15
				production_speed_buildings_factor = 0.1
				global_building_slots_factor = 0.1
				production_factory_efficiency_gain_factor = 0.1
				production_factory_max_efficiency_factor = 0.2
			}
		}
		GXC_peasant_and_free_trade_reform = {
			on_add = { log = "[GetLogRoot]: add idea GXC_peasant_and_free_trade_reform" }
			picture = POL_successful_four_year_plan
			allowed = { always = no }
			cancel = {
				china_is_the_unifier_of_china_trigger = yes
			}
			on_remove = {
				country_event = { id = GXC.lategame.200 days = 3 } #Liangguang Beyond Its Borders
			}
			modifier = {
				consumer_goods_factor = -0.3
				monthly_population = 0.25
				stability_factor = 0.15
				war_support_factor = 0.15
				production_speed_buildings_factor = 0.1
				production_factory_efficiency_gain_factor = 0.2
				production_factory_max_efficiency_factor = 0.1
			}
		}
		GXC_modernized_and_autarkic_reform = {
			on_add = { log = "[GetLogRoot]: add idea GXC_modernized_and_autarkic_reform" }
```

