# The Republic from Below — Kaiserreich / Beatrice Wong

**Working design memorandum v0.1 · 31 December 2026**  
**Scope:** GXC → UPC; character-led Federalist expansion for private play.  
**Status:** Design only. No code, localisation or lore changes have been committed. The narrative, event prose and final creative decisions remain Robert's. Proposed names, thresholds, effects and backstory details are provisional.

## 1. Intent and characterization

The mod explores a second attempt at Federalism from a much worse starting position than the successful 1920s Federalist timeline. It is not a port of that history, a guaranteed victory path, or a portrait-and-buffs addition. It is an expansion of KR's existing Liangguang and national Federalist content, experienced partly through Dr. Beatrice Wong and her network. The decisive question is not whether Chen Jiongming can reunify China, but whether the coalition that does so can create a durable democracy with independent popular institutions and a credible reformist socialist programme.

Robert's design direction: begin before Chen takes power; make Bea's support conditional and cross-factional; allow agreements with agrarians and selected KMT actors; make agrarian reform a major contested process; make provincial and national military alliances politically consequential; allow a serious failure state. Preserve the existing paths where practicable. A highly successful playthrough earns strong institutional and mobilisation benefits, but the ability to enact reforms is not an automatic economic miracle. Some benefits are delayed, and some reforms are worth doing without a mechanical reward.

### 1.1 The woman returning to politics

- Born 1898; a mathematician, libertarian socialist, publisher and member of a Hong Kong industrial-commercial family. She is 37 or 38 in 1936 depending on birthday (not fixed here).
- The proposed KRTL chronology retains her early academic formation, a version of The Dawn, and her contacts with Chen and the Cantonese reformist/agrarian left in 1919–25. Her first Federalist intervention fails. She withdraws voluntarily to pursue mathematics in Europe rather than seek a career under the KMT or Zhili. A doctorate and return around 1932 are working assumptions from prior discussion. Exact university, degree date, residence and the wartime divergence in her education need fixing; do not transplant the OTL German defeat, Cambridge contacts or the successful ATL political career unaltered.
- Hong Kong is the default candidate for her base after 1932, with an academic appointment and family commercial work as compatible activities. Shanghai or another Legation City connection is possible; exact residence and institution remain open. The Dawn's 1932–36 staff, branches, editorial independence and finances need a separate lore pass. Do not assume its ATL scale survived defeat and repression.
- Peng Pai and Bea have a personal and intellectual relationship dating to the early agrarian movement. The successful ATL arrangement does not occur here. Instead, her earlier defense of peasant association rights, efforts at relief and willingness to publicly challenge Federalist abuses provide a plausible basis for continued sympathy despite political rupture. Her failure to deliver meaningful protection should matter in their later conversations. Peng does not owe her obedience and his organization is not hers to trade away.
- In 1936 she is not an established minister, general or national saviour. She is experienced, jaded, financially connected and conscious of how promises were broken before. She will not help Chen simply because his party calls itself Federalist; nor is she reconciled to the KMT or Zhili establishment. Her choices may favor agrarians, workers and civic bodies over Federalist officers. She can help an old political opponent when it advances a genuine constitutional settlement.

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

## 3. Phase I — The second return (first implementation target)

**Design objective:** the player can experience the existing opening with or without Bea. Choosing her network creates a meaningful alternative route to a Federalist victory that trades immediate military advantage for enforceable political promises. She is not unconditionally aligned with the UPC score, and peace agreements should have a distinct narrative and aftermath.

### 3.1 Opening sequence and event map

| Existing hook | Existing choice/context | Proposed addition (design, not prose) |
|---|---|---|
| Start / `.001` Crumbling Hegemonies | Rival patrons compete in the region. | Optional short character introduction, with perspective from Hong Kong or the chosen academic base. Establish old defeat, present crisis, family resources and relationship with Peng. Offer the character-led campaign; keep normal path if declined. |
| `.002` Warring Factions in Eastern Guangdong | Lu's liaison with Shen (NPA), Chen's tour (UPC), Peng sends messengers to MinGan (KMT); Yue allies include Yang Kunru and Hong Zhaolin. | Bea refuses to treat the Yue gentry base as sacrosanct. Open her own channel to the agrarians: relief, protection of legal associations, communication with Peng, and offer of local truce. An option that simply aids Peng may initially strengthen the KMT or leave the UPC score unchanged; a negotiated agreement can later help the Federalists. |
| `.003` Anti-Concessionist Violence in Canton | Radical or reformist responses to protests. | Support legitimate strikes and anti-concession demands, oppose indiscriminate violence and merchant militia repression. Increase credibility with labour; risk losing commercial/gentry support. |
| `.006` Young Guangxi War Council | Show of force, anti-concessionism or more councils. | Conditional intervention for civilian assemblies, with Guangxi autonomy respected. Not every event needs a Bea option. |
| `.007` Black Monday | Merchant Corps or extraction from merchants; existing options grant KMT or NPA strength in Guangzhou respectively. | Offer a conditional commercial credit/relief package (not unlimited money). Can help UPC in Guangzhou, at the price of credit, oversight, labour protections and explicit reform obligations. Keep Black Monday's existing after-effects. |
| `.008` The Smiling Tiger Falls | Ye Ju brokers agreement with Hong Zhaolin (UPC) or Shen restores control (NPA). | Do not erase this existing bargain. If agrarian negotiations are active, require non-aggression and restraints on private militias; alternatively reject Hong's terms and accept a weaker immediate UPC position. |
| `.009–010` War on Two Fronts / Turning Point in Guangzhou | Select Chen, Chen Lianbo or Chen Jitang; player faction choice. | Bea endorses Chen only if a credible compact is available. The player may reject terms and still choose Chen. Offer appointment prospect, but formal authority follows victory. |
| `.150–220` Civil war/minigame resolution | Regional points, recurring missions and victory. | Limited truces, local cooperation and negotiated stand-downs reduce fronts; persist the terms beyond cleanup. Do not permit a free annexation of an active KMT national government. |
| `.600` Federalists Seize Liangguang | Standard victory, recruitment and phase switch. | Variants for military victory versus negotiated settlement, preserve character/army setup, register commitments and transition to phase II. Failed negotiation carries a memory of the breach. |

### 3.2 Negotiated Eastern Guangdong

First implement a Haifeng/Huiyang-centered political accommodation in narrative and the nearest relevant region score, rather than model all counties on the strategic map. Peng's associations are not equivalent to the whole KMT faction, and Hong's local officers are not equivalent to all UPC support. Give both distinct reactions.

1. Contact Peng; establish credibility from previous relationship, independent relief and willingness to acknowledge past abuse.
2. Secure reciprocal local stand-down and protection for lawful association activity; Chen and local officers must agree. Decide what to do if one side refuses. Allow a tentative ceasefire without a political alliance.
3. Offer a political settlement: no collective punishment, legal status of associations, rent/tenancy hearings, accountable local government, clear timetable. In return the agrarians suspend hostilities or cooperate against the common threat while preserving their organization. Officers and landholders may insist on safeguards against unlawful seizures. Peng may accept only the truce.
4. Optional later mediation with selected KMT commanders or local moderates, such as a faction associated with Chen Mingshu if circumstances permit. Do not assume he can speak for the KMT Central Committee or all insurgents. A refusal should be a legitimate outcome. Wider ceasefire with another tag is a separate diplomacy problem; do not create a NAP that breaks national unification decisions unintentionally.
5. If settlement holds, remove local combat opposition through an explicit scripted conversion into provisional UPC administrative control (not literal ideological conversion). In v1, use the existing 30-point victory model and a guarded, documented region settlement effect; maintain a separate flag for neutral/conditional constituents. No one-point action should accidentally convert the wrong rival faction. A genuine fourth neutral pool, alternative victory condition or changes to battle missions should be reserved for v2 if the abstraction proves inadequate. Retain vanilla cleanup and test AI game rules.

**Result:** substantial but bounded help in the early contest, especially by neutralizing expensive conflicts rather than giving extra divisions. An easy opening is earned by accepting future constraints. A Federalist victory without Bea remains feasible. If the player betrays an agreement, the associations may remobilize even after the score minigame has ended.

### 3.3 Commitments and bookkeeping

Use a compact persistent state model, not four competing political meters. Names below are illustrative namespace candidates, not final script IDs.

- `BW_involved`, `BW_in_government`, `BW_agrarian_truce`, `BW_agrarian_settlement` and appointment/resignation flags; maintain mutually exclusive relationship statuses where appropriate.
- `BW_agrarian_trust` measures cooperation with organized rural constituencies, not Peng's personal loyalty or generic socialist popularity. Track Peng's own relationship separately through event states when needed.
- `BW_credit_remaining` is a limited reserve; Black Monday also hurts the family. No repeatable unlimited political power or factories.
- Named reform milestones distinguish promise, legal enactment, first verified enforcement and wider implementation. Record deadlines and breach flags; expose them through decisions and tooltips.
- Existing KR faction effects and enthusiasm handle broader political changes. Do not raise popularity directly if the intended effect should trigger KR's faction-development chains. Avoid a second democracy meter. Initial credit, trust values, costs and timers require balance testing.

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

## 5. Phase III–V — National project, alliances, war and reconstruction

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

Economic modeling: agriculture is not a substitute for industrial investment. Rent reduction can improve household welfare, incentives, demand and political stability, but its aggregate growth effect is uncertain. Cooperative credit and food supply may assist industrialization indirectly; redistribution may also absorb scarce capital. Reserve strong industrial bonuses for actual industrial policies and later tested workplace experiments. Early benefits should principally be political trust, mobilisation, logistics and stability. Historical research target: CCP rural base areas and wartime mobilisation, comparing rent reduction, association organization, tax/requisition capacity, recruitment, coercion and weapons constraints. Do not import revolutionary land confiscation or later PRC results as evidence for Bea's constitutional model; no quantitative OTL claim is established in this draft.

### 5.3 National politics and external affairs

Extend the existing Guangzhou Conference and UPC constitution/elections rather than create a parallel republic. Use PIP and DSP faction competition and coalition promises; introduce a broader agrarian–labour alliance as a faction or electoral arrangement first. A genuinely separate party with its own seats/leadership needs a later electoral audit because KR's seat model is tied to ideology slots. Constitutional milestones include county self-government, judicial independence, civil rights, universal suffrage, civilian supremacy, and accountable executive government. No appointment is automatic: Bea may be independent, a reform minister, head of government or an exceptional compromise candidate, with resignation/withdrawal if conditions fail.

Foreign policy later: rational anti-imperialism, treaty revision, credible trade and investment, defense of sovereignty, and conditional relations with German DU/SWR, the Internationale, Legation Cities and Japan. An old German academic connection does not imply political alignment with Germany. Sympathies with syndicalist workers do not imply subordination to the Internationale. Audit actual country paths and foreign-policy hooks before designing specific outcomes. The mature postwar Wong–Bronowski model must not appear fully formed in 1936; family firms could host earlier cooperative/worker-participation experiments.

## 6. Outcome philosophy

- **Constitutional transformation:** successful reforms, genuine independent organization, defensible war and constitutional integration. Strong but earned long-term institutional and mobilisation benefits; reforms persist after Bea leaves office.
- **Imperfect republic:** democracy survives and some reforms succeed; political constraints, financial scarcity or provincial variation limit delivery. Moderate bonuses, continued disputes. A legitimate endpoint, not a disguised failure.
- **Betrayed promises:** unification or survival at the expense of reforms and democratic commitments. Bea may resign; loss of support and delayed crises follow, even if the war is won.
- **Fracture:** escalating agrarian conflict, gentry/military resistance, possible coup or civil war, Peng realignment. Neither a random punishment nor guaranteed by any single policy choice; severe outcomes must be telegraphed and causally tied to earlier choices.

The player can take Bea's advice, reject it, or make compromises she finds painful. Her perspective is a narrative lens, not an omniscient tutorial or mandatory optimal play. The final achievement is a functioning republic that does not need her.

## 7. Implementation roadmap and acceptance tests

**Milestone A — Opening only:** confirm KRTL background, define opt-in and persistent flags; add introduction, Eastern Guangdong contact, conditional credit, truce/settlement decision chain, and victory aftermath. Read all original phase-1 transitions and cleanup before editing. Retain existing event IDs; use a separate namespace for new events, effects, decisions and localisation, with small explicit patches to vanilla hooks. Track each promise and display its consequence. No new national party or focus tree required for the first playable build.

**Milestone B — Provincial agrarian vertical slice:** adapt existing rent/association/cooperative focuses, implement deadlines, one contested enforcement precedent, gentry and military reactions, and successful/partial/broken agreements. Establish how Bea is recruited, appointed and removed. Test that both support and opposition can be lawful and that choices remain meaningful under wartime pressure.

**Milestone C — Conference and allies:** add PIP/DSP/agrarian negotiations, partner-specific commitments, war stance events, and integration follow-up. Audit generic shared China mechanics before modification. Handle large northern ally and no-ally cases.

**Milestone D — National and international:** elections, constitution, coalition obligations, reform extension, foreign relations, career progression and severe failure states. Consider separate party and bespoke focus branches only after election and transfer scripts are understood.

Minimum test matrix: opt out reproduces vanilla; standard UPC victory; negotiated UPC victory; failed truce then UPC victory; KMT/NPA victory with no orphaned timers or benefits; external backing/AI game rules still work; no repeated credit or double-firing victory; load/save persistence; reform enactment vs enforcement; late breach; war with equipment shortage; alliance with stronger partner; no northern ally; tag transition and eventual resignation without removing institutional bonuses. Use HOI4 error logs and real playtests. No claims of validated balance until those tests exist.

## 8. Reference and ownership notes

**Local KR snapshot:**
- `history/countries/GXC - Liangguang.txt` (30-point initialization, line 900); `common/scripted_effects/GXC effects (Liangguang).txt` (cleanup and victory, lines 212–345; scoring, 371–481); `common/decisions/GXC decisions (Liangguang).txt` (state contest and mission logic).
- `events/GXC events (Liangguang).txt` (opening `.001–010`, `.150–220`; `.earlygame.224`, `.600`, `.604`, `.706–708`; `.midgame.600–607`, `.625`, `.641`, `.662–665`; `.lategame.630`, `.650`). `localisation/english/KR_country_specific/GXC - Liangguang l_english.yml` for titles, actors and story.
- `common/national_focus/GXC focus (Liangguang).txt` (economic branch 2645 onward; rent/association/cooperatives 3084–3225; Federalist branch 5040 onward; national democratic paths 10800 onward).
- `common/bop/UPC.txt`; `events/UPC events (Federalist China).txt` (elections 1133 onward, constitution 4915 onward); `common/decisions/UPC decisions (Federalist China).txt` (coalition expectations 725 onward); `common/scripted_effects/UPC effects (Federalist China).txt`.
- `common/decisions/01 China decisions.txt` (offers 4239, 4412; submission 4497); `events/01 China events.txt` (`china_events.1`, `.7`); shared China effects, character definitions and Federalist on-actions for subsequent audit.

**Character/programme reference:** `Bea Description.txt`, `dawn_founding_timeline_1916_1926.md`, `bea_peng_1923_1924_arrangement.md`, `canon_addendum_gentry_force_doctrine.md`, `bea_act_3_wong_model.md`. These establish the original timeline's relationships and institutional mechanisms; they are inspiration, not proof that those events occurred in KRTL. In particular, the original successful agrarian arrangement and postwar economic model must be adapted rather than copied.

**Open issues:** exact 1922–25 failure and exile chronology; Peng's relationship with Bea and the KMT; post-1932 residence and The Dawn's condition; timing and scope of negotiated truces; regional representation vs real neutral points; exact ally acceptance/integration scripts; national party structure, leadership and constitutional offices; historical quantitative mobilisation benchmarks. No in-game test or upstream commit comparison has been performed. Robert retains final control over lore and all production localisation; this is a design aid, not a claim of authorship over his creative work.
