# UPC events twindragonevents — 7 definitions

Stock KR snapshot. Full original relevant localisation and script blocks. Links are static references, not a proof of runtime reachability. Scope and branches must be read in the actual code. [Contents](README.md).

| ID | Localised title | Line |
|---|---|---:|
| [UPC.twindragonevents.001](#upctwindragonevents001) | An Offer From a Marshal | 5148 |
| [UPC.twindragonevents.002](#upctwindragonevents002) | [FROM.GetLeader] Accepts Alliance! | 5237 |
| [UPC.twindragonevents.003](#upctwindragonevents003) | [FROM.GetLeader] Declines Alliance! | 5264 |
| [UPC.twindragonevents.004](#upctwindragonevents004) | [FROM.GetLeader] Submits to [FROM.FROM.Capital.GetCapitalVictoryPointName] | 5283 |
| [UPC.twindragonevents.005](#upctwindragonevents005) | Unification On Equal Terms | 5299 |
| [UPC.twindragonevents.006](#upctwindragonevents006) | The [FROM.GetAdjective] Revolt | 5453 |
| [UPC.twindragonevents.007](#upctwindragonevents007) | The Federalist Compromise | 5512 |

---

<a id="upctwindragonevents001"></a>
## An Offer From a Marshal — `UPC.twindragonevents.001`

`events/UPC events (Federalist China).txt:5148–5235`

**`UPC.twindragonevents.001.a`** (03 Federalist China l_english.yml:1417)

To unite the nation through words is a noble thing.

**`UPC.twindragonevents.001.b`** (03 Federalist China l_english.yml:1418)

The North and South could never reconcile.

**`UPC.twindragonevents.001.d`** (03 Federalist China l_english.yml:1416)

Ever since the fallout of the Xinhai Revolution, the North and South of the nation have continuously made attempts to bridge the monumental divide between their common sensibilities. At the end of Xinhai, Yuan Shikai and Sun Yat-sen sent their representatives to promulgate the Beiyang Republic. In the Warlord Era, various figures met intermittently to conduct the infamous North-South Peace Talks, to little success. In 1925, Sun Yat-sen and the Kuomintang attended Duan Qirui's National Unification Conference, which again sputtered into irrelevant bickering and served as pre-amble for the Northern Expedition. Only under coercion through force of arms was the North, under the Zhili, able to subjugate the South.

But folly and utopianism continues to loom large in the minds of many of China's leading figures, intermixed with pragmatism and opportunism. Of such a variety of offers is that of the most recent set of messages from [FNG.GetLeader], with some of his private envoys having even travelled all the way to [ROOT.Capital.GetCapitalVictoryPointName], requesting an audience with [ROOT.GetLeader]. Under dire circumstances of a war of national preservation, it would appear that attempts rekindle North-South unity have emerged once more.

The terms, as proposed by the Northern representatives, and their accompanying messages, are fairly simple. In layman's terms, [ROOT.GetLeader]'s administration and his allies would place themselves under the nominal jurisdiction of the Anguojun, and in-exchange, various promised reforms and political amendments, alongside assurances of autonomy, would be implemented after national unification.

Naturally, such an offer is enticing, for it would prevent another bloody feud in a nation so marred by eternal conflict. But the words and promises of an unscrupulous Northerner can hardly be binding, and it takes a lot to trust a militarist so keen on his self-aggrandisement.

**`UPC.twindragonevents.001.t`** (03 Federalist China l_english.yml:1415)

An Offer From a Marshal

**Incoming references (1)**

- [UPC_twin_dragons_united_by_chance](UPC_decisions.md#upc_twin_dragons_united_by_chance) · `common/decisions/UPC decisions (Federalist China).txt:1761` — `FROM = { country_event = { id = UPC.twindragonevents.001 days = 3 } }`

**Outgoing indexed references:** [UPC.twindragonevents.002](UPC_events_twindragonevents.md#upctwindragonevents002), [UPC.twindragonevents.003](UPC_events_twindragonevents.md#upctwindragonevents003), [UPC.twindragonevents.004](UPC_events_twindragonevents.md#upctwindragonevents004)

**Original script (complete definition)**

```text
country_event = { #An Offer From a Marshal
	id = UPC.twindragonevents.001
	title = UPC.twindragonevents.001.t
	desc = UPC.twindragonevents.001.d

	picture = GFX_report_event_FNG_zhang_zuolin_1
	is_triggered_only = yes #Triggered by decision UPC_twin_dragons_united_by_chance
	trigger = {
		NOT = { has_war_with = FNG }
	}
	fire_only_once = yes

	option = {
		log = "[GetLogInfo]: event UPC.twindragonevents.001 option UPC.twindragonevents.001.a"
		name = UPC.twindragonevents.001.a #To unite the nation through words is a noble thing.
		ai_chance = {
			base = 30
			modifier = { #Measure Military Strength
				factor = 2
				strength_ratio = {
					tag = FROM
					ratio < 0.75
				}
			}
			modifier = { #Measure Military Strength
				factor = 3
				strength_ratio = {
					tag = FROM
					ratio < 0.5
				}
			}
			modifier = { #If FNG dwarfs Federalist industry
				factor = 3
				ic_ratio = {
					tag = FROM
					ratio < 0.5
				}
			}
		}
		effect_tooltip = { FROM = { china_puppet_ROOT_effect = yes } }
		set_country_flag = FNG_twin_dragon_subjugation_flag
		hidden_effect = {
			FROM = { country_event = { id = UPC.twindragonevents.002 days = 3 } }
			every_subject_country = {
				country_event = { id = UPC.twindragonevents.004 days = 3 }
			}
		}
	}
	option = {
		log = "[GetLogInfo]: event UPC.twindragonevents.001 option UPC.twindragonevents.001.b"
		name = UPC.twindragonevents.001.b #The North and South could never reconcile.
		ai_chance = {
			base = 70
			modifier = { #Measure Military Strength
				factor = 2
				strength_ratio = {
					tag = FROM
					ratio > 1.3
				}
			}
			modifier = { #Measure Military Strength
				factor = 3
				strength_ratio = {
					tag = FROM
					ratio > 2
				}
			}
			modifier = { #Measure # of Fed Puppets
				factor = 3
				num_subjects > 2
			}
			modifier = { #Measure # of Fed Puppets
				factor = 5
				num_subjects > 4
			}
			modifier = {
				factor = 0
				has_game_rule = { rule = FNG_path option = FNG_PATH_TWIN_DRAGONS_AUTDEM }
			}
		}
		add_opinion_modifier = {
			target = FROM
			modifier = KR_outraged
		}
		add_war_support = -0.10
		FROM = { hidden_effect = { country_event = { id = UPC.twindragonevents.003 days = 3 } } }
	}
}
```


---

<a id="upctwindragonevents002"></a>
## [FROM.GetLeader] Accepts Alliance! — `UPC.twindragonevents.002`

`events/UPC events (Federalist China).txt:5237–5262`

**`UPC.twindragonevents.002.a`** (03 Federalist China l_english.yml:1422)

Now, are we men of our word?

**`UPC.twindragonevents.002.d`** (03 Federalist China l_english.yml:1421)

Miraculously, it would appear that better minds and braver men have prevailed over political divisions and regional sentiments. Promising [FROM.GetLeader] a variety of reforms down-the-line, and of assuring their prestige and autonomy within the new Republic, we have managed to somewhat officially sanction their role as constituents of the Anguojun. Whilst this means very little at the present moment, it signifies both a new leaf for Chinese diplomacy, and assurances of their prospective loyalty upon the arrival of National Unification. However, this is all staked upon the fulfillment of our promises, something [FROM.GetLeader] and his allies will undoubtedly hold [ROOT.GetLeader] to.

**`UPC.twindragonevents.002.t`** (03 Federalist China l_english.yml:1420)

[FROM.GetLeader] Accepts Alliance!

**Incoming references (1)**

- [UPC.twindragonevents.001](UPC_events_twindragonevents.md#upctwindragonevents001) · `events/UPC events (Federalist China).txt:5190` — `FROM = { country_event = { id = UPC.twindragonevents.002 days = 3 } }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
country_event = { #[FROM.GetLeader] Accepts Alliance!
	id = UPC.twindragonevents.002
	title = UPC.twindragonevents.002.t
	desc = UPC.twindragonevents.002.d

	picture = GFX_report_event_FNG_zhang_zuolin_2
	is_triggered_only = yes #Triggered by UPC.twindragonevents.002.a
	fire_only_once = yes

	option = {
		log = "[GetLogInfo]: event UPC.twindragonevents.002 option UPC.twindragonevents.002.a"
		name = UPC.twindragonevents.002.a #Now, are we men of our word?
		china_puppet_FROM_effect = yes
		hidden_effect = {
			FROM = {
				if = {
					limit = {
						original_tag = GXC
						china_is_aligned_with_federalists = yes
					}
					set_cosmetic_tag = GXC_UPC_warlord_cosmetic
				}
			}
		}
	}
}
```


---

<a id="upctwindragonevents003"></a>
## [FROM.GetLeader] Declines Alliance! — `UPC.twindragonevents.003`

`events/UPC events (Federalist China).txt:5264–5281`

**`UPC.twindragonevents.003.a`** (03 Federalist China l_english.yml:1426)

This is their mistake to make.

**`UPC.twindragonevents.003.d`** (03 Federalist China l_english.yml:1425)

It would appear that like all attempts before it, any prospect of peaceful unification by the North and South cannot be ushered in through force of words alone. Even under such dire conditions such as the prospective annihilation by the hands of Tokyo, personalities and differences have prevailed over national unity. Whilst the war continues to rage, it would appear that we must fight with one-hand tied behind our backs, for preparation against the ambitions of [ROOT.GetLeader] and his cronies.

**`UPC.twindragonevents.003.t`** (03 Federalist China l_english.yml:1424)

[FROM.GetLeader] Declines Alliance!

**Incoming references (1)**

- [UPC.twindragonevents.001](UPC_events_twindragonevents.md#upctwindragonevents001) · `events/UPC events (Federalist China).txt:5233` — `FROM = { hidden_effect = { country_event = { id = UPC.twindragonevents.003 days = 3 } } }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
country_event = { #[FROM.GetLeader] Declines Alliance!
	id = UPC.twindragonevents.003
	title = UPC.twindragonevents.003.t
	desc = UPC.twindragonevents.003.d

	picture = GFX_report_event_FNG_tang_yulin_staff
	is_triggered_only = yes #Triggered by UPC.twindragonevents.001.b
	fire_only_once = yes

	option = {
		log = "[GetLogInfo]: event UPC.twindragonevents.003 option UPC.twindragonevents.003.a"
		name = UPC.twindragonevents.003.a #This is their mistake to make.
		add_opinion_modifier = {
			target = FROM
			modifier = KR_outraged
		}
	}
}
```


---

<a id="upctwindragonevents004"></a>
## [FROM.GetLeader] Submits to [FROM.FROM.Capital.GetCapitalVictoryPointName] — `UPC.twindragonevents.004`

`events/UPC events (Federalist China).txt:5283–5297`

**`UPC.twindragonevents.004.a`** (03 Federalist China l_english.yml:1430)

We must remain united...

**`UPC.twindragonevents.004.d`** (03 Federalist China l_english.yml:1429)

Uniting the once fairly disparate provincial movements of China has been nothing short of a Herculean task, and yet surprisingly recent efforts have blossomed into something of an informal arrangement of genuine intent. [FROM.GetLeader], recognised as the national flagbearer of such a movement, has managed to cooperate with various figures from provincial governors to national personalities to see the conclusion of the Chinese unification where it had failed in the 1920s. And for his part, [ROOT.GetLeader] has played a crucial role in the injection of momentum into the second rebound of Chinese unity.

And it would appear that they are not the only force keen to parley with words. Oft derided as Japanese lackeys, traitors, isolated functionaries, or spent wastrels, the Fengtian Clique of the Northeast has seen itself resurge in prominence as of recent. Effectively the boogeyman of Beijing, they have finally managed to secure the city for a third time in recent history.

Amongst all the fanfare, forced or willing, a curious flurry of messages and envoys have been seen descending from the Northern militarists, descended to meet with representatives of [FROM.GetLeader]. Whilst few within our own administration through that much would emerge from this contact, perhaps merely wartime protocols against the foreign imperialists, it would appear it has bloomed into something more. With promises of political reform in the future, the Anguojun has placed itself as the nominal overlords not only [FROM.GetLeader], but by extension [ROOT.GetLeader] too, without much say in the matter.

**`UPC.twindragonevents.004.t`** (03 Federalist China l_english.yml:1428)

[FROM.GetLeader] Submits to [FROM.FROM.Capital.GetCapitalVictoryPointName]

**Incoming references (1)**

- [UPC.twindragonevents.001](UPC_events_twindragonevents.md#upctwindragonevents001) · `events/UPC events (Federalist China).txt:5192` — `country_event = { id = UPC.twindragonevents.004 days = 3 }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
country_event = { #[FROM.GetLeader] Submits to [FROM.FROM.Capital.GetCapitalVictoryPointName]
	id = UPC.twindragonevents.004
	title = UPC.twindragonevents.004.t
	desc = UPC.twindragonevents.004.d
	picture = GFX_report_event_FNG_zhang_xueliang_6

	is_triggered_only = yes #Triggered by event UPC.twindragonevents.002.a

	trigger = { is_subject_of = FNG }

	option = {
		log = "[GetLogInfo]: event UPC.twindragonevents.004 option UPC.twindragonevents.004.a"
		name = UPC.twindragonevents.004.a #The Federalist movement must remain united...
	}
}
```


---

<a id="upctwindragonevents005"></a>
## Unification On Equal Terms — `UPC.twindragonevents.005`

`events/UPC events (Federalist China).txt:5299–5451`

**`UPC.twindragonevents.005.a`** (03 Federalist China l_english.yml:1434)

They can hardly be trusted!

**`UPC.twindragonevents.005.b`** (03 Federalist China l_english.yml:1435)

Wait our turn...

**`UPC.twindragonevents.005.c`** (03 Federalist China l_english.yml:1436)

Let us work together, for a better future.

**`UPC.twindragonevents.005.d`** (03 Federalist China l_english.yml:1433)

Bringing unification to China has been no easy task, and yet it would appear that the consistent, ever-present rival of the Zhili Government has finally emerged on top. Residing within their Northeast sanctuary, and backed by the Japanese, the Fengtian government has finally, for the third time, retaken Beijing. Running through the consequences of national unification, their government has been beset with critical economic shortcomings, and a wasteland of political support; few have forgotten the reputation of Fengtian's aficionados.

Furthermore, it would appear that despite Marshal Zhang's best efforts, the fracturing Anguojun alliance has begun to tear itself apart. With the ambitions of Tokyo intermixed, a rapidly unfolding tornado of political rivalry and infighting has emerged under the Five Banner flag. The Shikan Clique, the Communications Clique, Recovery League, various democrats and other smaller cliques have all begun to feud over patronage positions and the direction of the government.

Suffice to say, having been the largest bloc of non-descript affiliates of the Anguojun, there has been an increasing sense of resentment brewing in the South. Having hitched themselves under national duress to the Anguojun, it would appear they have become oft forgettin in the affairs of Beijing. With the unique position of Fengtian weakness on the playing field, many in [ROOT.GetLeader]'s government have advised a rebellion, or revolt, of sorts. For the South and North could never truly be united by mere frivolous peace talks.

**`UPC.twindragonevents.005.t`** (03 Federalist China l_english.yml:1432)

Unification On Equal Terms

**Incoming references (3)**

- external · `events/FNG events (Fengtian).txt:13366` — `country_event = { id = UPC.twindragonevents.005 days = 5 }`
- external · `common/national_focus/FNG focus (Fengtian).txt:2539` — `country_event = { id = UPC.twindragonevents.005 days = 3 }`
- external · `common/national_focus/FNG focus (Fengtian).txt:2694` — `country_event = { id = UPC.twindragonevents.005 days = 3 }`

**Outgoing indexed references:** [UPC.twindragonevents.006](UPC_events_twindragonevents.md#upctwindragonevents006), [UPC.twindragonevents.007](UPC_events_twindragonevents.md#upctwindragonevents007)

**Original script (complete definition)**

```text
country_event = { #Unification On Equal Terms
	id = UPC.twindragonevents.005
	title = UPC.twindragonevents.005.t
	desc = UPC.twindragonevents.005.d
	picture = GFX_report_event_FNG_anguojun_confrence

	is_triggered_only = yes #Triggered by event UPC.twindragonevents.002.a

	trigger = { is_subject_of = FNG }

	option = {
		log = "[GetLogInfo]: event UPC.twindragonevents.005 option UPC.twindragonevents.005.a"
		name = UPC.twindragonevents.005.a #They can hardly be trusted!
		trigger = {
			china_compatible_alignment_to_FROM = no
		}
		ai_chance = {
			base = 30
			modifier = {
				factor = 2
				strength_ratio = {
					tag = FNG
					ratio > 1.25
				}
			}
			modifier = {
				factor = 2
				ic_ratio = {
					tag = FNG
					ratio > 0.8
				}
			}
			modifier = {
				factor = 0.1
				has_opinion_modifier = KR_approves_of_govt
			}
			modifier = {
				factor = 0
				has_game_rule = { rule = FNG_path option = FNG_PATH_TWIN_DRAGONS_AUTDEM }
			}
			modifier = {
				add = 1000 #Guaranteed to revolt if betrayed by FNG
				FNG = {
					OR = {
						has_completed_focus = FNG_clear_cut_political_economics
						has_completed_focus = FNG_commencing_true_recovery
					}
				}
			}
		}
		china_break_puppet_effect = yes
		set_potential_national_government = yes
		china_enable_alliances_decisions = yes
		china_enable_all_demand_submission_decisions = yes
		if = {
			limit = { can_declare_war_on = FROM }
			create_wargoal = {
				target = FROM
				type = topple_government
			}
		}

		hidden_effect = {
			every_other_country = {
				limit = { is_chinese_tag = yes }
				country_event = { id = UPC.twindragonevents.006 days = 1 } #The [FROM.Adjective] Revolt
			}
		}
	}

	option = {
		log = "[GetLogInfo]: event UPC.twindragonevents.005 option UPC.twindragonevents.005.b"
		name = UPC.twindragonevents.005.b #Wait our turn...
		trigger = {
			china_compatible_alignment_to_FROM = no
			NOT = { has_country_flag = FNG_twin_dragon_subjugation_flag }
		}
		ai_chance = {
			base = 30
			modifier = {
				factor = 2
				strength_ratio = {
					tag = FNG
					ratio > 1.25
				}
			}
			modifier = {
				factor = 2
				ic_ratio = {
					tag = FNG
					ratio > 0.8
				}
			}
			modifier = {
				factor = 0.1
				has_opinion_modifier = KR_approves_of_govt
			}
			modifier = {
				factor = 0
				has_game_rule = { rule = FNG_path option = FNG_PATH_TWIN_DRAGONS_AUTDEM }
			}
		}
		add_political_power = 15
	}

	option = {
		log = "[GetLogInfo]: event UPC.twindragonevents.005 option UPC.twindragonevents.005.c"
		name = UPC.twindragonevents.005.c #Let us work together, for a better future.
		trigger = {
			OR = {
				china_compatible_alignment_to_FROM = yes
				has_country_flag = FNG_twin_dragon_subjugation_flag
			}
		}
		ai_chance = {
			base = 70
			modifier = {
				factor = 2
				strength_ratio = {
					tag = FNG
					ratio < 0.80
				}
			}
			modifier = {
				factor = 2
				ic_ratio = {
					tag = FNG
					ratio < 0.5
				}
			}
			modifier = {
				factor = 10
				has_opinion_modifier = KR_approves_of_govt #Yeah there's plenty of room for cheese but it's whatever
			}
		}
		if = {
			limit = {
				tag = UPC
			}
			hidden_effect = {
				ROOT = { save_global_event_target_as = FNG_federalist_leader }
				FNG = { country_event = { id = UPC.twindragonevents.007 days = 3 } } #The Federalist Compromise
			}
		}
		else = {
			effect_tooltip = { china_integrate_ally_effect = yes }
			hidden_effect = {
				FNG = { country_event = { id = china_events.191 days = 3 } } #[FROM.Adjective] Joins Our Government
			}
		}
		FNG = { change_tag_from = ROOT }
	}
}
```


---

<a id="upctwindragonevents006"></a>
## The [FROM.GetAdjective] Revolt — `UPC.twindragonevents.006`

`events/UPC events (Federalist China).txt:5453–5510`

**`UPC.twindragonevents.006.a`** (03 Federalist China l_english.yml:1442)

They can't betray us, if we betray them first!

**`UPC.twindragonevents.006.b`** (03 Federalist China l_english.yml:1443)

It was never going to work.

**`UPC.twindragonevents.006.c`** (03 Federalist China l_english.yml:1444)

My loyalty was to the republic! To democracy!

**`UPC.twindragonevents.006.d.npa`** (03 Federalist China l_english.yml:1440)

$UPC.twindragonevents.006.d.start$

Feeling incensed due to a seeming betrayal of the priorities of the South for petty infighting within the Northern political establishment, [FROM.GetLeader] and the [FROM.GetRulingParty] have managed to rally a banner all too similar to the numerous Southern governments that precede them: Southern opposition to Northern Conservativism and corruption. Initially allied under terms of the War against Foreign Imperialists, it truly appears that only fools would believe in the ability to bridge North and South on words alone.

**`UPC.twindragonevents.006.d.start`** (03 Federalist China l_english.yml:1439)

Following the realisation of Anguojun unification of China, the various cliques and power-holders in China's restored republic have begun to scramble for power and support across the country. Within regionalist sentiment lies a fear of growing government centralisation, corruption within the government ranks (all too well known to the Northeasterners), and a fear of dominance from Dongbei political cliques. With [FROM.GetLeader]'s supporters willing to back their claims with arms, a civil war is likely underway.

The Central Government of course is expected to have a major advantage, controlling China's major cities and commanding international legitimacy (at least for now) which as given them greater access to loans as well as a larger tax and manpower base to draft an army. The centralised Anguojun however still holds many disloyal regionalists within its ranks. Furthermore, [FROM.GetAdjective] regionalists are confident in the abilities of their forces and expect that others will rise up against the tyrannical dictatorship of the Central Government. And China is no stranger to upsets. What both sides can agree on, however, is that they will not tolerate another warlord era.

**`UPC.twindragonevents.006.d.upc`** (03 Federalist China l_english.yml:1441)

$UPC.twindragonevents.006.d.start$

Viewing the Northeasterner's commitments towards democracy and Federalism as nothing but a farce, the Southern Federalist Government, initially allied with the Anguojun due to wartime conditions, has placed itself in firm opposition to Dongbei and its desires. Insisting upon the principles of the Federalist movement as the only means for China to progress and advance, it would appear that China has descended once more into open conflict, and once more between the South and North.

**`UPC.twindragonevents.006.t`** (03 Federalist China l_english.yml:1438)

The [FROM.GetAdjective] Revolt

**Incoming references (1)**

- [UPC.twindragonevents.005](UPC_events_twindragonevents.md#upctwindragonevents005) · `events/UPC events (Federalist China).txt:5364` — `country_event = { id = UPC.twindragonevents.006 days = 1 }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
country_event = { #The [FROM.Adjective] Revolt
	id = UPC.twindragonevents.006
	title = UPC.twindragonevents.006.t
	desc = {
		text = UPC.twindragonevents.006.d.upc
		trigger = {
			FROM = { tag = UPC }
		}
	}
	desc = {
		text = UPC.twindragonevents.006.d.npa
		trigger = {
			FROM = { tag = NPA }
		}
	}
	picture = GFX_report_event_FNG_jehol_northeast_troops

	is_triggered_only = yes #[EVENT] UPC.twindragonevents.005.a

	option = {
		log = "[GetLogInfo]: event UPC.twindragonevents.006 option UPC.twindragonevents.006.a"
		name = UPC.twindragonevents.006.a #They can't betray us, if we betray them first!
		trigger = { tag = FNG }
		ai_chance = { base = 100 }
		if = {
			limit = { can_declare_war_on = FROM }
			create_wargoal = {
				target = FROM
				type = annex_everything
			}
		}
	}

	option = {
		log = "[GetLogInfo]: event UPC.twindragonevents.006 option UPC.twindragonevents.006.b"
		name = UPC.twindragonevents.006.b #It was never going to work.
		trigger = {
			NOT = {
				tag = FNG
				tag = UPC
				tag = NPA
			}
		}
		ai_chance = { base = 100 }
	}

	option = {
		log = "[GetLogInfo]: event UPC.twindragonevents.006 option UPC.twindragonevents.006.c"
		name = UPC.twindragonevents.006.c #My loyalty was to the republic! To democracy!
		trigger = {
			OR = {
				tag = UPC
				tag = NPA
			}
		}
		ai_chance = { base = 100 }
	}
}
```


---

<a id="upctwindragonevents007"></a>
## The Federalist Compromise — `UPC.twindragonevents.007`

`events/UPC events (Federalist China).txt:5512–5544`

**`GXC_zhang_junmai_advisor_desc`** (GXC - Liangguang l_english.yml:675)

§YBorn:§! §LJanuary 18th, 1887, in Jiading County, Jiangsu Province, Great Qing§!
§YAlignment:§! §SDemocratic Socialist Party§!
§YBackground:§! §L$GXC_zhang_junmai_bio$§!

§YNotes: Enamoured by the SPD in Germany, Zhang is the epitome of a Social Democrat in the Western sense.
He is considered Liang Qichao's de-facto successor.
He is reputed for his obstinate nature.§!

**`UPC.twindragonevents.007.a`** (03 Federalist China l_english.yml:1448)

Ought to hold up our word, then.

**`UPC.twindragonevents.007.d`** (03 Federalist China l_english.yml:1447)

Despite all pretence to the contrary, it would appear that the flashpoint alliance with the Southern Federalist movement during the War of National Resistance has blossomed into a new opportunity. A light shining in the darkness, the Federalist Government has acquiesced to the formal terms of the Anguojun alliance. Hoping, perhaps insisting, on the promulgation of a new movement to bring forward Federalism and Democracy within the Republic, the Fengtian and Federalist government's have to come to terms of mutual acknowledgement and respect; cemented by the appointment of Zhang Junmai, leading democrat, as Prime Minister of the Republic.

Whilst some pessimistically view his appointment as insurance, and others as a genuine idealist effort, Zhang has already begun to but heads with various members of the Northeastern Government, as he insists upon various reforms and appointments to be made almost nigh immediately. Similarly, he has found himself constrained and restricted by the isolating cliques of the Northeast, with few individuals willing to work with whom they deem to be a radical, or a socialist.

Nonetheless, the current state of affairs is still marred with tension, as many do not believe that [ROOT.GetLeader] will properly follow through with his end of the agreement. As such, various components of the Federalist's armed forces retain their autonomy within the Anguojun, and are on high alert. However, if the Marshal managed to fulfill his duties, against his best-judgement, he would be nothing short of a hero.

**`UPC.twindragonevents.007.t`** (03 Federalist China l_english.yml:1446)

The Federalist Compromise

**Incoming references (1)**

- [UPC.twindragonevents.005](UPC_events_twindragonevents.md#upctwindragonevents005) · `events/UPC events (Federalist China).txt:5440` — `FNG = { country_event = { id = UPC.twindragonevents.007 days = 3 } }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
country_event = { #The Federalist Compromise
	id = UPC.twindragonevents.007
	title = UPC.twindragonevents.007.t
	desc = UPC.twindragonevents.007.d
	picture = GFX_report_event_FNG_zhang_zuolin_handshake

	is_triggered_only = yes #[EVENT] UPC.twindragonevents.005.c

	option = {
		log = "[GetLogInfo]: event UPC.twindragonevents.007 option UPC.twindragonevents.007.a"
		name = UPC.twindragonevents.007.a #Ought to hold up our word, then.
		GXC = {
			GXC_zhang_junmai = {
				hidden_effect = {
					set_nationality = FNG
					remove_second_in_command_role = yes
				}
				add_advisor_role = {
					character = GXC_zhang_junmai
					advisor = {
						slot = second_in_command
						idea_token = GXC_zhang_junmai_sic
						desc = GXC_zhang_junmai_advisor_desc
						traits = { KR_herald_of_the_third_force_sic }
						cost = 0
						can_be_fired = no
					}
					activate = yes
				}
			}
		}
	}
}
```

