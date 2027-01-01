# UPC events digestionevents — 7 definitions

Stock KR snapshot. Full original relevant localisation and script blocks. Links are static references, not a proof of runtime reachability. Scope and branches must be read in the actual code. [Contents](README.md).

| ID | Localised title | Line |
|---|---|---:|
| [UPC.digestionevents.001](#upcdigestionevents001) | The Zhejiang Federalists | 601 |
| [UPC.digestionevents.002](#upcdigestionevents002) | The Democratic Stronghold | 677 |
| [UPC.digestionevents.003](#upcdigestionevents003) | Entering the King's Domain | 765 |
| [UPC.digestionevents.004](#upcdigestionevents004) | Breaking Qian from Dian | 854 |
| [UPC.digestionevents.005](#upcdigestionevents005) | Federalism's Cadres in the Red River Basin | 915 |
| [UPC.digestionevents.006](#upcdigestionevents006) | In the Land of Rivers and Valleys | 997 |
| [UPC.digestionevents.007](#upcdigestionevents007) | Old Allies and the Crown Jewel | 1053 |

---

<a id="upcdigestionevents001"></a>
## The Zhejiang Federalists — `UPC.digestionevents.001`

`events/UPC events (Federalist China).txt:601–675`

**`UPC.digestionevents.001.a`** (03 Federalist China l_english.yml:956)

Of course, we can use all the help that we can get!

**`UPC.digestionevents.001.b`** (03 Federalist China l_english.yml:957)

We must be selective about who we allow into our movement.

**`UPC.digestionevents.001.d`** (03 Federalist China l_english.yml:955)

The Federalist Movement of the 1920s had its proponents in the Eastern Five Provinces that would ultimately form the nucleus of Sun Chuanfang's League. Indeed, Marshal Sun at least paid lip-service to the idea of Federalism during his rule, though his brand of Federalism was much more reactionary and authoritarian than the earlier iterations of the movement. Having secured Nanjing and brought the Five Provinces to heel, local Federalist-sympathetic groups have had more room to breathe.

Perhaps the most directly analogous faction is the Zhejiang Autonomy Movement, now led by Chu Fucheng. Made up of local Tongmenghui Reformers and various intellectuals, they responded positively to Hunan's Federalist Constitution, and along with similar groups in Jiangxi and Fujian, they attempted to pass provincial constitutions of their own. While not achieving anywhere near the same success as Hunan and Guangdong, they prove to be willing collaborators.

Ma Xulun is an educator who worked with Zhang Taiyan in the past. A Zhejiang born intellectual, he was dogged by allegations of sympathies to the Kuomintang during the Northern Expedition but managed to make a political comeback during the brief period of Zhili liberalisation. His China Association for Promoting Democracy was mostly forced underground after 1932, but is similarly sympathetic to our movement.

Attempting to follow them are various warlords, nationalists, and regionalists who gave them patronage during Sun's rule and expect protection in return. Most of them are of Chen Yi's clique of Zhejiangers, though some were former members of Chen Tiaoyuan's Anhui government. They will no doubt expect positions of prominence in addition to provincial autonomy should they join our government.

**`UPC.digestionevents.001.t`** (03 Federalist China l_english.yml:954)

The Zhejiang Federalists

**Incoming references (1)**

- external · `common/on_actions/on_actions_Federalist_China.txt:47` — `country_event = { id = UPC.digestionevents.001 days = 3 }`

**Outgoing indexed references:** [GXC_DSP_small_effect](GXC_effects.md#gxc_dsp_small_effect), [GXC_PIP_medium_effect](GXC_effects.md#gxc_pip_medium_effect), [GXC_PIP_small_effect](GXC_effects.md#gxc_pip_small_effect), [GXC_SAF_large_effect](GXC_effects.md#gxc_saf_large_effect), [UPC_add_enthusiasm_medium_effect](UPC_effects.md#upc_add_enthusiasm_medium_effect), [UPC_sub_enthusiasm_large_effect](UPC_effects.md#upc_sub_enthusiasm_large_effect)

**Original script (complete definition)**

```text
country_event = { #The Zhejiang Federalists
	id = UPC.digestionevents.001
	title = UPC.digestionevents.001.t
	desc = UPC.digestionevents.001.d
	picture = GFX_report_event_LEP_UPC_zhejiang_feds

	is_triggered_only = yes #[On Action]: Completes Peace Conference while owning Nanjing and Zhejiang, LEP/ANQ/CHI don’t exist.

	fire_only_once = yes

	option = {
		log = "[GetLogInfo]: event UPC.digestionevents.001 option UPC.digestionevents.001.a"
		name = UPC.digestionevents.001.a #Of course, we can use all the help that we can get!
		LEP = {
			LEP_ma_xulun = { CHN_recruit_character_effect = yes }
			LEP_chu_fucheng = { CHN_recruit_character_effect = yes }
			LEP_chen_yi = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			LEP_tang_enbo = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			LEP_ge_jingen = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			LEP_lin_wei = { custom_effect_tooltip = character_becomes_a_general }
		}
		ANQ = {
			ANQ_cao_wanshun = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			ANQ_chen_anbao = { custom_effect_tooltip = character_becomes_a_general }
		}
		custom_effect_tooltip = tooltip_white_line
		UPC_sub_enthusiasm_large_effect = yes
		if = {
			limit = { tag = GXC }
			GXC_SAF_large_effect = yes
			GXC_PIP_medium_effect = yes
			GXC_DSP_small_effect = yes
		}
		else = {
			YUN_HRY_large_effect = yes
			YUN_PGP_medium_effect = yes
			YUN_CMS_small_effect = yes
		}
		hidden_effect = {
			LEP = {
				LEP_chen_yi = { CHN_recruit_character_effect = yes }
				LEP_tang_enbo = { CHN_recruit_character_effect = yes }
				LEP_ge_jingen = { CHN_recruit_character_effect = yes }
				LEP_lin_wei = { CHN_recruit_character_effect = yes }
			}
			ANQ = {
				ANQ_cao_wanshun = { CHN_recruit_character_effect = yes }
				ANQ_chen_anbao = { CHN_recruit_character_effect = yes }
			}
		}
	}
	option = {
		log = "[GetLogInfo]: event UPC.digestionevents.001 option UPC.digestionevents.001.b"
		name = UPC.digestionevents.001.b #We must be selective about who we allow into our movement.
		LEP = {
			LEP_ma_xulun = { CHN_recruit_character_effect = yes }
			LEP_chu_fucheng = { CHN_recruit_character_effect = yes }
		}
		custom_effect_tooltip = tooltip_white_line
		UPC_add_enthusiasm_medium_effect = yes
		if = {
			limit = { tag = GXC }
			GXC_PIP_small_effect = yes
			GXC_DSP_small_effect = yes
		}
		else = {
			YUN_PGP_small_effect = yes
			YUN_CMS_small_effect = yes
		}
	}
}
```


---

<a id="upcdigestionevents002"></a>
## The Democratic Stronghold — `UPC.digestionevents.002`

`events/UPC events (Federalist China).txt:677–763`

**`HNN_li_jiannong_sic_desc`** (HNN - Hunan l_english.yml:319)

§YBorn:§! §LJune 10th, 1880, in Shaoyang County, Hunan Province, Great Qing§!
§YAlignment:§! §cFederalist§!
§YBackground:§! §LBorn into a peasant family, Li Jiannong attended a local academy upon growing up. Li would grow resentful of the officials there for incompetence and lack of knowledge on their part. He attended the Hunan Middle Road Normal School in 1904, and graduated with a specialisation in history. While studying economics in Japan, Li became associated with Sun and the Tongmenghui. After the Qing Dynasty fell, Li became a staunch defender of the republic.

In his newspapers, Li advocated for provincial autonomy, and opposed warlordism. Li's work on provincial autonomy and political reform attracted the attention of Governor Zhao Hengti, who invited Li to Changsha to draft a provincial constitution in 1922. Li would remain in Hunan thereafter, helping Zhao promote his political programme. Li's work in promoting federalism has turned him into Governor Zhao's right hand man and a capable theorist for the Hunanese federalist movement.§!

**`HNN_tang_hualong_sic_desc`** (HNN - Hunan l_english.yml:344)

§YBorn:§! §LNovember 27th, 1874, in Huangzhou, Hubei Province, Great Qing§!
§YAlignment:§! §SCERA§!
§YBackground:§! §LThe older brother of Tang Xiangming, the older Tang is different from the admiral in many respects. A graduate of Huanggang Jinggu Academy, Tang became a capable economist and rationalist thinker. Tang spent the last few years of the Qing Dynasty teaching at various institutions, and then worked as a government official.

When the Xinhai Revolution kicked off, Tang pushed for various officers to join up with the republicans, including Tang Xiangming and Li Yuanhong. Tang served Yuan Shikai's government until the former decided to make his imperial ambitions known, after which Tang fled to Tianjin and then to Shanghai. Tang returned to Beijing after Yuan's death and Duan ascended, but found himself alienated by 1918 and left to travel abroad.

He returned to China a nearly decade later, first to Beijing in 1927 with his political ally Liang Qichao, then a year later he went to join his brother in Hunan, where the younger Tang was serving as the garrison commander of Yueyang. Tang became the mayor of the city, and spearheaded the expansion of the Chinese Constitutionalist Party within Hunan, building it as one of the two major rivals to Zhao's PRS. However the 1932 election, Tang Hualong's best chance at the Governorship, saw it slip through his fingers due to disagreements with the Hunan FCDP Chairman Zhou Shizhao and the defection of the YCP to Zhao's side. With this chance lost, Tang Hualong's hopes of returning to prominence rest on the actions of his brother, and how much constitutional reform the admiral is willing to adhere to.§!

**`UPC.digestionevents.002.a`** (03 Federalist China l_english.yml:961)

Hunan's civilian apparatus is its greatest strength, we should use it.

**`UPC.digestionevents.002.b`** (03 Federalist China l_english.yml:962)

Hunan only survived this long due to the Xiang Army, we should repay them in kind.

**`UPC.digestionevents.002.d`** (03 Federalist China l_english.yml:960)

Sometimes called the democratic island of China, we've recently brought Hunan into the fold. For over a decade the Province has been ruled by its Civilian Governor, Zhao Hengti. Soon after taking power in late 1920 one of his first actions was to foment the creation and implementation of Hunan's Provincial Constitution. Since it was implemented on January 1st, 1922, Zhao has been a notable name in the Federalist Movement. Even while a part of the Zhili clique, and unable to outright join the Grand Republican Alliance, Zhao used his position to soften the Zhili against the GRA, acting as a legal front for us in many ways.

However he is not Hunan's only name in the movement. Most famously in 1932 Huang Yanpei fled Shanghai and found himself in Changsha, and has operated from there for the last few years. And locally the FCDP is uniquely able to stand on its own, led by Zhou Shizhao, a harsh critic of Zhao's who would want him removed as Governor. Hunan's decade as the Federalist experiment has caused it to develop quite a robust civilian apparatus, one that could be of assistance to us.

But that's not the entire story, Zhao's remained Governor not just due to his civilian apparatus, but because of the Xiang Army. While nowhere near apolitical or lacking opinions, it has been accepting of Zhao being a civilian first and the growing civilian control over the local army. While only a small few of the commanders are truly Federalists, the army as a whole would be an excellent addition to our ranks, allowing us to rely less on our more unsavoury generals.

Our resources are limited however, and we can't recruit everyone, so we'll need to make a choice between Hunan's civilian apparatus or the Xiang Army commanders.

**`UPC.digestionevents.002.t`** (03 Federalist China l_english.yml:959)

The Democratic Stronghold

**Incoming references (1)**

- external · `common/on_actions/on_actions_Federalist_China.txt:63` — `country_event = { id = UPC.digestionevents.002 days = 3 }`

**Outgoing indexed references:** [GXC_DSP_medium_effect](GXC_effects.md#gxc_dsp_medium_effect), [GXC_PIP_small_effect](GXC_effects.md#gxc_pip_small_effect), [GXC_YUE_medium_effect](GXC_effects.md#gxc_yue_medium_effect), [UPC_ctr_enthusiasm_medium_effect](UPC_effects.md#upc_ctr_enthusiasm_medium_effect), [UPC_ext_enthusiasm_medium_effect](UPC_effects.md#upc_ext_enthusiasm_medium_effect)

**Original script (complete definition)**

```text
country_event = { #The Democratic Stronghold
	id = UPC.digestionevents.002
	title = UPC.digestionevents.002.t
	desc = UPC.digestionevents.002.d
	picture = GFX_report_event_HNN_UPC_hunan_feds

	is_triggered_only = yes ##[On Action]: Completes Peace Conference while owning Changsha, HNN doesn't exist.

	fire_only_once = yes

	option = {
		log = "[GetLogInfo]: event UPC.digestionevents.002 option UPC.digestionevents.002.a"
		name = UPC.digestionevents.002.a #Hunan's civilian apparatus is its greatest strength, we should use it.
		HNN = {
			HNN_li_jiannong = { CHN_recruit_character_effect = yes }
			HNN_tang_hualong = { CHN_recruit_character_effect = yes }
			HNN_zhou_shizhao = { CHN_recruit_character_effect = yes }
			HNN_huang_yanpei = { CHN_recruit_character_effect = yes }
			HNN_zhao_hengti = { custom_effect_tooltip = character_becomes_a_general }
		}
		custom_effect_tooltip = tooltip_white_line
		UPC_ctr_enthusiasm_medium_effect = yes
		if = {
			limit = { tag = GXC }
			GXC_DSP_medium_effect = yes
			GXC_PIP_small_effect = yes
		}
		else = {
			YUN_CMS_medium_effect = yes
			YUN_PGP_small_effect = yes
		}
		hidden_effect = {
			add_advisor_role = {
				character = HNN_li_jiannong
				advisor = {
					slot = political_advisor
					idea_token = HNN_li_jiannong_advisor
					desc = HNN_li_jiannong_sic_desc
					traits = { KR_influential_intellectual }
				}
			}
			add_advisor_role = {
				character = HNN_tang_hualong
				advisor = {
					slot = political_advisor
					idea_token = HNN_tang_hualong_advisor
					desc = HNN_tang_hualong_sic_desc
					traits = { KR_leftist_lawyer }
				}
			}
			HNN = {
				HNN_zhao_hengti = { CHN_recruit_character_effect = yes }
			}
		}
	}
	option = {
		log = "[GetLogInfo]: event UPC.digestionevents.002 option UPC.digestionevents.002.b"
		name = UPC.digestionevents.002.b #Hunan only survived this long due to the Xiang Army, we should repay them in kind.
		HNN = {
			HNN_zhao_hengti = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			HNN_chen_quzhen = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			HNN_ye_kaixin = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			HNN_he_yaozu = { custom_effect_tooltip = character_becomes_a_general }
		}
		custom_effect_tooltip = tooltip_white_line
		UPC_ext_enthusiasm_medium_effect = yes
		if = {
			limit = { tag = GXC }
			GXC_YUE_medium_effect = yes
			GXC_PIP_small_effect = yes
		}
		else = {
			YUN_TJY_medium_effect = yes
			YUN_PGP_small_effect = yes
		}
		hidden_effect = {
			HNN = {
				HNN_zhao_hengti = { CHN_recruit_character_effect = yes }
				HNN_chen_quzhen = { CHN_recruit_character_effect = yes }
				HNN_ye_kaixin = { CHN_recruit_character_effect = yes }
			}
		}
	}
}
```


---

<a id="upcdigestionevents003"></a>
## Entering the King's Domain — `UPC.digestionevents.003`

`events/UPC events (Federalist China).txt:765–852`

**`UPC.digestionevents.003.a`** (03 Federalist China l_english.yml:966)

Yunnan's Federalism is Tang's game, not their's.

**`UPC.digestionevents.003.b`** (03 Federalist China l_english.yml:967)

They were only acting for the sake of their province.

**`UPC.digestionevents.003.d`** (03 Federalist China l_english.yml:965)

The bastion of the Southwest and the kingdom of the Republicans has finally fallen to [ROOT.GetNameDef]'s armies. And with it, the inheritance of a muddied political structure and dynamic prime for exploitation, or to undermine any stable rulership within the province. With the fall of Tang Jiyao, a Pandora's Box of politics has unravelled before [ROOT.GetLeader] and his administration, and it is crucial that a stable provincial policy be implemented.

For all of his faults, Tang Jiyao presents himself as perhaps an unabashed foregone conclusion. In any other ambition for the Federalist project within Yunnan, it would be doomed to failure without Tang carrying it. Arguably the most prominent Federalist leader on the national level, his more pragmatic outlook on the ideology penned with Zhang Taiyan, one of its intellectual founders, has seen his interpretation be that of a conservative yet progressive one. Marred by a political career of sacrifice, he is nonetheless too big of a name to refuse. Tied together, the local new style democrats are a natural addition to defang some of Tang's authoritarian inclinations.

The real question is whether to expand the provincial administration to include some of Tang's detractors, or his enemies. Long Yun's clique of Kuomintang sympathetic Beiyang aides and staffers, for example, or Hu Ruoyu and his pull amongst the gentry classes. Whilst their incorporation would posit a stronger national movement, it would open up Yunnanese politics to become another powder-keg of instability.

**`UPC.digestionevents.003.t`** (03 Federalist China l_english.yml:964)

Entering the King's Domain

**Incoming references (1)**

- external · `common/on_actions/on_actions_Federalist_China.txt:79` — `country_event = { id = UPC.digestionevents.003 days = 3 }`

**Outgoing indexed references:** [GXC_DSP_small_effect](GXC_effects.md#gxc_dsp_small_effect), [GXC_PIP_small_effect](GXC_effects.md#gxc_pip_small_effect), [GXC_SAF_large_effect](GXC_effects.md#gxc_saf_large_effect), [GXC_YUE_medium_effect](GXC_effects.md#gxc_yue_medium_effect), [UPC_sub_enthusiasm_medium_effect](UPC_effects.md#upc_sub_enthusiasm_medium_effect)

**Original script (complete definition)**

```text
country_event = { #Entering the King's Domain
	id = UPC.digestionevents.003
	title = UPC.digestionevents.003.t
	desc = UPC.digestionevents.003.d
	picture = GFX_report_event_YUN_UPC_yunnan_federalists

	is_triggered_only = yes #[On Action]: Completes Peace Conference while owning Kunming, YUN doesn’t exist.

	fire_only_once = yes

	option = {
		log = "[GetLogInfo]: event UPC.digestionevents.003 option UPC.digestionevents.003.a"
		name = UPC.digestionevents.003.a #Yunnan's Federalism is Tang's game, not their's.
		YUN = {
			YUN_wang_dong = { CHN_recruit_character_effect = yes }
			YUN_liang_shiqiu = { CHN_recruit_character_effect = yes }
			YUN_wen_yiduo = { CHN_recruit_character_effect = yes }
			YUN_tang_jiyao = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			YUN_tang_jiyu = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			YUN_tang_xiaoying = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			YUN_sun_du = { custom_effect_tooltip = character_becomes_a_general }
		}
		custom_effect_tooltip = tooltip_white_line
		UPC_EXT_enthusiasm_small_effect = yes
		if = {
			limit = { tag = GXC }
			GXC_YUE_medium_effect = yes
			GXC_PIP_small_effect = yes
			GXC_DSP_small_effect = yes
		}
		hidden_effect = {
			YUN = {
				YUN_tang_jiyao = { CHN_recruit_character_effect = yes }
				YUN_tang_xiaoying = { CHN_recruit_character_effect = yes }
				YUN_tang_jiyu = { CHN_recruit_character_effect = yes }
				YUN_sun_du = { CHN_recruit_character_effect = yes }
			}
		}
	}
	option = {
		log = "[GetLogInfo]: event UPC.digestionevents.003 option UPC.digestionevents.003.b"
		name = UPC.digestionevents.003.b #They were only acting for the sake of their province.
		YUN = {
			YUN_wang_dong = { CHN_recruit_character_effect = yes }
			YUN_li_peiyan = { CHN_recruit_character_effect = yes }
			YUN_liang_shiqiu = { CHN_recruit_character_effect = yes }
			YUN_wen_yiduo = { CHN_recruit_character_effect = yes }
			YUN_tang_jiyao = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			YUN_tang_xiaoying = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			YUN_tang_jiyu = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			YUN_sun_du = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			YUN_long_yun = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			YUN_hu_ruoyu = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			YUN_li_xuanting = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			YUN_zhang_ruji = { custom_effect_tooltip = character_becomes_a_general }
		}
		custom_effect_tooltip = tooltip_white_line
		UPC_sub_enthusiasm_medium_effect = yes
		if = {
			limit = { tag = GXC }
			GXC_SAF_large_effect = yes
			GXC_YUE_medium_effect = yes
			GXC_DSP_small_effect = yes
		}
		hidden_effect = {
			YUN = {
				YUN_tang_jiyao = { CHN_recruit_character_effect = yes }
				YUN_tang_xiaoying = { CHN_recruit_character_effect = yes }
				YUN_tang_jiyu = { CHN_recruit_character_effect = yes }
				YUN_sun_du = { CHN_recruit_character_effect = yes }
				YUN_long_yun = { CHN_recruit_character_effect = yes }
				YUN_hu_ruoyu = { CHN_recruit_character_effect = yes }
				YUN_li_xuanting = { CHN_recruit_character_effect = yes }
				YUN_zhang_ruji = { CHN_recruit_character_effect = yes }
			}
		}
	}
}
```


---

<a id="upcdigestionevents004"></a>
## Breaking Qian from Dian — `UPC.digestionevents.004`

`events/UPC events (Federalist China).txt:854–913`

**`UPC.digestionevents.004.a`** (03 Federalist China l_english.yml:971)

The Patriot and the Executioner guarantee progress.

**`UPC.digestionevents.004.b`** (03 Federalist China l_english.yml:972)

Liu Xianqian and his clan are malleable.

**`UPC.digestionevents.004.c`** (03 Federalist China l_english.yml:973)

The Constitutionalists will ensure civilian primacy.

**`UPC.digestionevents.004.d`** (03 Federalist China l_english.yml:970)

Perhaps the black spot of the Southwest, Guizhou's domestic politics has always been married to those of its stronger, wealthier, and more influential neighbours: Hunan, Yunnan, Sichuan, and Guangxi. Once long dominated by the Liu clan, based out of Xingyi and tenuously backed by the Yunnan Clique, Guizhou had found itself enwrapped in the chaotic inertia of the Warlord Era, and until recently was de-facto split in half.

Thrust into the chaos of Xinhai, invaded by Tang Jiyao with the aide of Liu Xianshi (and on behalf of Cai E), the subsequent rulership by Liu would see Guizhou's political scene settle on battlelines within the Guizhou clique. The Old Xingyi Clique, led by the Liu family, and the New Xingyi Clique led by Yuan Zuming. In addition there is the Tongzi Clique, the gentry, the Constitutionalists, the functionally dead New Guizhou Clique, and others.

Whilst the Old Guizhou Clique harkens towards the era of Xinhai reformers, at least in spirit, a split has occurred within the present occupation's mandate of which local power player to empower. Presently on the field there exists Yuan Zuming's eclectic New Xingyi Clique with its tepid ties to the Young China Party and the Federalist project, alongside Zhou Xicheng's insidious Tongzi Clique. Another option is that of the Liu clan under Liu Xianqian, an ancient man with bad blood against Yuan, but ultimately expected to not amount to much. Or the middle of the road option, the Constitutionalists under Ren Kecheng, who have sat in the back wings of politics since their heyday in Xinhai, but would likely upset local politics to a tense degree.

**`UPC.digestionevents.004.t`** (03 Federalist China l_english.yml:969)

Breaking Qian from Dian

**Incoming references (1)**

- external · `common/on_actions/on_actions_Federalist_China.txt:105` — `country_event = { id = UPC.digestionevents.004 days = 3 }`

**Outgoing indexed references:** [GXC_CMC_small_effect](GXC_effects.md#gxc_cmc_small_effect), [GXC_GIM_medium_effect](GXC_effects.md#gxc_gim_medium_effect), [GXC_SAF_medium_effect](GXC_effects.md#gxc_saf_medium_effect), [GXC_YUE_medium_effect](GXC_effects.md#gxc_yue_medium_effect), [UPC_ctr_enthusiasm_medium_effect](UPC_effects.md#upc_ctr_enthusiasm_medium_effect)

**Original script (complete definition)**

```text
country_event = { #Breaking Qian from Dian
	id = UPC.digestionevents.004
	title = UPC.digestionevents.004.t
	desc = UPC.digestionevents.004.d
	picture = GFX_report_event_HNN_UPC_guizhou_clique

	is_triggered_only = yes #[On Action]: Completes Peace Conference while owning Guiyang, YUN/HNN, don’t exist.

	fire_only_once = yes

	option = {
		log = "[GetLogInfo]: event UPC.digestionevents.004 option UPC.digestionevents.004.a"
		name = UPC.digestionevents.004.a #The Patriot and the Executioner guarantee progress.
		HNN = {
			HNN_yuan_zuming = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			HNN_zhou_xicheng = { custom_effect_tooltip = character_becomes_a_general }
		}
		custom_effect_tooltip = tooltip_white_line
		UPC_EXT_enthusiasm_large_effect = yes
		if = {
			limit = { tag = GXC }
			GXC_SAF_medium_effect = yes
			GXC_YUE_medium_effect = yes
		}
		hidden_effect = {
			HNN = {
				HNN_yuan_zuming = { CHN_recruit_character_effect = yes }
				HNN_zhou_xicheng = { CHN_recruit_character_effect = yes }
			}
		}
	}
	option = {
		log = "[GetLogInfo]: event UPC.digestionevents.004 option UPC.digestionevents.004.b"
		name = UPC.digestionevents.004.b #Liu Xianqian and his clan are malleable.
		YUN = {
			YUN_liu_xianqian = { custom_effect_tooltip = character_becomes_a_general }
		}
		custom_effect_tooltip = tooltip_white_line
		UPC_SUB_enthusiasm_medium_effect = yes
		if = {
			limit = { tag = GXC }
			GXC_SAF_medium_effect = yes
			GXC_GIM_medium_effect = yes
			GXC_CMC_small_effect = yes
		}
		hidden_effect = {
			YUN = {
				YUN_liu_xianqian = { CHN_recruit_character_effect = yes }
			}
		}
	}
	option = {
		log = "[GetLogInfo]: event UPC.digestionevents.004 option UPC.digestionevents.004.c"
		name = UPC.digestionevents.004.c #The Constitutionalists will ensure civilian primacy.
		add_political_power = -30
		add_stability = -0.02
		UPC_ctr_enthusiasm_medium_effect = yes
	}
}
```


---

<a id="upcdigestionevents005"></a>
## Federalism's Cadres in the Red River Basin — `UPC.digestionevents.005`

`events/UPC events (Federalist China).txt:915–995`

**`UPC.digestionevents.005.a`** (03 Federalist China l_english.yml:977)

Putting on a suit does not wash you of your sins.

**`UPC.digestionevents.005.b`** (03 Federalist China l_english.yml:978)

Their reorientation may have saved them just yet.

**`UPC.digestionevents.005.d`** (03 Federalist China l_english.yml:976)

With the fall of Chongqing in the past few days, it has been advised that officials should be sent to Sichuan to start laying the groundwork for self-governance. The capture of this hub has brought many interest groups and past federalist advocates to our attention, the main proponent being Xiong Kewu's clique of officers that have emerged from hiding.

Xiong, for his part, championed federalism as early as the 1920s, though his influence has faded up until now due to the particularly hostile attitudes towards this ideal in the intervening years. With Xiong also comes a mix of progressive thinkers who have opened up to the federal model, headed by Zhang Lan. Naturally, their incorporation as local and national actors is a foregone conclusion.

The more pressing concern is the presence of other political figures who are less devoted to federalism's cause. Sichuan's infamously fragmented nature has resulted in many petty warlords holding out in their own jurisdictions, the main heads being generals Liu Wenhui, Deng Xihou and Li Jiayu, who have all recently aimed to promote an agenda more open to the federalist goal, though suspicions remain about their devotion to the movement as a whole. With their main connection to the Young China Party, itself an old force founded in Sichuan, these men are privy to the Federalist cause, albeit deviate on ideology in some areas — leaving much division on their acceptance into government.

**`UPC.digestionevents.005.t`** (03 Federalist China l_english.yml:975)

Federalism's Cadres in the Red River Basin

**Incoming references (1)**

- external · `common/on_actions/on_actions_Federalist_China.txt:121` — `country_event = { id = UPC.digestionevents.005 days = 3 }`

**Outgoing indexed references:** [GXC_DSP_medium_effect](GXC_effects.md#gxc_dsp_medium_effect), [GXC_DSP_small_effect](GXC_effects.md#gxc_dsp_small_effect), [GXC_PIP_medium_effect](GXC_effects.md#gxc_pip_medium_effect), [GXC_YUE_medium_effect](GXC_effects.md#gxc_yue_medium_effect), [UPC_add_enthusiasm_medium_effect](UPC_effects.md#upc_add_enthusiasm_medium_effect), [UPC_sub_enthusiasm_large_effect](UPC_effects.md#upc_sub_enthusiasm_large_effect)

**Original script (complete definition)**

```text
country_event = { #Federalism's Cadres in the Red River Basin
	id = UPC.digestionevents.005
	title = UPC.digestionevents.005.t
	desc = UPC.digestionevents.005.d
	picture = GFX_report_event_SZC_UPC_sichuan_feds

	is_triggered_only = yes #[On Action]: Completes Peace Conference while owning Chongqing, SZC doesn’t exist.

	fire_only_once = yes

	option = {
		log = "[GetLogInfo]: event UPC.digestionevents.005 option UPC.digestionevents.005.a"
		name = UPC.digestionevents.005.a #Putting on a suit does not wash you of your sins.
		SZC = {
			SZC_zhang_lan = { CHN_recruit_character_effect = yes }
			SZC_xiong_kewu = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			SZC_dan_maoxin = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			SZC_che_yaoxian = { custom_effect_tooltip = character_becomes_a_general }
		}
		custom_effect_tooltip = tooltip_white_line
		UPC_add_enthusiasm_medium_effect = yes
		if = {
			limit = { tag = GXC }
			GXC_PIP_medium_effect = yes
			GXC_DSP_medium_effect = yes
		}
		else = {
			YUN_PGP_medium_effect = yes
			YUN_CMS_medium_effect = yes
		}
		hidden_effect = {
			SZC = {
				SZC_xiong_kewu = { CHN_recruit_character_effect = yes }
				SZC_dan_maoxin = { CHN_recruit_character_effect = yes }
				SZC_che_yaoxian = { CHN_recruit_character_effect = yes }
			}
		}
	}
	option = {
		log = "[GetLogInfo]: event UPC.digestionevents.005 option UPC.digestionevents.005.b"
		name = UPC.digestionevents.005.b #Their reorientation may have saved them just yet.
		SZC = {
			SZC_zhang_lan = { CHN_recruit_character_effect = yes }
			SZC_xiong_kewu = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			SZC_dan_maoxin = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			SZC_liu_wenhui = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			SZC_li_jiayu = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			SZC_deng_xihou = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			SZC_leng_yindong = { custom_effect_tooltip = character_becomes_a_general }
		}
		custom_effect_tooltip = tooltip_white_line
		UPC_sub_enthusiasm_large_effect = yes
		if = {
			limit = { tag = GXC }
			GXC_YUE_medium_effect = yes
			GXC_DSP_small_effect = yes
		}
		else = {
			YUN_TJY_medium_effect = yes
			YUN_CMS_small_effect = yes
		}
		hidden_effect = {
			SZC = {
				SZC_xiong_kewu = { CHN_recruit_character_effect = yes }
				SZC_dan_maoxin = { CHN_recruit_character_effect = yes }
				SZC_che_yaoxian = { CHN_recruit_character_effect = yes }
				SZC_liu_wenhui = { CHN_recruit_character_effect = yes }
				SZC_li_jiayu = { CHN_recruit_character_effect = yes }
				SZC_deng_xihou = { CHN_recruit_character_effect = yes }
				SZC_leng_yindong = { CHN_recruit_character_effect = yes }
			}
		}
	}
}
```


---

<a id="upcdigestionevents006"></a>
## In the Land of Rivers and Valleys — `UPC.digestionevents.006`

`events/UPC events (Federalist China).txt:997–1051`

**`UPC.digestionevents.006.a`** (03 Federalist China l_english.yml:982)

You'd scant find an honest Federalist here...

**`UPC.digestionevents.006.b`** (03 Federalist China l_english.yml:983)

We can be magnanimous, if only a little.

**`UPC.digestionevents.006.d`** (03 Federalist China l_english.yml:981)

Perhaps comparable only to Hunan in its national repute for a highly militaristic provincial culture, Guangxi's landscape and people equally represent its war-torn history. As the common Guangxi saying goes: "In Guangxi there is no place without mountains; there is no mountains without caves; there is no cave without bandits". Torn up between deep river valleys and soaring mountain heights, with bandits at every level in-between, Guangxi is a terribly poor province, with practically only one city of note: the provincial capital of Nanning.

Similarly, due to the sheer dominance of the Old and New Guangxi Cliques, Federalism has hardly had the ripe environment to take root within the province. Of course, that isn't to say it hasn't been tried. During the heyday of the Guangxi Age of Heroes of the 1920s, many alternatives were floated so as to be an ally to either Chen Jiongming, or Tang Jiyao.

For instance, Liu Zhenhuan, whilst ostensibly tied to the Old Political Science Clique and the China Democratic League, petitioned Tang Jiyao in the 1920s to aid his invasion on the eve of the Northern Expedition, in exchange for the Guangxi governorship. Lin Hu, a member of the Young Guangxi faction of the Old Guangxi Clique, was a potential rival and simultaneously strong ally of Chen Jiongming, and even Ma Ji himself had ties to Zhao Hengti in Hunan.

As it stands currently, with the growing national prospects of the Federalist movement, it is integral that [ROOT.GetLeader] secure an alliance with any willing takers within the region. But his choices are rather limited; the ever present option is that of Liu Zhenhuan, who's Machiavellian manoeuvring has seen him positioned as a "democrat". But it also possible to balance his ambitions, by establishing a connection with Lin Hu, and Yang Ximin; his own tenuous old allies.

**`UPC.digestionevents.006.t`** (03 Federalist China l_english.yml:980)

In the Land of Rivers and Valleys

**Incoming references (1)**

- external · `common/on_actions/on_actions_Federalist_China.txt:137` — `country_event = { id = UPC.digestionevents.006 days = 3 }`

**Outgoing indexed references:** [UPC_sub_enthusiasm_medium_effect](UPC_effects.md#upc_sub_enthusiasm_medium_effect), [UPC_sub_enthusiasm_small_effect](UPC_effects.md#upc_sub_enthusiasm_small_effect)

**Original script (complete definition)**

```text
country_event = { #In the Land of Rivers and Valleys
	id = UPC.digestionevents.006
	title = UPC.digestionevents.006.t
	desc = UPC.digestionevents.006.d
	picture = GFX_report_event_GXC_UPC_guangxi_feds

	is_triggered_only = yes #[On Action]: Completes Peace Conference while owning Nanning, GXC doesn’t exist.

	fire_only_once = yes

	option = {
		log = "[GetLogInfo]: event UPC.digestionevents.006 option UPC.digestionevents.006.a"
		name = UPC.digestionevents.006.a #You'd scant find an honest Federalist here...
		GXC = {
			GXC_liu_zhenhuan = { custom_effect_tooltip = character_becomes_a_general }
		}
		custom_effect_tooltip = tooltip_white_line
		UPC_sub_enthusiasm_small_effect = yes
		if = {
			limit = { tag = YUN }
			YUN_TJY_medium_effect = yes
			YUN_CMS_medium_effect = yes
		}
		hidden_effect = {
			GXC = {
				GXC_liu_zhenhuan = { CHN_recruit_character_effect = yes }
			}
		}
	}
	option = {
		log = "[GetLogInfo]: event UPC.digestionevents.006 option UPC.digestionevents.006.b"
		name = UPC.digestionevents.006.b #We can be magnanimous, if only a little.
		GXC = {
			GXC_liu_zhenhuan = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			GXC_yang_ximin = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			GXC_lin_hu = { custom_effect_tooltip = character_becomes_a_general }
		}
		custom_effect_tooltip = tooltip_white_line
		UPC_sub_enthusiasm_medium_effect = yes
		if = {
			limit = { tag = YUN }
			YUN_TJY_medium_effect = yes
			YUN_HRY_large_effect = yes
		}
		hidden_effect = {
			GXC = {
				GXC_liu_zhenhuan = { CHN_recruit_character_effect = yes }
				GXC_yang_ximin = { CHN_recruit_character_effect = yes }
				GXC_lin_hu = { CHN_recruit_character_effect = yes }
			}
		}
	}
}
```


---

<a id="upcdigestionevents007"></a>
## Old Allies and the Crown Jewel — `UPC.digestionevents.007`

`events/UPC events (Federalist China).txt:1053–1123`

**`UPC.digestionevents.007.a`** (03 Federalist China l_english.yml:987)

Only the pure, vet them all for... importance.

**`UPC.digestionevents.007.b`** (03 Federalist China l_english.yml:988)

The whole Yue Clique are gallant warriors for Federalism.

**`UPC.digestionevents.007.d`** (03 Federalist China l_english.yml:986)

And it has been done, the army's grand campaign has won it perhaps the finest city in the Southwest, except for perhaps Hong Kong. The Shining Light on the Pearl River Delta, Guangzhou, has long been the seat of all major Southern Governments during the Warlord Era. Hosting all manner of officials within its urban sprawl, such as Sun Yat-sen, Cen Chunxuan, Chen Jiongming, Tang Jiyao, Tang Shaoyi, Hu Hanmin, Wang Jingwei, and many more. Considering to be the Southern equivalent to Nanjing, or Beijing, in terms of projecting national power, its seizure by [ROOT.GetLeader] has all but legitimised his authority in the Southwest.

Naturally however, with the induction of Guangzhou and its surrounding territories into his administration, [ROOT.GetLeader] has been left with... what some would consider a mixture of loose friends and gaping wounds making their acquaintances once again. On the road to Federalism, there has perhaps been as few an assortment of staunch defenders of its values, or more sincerely, of Chen Jiongming, than that of the Yue Army.

Led by Ye Ju and staffed by individuals close to their Old Chief, namely the Haifeng Clique, they have managed to persist in perpetuity due to grit, determination, a little bit of luck, and a few less than glorious deals. However, it is only natural that the Yue Clique and Army be incorporated into the new administration.

For his part, Chen Jiongming has signalled that he seeks not field command, instead opting to retain himself to politics. The question left on the table is: how wide do we open the door for them?

**`UPC.digestionevents.007.t`** (03 Federalist China l_english.yml:985)

Old Allies and the Crown Jewel

**Incoming references (1)**

- external · `common/on_actions/on_actions_Federalist_China.txt:153` — `country_event = { id = UPC.digestionevents.007 days = 3 }`

**Outgoing indexed references:** [UPC_add_enthusiasm_small_effect](UPC_effects.md#upc_add_enthusiasm_small_effect), [UPC_sub_enthusiasm_small_effect](UPC_effects.md#upc_sub_enthusiasm_small_effect)

**Original script (complete definition)**

```text
country_event = { #Old Allies and the Crown Jewel
	id = UPC.digestionevents.007
	title = UPC.digestionevents.007.t
	desc = UPC.digestionevents.007.d
	picture = GFX_report_event_GXC_UPC_guangdong_feds

	is_triggered_only = yes #[On Action]: Completes Peace Conference while owning Guangzhou, GXC doesn’t exist.

	fire_only_once = yes

	option = {
		log = "[GetLogInfo]: event UPC.digestionevents.007 option UPC.digestionevents.007.a"
		name = UPC.digestionevents.007.a #Of course we'd welcome our Yue friends! Just you know, vet them first.
		GXC = {
			GXC_chen_qiyou = { CHN_recruit_character_effect = yes }
			GXC_chen_yansheng = { CHN_recruit_character_effect = yes }
			GXC_ye_ju = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			GXC_ma_yuhang = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			GXC_zhong_xiunan = { custom_effect_tooltip = character_becomes_a_general }
		}
		custom_effect_tooltip = tooltip_white_line
		UPC_add_enthusiasm_small_effect = yes
		if = {
			limit = { tag = YUN }
			YUN_PGP_medium_effect = yes
			YUN_TJY_small_effect = yes
		}
		hidden_effect = {
			GXC = {
				GXC_ye_ju = { CHN_recruit_character_effect = yes }
				GXC_ma_yuhang = { CHN_recruit_character_effect = yes }
				GXC_zhong_xiunan = { CHN_recruit_character_effect = yes }
			}
		}
	}
	option = {
		log = "[GetLogInfo]: event UPC.digestionevents.007 option UPC.digestionevents.007.b"
		name = UPC.digestionevents.007.b #The Yue Army preserved Cantonese Federalism.
		GXC = {
			GXC_chen_qiyou = { CHN_recruit_character_effect = yes }
			GXC_chen_yansheng = { CHN_recruit_character_effect = yes }
			GXC_ye_ju = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			GXC_ma_yuhang = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			GXC_zhong_xiunan = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			GXC_xiong_lue = { custom_effect_tooltip = character_becomes_a_general }
			custom_effect_tooltip = tooltip_white_line
			GXC_yang_kunru = { custom_effect_tooltip = character_becomes_a_general }
		}
		custom_effect_tooltip = tooltip_white_line
		UPC_sub_enthusiasm_small_effect = yes
		if = {
			limit = { tag = YUN }
			YUN_TJY_large_effect = yes
			YUN_PGP_small_effect = yes
		}
		hidden_effect = {
			GXC = {
				GXC_ye_ju = { CHN_recruit_character_effect = yes }
				GXC_ma_yuhang = { CHN_recruit_character_effect = yes }
				GXC_zhong_xiunan = { CHN_recruit_character_effect = yes }
				GXC_xiong_lue = { CHN_recruit_character_effect = yes }
				GXC_yang_kunru = { CHN_recruit_character_effect = yes }
			}
		}
	}
}
```

