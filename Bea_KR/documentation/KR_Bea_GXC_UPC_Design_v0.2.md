# The Republic from Below — Kaiserreich / Beatrice Wong

**Working design memorandum v0.2 · 31 December 2026**  
**Scope:** GXC phases I–III, through national contender and wartime diplomacy; post-unification UPC deferred. Character-led expansion for private play.  
**Status:** Design only. No code, localisation or lore changes have been committed. The narrative, event prose and final creative decisions remain Robert's. Proposed names, thresholds, effects and backstory details are provisional.

## 1. Intent and characterization

The mod explores a second attempt at Federalism from a much worse starting position than the successful 1920s Federalist timeline. It is not a port of that history, a guaranteed victory path, or a portrait-and-buffs addition. It is an expansion of KR's existing Liangguang and national Federalist content, experienced partly through Dr. Beatrice Wong and her network. The decisive question is not whether Chen Jiongming can reunify China, but whether the coalition that does so can create a durable democracy with independent popular institutions and a credible reformist socialist programme.

Robert's design direction: begin before Chen takes power; make Bea's support conditional and cross-factional; allow agreements with agrarians and selected KMT actors; make agrarian reform a major contested process; make provincial and national military alliances politically consequential; allow a serious failure state. Preserve the existing paths where practicable. A highly successful playthrough earns strong institutional and mobilisation benefits, but the ability to enact reforms is not an automatic economic miracle. Some benefits are delayed, and some reforms are worth doing without a mechanical reward.

### 1.1 The woman returning to politics

- Born 1898; a mathematician, libertarian socialist, publisher and member of a Hong Kong industrial-commercial family. She is 37 or 38 in 1936 depending on birthday (not fixed here).
- The proposed KRTL chronology retains her early academic formation, a version of The Dawn, and her contacts with Chen and the Cantonese reformist/agrarian left in 1919–25. Her first Federalist intervention fails. She withdraws voluntarily to pursue mathematics in Europe rather than seek a career under the KMT or Zhili. A doctorate and return around 1932 are working assumptions from prior discussion. Exact university, degree date, residence and the wartime divergence in her education need fixing; do not transplant the OTL German defeat, Cambridge contacts or the successful ATL political career unaltered.
- Hong Kong is the default candidate for her base after 1932, with an academic appointment and family commercial work as compatible activities. Shanghai or another Legation City connection is possible; exact residence and institution remain open. The Dawn's 1932–36 staff, branches, editorial independence and finances need a separate lore pass. Do not assume its ATL scale survived defeat and repression.
- Peng Pai and Bea have a personal and intellectual relationship dating to the early agrarian movement. The successful ATL arrangement does not occur here. Instead, her earlier defense of peasant association rights, efforts at relief and willingness to publicly challenge Federalist abuses provide a plausible basis for continued sympathy despite political rupture. Her failure to deliver meaningful protection should matter in their later conversations. Peng does not owe her obedience and his organization is not hers to trade away.
- In 1936 she is not an established minister, general or national saviour. She is experienced, jaded, financially connected and conscious of how promises were broken before. A libertarian socialist and Germanophile, she is neither a German client nor an Internationale loyalist. She will not help Chen simply because his party calls itself Federalist; nor is she reconciled to the KMT or Zhili establishment. Her choices may favor agrarians, workers and civic bodies over Federalist officers. She can help an old political opponent when it advances a genuine constitutional settlement.

### 1.2 Ideological and political objectives

Constitutional transformation from below, with legal protection from above: county self-government, independent worker and peasant associations, civil liberties, enforceable rent/tenancy rights, accountable government, and a progressive transition toward cooperative and industrial democracy. She shares Chen's federalism, aspects of the two Zhangs' democratic socialism and guild socialism, and aspects of Peng's early mutual-aid tradition, but opposes elite tutelage, arbitrary force and party monopoly. She would favor a negotiated political alliance before a new party; its composition is contingent on actual popular organization and reform performance. Head of government or reform minister is more natural than president; a compromise presidency is possible but not a predetermined reward. Existing political actors must retain independent agendas.

Her attitude to war: constitutional self-defense and conditional intervention, not pacifism, nor automatic Northern Expedition. She recognizes that armed federalism may be necessary after the failed negotiations and repression of the 1920s–30s. She prefers a credible offer of settlement, defensive preparation, and alliances compatible with constitutional commitments; if peaceful coexistence becomes untenable, she can support a campaign for unification. The distinction is political purpose, civilian authority, proportionality and willingness to accept a real negotiated peace, not a permanent peace/war faction label. Different circumstances may lead her to support or oppose the player's war.

## 2. Existing KR baseline (inspected local snapshot)

The supplied `kr.zip` is the technical reference for this draft. It is a source snapshot, not a verified playable checkout or pinned Git commit. The following observations refer to actual scripts and localisation; proposed extensions below are not present in KR.

| Phase | What KR already does | Implication for expansion |
|---|---|---|
| Opening | Three-way Federalist (UPC), Nationalist (KMT), Regionalist (NPA) contest, using six regions and 30 points. | Build on the minigame; do not replace it with an unrelated score system. |
| Provincial victory | `GXC.earlygame.600` recruits Federalist characters and starts phase 2. | A natural place to resolve promises and appoint Bea. |
| Provincial reconstruction | Economic stabilization, the Yue-Gui Three Year Plan, The Good Earth, Land Rent Caps (mutually exclusive with Harmonious Land Cooperation), Deal with the Peasants' Association, and cooperative credit/development. | Preserve the branch, make enactment and enforcement distinct, retime focuses as needed. |
| Federalist political reconstruction | Return to Canton, expenditure restraint, new coalition, provincial constitution, county democracy, and the Guangzhou conference. | Use existing narrative choices, factions, advisors and effects. |
| National project | Conference, competing PIP and DSP programmes, external alliances, war and integration. | Add negotiated obligations and consequences to military support. |
| National transition | Democratic enthusiasm/balance of power, GRA/CDL elections, coalition expectations, constitutional convention and possible military intervention. | Extend, don't duplicate. National reform should depend on provincial delivery and the coalition's real composition. |

### 2.1 Opening architecture

The six minigame regions are Guangzhou (592), Shaoguan (800), Haikou (591), Nanning (594), Guilin (599) and Baise (1054). These are abstractions, not literal boundaries of individual actors' bases. In particular, the Eastern Guangdong narrative uses the Shaoguan score (800). The existing `GXC_introgame_UPC_add_state_strength_effect` adds one UPC point and removes one from an opposing faction, recalculating totals. A faction wins when its total reaches the full 30-point pool. The Federalist victory routine fires `GXC.earlygame.600`, cleans up the minigame and replaces specified army units. A truce is not already represented as a fourth alignment; it needs either a careful translation into the existing score model or changes to victory and cleanup logic.

### 2.2 Agrarian and democratic baseline

`GXC_land_rent_caps` costs 8 focus units, adjusts popularity, swaps an agricultural spirit and schedules later economic events. `GXC_negotiate_with_peasants_association` costs 4 units, adds Radical Socialist popularity, war support and a building slot, and triggers `GXC.earlygame.224` after three days. The arrangement option in that event, for Federalists, adds Radical Socialist popularity, DSP influence and external enthusiasm. `GXC_the_guangdong_cooperative_plan` costs 8 units, grants a timed idea and develops state categories. This is real agrarian content; its limitation for this design is that it does not amount to the proposed sustained contest over actual enforcement and an autonomous political relationship with peasant organizations.

Existing political hooks include `GXC.earlygame.604` (Rise of the Chinese Centre Left), `.706` (Election of County Magistrates), `.707` (Guangzhou City Government), `.708` (Democratic Education); `GXC.midgame.600–607` (Guangzhou Conference), `.625` (Labour Issues Linger), `.641` (Democracy Among Democratic Socialists?), `.662–665` (gentry abuses, intellectualism, mass enthusiasm, Federalist fracture). National elections include party-seat and coalition mechanics, and `UPC_annual_coalition_expectations_timer` tracks coalition promises. `UPC.federalelections.600–606` handles the constitution; `GXC.lategame.650` can suspend elections through military intervention. The existing system already makes enthusiasm costly at high levels, so we should reward effective delivery rather than simply maximize enthusiasm.

### 2.3 Alliance baseline

`china_offer_alliance` and `china_offer_alliance_northwest` in the shared China decisions both trigger `china_events.7` and preview `china_puppet_FROM_effect` on acceptance. The demand-submission decision calls `china_events.1`; it has conditions and an acceptance system rather than being unconditional. The concern is not that KR has literally no checks, but that a successful agreement can compress substantial political bargaining into subject/integration mechanics. Robert's Feng/Tang playthrough is a useful observed example, not a reproduced test. Exact acceptance factors and each ally's existing bespoke mechanics require further audit before alteration.

## 3. Phase I — The second return (revised, deliberately small)

**Design decision:** only three existing opening events receive substantive new choices: `.002`, `.003`, `.007`. Add one starter event and conditional appointment/aftermath at `.010` / `.earlygame.600`. `.009` is a possible contextual check, not another required choice. Leave `.006`, `.008` and the remaining stock opening unchanged. No fourth faction, separate truce minigame, or KMT victory campaign in v1. Reserve a future Peng-aligned KMT career without deciding its outcome. The player can opt out of the character perspective and play vanilla.

### 3.1 Event map

| Hook | Existing behavior | Proposed Bea option and consequences |
|---|---|---|
| Starter | No Bea introduction | Dr. Wong at home in Hong Kong (Legation Cities); provisional academic/commercial roles and voluntary exile backstory. Opt into POV, establish network and relationships. No forced appointment. |
| `GXC.introgame.002` — Warring Factions in Eastern Guangdong | Chen tours his Yue supporters (UPC); Peng contacts MinGan (KMT); Lu's liaison strengthens NPA in Shaoguan (800). | Bea opens negotiations with Peng. Promise lawful recognition, protection from private coercion and meaningful tenancy reform. If accepted, small stability gain and transfer up to 2 actual KMT points to UPC in state 800. This is conditional administrative cooperation/non-belligerence, not conversion of Peng to Federalism. If refused, no conversion; an optional modest agrarian trust gain for good-faith outreach. |
| `GXC.introgame.003` — Anti-Concessionist Violence in Canton | Radical or reformist protesters strengthen KMT or UPC in Guangzhou (592). | The Dawn publicly backs peaceful labour organization, sovereignty and protest rights; condemns indiscriminate violence and repression. Moderate UPC benefit where supported; record union/press protections and potential merchant friction. No blanket guarantee of Peng's obedience. |
| `GXC.introgame.007` — Black Monday Devastates Canton | Two choices strengthen KMT or NPA in Guangzhou; shared after block swaps deteriorating economic spirits. | Pressure government/assembly with public campaigning and threat of withdrawing financial support; demand an emergency employment and relief programme inspired by German trade-union economics. Modest UPC advantage, cost/commitment and future delivery mission. Preserve original after block. |
| `.009–010` — War on Two Fronts / Turning Point | The player ultimately selects Chen, Chen Lianbo or Chen Jitang. | On choosing Chen, offer Bea conditional economic reconstruction/civilian government role if enough commitments accepted. Otherwise she can remain a sympathetic independent publisher and assist later. Do not override faction selection or pre-victory cleanup. |
| Civil war missions | Regional influence shifts, decisions and recurring events. | Optional one-use background mediation/credit event (POV: a difficult bargain with a local commander); real finite cost, obligations and capped score transfer. No separate conflict system. |
| `GXC.earlygame.600` | Federalist victory, character recruitment and phase II. | Register surviving commitments, open provincial programme, recruit/appoint Bea if eligible. If independent, retain access to political dialogue and future recruitment. On other victories disable GXC-specific missions; leave future KMT/Peng route open. |

### 3.2 Specific score transfer and guardrails

The 30-point total stays fixed. Implement a narrowly scoped effect for the Shaoguan agreement: `d = min(2, current local KMT strength)`; subtract d from KMT and add d to UPC in the same state, then recalculate totals once through `GXC_introgame_calculate_total_strength_effect`. Record the promise/truce before recalculation in case it causes victory. Guard phase I, one-use, and correct state scope; do not accidentally take NPA points or mint command power when the UPC state is already fully controlled. The stock UPC add-strength effect targets the stronger rival and awards command power at full control, so calling it twice is not equivalent. If d=0, the agreement may still establish political obligations but cannot confer phantom points. Do not globally disable KMT actions or freeze the entire state in v1. A stronger or more literal ceasefire can be considered only if playtests show a need. All numerical values are initial tuning proposals, not approved balance.

### 3.3 Black Monday: a Canton employment programme

Bea's proposal is an expansionary, WTB-inspired emergency budget rather than a bailout limited to merchant assets. Prioritize paid public works, food relief and employment of displaced workers; temporary credit and deficit financing, with procurement oversight and a later fiscal exit. Family funds can underwrite an initial tranche, not replace the public budget. A provincial currency and fragmented credit market impose real constraints: financing costs, exchange pressure, capacity to deliver, and opposition from fiscal conservatives. Avoid assuming historical Germany's 1932 WTB proposal happened unchanged in KR. The local KR German localization (`GER - Germany l_english.yml`, `germany_events.20`, `GER_tarnow_baade_plan`, `GER_public_works`) establishes an in-world Tarnow–Baade employment debate after Black Monday. Bea may draw on earlier European ideas independently; later German adoption can inform her own programme. Do not require the German player to complete a focus before she can advocate relief. Media pressure is public accountability and political bargaining; The Dawn remains editorially independent, not a personal extortion machine.

### 3.4 Compact bookkeeping

Keep discrete obligations, not one arbitrary loyalty score. Each promise has a lifecycle: absent → pledged → enacted → implemented, or delayed/breached. Suggested flags for association recognition, tenancy protection, labour rights and emergency relief; optional deadlines start once the relevant authority exists. Each should display an explicit obligation and status. Record whether the negotiated score advantage was obtained and what was promised even if the formal appointment is refused. Use KR faction effects and existing enthusiasm where available; initialize phase-III enthusiasm effects only when its system is active. No duplicate democracy gauge. Relationship with Peng as an individual, organized rural constituency, and government are distinct. See phase II for ongoing decisions and variables.

## 4. Phase II — The agrarian settlement as a contested programme

Retain the existing focuses as anchors. A focus authorizes a programme; decisions, timed missions and events determine whether it actually operates. This makes reform run concurrently with industrial and military focuses rather than forcing dozens of additional 56-day prerequisites before national unification. Keep the vanilla experience available when Bea is not involved; audit AI focus weights, mutually exclusive branches and delayed event triggers before retiming.

| Milestone | Mechanic and opposition | Reward / risk |
|---|---|---|
| Recognition | Register autonomous associations, protect organizers and electoral participation; gentry press attacks and rival associations. | Trust, organizing capacity; no automatic factory. |
| Legal force | Recall or discipline officers lending state force to private interests; disarm unlawful private militias before distributive enforcement. Apply law equally to violent reprisal or unlawful seizures. | Opens enforceable reform; risk officer resistance, organized obstruction or localized armed crisis. |
| Rent caps | Existing rent cap focus authorizes the law. County negotiation, tenancy tribunals and hearings determine practical delivery. | Trust from enforcement, not passage alone; gentry boycott, fraudulent records, threatened administrators, refusal to comply. |
| First precedent | A contested tribunal decision is upheld, publicized by The Dawn, and not reversed by political pressure. | Demonstration effect; future reform becomes cheaper, subject to credible follow-through. |
| Rural cooperative credit | Existing cooperative branch supports access to loans, relief and protection against foreclosure. | Financial cost now, rural resilience and ability to sustain reforms later. |
| Land purchase | Later staged compensation and transfer, with safeguards for tenants, fiscal limits and credible bonds. | Long-term reduction of conflict; risk debt, opposition and compensation disputes. Not instant redistribution or an automatic industrial bonus. |
| Consolidation | Repeated successful enforcement, legal elections, and associations that are genuinely independent rather than gentry-captured. | Mobilisation, legitimacy, reformist agrarian political representation. |

Resistance must have agency: legislative delay, amendments, opposition press, litigation, strikes, capital withdrawal, local administrative refusal, private militia intimidation and military demands. Do not equate lawful conservative opposition with sedition. The point is to shift contestation from private coercion to lawful political competition, not eliminate the opposition. The Dawn is independent and can criticize the player, Bea or Peng. Use public arguments, letters and cabinet disagreements to tell the story; avoid a single omniscient event narrator.

Failure escalates coherently: delayed reform → broken trust → loss of moderate constituents → renewed insurgency or military/gentry coercion. Repression or breach can prompt Peng to cooperate with an available KMT movement, remain autonomous, or break the truce. A late actual HOI4 civil war should require a severe, sustained failure and a tested territorial/character setup; start with local unrest and political crises. Conversely, Peng need not personally join the government for a successful independent reformist agrarian base to emerge. A legal opposition may be a good outcome.

### 4.1 Existing economic tree: additional interventions

The shared economic branch is already extensive; do not lock RKMT out of it globally for this private Federalist prototype. The rework's own report portrays some right-KMT figures as serious reformers, so land reform is not inherently incompatible with right-nationalist government. The difference is independent organization and enforcement under Bea's coalition. Gate the new benefits and conflicts behind Bea involvement, not a blanket rewrite of other paths.

| Stock focus or event | Design treatment |
|---|---|
| `GXC_initiate_economic_stabilisation` and four recovery alternatives (taxes/levies, currency, industry bailout, military spending) | Honor emergency budget commitment via parallel mission. Existing choices have real phase-I regional score effects; preserve them. Do not force a global economic path before the contest. |
| `GXC_rein_in_expenditures` | Existing Federalist political focus (cost 3) cuts war support by 10 points, grants stability, schedules demilitarisation and Guangxi governor events. Distinguish military waste from relief spending; allow Bea to defend the latter instead of blanket austerity. |
| `GXC_simplify_tax_and_duties` / `.earlygame.301` | Tax legitimacy and anti-opium transition; protect poor households, replace lost revenue, target corruption rather than blanket repression. |
| `GXC_rural_educational_effort` / `GXC_expand_guangdong_university` | Literacy, accounting, legal awareness, teachers and engineers; open association development and later skilled labour benefits. |
| `GXC_the_good_earth`, `GXC_land_rent_caps`, `GXC_negotiate_with_peasants_association`, `GXC_the_guangdong_cooperative_plan` | Primary contested agrarian programme. Early agreement modifies rather than repeats `.earlygame.224`. A legal rent ceiling unlocks enforcement; no double award of original and replacement modifiers. |
| `GXC_promote_harmonious_land_cooperation` | Existing mutually exclusive alternative to caps; accepting it after promising enforceable caps can represent a broken or renegotiated pledge, not automatic success. |
| `GXC_ambitious_water_control_projects` | Paid rural public works, flood resilience and productive capacity; tie to relief where completed, no magic instant literacy or organization. |
| `GXC_addressing_the_urban_plight`, `GXC_mobilise_the_guangzhou_syndicates` | Urban relief, union recognition and collective bargaining. Keep employer/worker disagreement substantive. |
| `GXC_continued_external_investment`, `GXC_alliance_with_the_merchants` | Retain option of foreign credit and merchant cooperation, with transparency, no special exemption from labour/tenancy protections, and tension over sovereignty. |

### 4.2 Decisions and state tracking

Prefer a small number of exposed indicators and discrete milestones. Proposed: association reach/organization (state-level or coarse regions), agrarian trust/cooperation (political), enforcement milestones (legal and administrative), and finite emergency/credit commitments (financial). Track union access separately with a few flags; Peng relationship, PIP/Chen support and military attitude via event states and existing factions where possible. Formal position and influence are separate: independent publisher, adviser, minister; a high-trust outsider can still be influential. A single repeatable public-organizing decision must not generate infinite manpower, enthusiasm or political power. Use cooldowns, geographic eligibility and diminishing returns. Education and relief can enhance reach; legal recognition alone is insufficient. Opium suppression may improve welfare and legitimacy when coupled with income alternatives; enforcement without alternatives can harm trust. A widespread Peng network can help delivery under a compact, or obstruct the state if betrayed. Don't turn association organization into a generic popularity proxy. No independent fourth ideology slot or electoral party in current scope.

Use timed missions for legislation and implementation; stage outcomes from amendments, hostile editorials, gentry obstruction, tribunal decisions and security crises. Legal opposition is not treason. Armed resistance or coup is an escalation after clearly identified breaches, not an automatic result of low approval. Success gives mobilization and local legitimacy before delayed gains from education plus actual industrial investment. A failed pledge can strengthen the radical left and weaken the government even if Bea personally remains respected.

### 4.3 Focus pacing

Do not change the global focus-time define. In ordinary HOI4 cost units are seven days each; confirm effective KR configuration in full playable build. Existing values such as rent caps cost 8, association negotiation cost 4, cooperative plan cost 8 are substantial. For Bea-only legislative authorization or new short political focuses, use cost 1–3 as a starting proposal; preserve substantive elapsed time through decisions/missions and actual implementation. Consider targeted retiming of existing affected focuses only after checking all delayed events (several currently fire 21, 30 or 180 days later), AI weighting, phase gates and prerequisites. Keep at least one full playthrough of vanilla GXC as a timing control. Do not shorten every focus or add many mandatory focuses that block war preparation. No final balance selected.

## 5. Phase III — National project, alliances and wartime diplomacy

### 5.1 Alliances must have a price

Use existing diplomatic offers and integration, with additional political settlement events attached where appropriate. Distinguish a ceasefire, military alliance, provincial accession and full constitutional integration. No button should imply that a leader with a larger army, population or territory has surrendered all bargaining power. Use relative controlled territory, forces, legitimacy and military need as coarse bargaining inputs after confirming engine support. Never penalize an ally twice for the same concession.

- Zhao Hengti: shared constitutional language; negotiation over tenancy standards, independent associations and conservative local power. A relatively natural ally, not a guaranteed socialist province.
- Tang Jiyao: military assistance and Yunnan autonomy; possible conflicts over opium revenues, civil control and fiscal arrangements. Exact terms depend on KR's route and leader.
- Xiong Kewu or other Sichuan leadership: negotiate the actual government in power; shared Federalism need not mean acceptance of Cantonese tutelage. Include exile/fallback only after the primary path works.
- Feng Yuxiang: distinguish cooperation against a common enemy from surrender to Guangzhou; a powerful northern partner may demand command, portfolios, autonomy or delayed reform. In a viable playthrough with no northern ally, reward coherent independent strategy rather than impose a mandatory alliance.

Allies can resist implementation; a compromise can preserve the alliance while leaving uneven reform across provinces. Annexation/integration should not automatically erase those obligations. No universal national instant reform from a successful Guangdong pilot.

### 5.2 War and mobilisation

Bea may favor war when a credible constitutional settlement is refused or the Republic faces aggression. Existing conference and national unification phases provide the decision points: offer terms, prepare defense, determine alliance commitments, then decide when a campaign is justified. She can dissent over aggressive wars or reckless concessions; a genuinely defensible war need not reduce her support. Retain strategic freedom and make consequences legible rather than force a single correct choice.

War is pressure on the settlement: taxation, requisitions, mobilisation, officer demands, arms shortages, foreign aid and emergency restrictions. Peasant organizations that trust the Republic may help recruit volunteers, supply local administration, sustain logistics and reduce insurgency. This is not equivalent to free guns, divisions or military factories. Recruitment must still face manpower and equipment constraints; any auxiliary units require real equipment and appropriate training. Disaffected groups may withhold cooperation, resist requisitions or organize opposition.

Economic modeling: agriculture is not a substitute for industrial investment. Rent reduction can improve household welfare, incentives, demand and political stability, but its aggregate growth effect is uncertain. Cooperative credit and food supply may assist industrialization indirectly; redistribution may also absorb scarce capital. Early benefits should principally be political trust, mobilisation, logistics and stability. Redistributive reform can also facilitate later structural transformation, particularly in conjunction with education, productive credit and industry. Introduce delayed, conditional economic effects rather than immediate factories or blanket production bonuses; distinguish rent caps from sustained redistribution. Historical research target: CCP rural base areas and wartime mobilisation, comparing rent reduction, association organization, tax/requisition capacity, recruitment, coercion and weapons constraints. Do not import revolutionary land confiscation or later PRC results as evidence for Bea's constitutional model; no quantitative OTL claim is established in this draft.

### 5.3 Domestic and foreign diplomacy before unification

Character voice: both libertarian socialist and Germanophile, with genuine interest in German scholarship, labour institutions and culture; sympathies for parts of syndicalist self-management without accepting one-party or foreign domination. Do not reduce her foreign policy to an ideology alignment score. Her Hong Kong residence provides access to Legation Cities, international capital, overseas Chinese and foreign press, but creates jurisdictional and sovereignty tensions. Verify exact location and academic institution before writing biography.

| Counterparty / context | Proposed substantive disagreement or opportunity |
|---|---|
| LKMT / MinGan | Recognize shared labour and agrarian concerns; offer ceasefire, legal pluralist cooperation and resistance to Japan conditional on actual leadership and conduct. Reject party monopoly and coercive subordination; armed threats may require defense. Agrarians are not an asset to sell to either camp. |
| Zhili / Qing | Differentiate constitutional opening, military regime, monarchy and repression; the Seven Gentlemen incident matters. Conditional talks on constitutional assembly, non-aggression and military accountability; failure can legitimate defensive unification. |
| Fengtian | Test actual leadership and relationship with Japan; national sovereignty, regional autonomy, and security guarantees. A genuine independent agreement is different from Japanese proxy rule. |
| Zhao, Tang, Xiong, Feng and other allies | Bargaining proportional to effective strength, political legitimacy and territorial control; do not allow integration to erase obligations. Specific political variants determined from scripts later. |
| Germany (DU, SWR, Schleicher) | Academic and labour contacts, credit, expertise, and public works; distinguish culture from the state's imperial interests. DU offers easier democratic dialogue; other regimes require more caution. All require scrutiny of concessions and sovereignty. |
| Third Internationale | Study worker management, unions, cooperatives and welfare institutions. Maintain independent Chinese politics; oppose foreign-directed revolutionary violence and conditional aid that requires party monopoly. |
| Russia | Distinguish actual Russian regimes and foreign-policy choices; not every Russia is Bolshevik. Consider diplomacy, trade, revolutionary contacts where present, and sovereignty in border regions. |
| America | Commerce and research connections, reaction to whichever US civil-war outcome occurs; democratic legitimacy, racism and labour relations matter alongside capital. |
| Japan and Legation Cities | Defensive diplomacy and negotiated treaty revision; protect residents and commerce without accepting permanent foreign jurisdiction. |

Write conditional dispatches, editorials, private letters and cabinet reactions tied to actual tags, government alignment, war status and developments, not a huge fixed event matrix. Choose a small initial set (LKMT, Zhili, Fengtian, German outcome) and reusable hooks; audit actual scripted triggers before coding. Bea's authority matters: independent publisher can advocate or criticize; adviser can negotiate informally; minister can propose formal commitments subject to government approval. Appointment is not the same as personal trust or policy leverage. Keep national presidency, electoral restructuring, national constitutional convention, late industrial democracy and post-unification UPC expansion explicitly deferred.

## 6. Outcome philosophy (long-term direction; not phase I–III implementation)

- **Constitutional transformation:** successful reforms, genuine independent organization, defensible war and constitutional integration. Strong but earned long-term institutional and mobilisation benefits; reforms persist after Bea leaves office.
- **Imperfect republic:** democracy survives and some reforms succeed; political constraints, financial scarcity or provincial variation limit delivery. Moderate bonuses, continued disputes. A legitimate endpoint, not a disguised failure.
- **Betrayed promises:** unification or survival at the expense of reforms and democratic commitments. Bea may resign; loss of support and delayed crises follow, even if the war is won.
- **Fracture:** escalating agrarian conflict, gentry/military resistance, possible coup or civil war, Peng realignment. Neither a random punishment nor guaranteed by any single policy choice; severe outcomes must be telegraphed and causally tied to earlier choices.

The player can take Bea's advice, reject it, or make compromises she finds painful. Her perspective is a narrative lens, not an omniscient tutorial or mandatory optimal play. The final achievement is a functioning republic that does not need her.

## 7. Implementation roadmap and acceptance tests

**Milestone A — Opening only:** confirm KRTL background, define opt-in and persistent flags; add introduction, exactly three core existing-event options (.002, .003, .007), targeted capped score conversion, conditional appointment at .010/.600, and at most one optional civil-war assistance event. Read all original phase-1 transitions and cleanup before editing. Retain existing event IDs; use a separate namespace for new events, effects, decisions and localisation, with small explicit patches to vanilla hooks. Track each promise and display its consequence. No new national party or focus tree required for the first playable build.

**Milestone B — Provincial agrarian vertical slice:** adapt existing rent/association/cooperative focuses, implement deadlines, one contested enforcement precedent, gentry and military reactions, and successful/partial/broken agreements. Establish how Bea is recruited, appointed and removed. Test that both support and opposition can be lawful and that choices remain meaningful under wartime pressure.

**Milestone C — Conference and allies:** add PIP/DSP/agrarian negotiations, partner-specific commitments, war stance events, and integration follow-up. Audit generic shared China mechanics before modification. Handle large northern ally and no-ally cases.

**Milestone D — Deferred:** post-unification UPC elections, constitution, national coalition obligations, reform extension, career progression and severe national failure states. International diplomacy before unification belongs in milestone C. Consider a separate party only after the election and transfer scripts are understood.

Minimum test matrix: opt out reproduces vanilla; standard UPC victory; negotiated UPC victory; failed truce then UPC victory; KMT/NPA victory with no orphaned timers or benefits; external backing/AI game rules still work; no repeated credit or double-firing victory; load/save persistence; reform enactment vs enforcement; late breach; war with equipment shortage; alliance with stronger partner; no northern ally; tag transition and eventual resignation without removing institutional bonuses. Use HOI4 error logs and real playtests. No claims of validated balance until those tests exist.

## 8. Reference and ownership notes

**Local KR snapshot:**
- `history/countries/GXC - Liangguang.txt` (30-point initialization, line 900); `common/scripted_effects/GXC effects (Liangguang).txt` (cleanup and victory, lines 212–345; scoring, 371–481); `common/decisions/GXC decisions (Liangguang).txt` (state contest and mission logic).
- `events/GXC events (Liangguang).txt` (opening `.001–010`, `.150–220`; `.earlygame.224`, `.600`, `.604`, `.706–708`; `.midgame.600–607`, `.625`, `.641`, `.662–665`; `.lategame.630`, `.650`). `localisation/english/KR_country_specific/GXC - Liangguang l_english.yml` for titles, actors and story.
- `common/national_focus/GXC focus (Liangguang).txt` (economic branch 2645 onward; rent/association/cooperatives 3084–3225; Federalist branch 5040 onward; national democratic paths 10800 onward).
- `common/bop/UPC.txt`; `events/UPC events (Federalist China).txt` (elections 1133 onward, constitution 4915 onward); `common/decisions/UPC decisions (Federalist China).txt` (coalition expectations 725 onward); `common/scripted_effects/UPC effects (Federalist China).txt`.
- `common/decisions/01 China decisions.txt` (offers 4239, 4412; submission 4497); `events/01 China events.txt` (`china_events.1`, `.7`); shared China effects, character definitions and Federalist on-actions for subsequent audit.

**Character/programme reference:** `Bea Description.txt`, `dawn_founding_timeline_1916_1926.md`, `bea_peng_1923_1924_arrangement.md`, `canon_addendum_gentry_force_doctrine.md`, `bea_act_3_wong_model.md`. These establish the original timeline's relationships and institutional mechanisms; they are inspiration, not proof that those events occurred in KRTL. In particular, the original successful agrarian arrangement and postwar economic model must be adapted rather than copied.

**Open issues:** exact 1922–25 failure and exile chronology; Peng's relationship with Bea and the KMT; post-1932 residence and The Dawn's condition; exact opening promise terms and score tuning; targeted score abstraction chosen for v1; exact ally acceptance/integration scripts; national party structure, leadership and constitutional offices; historical quantitative mobilisation benchmarks. No in-game test or upstream commit comparison has been performed. Robert retains final control over lore and all production localisation; this is a design aid, not a claim of authorship over his creative work.


### v0.2 supplementary references and change record

User-provided KR development reports (read as design context; local scripts remain authoritative for implementation):
- [PR 149: Regional China Rework Part 1](https://www.reddit.com/r/Kaiserreich/comments/1o35wae/progress_report_149_regional_china_rework_part_1/) — economic/military branches, regional and national phases.
- [PR 150: Regional China Rework Part 2](https://www.reddit.com/r/Kaiserreich/comments/1o91h0t/progress_report_150_regional_china_rework_part_2/) — political actors, phase I off-map contest, provincial rebuilding, phase III contender. DSP emerges from National Renaissance Society after the Seven Gentlemen Incident; don't treat it as an established January 1936 party in new prose.
- [PR 150 Part 2.2](https://www.reddit.com/r/Kaiserreich/comments/1o91mo2/progress_report_150_regional_china_rework_part_22/) — late national democracy; deferred.
- [Redistributive Land Reform and Structural Change in Japan, South Korea, and Taiwan (AJAE, 2018)](https://doi.org/10.1093/ajae/aax093) — model-based estimate that reforms explain at least half of observed post-reform labor reallocation out of agriculture; not a direct quantitative prediction for 1930s Guangdong or proof of industrial democracy.
- [The Challenge of Modernising the Economic Structure (Cambridge, 2023)](https://www.cambridge.org/core/books/institutional-challenges-at-the-early-stages-of-development/challenge-of-modernising-the-economic-structure/31AA080AAF99E5448EE5146C2894BBD8) — complementary conditions and industrial policy in East Asian structural transformation.

Changes from v0.1: narrow opening hooks, explicit capped KMT-to-UPC score transfer, WTB-inspired relief, conditional appointment without mandatory withdrawal, association reach and implementation mechanics, expanded pre-unification diplomacy, delayed economic rewards, target-only pacing, and deferral of post-unification UPC. No new art, production localization, code or commits in this revision. Portraits of Bea and Dawn staff are a future asset task. No game testing or exhaustive diplomacy/AI audit. Final numbers, appointment portfolio, residence, and the contents of individual promises remain subject to Robert's approval and human writing.
