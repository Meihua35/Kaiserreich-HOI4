# UPC events enthusiasmmechanic — 6 definitions

Stock KR snapshot. Full original relevant localisation and script blocks. Links are static references, not a proof of runtime reachability. Scope and branches must be read in the actual code. [Contents](README.md).

| ID | Localised title | Line |
|---|---|---:|
| [UPC.enthusiasmmechanic.001](#upcenthusiasmmechanic001) | Rising Authoritarianism in [FROM.GetNameDef] | 304 |
| [UPC.enthusiasmmechanic.002](#upcenthusiasmmechanic002) | Democratic Implementation in [FROM.GetNameDef] | 324 |
| [UPC.enthusiasmmechanic.003](#upcenthusiasmmechanic003) | [FROM.GetNameDef] Reaffirms Provincial Rights! | 344 |
| [UPC.enthusiasmmechanic.004](#upcenthusiasmmechanic004) | [FROM.GetNameDef] Reaffirms Support for Federal Policies! | 364 |
| [UPC.enthusiasmmechanic.005](#upcenthusiasmmechanic005) | Growing Pacifism in [FROM.GetNameDef] | 384 |
| [UPC.enthusiasmmechanic.006](#upcenthusiasmmechanic006) | [FROM.GetNameDef] Rallies for National Unification! | 404 |

---

<a id="upcenthusiasmmechanic001"></a>
## Rising Authoritarianism in [FROM.GetNameDef] — `UPC.enthusiasmmechanic.001`

`events/UPC events (Federalist China).txt:304–322`

**`UPC.enthusiasmmechanic.001.a`** (03 Federalist China l_english.yml:889)

We must hold them accountable and uphold civil rights!

**`UPC.enthusiasmmechanic.001.b`** (03 Federalist China l_english.yml:890)

Provincial authority cannot be trampled upon...

**`UPC.enthusiasmmechanic.001.d`** (03 Federalist China l_english.yml:888)

The Federalist movement has always been fractious, with many differing interpretations espoused by different local leaders owing to the movement's decentralised nature. Although a majority of the movement believes in democracy and that it works hand in hand with Federalism, there are some that have a looser conviction towards implementing democracy within their respective administration, but still generally maintain their commitment to a federalist system in China.

It would seem Governor [FROM.GetLeader] has fallen into that category, as limited reports indicate growing authoritarianism in [FROM.GetNameDef]. Under the guise of maintaining order and stability, the provincial government in [FROM.Capital.GetCapitalVictoryPointName] has come under stricter control by [FROM.GetLeader].

Though the Federal Government has no right in meddling in provincial affairs and dictate how they administrate, many implore [ROOT.GetLeader] to hold Governor [FROM.GetLeader] accountable for his blatant authoritarianism and want of political gain.

**`UPC.enthusiasmmechanic.001.t`** (03 Federalist China l_english.yml:887)

Rising Authoritarianism in [FROM.GetNameDef]

**Incoming references (1)**

- [UPC_bolster_provincial_security_decision](UPC_decisions.md#upc_bolster_provincial_security_decision) · `common/decisions/UPC decisions (Federalist China).txt:1908` — `UPC = { country_event = UPC.enthusiasmmechanic.001 }`

**Outgoing indexed references:** [UPC_sub_enthusiasm_medium_effect](UPC_effects.md#upc_sub_enthusiasm_medium_effect)

**Original script (complete definition)**

```text
country_event = {
	id = UPC.enthusiasmmechanic.001 #Rising Authoritarianism in [FROM.GetNameDef]
	title = UPC.enthusiasmmechanic.001.t
	desc = UPC.enthusiasmmechanic.001.d
	picture = GFX_report_event_CHN_riot_police

	is_triggered_only = yes #Decision UPC_bolster_provincial_security_decision

	option = {
		log = "[GetLogInfo]: event UPC.enthusiasmmechanic.001 option UPC.enthusiasmmechanic.001.a"
		name = UPC.enthusiasmmechanic.001.a #We must hold them accountable and uphold civil rights!
		add_political_power = -30
	}
	option = {
		log = "[GetLogInfo]: event UPC.enthusiasmmechanic.001 option UPC.enthusiasmmechanic.001.b"
		name = UPC.enthusiasmmechanic.001.b #Provincial authority cannot be trampled upon...
		UPC_sub_enthusiasm_medium_effect = yes
	}
}
```


---

<a id="upcenthusiasmmechanic002"></a>
## Democratic Implementation in [FROM.GetNameDef] — `UPC.enthusiasmmechanic.002`

`events/UPC events (Federalist China).txt:324–342`

**`UPC.enthusiasmmechanic.002.a`** (03 Federalist China l_english.yml:894)

Civil rights and the rule of law prevail!

**`UPC.enthusiasmmechanic.002.b`** (03 Federalist China l_english.yml:895)

A model province for all the country to follow!

**`UPC.enthusiasmmechanic.002.d`** (03 Federalist China l_english.yml:893)

Constitutional democracy has long flickered in China, as authoritarian militarism had overtaken the political will of the people to act, instead sailing the nation towards corruption and flagrant cronyism. Despite this, the Federalist movement has persisted in attempting to bring democracy and constitutionalism back to China and revive the idealism of the Xinhai Revolution, away from the North's illiberal crony oligarghic democracy and the Kuomintang's revolutionary vanguardist one-party dictatorship.

That mission is most clear within [FROM.GetNameDef], as democratic reforms have been steadily introduced by Governor [FROM.GetLeader]. Transforming [FROM.GetNameDef] into one of many bastions of constitutional democracy within China, [FROM.GetLeader] has earned the trust of many officials in [ROOT.Capital.GetCapitalVictoryPointName].

With high praise from many, the Federalist movement has got itself a "Model Province", showing the rest of China how a province ought to be governed, which works in accordance to the people's wishes and to the people's welfare.

**`UPC.enthusiasmmechanic.002.t`** (03 Federalist China l_english.yml:892)

Democratic Implementation in [FROM.GetNameDef]

**Incoming references (1)**

- [UPC_implement_democratic_reforms_decision](UPC_decisions.md#upc_implement_democratic_reforms_decision) · `common/decisions/UPC decisions (Federalist China).txt:1939` — `UPC = { country_event = UPC.enthusiasmmechanic.002 }`

**Outgoing indexed references:** [UPC_add_enthusiasm_medium_effect](UPC_effects.md#upc_add_enthusiasm_medium_effect)

**Original script (complete definition)**

```text
country_event = {
	id = UPC.enthusiasmmechanic.002 #Democratic Implementation in [FROM.GetNameDef]
	title = UPC.enthusiasmmechanic.002.t
	desc = UPC.enthusiasmmechanic.002.d
	picture = GFX_report_event_CHN_vote

	is_triggered_only = yes #Decision UPC_implement_democratic_reforms_decision

	option = {
		log = "[GetLogInfo]: event UPC.enthusiasmmechanic.002 option UPC.enthusiasmmechanic.002.a"
		name = UPC.enthusiasmmechanic.002.a #Civil rights and the rule of law prevail!
		add_political_power = 30 #Does not include the 10 pp"tax"
	}
	option = {
		log = "[GetLogInfo]: event UPC.enthusiasmmechanic.002 option UPC.enthusiasmmechanic.002.b"
		name = UPC.enthusiasmmechanic.002.b #A model province for all the country to follow!
		UPC_add_enthusiasm_medium_effect = yes
	}
}
```


---

<a id="upcenthusiasmmechanic003"></a>
## [FROM.GetNameDef] Reaffirms Provincial Rights! — `UPC.enthusiasmmechanic.003`

`events/UPC events (Federalist China).txt:344–362`

**`UPC.enthusiasmmechanic.003.a`** (03 Federalist China l_english.yml:899)

Do they not see the burdens of the government?

**`UPC.enthusiasmmechanic.003.b`** (03 Federalist China l_english.yml:900)

They should fulfill their obligations to [ROOT.Capital.GetCapitalVictoryPointName] first.

**`UPC.enthusiasmmechanic.003.d`** (03 Federalist China l_english.yml:898)

Provincial autonomy has always been a core tenet of the Federalist ideology in China, even if many argue over the nature on how it is implemented. As power in China started to decentralise and moved increasingly towards the provincial level, provincialism too became increasingly common, as many distrusted the Central Government's inability to address local issues and instead turned towards local militarists to solve them.

It seems despite our common affinity towards the Federalist cause, Governor [FROM.GetLeader] has stated his commitment to maintaining [FROM.GetNameDef]'s provincial autonomy, backing it up with actions by discretely withholding taxes owed to the Federal Government alongside quiet sabotage against the already limited Federal oversight over the province.

It is clear that this is nothing but a thinly veiled snub, illustrating [FROM.Capital.GetCapitalVictoryPointName]'s displeasure against the Federal Government. Whilst we can do nought but keep silent over this minor incident lest we provoke accusations of betraying the Federalist cause, obligations between the federal and provincial governments should be met as well.

**`UPC.enthusiasmmechanic.003.t`** (03 Federalist China l_english.yml:897)

[FROM.GetNameDef] Reaffirms Provincial Rights!

**Incoming references (1)**

- [UPC_protect_provincial_rights_decision](UPC_decisions.md#upc_protect_provincial_rights_decision) · `common/decisions/UPC decisions (Federalist China).txt:1970` — `UPC = { country_event = UPC.enthusiasmmechanic.003 }`

**Outgoing indexed references:** [UPC_sub_enthusiasm_medium_effect](UPC_effects.md#upc_sub_enthusiasm_medium_effect)

**Original script (complete definition)**

```text
country_event = {
	id = UPC.enthusiasmmechanic.003 #[FROM.GetNameDef] Reaffirms Provincial Rights!
	title = UPC.enthusiasmmechanic.003.t
	desc = UPC.enthusiasmmechanic.003.d
	picture = GFX_report_event_GXC_federalist_party_1

	is_triggered_only = yes #Decision UPC_protect_provincial_rights_decision

	option = {
		log = "[GetLogInfo]: event UPC.enthusiasmmechanic.003 option UPC.enthusiasmmechanic.003.a"
		name = UPC.enthusiasmmechanic.003.a #Do they not see the burdens of the government?
		add_stability = -0.03
	}
	option = {
		log = "[GetLogInfo]: event UPC.enthusiasmmechanic.003 option UPC.enthusiasmmechanic.003.b"
		name = UPC.enthusiasmmechanic.003.b #They should fulfill their obligations to [ROOT.Capital.GetCapitalVictoryPointName] first.
		UPC_sub_enthusiasm_medium_effect = yes
	}
}
```


---

<a id="upcenthusiasmmechanic004"></a>
## [FROM.GetNameDef] Reaffirms Support for Federal Policies! — `UPC.enthusiasmmechanic.004`

`events/UPC events (Federalist China).txt:364–382`

**`UPC.enthusiasmmechanic.004.a`** (03 Federalist China l_english.yml:904)

[ROOT.Capital.GetCapitalVictoryPointName]'s political will grows stronger.

**`UPC.enthusiasmmechanic.004.b`** (03 Federalist China l_english.yml:905)

Only through political unity can China be whole again!

**`UPC.enthusiasmmechanic.004.d`** (03 Federalist China l_english.yml:903)

The federal system relies solely on mutual trust, as policies enacted by the Federal Government can only hope to be enforced by provincial governments should they be in the province's interests. In turn, the Federal Government too has to trust the provincial governments to conduct its governance in line with Federal wishes, whilst ensuring not to overstep its boundary and cause irreparable damage to trust.

Governor [FROM.GetLeader] has voiced his confidence in the Federal Government's policies, reinforcing political unity between federal and provincial governments. Although maintaining [FROM.GetNameDef]'s political autonomy from [ROOT.Capital.GetCapitalVictoryPointName], [FROM.GetLeader] has shown that [FROM.GetNameDef] is willing to cooperate with the Federal Government.

This act of submission has earned praises from [ROOT.GetAdjective] officials, who view this as a step towards strengthening the resolve and unity of the Federalist movement. For [ROOT.GetLeader], it is a boost of confidence politically as recognition of his and his government's national authority has also increased [ROOT.Capital.GetCapitalVictoryPointName]'s legitimacy as the true government of China.

**`UPC.enthusiasmmechanic.004.t`** (03 Federalist China l_english.yml:902)

[FROM.GetNameDef] Reaffirms Support for Federal Policies!

**Incoming references (1)**

- [UPC_follow_federal_policies_decision](UPC_decisions.md#upc_follow_federal_policies_decision) · `common/decisions/UPC decisions (Federalist China).txt:2003` — `UPC = { country_event = UPC.enthusiasmmechanic.004 }`

**Outgoing indexed references:** [UPC_add_enthusiasm_medium_effect](UPC_effects.md#upc_add_enthusiasm_medium_effect)

**Original script (complete definition)**

```text
country_event = {
	id = UPC.enthusiasmmechanic.004 #[FROM.GetAdjective] Support for the Federal Government!
	title = UPC.enthusiasmmechanic.004.t
	desc = UPC.enthusiasmmechanic.004.d
	picture = GFX_report_event_GXC_federalist_party_3

	is_triggered_only = yes #Decision UPC_follow_federal_policies_decision

	option = {
		log = "[GetLogInfo]: event UPC.enthusiasmmechanic.004 option UPC.enthusiasmmechanic.004.a"
		name = UPC.enthusiasmmechanic.004.a #[ROOT.Capital.GetCapitalVictoryPointName]'s political will grows stronger.
		add_stability = 0.03
	}
	option = {
		log = "[GetLogInfo]: event UPC.enthusiasmmechanic.004 option UPC.enthusiasmmechanic.004.b"
		name = UPC.enthusiasmmechanic.004.b #Only through political unity can China be whole again!
		UPC_add_enthusiasm_medium_effect = yes
	}
}
```


---

<a id="upcenthusiasmmechanic005"></a>
## Growing Pacifism in [FROM.GetNameDef] — `UPC.enthusiasmmechanic.005`

`events/UPC events (Federalist China).txt:384–402`

**`UPC.enthusiasmmechanic.005.a`** (03 Federalist China l_english.yml:909)

War will not be sought out nor shall it be forced upon others.

**`UPC.enthusiasmmechanic.005.b`** (03 Federalist China l_english.yml:910)

Their wants are below the needs for national unity!

**`UPC.enthusiasmmechanic.005.d`** (03 Federalist China l_english.yml:908)

China has been in constant warfare ever since the Xinhai Revolution, with its people suffering under the harsh conditions they live under, from extortionate taxation by oppressive local governors to rampant banditry ravaging across the lands. As such, pacifism has become something of a trend amongst the people who decry the destructive adventurism of militarist warlords.

Within [FROM.GetNameDef], the trend has clearly manifested itself with [FROM.GetLeader] showing to have taken a pro-peace stance, imploring the Federal Government to keep the peace and pushing for "Unification by Negotiation". Governor [FROM.GetLeader]'s concerns do show merit, as many do not want to want to plunge China back into civil war. Besides that, the Federalist movement historically broke with the Kuomintang over this issue, when the KMT sought to unite China with a Northern Expedition that eventually failed catastrophically.

Although this might postpone any decision of uniting China by force, as opinions shift towards pacifism, [ROOT.GetLeader] has to decide follow the public's demand, or continue militarisation against popular sentiment.

**`UPC.enthusiasmmechanic.005.t`** (03 Federalist China l_english.yml:907)

Growing Pacifism in [FROM.GetNameDef]

**Incoming references (1)**

- [UPC_stressing_our_neutrality_decision](UPC_decisions.md#upc_stressing_our_neutrality_decision) · `common/decisions/UPC decisions (Federalist China).txt:2034` — `UPC = { country_event = UPC.enthusiasmmechanic.005 }`

**Outgoing indexed references:** [UPC_sub_enthusiasm_medium_effect](UPC_effects.md#upc_sub_enthusiasm_medium_effect)

**Original script (complete definition)**

```text
country_event = {
	id = UPC.enthusiasmmechanic.005 #Growing Pacifism in [FROM.GetNameDef]
	title = UPC.enthusiasmmechanic.005.t
	desc = UPC.enthusiasmmechanic.005.d
	picture = GFX_report_event_CHN_student_protest_3

	is_triggered_only = yes #Decision UPC_stressing_our_neutrality_decision

	option = {
		log = "[GetLogInfo]: event UPC.enthusiasmmechanic.005 option UPC.enthusiasmmechanic.005.a"
		name = UPC.enthusiasmmechanic.005.a #We can't force them to war if they don't want it.
		add_war_support = -0.03
	}
	option = {
		log = "[GetLogInfo]: event UPC.enthusiasmmechanic.005 option UPC.enthusiasmmechanic.005.b"
		name = UPC.enthusiasmmechanic.005.b #Their wants are below the needs for national unity!
		UPC_sub_enthusiasm_medium_effect = yes
	}
}
```


---

<a id="upcenthusiasmmechanic006"></a>
## [FROM.GetNameDef] Rallies for National Unification! — `UPC.enthusiasmmechanic.006`

`events/UPC events (Federalist China).txt:404–422`

**`UPC.enthusiasmmechanic.006.a`** (03 Federalist China l_english.yml:914)

The march towards National Unification grows nearer!

**`UPC.enthusiasmmechanic.006.b`** (03 Federalist China l_english.yml:915)

Only together can we move towards National Unification!

**`UPC.enthusiasmmechanic.006.d`** (03 Federalist China l_english.yml:913)

Ever since the National Protection War, China has collapsed into constant civil war as infighting between different military cliques as well as rivalling governments. As the years went on, many governments had since formed and collapsed, with no end in sight, as war slowly became a normalcy engrained within the minds of the people.

Attempts have been made before to unify the nation, whether it be through diplomacy or through force. Duan Qirui's expedition against the Constitutional Protection Movement during the Weltkrieg ended in failure and fractured the Beiyang government, whereas the Kuomintang's Northern Expedition to rid the North of the Beiyang cliques collapsed and nearly disintegrated the party.

However, times have changed, as many still yearn for National Unification. Governor [FROM.GetLeader] is one amongst them, who has rallied the people of [FROM.GetNameDef] to support National Unification under our government. His support is a show of confidence for [ROOT.GetLeader], who is now entrusted and supported by [FROM.GetNameDef] to achieve National Unification and realise the dreams of the Xinhai Revolution.

**`UPC.enthusiasmmechanic.006.t`** (03 Federalist China l_english.yml:912)

[FROM.GetNameDef] Rallies for National Unification!

**Incoming references (1)**

- [UPC_support_for_unification_efforts_decision](UPC_decisions.md#upc_support_for_unification_efforts_decision) · `common/decisions/UPC decisions (Federalist China).txt:2066` — `UPC = { country_event = UPC.enthusiasmmechanic.006 }`

**Outgoing indexed references:** [UPC_add_enthusiasm_medium_effect](UPC_effects.md#upc_add_enthusiasm_medium_effect)

**Original script (complete definition)**

```text
country_event = {
	id = UPC.enthusiasmmechanic.006 #[FROM.GetNameDef] Rallies for National Unification!
	title = UPC.enthusiasmmechanic.006.t
	desc = UPC.enthusiasmmechanic.006.d
	picture = GFX_report_event_CHN_victory3

	is_triggered_only = yes #Decision UPC_support_for_unification_efforts_decision

	option = {
		log = "[GetLogInfo]: event UPC.enthusiasmmechanic.006 option UPC.enthusiasmmechanic.006.a"
		name = UPC.enthusiasmmechanic.006.a #The march towards National Unification grows nearer!
		add_war_support = 0.03
	}
	option = {
		log = "[GetLogInfo]: event UPC.enthusiasmmechanic.006 option UPC.enthusiasmmechanic.006.b"
		name = UPC.enthusiasmmechanic.006.b #Only together can we move towards National Unification!
		UPC_add_enthusiasm_medium_effect = yes
	}
}
```

