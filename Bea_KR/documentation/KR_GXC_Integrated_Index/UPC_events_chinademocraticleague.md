# UPC events chinademocraticleague — 5 definitions

Stock KR snapshot. Full original relevant localisation and script blocks. Links are static references, not a proof of runtime reachability. Scope and branches must be read in the actual code. [Contents](README.md).

| ID | Localised title | Line |
|---|---|---:|
| [UPC.chinademocraticleague.001](#upcchinademocraticleague001) | The Seven Gentlemen Incident | 35 |
| [UPC.chinademocraticleague.002](#upcchinademocraticleague002) | The China Democratic Socialist Party | 87 |
| [UPC.chinademocraticleague.003](#upcchinademocraticleague003) | Trial of the Seven Gentlemen | 170 |
| [UPC.chinademocraticleague.100](#upcchinademocraticleague100) | The China Democratic League | 218 |
| [UPC.chinademocraticleague.200](#upcchinademocraticleague200) | The China Democratic League | 258 |

---

<a id="upcchinademocraticleague001"></a>
## The Seven Gentlemen Incident — `UPC.chinademocraticleague.001`

`events/UPC events (Federalist China).txt:35–85`

**`UPC.chinademocraticleague.001.a`** (03 Federalist China l_english.yml:847)

A lot of socialist rabble rousers getting what they deserve.

**`UPC.chinademocraticleague.001.b`** (03 Federalist China l_english.yml:848)

An affront to civil rights in China!

**`UPC.chinademocraticleague.001.c`** (03 Federalist China l_english.yml:849)

Proof bourgeois reformism goes nowhere.

**`UPC.chinademocraticleague.001.d`** (03 Federalist China l_english.yml:846)

With the anti-concessionist hysteria taking a radical turn, conservative backlash seemed inevitable. But many were shocked when seven prominent members of the National Salvation Federation were suddenly detained by Legation authorities in Shanghai and extradited to Beijing on treason charges, where they remain imprisoned awaiting trial.

While the National Salvation Federation has gained traction in recent months for organising anti-concessionist protests, their arrest also takes place in the backdrop of the broader Chinese democratic movement. Exploiting the post-Northern Expedition power vacuum among the left in 1928, the NSF along with the Chinese Constitutionalist Party, the Chinese Vocational Educational Society, the Rural Reconstruction Alliance, and many other independents ranging from Hu Shih to socialists like Zhang Bojun and Tan Pingshan formed the United National Construction League.

The appearance of many socialist-adjacent figures triggered considerable suspicion, forcing the UNCL to publish a 12-point Articles of Faith, that included calls for unity, peaceful negotiations, reconstruction, the promulgation of a constitution and enforcement of it, recognition of political parties, the end of military involvement in politics, anti-corruption, and non-partisanship. Humoured by Zhili authorities in the lead-up to the 1929 Elections, the 1932 Shanghai Uprising saw a brutal crackdown that forced the UNCL underground.

After the Zhili purge, many liberal and progressive intellectuals fled the League to the southwest where they found warlord governments willing to tolerate them. A new coalition was formed known as the Federation of Chinese Democratic Parties. The FCDP operated in secret, though it purged itself of leftist members who drew too much heat like Zhang and Tan. The NSF was not initially invited to the FCDP, but were eventually readmitted. 1936 gave the FCDP a boost but the weak response by FCDP authorities have caused the fragile movement to splinter.

**`UPC.chinademocraticleague.001.e`** (03 Federalist China l_english.yml:850)

Beiyang slides back into authoritarianism.

**`UPC.chinademocraticleague.001.t`** (03 Federalist China l_english.yml:845)

The Seven Gentlemen Incident

**Incoming references (1)**

- external · `history/countries/QIE - Qing Empire.txt:108` — `country_event = { id = UPC.chinademocraticleague.001 days = 315 }`

**Outgoing indexed references:** [UPC.chinademocraticleague.002](UPC_events_chinademocraticleague.md#upcchinademocraticleague002), [UPC.chinademocraticleague.003](UPC_events_chinademocraticleague.md#upcchinademocraticleague003)

**Original script (complete definition)**

```text
country_event = {
	id = UPC.chinademocraticleague.001 #The Seven Gentlemen Incident
	title = UPC.chinademocraticleague.001.t
	desc = UPC.chinademocraticleague.001.d
	picture = GFX_report_event_CHN_china_QIE_seven_gentlemen

	is_triggered_only = yes

	major = yes

	show_major = {
		is_tag_in_china_area = yes
	}

	immediate = {
		hidden_effect = {
			every_country = {
				limit = { is_chinese_tag = yes }
				country_event = { id = UPC.chinademocraticleague.002 days = 30 } #The China Democratic Socialist Party
			}
			QIE = { country_event = { id = UPC.chinademocraticleague.003 days = 120 } } #Trial of the Seven Gentlemen
		}
	}

	option = {
		log = "[GetLogInfo]: event UPC.chinademocraticleague.001 option UPC.chinademocraticleague.001.a"
		name = UPC.chinademocraticleague.001.a #A lot of socialist rabble rousers getting what they deserve.
		trigger = { china_is_aligned_with_beiyang = yes }
	}
	option = {
		log = "[GetLogInfo]: event UPC.chinademocraticleague.001 option UPC.chinademocraticleague.001.b"
		name = UPC.chinademocraticleague.001.b #An affront to civil rights in China!
		trigger = { china_is_aligned_with_federalists = yes }
	}
	option = {
		log = "[GetLogInfo]: event UPC.chinademocraticleague.001 option UPC.chinademocraticleague.001.c"
		name = UPC.chinademocraticleague.001.c #Proof bourgeois reformism goes nowhere.
		trigger = { china_is_aligned_with_kmt = yes }
	}
	option = {
		log = "[GetLogInfo]: event UPC.chinademocraticleague.001 option UPC.chinademocraticleague.001.e"
		name = UPC.chinademocraticleague.001.e #Beiyang slides back into authoritarianism.
		trigger = {
			NOT = {
				china_is_aligned_with_beiyang = yes
				china_is_aligned_with_federalists = yes
				china_is_aligned_with_kmt = yes
			}
		}
	}
}
```


---

<a id="upcchinademocraticleague002"></a>
## The China Democratic Socialist Party — `UPC.chinademocraticleague.002`

`events/UPC events (Federalist China).txt:87–168`

**`GXC_GRA_DSP_party`** (GXC - Liangguang l_english.yml:286)

GRA-DSP

**`UPC.chinademocraticleague.002.a`** (03 Federalist China l_english.yml:854)

The dawn of a new way for China!

**`UPC.chinademocraticleague.002.b`** (03 Federalist China l_english.yml:855)

Proof that there is an alternative for China!

**`UPC.chinademocraticleague.002.c`** (03 Federalist China l_english.yml:856)

Could they breathe new life into Southern democracy?

**`UPC.chinademocraticleague.002.d`** (03 Federalist China l_english.yml:853)

The arrest of the Seven Gentlemen has sent shockwaves across China. But the upwelling in anger has not only been pointed at [QIE.GetAdjective] authorities. The Federation of Chinese Democratic Parties, has proven ineffectual in their response to the crisis with its component parties divided on their response and their leaders mostly calling for calm.

In particular the Chinese Constitutionalist Party, the largest component of the FCDP and the only formal political party, has been accused of being spineless - too afraid of losing their influence in the National Assembly. The FCDP response has been limited to a belated statement condemning the arrests and funding lawyers for the accused.

Many disgruntled FCDP intellectuals in the south have gathered in Guangzhou, where after weeks of discussion they have announced the formation of the China Democratic Socialist Party. Heading the party are former members of the China National Renaissance Society, a clique of left-Liangists within the CCP led by Zhang Junmai and Zhang Dongsun. Another major faction are the (Tsinghua University clique of the) Crescent Moon Society led by Long Longji, Wen Yiduo, and Liang Shiqiu.

The new party claims to stand for a Western-style parliamentary democracy, a mixed economic system that blends guild socialism and social democracy, and a nationalistic outlook that elevates race as the most important principle in society. In addition to calling for a new constitution, they also demand an immutable Five Year Plan after reunification, with a focus on unity, efficiency, and stability.

DSP leaders have a history of working with southern warlords such as Sun Chuanfang, Federalists such as Zhao Hengti, Chen Jiongming, and Tang Jiyao, and intellectuals such as Hu Shih. They also have had some overlap with the Young China Party, another Liangist offshoot. Though only boasting about ten thousand followers on the onset, the Renaissance Weekly newspaper has seen a notable uptick in subscribers.

**`UPC.chinademocraticleague.002.e`** (03 Federalist China l_english.yml:857)

Revisionist, bourgeois, and counter-revolutionary!

**`UPC.chinademocraticleague.002.f`** (03 Federalist China l_english.yml:858)

Another socialist splinter? Really?

**`UPC.chinademocraticleague.002.t`** (03 Federalist China l_english.yml:852)

The China Democratic Socialist Party

**`YUN_YCD_party`** (YUN - Yunnan l_english.yml:280)

CDL-Dian Faction

**Incoming references (1)**

- [UPC.chinademocraticleague.001](UPC_events_chinademocraticleague.md#upcchinademocraticleague001) · `events/UPC events (Federalist China).txt:53` — `country_event = { id = UPC.chinademocraticleague.002 days = 30 }`

**Outgoing indexed references:** [GXC_DSP_large_effect](GXC_effects.md#gxc_dsp_large_effect)

**Original script (complete definition)**

```text
country_event = {
	id = UPC.chinademocraticleague.002 #The China Democratic Socialist Party
	title = UPC.chinademocraticleague.002.t
	desc = UPC.chinademocraticleague.002.d

	picture = GFX_report_event_GXC_DSP_meeting
	is_triggered_only = yes

	option = {
		log = "[GetLogInfo]: event UPC.chinademocraticleague.002 option UPC.chinademocraticleague.002.a"
		name = UPC.chinademocraticleague.002.a #The dawn of a new way for China!
		trigger = {
			tag = GXC
			NOT = { china_is_aligned_with_kmt = yes } #NPA and Feds will get this party switch.
		}
		set_party_name = {
			ideology = social_democrat
			name = GXC_GRA_DSP_party
			long_name = GXC_GRA_DSP_party_long_tt
		}
		GXC_DSP_large_effect = yes
		hidden_effect = {
			set_party_name = {
				ideology = social_democrat
				name = GXC_GRA_DSP_party
				long_name = GXC_GRA_DSP_party_long
			}
		}
	}
	option = {
		log = "[GetLogInfo]: event UPC.chinademocraticleague.002 option UPC.chinademocraticleague.002.b"
		name = UPC.chinademocraticleague.002.b #Proof that there is an alternative for China!
		trigger = {
			tag = YUN
			NOT = { china_is_aligned_with_kmt = yes } #NPA and Feds will get this party switch.
		}
		set_party_name = {
			ideology = social_democrat
			name = YUN_YCD_party
			long_name = YUN_YCD_party_long_tt
		}
		add_popularity = {
			ideology = social_democrat
			popularity = 0.10
		}
		hidden_effect = {
			set_party_name = {
				ideology = social_democrat
				name = YUN_YCD_party
				long_name = YUN_YCD_party_long
			}
		}
	}
	option = {
		log = "[GetLogInfo]: event UPC.chinademocraticleague.002 option UPC.chinademocraticleague.002.c"
		name = UPC.chinademocraticleague.002.c #Could they breathe new life into Southern democracy?
		trigger = {
			NOT = {
				tag = GXC
				tag = YUN
			}
			china_is_aligned_with_federalists = yes
		}
	}
	option = {
		log = "[GetLogInfo]: event UPC.chinademocraticleague.002 option UPC.chinademocraticleague.002.e"
		name = UPC.chinademocraticleague.002.e #Revisionist, bourgeoisie, and counter-revolutionary!
		trigger = { china_is_aligned_with_kmt = yes }
	}
	option = {
		log = "[GetLogInfo]: event UPC.chinademocraticleague.002 option UPC.chinademocraticleague.002.f"
		name = UPC.chinademocraticleague.002.f #Another socialist splinter? Really?
		trigger = {
			NOT = {
				china_is_aligned_with_federalists = yes
				china_is_aligned_with_kmt = yes
				tag = GXC
				tag = YUN
			}
		}
	}
}
```


---

<a id="upcchinademocraticleague003"></a>
## Trial of the Seven Gentlemen — `UPC.chinademocraticleague.003`

`events/UPC events (Federalist China).txt:170–215`

**`UPC.chinademocraticleague.003.a.manchu`** (03 Federalist China l_english.yml:865)

Popular pressure forces the Royalists to concede.

**`UPC.chinademocraticleague.003.a.zhili`** (03 Federalist China l_english.yml:863)

Bai Jianwu and Sun Danlin push for their release!

**`UPC.chinademocraticleague.003.b.manchu`** (03 Federalist China l_english.yml:866)

You can hardly expect such rabblerousers to stay out of trouble.

**`UPC.chinademocraticleague.003.b.zhili`** (03 Federalist China l_english.yml:864)

The Tianjin-Baoding Group rally for their continued detainment.

**`UPC.chinademocraticleague.003.d.manchu`** (03 Federalist China l_english.yml:861)

Naturally the institution of the Manchu over the ashes of the Beiyang Republic would've wrought serious condemnation from the public and concerns of instability. However, it would not be the monarchy itself that would be the source of recent controversy, but that of the arrest of a varied group of left-leaning intellectuals. Thrusting the already irate democratic and intellectual political circles into nigh fury, they have begun to fully siege down the government for a response. Mobilised in large part by the NSF, Endeavour, PSC, RRA, YCP, and even members of the rather passive CCP, many have sent a flurry of denouncements towards the ruling government.

Ever since the formation of the NSF, the public has keenly observed the government's conduct in regards towards concessions, and democracy. Black Monday, in conjunction with the arrest of the Seven Gentlemen and unrest in Shanghai, the League, and elsewhere has led to quite a dire state of affairs.

Extradited to Beijing, the Seven Gentlemen had been treated particularly well by the authorities. Nonetheless, leading jurists supported by the Aisin-Gioro family submitted their indictment. Accusing the Seven Gentlemen of "organising a group for the purpose of endangering the Government of China", citing multiple breaches of Chinese state law, they were successfully indicted.

However after four months of captivity, the Seven Gentlemen have given rise to a growing intellectual movement calling for their release, and in-part acting as a cover for broader calls for democracy, a peaceful end to the civil war, and unity against foreign aggression. Behind closed doors, various reformist aristocrats and intellectuals of the inner circle have pressured [QIE.GetSecondInCommand] to suggest to the Xuantong Emperor that he should grant them a pardon.

On the other end, hardliners within the aristocracy such as Xiqia, Pujie, Puren, Zaizhen and Xiankui have insisted that the Seven Gentlemen are socialist terrorists, merely Kuomintang adjacent political agitators; any concession now would make the Royal Government look weak.

**`UPC.chinademocraticleague.003.d.zhili`** (03 Federalist China l_english.yml:862)

One can hardly say that the Zhili's rule in China has been that of an all-popular one. The recent controversy surrounding the arrest of the "Seven Gentlemen" has thrust the already irate democratic and intellectual political circles into nigh fury as they siege down the government for a response. Mobilised in large part by the NSF, Endeavour, PSC, RRA, YCP, and even members of the rather passive CCP, many notables have sent a flurry of denouncements towards the ruling government.

Ever since the formation of the NSF, the public has keenly observed the government's conduct in regards towards the concessions, and democracy. Black Monday, in conjunction with the arrest of the Seven Gentlemen, and unrest in Shanghai, the League, and elsewhere has led to quite a dire state of affairs.

Extradited to Beijing, the Seven Gentlemen were treated particularly well by the authorities. Nonetheless, leading Harmony Association jurists led by Bian Shoujing of the Tianjin-Baoding Group submitted their indictment. Accusing the Seven Gentlemen of "organising a group for the purpose of endangering the Government of China", and citing multiple breaches of Chinese state law, they engineered a successful indictment.

However after four months of captivity, the Seven Gentlemen have given rise to a growing intellectual movement rallying for their release, although that is but a cover for broader calls for democracy, a peaceful end to the civil war, and unity against foreign aggression. Behind closed doors, Bai Jianwu, Sun Danlin, and their Political Affairs Department of the Luoyang Faction have taken the Jade Marshal aside, urging him to pressure the Government to drop the charges and release the imprisoned.

On the other end, the Tianjin-Baoding Group and other Zhili branches have put their foot down, insisting that the Seven Gentlemen are merely Kuomintang adjacent political agitators, that any concession now would make the Zhili look weak. Noticeably, Zhang Qihuang's Secretariat Faction and Cao Kun have remained outside the squabble, deigning to back whatever the majority decides.

**`UPC.chinademocraticleague.003.t`** (03 Federalist China l_english.yml:860)

Trial of the Seven Gentlemen

**Incoming references (1)**

- [UPC.chinademocraticleague.001](UPC_events_chinademocraticleague.md#upcchinademocraticleague001) · `events/UPC events (Federalist China).txt:55` — `QIE = { country_event = { id = UPC.chinademocraticleague.003 days = 120 } }`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
country_event = {
	id = UPC.chinademocraticleague.003 #Trial of the Seven Gentlemen
	title = UPC.chinademocraticleague.003.t
	desc = {
		text = UPC.chinademocraticleague.003.d.manchu
		trigger = { china_is_aligned_with_manchu = yes }
	}
	desc = {
		text = UPC.chinademocraticleague.003.d.zhili
		trigger = { china_is_aligned_with_manchu = no }
	}
	picture = GFX_report_event_CHN_china_QIE_seven_gentlemen

	is_triggered_only = yes

	option = {
		log = "[GetLogInfo]: event UPC.chinademocraticleague.003 option UPC.chinademocraticleague.003.a.manchu"
		name = UPC.chinademocraticleague.003.a.manchu #Popular pressure forces the Royalists to concede.
		trigger = { china_is_aligned_with_manchu = yes }
		add_political_power = -25
		add_war_support = 0.05
	}
	option = {
		log = "[GetLogInfo]: event UPC.chinademocraticleague.003 option UPC.chinademocraticleague.003.b.manchu"
		name = UPC.chinademocraticleague.003.b.manchu #You can hardly expect such rabblerousers to stay out of trouble.
		trigger = { china_is_aligned_with_manchu = yes }
		add_stability = 0.05
		set_temp_variable = { ideology_change_var = -0.10 }
		change_ruling_party_popularity = yes
	}
	option = {
		log = "[GetLogInfo]: event UPC.chinademocraticleague.003 option UPC.chinademocraticleague.003.a.zhili"
		name = UPC.chinademocraticleague.003.a.zhili #Bai Jianwu and Political Affairs push for their release!
		trigger = { china_is_aligned_with_manchu = no }
		add_political_power = 30
		set_temp_variable = { ideology_change_var = -0.10 }
		change_ruling_party_popularity = yes
	}
	option = {
		log = "[GetLogInfo]: event UPC.chinademocraticleague.003 option UPC.chinademocraticleague.003.b.zhili"
		name = UPC.chinademocraticleague.003.b.zhili #The Tianjin-Baoding Group rally for their continued detainment.
		trigger = { china_is_aligned_with_manchu = no }
		add_command_power = 25
		add_stability = 0.05
	}
}
```


---

<a id="upcchinademocraticleague100"></a>
## The China Democratic League — `UPC.chinademocraticleague.100`

`events/UPC events (Federalist China).txt:218–255`

**`UPC.chinademocraticleague.100.a`** (03 Federalist China l_english.yml:871)

Let us see if Chen is the democrat he claims to be.

**`UPC.chinademocraticleague.100.b`** (03 Federalist China l_english.yml:872)

Fools arguing with other fools.

**`UPC.chinademocraticleague.100.c`** (03 Federalist China l_english.yml:873)

[FROM.Capital.GetCapitalVictoryPointName] is at a crossroads.

**`UPC.chinademocraticleague.100.d`** (03 Federalist China l_english.yml:870)

As [GXC.GetAdjective] troops approached Beijing, concerns grew about the democratic future of the Federalist movement. Though Chen Jiongming has vowed to implement a stable transition to a democratic, federal republic, this has not satisfied many of his former progressive allies who worry about their decreasing leverage as unification draws near.

The old Federation of Chinese Democratic Parties has rebranded as the China Democratic League, led by Zhang Junmai of the Democratic Socialist Party. They have organised what they call a peaceful and patriotic opposition to demand the immediate implementation of democracy. The nation now looks to President Chen for his response.

**`UPC.chinademocraticleague.100.t`** (03 Federalist China l_english.yml:869)

The China Democratic League

**Incoming references (1)**

- [GXC.lategame.603](GXC_events_lategame.md#gxclategame603) · `events/GXC events (Liangguang).txt:20734` — `news_event = UPC.chinademocraticleague.100`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
news_event = { #The China Democratic League (Global) - Zhang Junmai Variant
	id = UPC.chinademocraticleague.100
	immediate = { log = "[GetLogInfo]: event UPC.chinademocraticleague.100" }
	title = UPC.chinademocraticleague.100.t
	desc = UPC.chinademocraticleague.100.d
	picture = GFX_news_event_GXC_zhang_junmai

	is_triggered_only = yes

	major = yes
	fire_for_sender = yes
	show_major = { regional_asia_news = yes }
	trigger = { wants_world_news = yes }

	option = {
		log = "[GetLogInfo]: event UPC.chinademocraticleague.100 option UPC.chinademocraticleague.100.a"
		name = UPC.chinademocraticleague.100.a #Let us see if Chen is the democratic he claims to be.
		trigger = {
			is_ally_with = UPC
		}
	}
	option = {
		log = "[GetLogInfo]: event UPC.chinademocraticleague.100 option UPC.chinademocraticleague.100.b"
		name = UPC.chinademocraticleague.100.b #Fools arguing with other fools.
		trigger = {
			is_chinese_tag = yes
			NOT = { is_ally_with = UPC }
		}
	}
	option = {
		log = "[GetLogInfo]: event UPC.chinademocraticleague.100 option UPC.chinademocraticleague.100.c"
		name = UPC.chinademocraticleague.100.c #[FROM.Capital.GetCapitalVictoryPointName] is at a crossroads.
		trigger = {
			is_chinese_tag = no
			NOT = { is_ally_with = UPC }
		}
	}
}
```


---

<a id="upcchinademocraticleague200"></a>
## The China Democratic League — `UPC.chinademocraticleague.200`

`events/UPC events (Federalist China).txt:258–295`

**`UPC.chinademocraticleague.200.a`** (03 Federalist China l_english.yml:878)

We will monitor these developments carefully.

**`UPC.chinademocraticleague.200.b`** (03 Federalist China l_english.yml:879)

Another day, another set of nonsense.

**`UPC.chinademocraticleague.200.c`** (03 Federalist China l_english.yml:880)

China seems to be at another crossroads.

**`UPC.chinademocraticleague.200.d`** (03 Federalist China l_english.yml:877)

Gathering in [UPC.Capital.GetCapitalVictoryPointName], leaders of several parties and groups that made up the Federation of Chinese Democratic Parties have gathered for a stunning announcement: they will henceforth be known as the China Democratic League. This united party, now led by Crescent Moon Society intellectual Luo Longji, have published their manifesto, seeking a third way between revolution and graduation evolution: conscious reform.

President [ROOT.GetLeader] has not yet made any statements on the matter, however it is clear that tensions between the executive and his opposition will continue to rise. How it will be resolved will set the tone for the future of the Federalist movement.

**`UPC.chinademocraticleague.200.t`** (03 Federalist China l_english.yml:876)

The China Democratic League

**Incoming references (1)**

- external · `events/YUN events (Yunnan Clique).txt:14576` — `news_event = UPC.chinademocraticleague.200`

**Outgoing indexed references:** none found

**Original script (complete definition)**

```text
news_event = { #The China Democratic League (Global) - Luo Longji Variant
	id = UPC.chinademocraticleague.200
	immediate = { log = "[GetLogInfo]: event UPC.chinademocraticleague.200" }
	title = UPC.chinademocraticleague.200.t
	desc = UPC.chinademocraticleague.200.d
	picture = GFX_news_event_YUN_luo_longji

	is_triggered_only = yes

	major = yes
	fire_for_sender = yes
	show_major = { regional_asia_news = yes }
	trigger = { wants_world_news = yes }

	option = {
		log = "[GetLogInfo]: event UPC.chinademocraticleague.200 option UPC.chinademocraticleague.200.a"
		name = UPC.chinademocraticleague.200.a #We will monitor these developments carefully.
		trigger = {
			is_ally_with = UPC
		}
	}
	option = {
		log = "[GetLogInfo]: event UPC.chinademocraticleague.200 option UPC.chinademocraticleague.200.b"
		name = UPC.chinademocraticleague.200.b #Another day, another set of nonsense.
		trigger = {
			is_chinese_tag = yes
			NOT = { is_ally_with = UPC }
		}
	}
	option = {
		log = "[GetLogInfo]: event UPC.chinademocraticleague.200 option UPC.chinademocraticleague.200.c"
		name = UPC.chinademocraticleague.200.c #China seems to be at another crossroads.
		trigger = {
			is_chinese_tag = no
			NOT = { is_ally_with = UPC }
		}
	}
}
```

