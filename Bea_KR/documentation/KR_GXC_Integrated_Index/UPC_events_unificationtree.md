# UPC events unificationtree — 6 definitions

Stock KR snapshot. Full original relevant localisation and script blocks. Links are static references, not a proof of runtime reachability. Scope and branches must be read in the actual code. [Contents](README.md).

| ID | Localised title | Line |
|---|---|---:|
| [UPC.unificationtree.001](#upcunificationtree001) | The Fork in the Road | 428 |
| [UPC.unificationtree.010](#upcunificationtree010) | Guangzhou Delegates Arrive | 448 |
| [UPC.unificationtree.020](#upcunificationtree020) | Paying the Piper | 471 |
| [UPC.unificationtree.021](#upcunificationtree021) | The Sinews of War | 502 |
| [UPC.unificationtree.030](#upcunificationtree030) | The Model Provinces | 533 |
| [UPC.unificationtree.031](#upcunificationtree031) | The Gifts of Peace | 565 |

---

<a id="upcunificationtree001"></a>
## The Fork in the Road — `UPC.unificationtree.001`

`events/UPC events (Federalist China).txt:428–446`

**`UPC.unificationtree.001.a`** (03 Federalist China l_english.yml:920)

We'd be fools if we didn't at least try again.

**`UPC.unificationtree.001.b`** (03 Federalist China l_english.yml:921)

Only the sword can compel others to see reason.

**`UPC.unificationtree.001.d`** (03 Federalist China l_english.yml:919)

For as long as the Warlord Era has persisted, China has largely been split upon a North-South axis. As ably stated by Sun Chuanfang, "We wheat eating Northerners will never get on with those rice eating Southerners".

Following the Xinhai revolution and the subsequent declarations of independence from Southern governors, Beijing's authority had become isolated to only those loyalists placed within the Southwest. With Yuan Shikai's restoration and the launching of the National Protection War from Yunnan saw the Southwest band together briefly to form their own failed government, essentially disuniting the south and north. Furthermore, the Constitutional Protection Movement ended with failed negotiations between Lu-Cen and Duan Qirui.

And again, negotiations failed, when Chen Jiongming tried to negotiate with the Zhili government in the early 1920s, whilst Sun Yat-sen tried to curry favour with the Anhui Clique. Afterwards, Chen tried again to negotiate with the North, albeit ultimately rejected Duan Qirui's 1925 reunification conference. In one final attempt, the South would launch the Northern Expedition to see unification by subjugation, yet would have the tables turned on them by the Zhili.

With the Zhili's victory validating unification by subjugation, there is ultimately the question of whether the South could lead their own unification, and whether it is worth the unpopular price amongst the populace. The other option of course, is to negotiate with Beijing, and hope they come to see reason.

**`UPC.unificationtree.001.t`** (03 Federalist China l_english.yml:918)

The Fork in the Road

**Incoming references (1)**

- [UPC_the_road_to_unification](UPC_focuss.md#upc_the_road_to_unification) · `common/national_focus/UPC focus (Federalist China).txt:110` — `country_event = { id = UPC.unificationtree.001 days = 1 }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
country_event = {
	id = UPC.unificationtree.001 #The Fork in the Road
	title = UPC.unificationtree.001.t
	desc = UPC.unificationtree.001.d
	picture = GFX_report_event_QIE_zhili_soldiers_2

	is_triggered_only = yes #[FOCUS]: UPC_the_road_to_unification

	option = {
		log = "[GetLogInfo]: event UPC.unificationtree.001 option UPC.unificationtree.001.a"
		name = UPC.unificationtree.001.a #We'd be fools if we didn't at least try again.
		add_political_power = 35
	}
	option = {
		log = "[GetLogInfo]: event UPC.unificationtree.001 option UPC.unificationtree.001.b"
		name = UPC.unificationtree.001.b #Only the sword can compel others to see reason.
		add_war_support = 0.03
	}
}
```


---

<a id="upcunificationtree010"></a>
## Guangzhou Delegates Arrive — `UPC.unificationtree.010`

`events/UPC events (Federalist China).txt:448–469`

**`UPC.unificationtree.010.a`** (03 Federalist China l_english.yml:925)

We would become heroes should we succeed. Welcome their overtures.

**`UPC.unificationtree.010.b`** (03 Federalist China l_english.yml:926)

They make demands... of *us*?

**`UPC.unificationtree.010.d`** (03 Federalist China l_english.yml:924)

For as long as the Warlord Era has persisted, China has largely been split upon a North-South axis. As ably stated by Sun Chuanfang, "We wheat eating Northerners will never get on with those rice eating Southerners".

Following the Xinhai revolution and the subsequent declarations of independence from Southern governors, these incredulous statesmen saw it fit to rule their own personal fiefdoms independently from the wishes of Beijing. Following Yuan Shikai's folly, and the launching of both the National Protection and Constitutional Protection Movements, the South would try their hand at forcing the issue of reunification of the country.

Naturally, their attempts failed. First, through a stalled frontline and a failed government, second similarly through governmental incompetence and failed diplomatic negotiation. Thirdly, with Chen Jiongming rejecting Northern overtures. And finally, forcing the issue with the Northern Expedition. As a result, the nation was united, just not by the South.

With the Zhili's unification of the country, Subjugation saw its validation in the minds of the country's statesmen, further bolstered by failed Zhili-Fengtian peace negotiations of the 30s. Aiming to see the nation united, Guangzhou has sent a mission to Beijing to fulfil the promises of unification, one way or another. Certainly, Negotiation has seen its resurgence amongst the populace, although the North's military leaders see no issue in putting down the South yet again.

**`UPC.unificationtree.010.t`** (03 Federalist China l_english.yml:923)

Guangzhou Delegates Arrive

**Incoming references (1)**

- [UPC_enter_negotiations_with_guangzhou](UPC_decisions.md#upc_enter_negotiations_with_guangzhou) · `common/decisions/UPC decisions (Federalist China).txt:2295` — `country_event = { id = UPC.unificationtree.010 days = 1 }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
country_event = {
	id = UPC.unificationtree.010 #Guangzhou Delegates Arrive
	title = UPC.unificationtree.010.t
	desc = UPC.unificationtree.010.d
	picture = GFX_report_event_CHN_china_five_colour_confrence

	is_triggered_only = yes #[DECISION]: UPC_enter_negotiations_with_guangzhou

	option = {
		log = "[GetLogInfo]: event UPC.unificationtree.010 option UPC.unificationtree.010.a"
		name = UPC.unificationtree.010.a #We would become heroes should we succeed. Welcome their overtures.
		add_political_power = 35
	}
	option = {
		log = "[GetLogInfo]: event UPC.unificationtree.010 option UPC.unificationtree.010.b"
		name = UPC.unificationtree.010.b #They make demands.. of *us*?
		add_war_support = 0.03
	}
	after = {
		custom_effect_tooltip = UPC_enter_negotiations_with_guangzhou_event_tt
	}
}
```


---

<a id="upcunificationtree020"></a>
## Paying the Piper — `UPC.unificationtree.020`

`events/UPC events (Federalist China).txt:471–500`

**`UPC.unificationtree.020.a`** (03 Federalist China l_english.yml:930)

Opium ebbs and flows as the nation needs it to, surely.

**`UPC.unificationtree.020.b`** (03 Federalist China l_english.yml:931)

Constitutions are only paper...

**`UPC.unificationtree.020.c`** (03 Federalist China l_english.yml:932)

Economic consequences pale in comparison to national aspirations.

**`UPC.unificationtree.020.d`** (03 Federalist China l_english.yml:929)

In order to build and maintain an army capable of full-scale war, sacrifices are required along the way. But warlords, progressives, and conservatives alike were promised peace and stability, rather than war and anguish of the dark days of the warlord era. Without military liberation, the Federalist government will always be in danger from its rivals. But the compromises needed for the war effort may very well endanger the precious Federalist reforms already underway.

This is an old story for Federalist Governors. In his previous tenures, Chen Jiongming was known for his attempts to crack down on the opium trade, burning hundreds of thousands of dollars worth of smuggled opium in public, and even becoming President of the Guangdong Branch of the International Anti-Opium Society. Similarly, he cracked down upon gambling, and other social ills before military setbacks (and greed) forced subordinates such as Hong Zhaolin to lift such restrictions. Tang Jiyao also took a hard line against opium in the past, but was ultimately forced to restart production when military expenditures dwarfed provincial revenues twofold.

Another avenue to secure finances would be through slashing civilian spending. This has always been a controversial move - the 1920s Guangdong Constitution tried to stipulate that no more than 30% of the budget may be used for military purposes, and at least 20% be used for education in protest of prior administrations' rampant military spending. Yunnanese Federalists' proposal to raze schools and government buildings and sell their building materials attracted such strong protests it had to be abandoned.

A final alternative would be the raising of money through the forced taxation of the gentry and merchants, along with a debasing of the local currency. This risks triggering unrest among the elites, hyperinflation, and an economic downturn. But with costs rapidly rising and war imminent, something has to give.

**`UPC.unificationtree.020.t`** (03 Federalist China l_english.yml:928)

Paying the Piper

**Incoming references (1)**

- [UPC_a_warchest_for_national_unification](UPC_focuss.md#upc_a_warchest_for_national_unification) · `common/national_focus/UPC focus (Federalist China).txt:229` — `country_event = { id = UPC.unificationtree.020 days = 1 }`

**Outgoing indexed references:** [UPC_CDL_medium_effect](UPC_effects.md#upc_cdl_medium_effect), [UPC_DCP_medium_effect](UPC_effects.md#upc_dcp_medium_effect), [UPC_KMT_medium_effect](UPC_effects.md#upc_kmt_medium_effect), [UPC_YCP_medium_effect](UPC_effects.md#upc_ycp_medium_effect), [UPC_sub_enthusiasm_large_effect](UPC_effects.md#upc_sub_enthusiasm_large_effect), [UPC_sub_enthusiasm_medium_effect](UPC_effects.md#upc_sub_enthusiasm_medium_effect)

**Original script (complete definition)**

```text
country_event = {
	id = UPC.unificationtree.020 #Paying the Piper
	title = UPC.unificationtree.020.t
	desc = UPC.unificationtree.020.d
	picture = GFX_report_event_CHN_warlord_cavalry

	is_triggered_only = yes #[FOCUS]: UPC_a_warchest_for_national_unification

	option = {
		log = "[GetLogInfo]: event UPC.unificationtree.020 option UPC.unificationtree.020.a"
		name = UPC.unificationtree.020.a #Opium ebbs and flows as the nation needs it to, surely.
		UPC_KMT_medium_effect = yes
		UPC_YCP_medium_effect = yes
		UPC_sub_enthusiasm_medium_effect = yes
	}
	option = {
		log = "[GetLogInfo]: event UPC.unificationtree.020 option UPC.unificationtree.020.b"
		name = UPC.unificationtree.020.b #Constitutions are only paper...
		add_stability = -0.03
		UPC_CDL_medium_effect = yes
		UPC_sub_enthusiasm_large_effect = yes
	}
	option = {
		log = "[GetLogInfo]: event UPC.unificationtree.020 option UPC.unificationtree.020.c"
		name = UPC.unificationtree.020.c #Economic consequences pale in comparison to national aspirations.
		add_political_power = -35
		add_stability = -0.03
		UPC_DCP_medium_effect = yes
	}
}
```


---

<a id="upcunificationtree021"></a>
## The Sinews of War — `UPC.unificationtree.021`

`events/UPC events (Federalist China).txt:502–531`

**`UPC.unificationtree.021.a`** (03 Federalist China l_english.yml:936)

Students of the Green Forest School can live off the land.

**`UPC.unificationtree.021.b`** (03 Federalist China l_english.yml:937)

We can afford books when the wars end and China is free.

**`UPC.unificationtree.021.c`** (03 Federalist China l_english.yml:938)

The entire economy must work towards victory!

**`UPC.unificationtree.021.d`** (03 Federalist China l_english.yml:935)

In order to build and maintain an army capable of full-scale war, sacrifices are required along the way. But warlords, progressives, and conservatives alike were promised peace and stability, rather than war and anguish of the dark days of the warlord era. Without military liberation, the National Protection government will always be in danger from its rivals. But the compromises needed for the war effort may very well endanger the precious reforms already underway.

This is hardly a new story for the south. Various leaders have sought to crack down on the opium trade and other social ills, though plenty of others were well willing to embrace the lucrative trade. Likewise, turning a blind eye to organised crime, protection rackets, and even outright looting has been used by southern warlords in their rapacious quest to fund their wars and decadent lifestyles.

Dipping into education and social funding is another potential target for quickly acquiring the funds needed for war. While the intelligentsia are adamantly against it and have made several attempts to protect their pet projects, particularly public schooling, when war breaks out the reality is that young men and school funds are needed at the battlefront.

A final alternative would be the raising of money through the forced taxation of the gentry and merchants, along with a debasing of the local currency. This risks triggering unrest among the elites, hyperinflation, and an economic downturn. But with costs rapidly rising and war imminent, something has to give.

**`UPC.unificationtree.021.t`** (03 Federalist China l_english.yml:934)

The Sinews of War

**Incoming references (1)**

- [UPC_a_warchest_for_national_unification](UPC_focuss.md#upc_a_warchest_for_national_unification) · `common/national_focus/UPC focus (Federalist China).txt:232` — `country_event = { id = UPC.unificationtree.021 days = 1 }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
country_event = {
	id = UPC.unificationtree.021 #The Sinews of War
	title = UPC.unificationtree.021.t
	desc = UPC.unificationtree.021.d
	picture = GFX_report_event_FNG_industry2

	is_triggered_only = yes #[FOCUS]: UPC_a_warchest_for_national_unification

	option = {
		log = "[GetLogInfo]: event UPC.unificationtree.021 option UPC.unificationtree.021.a"
		name = UPC.unificationtree.021.a #Students of the Green Forest School can live off the land.
		add_popularity = { ideology = totalist popularity = 0.03 }
		add_popularity = { ideology = syndicalist popularity = 0.03 }
		add_popularity = { ideology = radical_socialist popularity = 0.05 }
	}
	option = {
		log = "[GetLogInfo]: event UPC.unificationtree.021 option UPC.unificationtree.021.b"
		name = UPC.unificationtree.021.b #We can afford books when the wars end and China is free.
		add_stability = -0.05
		add_popularity = { ideology = social_democrat popularity = 0.03 }
		add_popularity = { ideology = social_liberal popularity = 0.03 }
	}
	option = {
		log = "[GetLogInfo]: event UPC.unificationtree.021 option UPC.unificationtree.021.c"
		name = UPC.unificationtree.021.c #The entire economy must work towards victory!
		add_political_power = -35
		add_stability = -0.03
		add_popularity = { ideology = market_liberal popularity = 0.03 }
	}
}
```


---

<a id="upcunificationtree030"></a>
## The Model Provinces — `UPC.unificationtree.030`

`events/UPC events (Federalist China).txt:533–563`

**`UPC.unificationtree.030.a`** (03 Federalist China l_english.yml:942)

Three cheers for [UPC.GetLeader]! Vanquisher of Opium!

**`UPC.unificationtree.030.b`** (03 Federalist China l_english.yml:943)

Three cheers for [UPC.GetLeader]! Subduer of Illiteracy!

**`UPC.unificationtree.030.c`** (03 Federalist China l_english.yml:944)

Three cheers for [UPC.GetLeader]! The Financially Capable!

**`UPC.unificationtree.030.d`** (03 Federalist China l_english.yml:941)

With few exceptions, Federalist leaders have consistently championed the cause of negotiation. Abstaining the cause of unnecessary bloodshed and brutalisation of the nation's people, [ROOT.GetLeader] has seen fit to transform the regions under their control into modern provinces, and a model for all to emulate within the nation.

Progress has always been earned painstakingly. Chen Jiongming, Tang Jiyao, Zhao Hengti, and Xiong Kewu have all made various diplomatic forays with rival governments, particularly with the Zhili Clique and the brief Anhui Revival of the mid-1920s. Either through their own choices, or the betrayal of promises by their partners, or because of their own ejection from power, these efforts fell through until the Zhili forced the submission of Hunan and Yunnan on unequal terms.

Despite this, with their return to power in the South, [UPC.GetLeader] has broadly charted a familiar course, albeit with lessons learned from the past. The bloated military budget has been slashed, allowing the government to reignite spending on social programs - particularly education. Vices such as gambling, opium, and prostitution have been contained if not outright banned in the provinces, as resources can be allocated to restoring social order. Financial responsibility and wise adoption of loans have allowed the Guangzhou government to prosper under his comparatively short tenure.

With added space to implement local reforms whilst looking for space to see Beijing arrive at its senses, an interesting dilemma has arisen. What makes our Model Society special? Is it its curbs on vice? Perhaps its education efforts, and the decreasing of bloated military spending? Or perhaps even its financial stability amongst a sea of chaos?

**`UPC.unificationtree.030.t`** (03 Federalist China l_english.yml:940)

The Model Provinces

**Incoming references (1)**

- [UPC_a_model_for_all_to_see](UPC_focuss.md#upc_a_model_for_all_to_see) · `common/national_focus/UPC focus (Federalist China).txt:347` — `country_event = { id = UPC.unificationtree.030 days = 1 }`

**Outgoing indexed references:** [UPC_CDL_medium_effect](UPC_effects.md#upc_cdl_medium_effect), [UPC_DCP_medium_effect](UPC_effects.md#upc_dcp_medium_effect), [UPC_GRA_medium_effect](UPC_effects.md#upc_gra_medium_effect), [UPC_REP_medium_effect](UPC_effects.md#upc_rep_medium_effect), [UPC_add_enthusiasm_medium_effect](UPC_effects.md#upc_add_enthusiasm_medium_effect)

**Original script (complete definition)**

```text
country_event = {
	id = UPC.unificationtree.030 #Chen's Model Province
	title = UPC.unificationtree.030.t
	desc = UPC.unificationtree.030.d
	picture = GFX_report_event_CHN_victory2

	is_triggered_only = yes #[FOCUS]: UPC_a_model_for_all_to_see

	option = {
		log = "[GetLogInfo]: event UPC.unificationtree.030 option UPC.unificationtree.030.a"
		name = UPC.unificationtree.030.a #Three cheers for Governor Chen! Vanquisher of Opium!
		add_political_power = 40
		UPC_GRA_medium_effect = yes
		UPC_add_enthusiasm_medium_effect = yes
	}
	option = {
		log = "[GetLogInfo]: event UPC.unificationtree.030 option UPC.unificationtree.030.b"
		name = UPC.unificationtree.030.b #Three cheers for Governor Chen! Subduer of Illiteracy!
		add_stability = 0.05
		UPC_CDL_medium_effect = yes
		UPC_add_enthusiasm_medium_effect = yes
	}
	option = {
		log = "[GetLogInfo]: event UPC.unificationtree.030 option UPC.unificationtree.030.c"
		name = UPC.unificationtree.030.c #Three cheers for Governor Chen! The Financially Capable!
		add_political_power = 20
		add_stability = 0.03
		UPC_DCP_medium_effect = yes
		UPC_REP_medium_effect = yes
	}
}
```


---

<a id="upcunificationtree031"></a>
## The Gifts of Peace — `UPC.unificationtree.031`

`events/UPC events (Federalist China).txt:565–595`

**`UPC.unificationtree.031.a`** (03 Federalist China l_english.yml:948)

Peace brings law and order to the land.

**`UPC.unificationtree.031.b`** (03 Federalist China l_english.yml:949)

Peace brings knowledge and understanding to the people.

**`UPC.unificationtree.031.c`** (03 Federalist China l_english.yml:950)

Peace brings prosperity and development to the nation.

**`UPC.unificationtree.031.d`** (03 Federalist China l_english.yml:947)

With few exceptions, Regionalist leaders have consistently championed the cause of negotiation. Abstaining the cause of unnecessary bloodshed and brutalisation of the nation's people, [ROOT.GetLeader] and other regional leaders can afford to turn their attention (at least temporarily) towards productive purposes.

This has never been an easy process. Lu Rongting, Cen Chunxuan, Chen Jiongming, Tang Jiyao, Zhao Hengti and other southern leaders have tried to negotiate with the Beiyang government and end the civil war, with limited success. Still, with this temporary respite from fighting, security forces can be deployed to clamp down on banditry and looting - including from their own ranks. This allows for order to be restored, and the people to flourish in this peace.

Educational efforts too can benefit from stability and greater access to funding. Stalled efforts to fight illiteracy and other projects to improve the plight of the people and revive the Chinese village can take flight.

Lastly, this peace has allowed businesses to grow, soldiers to demobilise, and for the people to contribute to charitable efforts. This peace cannot last forever, but while it does we ought to make the most of it.

**`UPC.unificationtree.031.t`** (03 Federalist China l_english.yml:946)

The Gifts of Peace

**Incoming references (1)**

- [UPC_a_model_for_all_to_see](UPC_focuss.md#upc_a_model_for_all_to_see) · `common/national_focus/UPC focus (Federalist China).txt:350` — `country_event = { id = UPC.unificationtree.031 days = 1 }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
country_event = {
	id = UPC.unificationtree.031 #The Gifts of Peace
	title = UPC.unificationtree.031.t
	desc = UPC.unificationtree.031.d
	picture = GFX_report_event_CHN_victory

	is_triggered_only = yes #[FOCUS]: UPC_a_model_for_all_to_see

	option = {
		log = "[GetLogInfo]: event UPC.unificationtree.031 option UPC.unificationtree.031.a"
		name = UPC.unificationtree.031.a #Peace brings law and order to the land.
		add_political_power = 40
		add_popularity = { ideology = paternal_autocrat popularity = 0.03 }
		add_popularity = { ideology = national_populist popularity = 0.03 }
	}
	option = {
		log = "[GetLogInfo]: event UPC.unificationtree.031 option UPC.unificationtree.031.b"
		name = UPC.unificationtree.031.b #Peace brings knowledge and understanding to the people.
		add_stability = 0.05
		add_popularity = { ideology = social_conservative popularity = 0.03 }
		add_popularity = { ideology = authoritarian_democrat popularity = 0.03 }
	}
	option = {
		log = "[GetLogInfo]: event UPC.unificationtree.031 option UPC.unificationtree.031.c"
		name = UPC.unificationtree.031.c #Peace brings prosperity and development to the nation.
		add_political_power = 20
		add_stability = 0.03
		add_popularity = { ideology = social_liberal popularity = 0.03 }
		add_popularity = { ideology = market_liberal popularity = 0.03 }
	}
}
```

