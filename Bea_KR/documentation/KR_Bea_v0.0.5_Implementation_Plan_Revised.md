# The Republic from Below
## Revised v0.0.5 implementation plan — open reconstruction and cabinet politics

**Revision:** 0.5.1 (design), 1 January 2027. **Target release:** v0.0.5 in testable sub-milestones. **Status:** proposed implementation, not code. Companion political programme: `KR_Bea_Programme_Democratic_Social_Reconstruction.md`. Read alongside `KR_Bea_Provincial_Campaign_Spec_v0.5.md` and `KR_GXC_Integration_Review.md`; this plan supersedes their conflicting integration and financing recommendations, not their still-valid defect audit, source index or authorial notes. The latest source index is the reference for original localisation and exact scripted consequences. Scope remains GXC opening aftermath through the Guangzhou Conference/national contender, before post-unification UPC.

## 1. Design settlement

The opt-in campaign is an alternative programme within Federalism, not a new faction of military strength in the opening and not an automatically better economic path. Wong operates as a cabinet executive, independent political advocate and mediator. Peng is an autonomous agrarian organiser with real political alternatives. Chen's cabinet remains an uneasy alliance of provincial, military, landed, merchant and intellectual interests. The player controls the government, not every member of the coalition or The Dawn.

The intended programme is expansionary, commercially outward-facing and politically liberal-socialist. It borrows SPD-style employment and fiscal instruments, and syndicalist-style independent unions and industrial democracy. Do not require economic autarky to support syndicates. Do not require alignment with a European faction to seek foreign investment. Do not make socialism a synonym for democratic enthusiasm. The constitutional programme remains valid even when the player is at war or an opposing party wins an election.

**Deliverable priority:** one complete political and economic loop that produces real material costs and contested outcomes. The cabinet appointment, Peng settlement, actual stimulus expenditure and first contested agrarian implementation must work before expanding the number of narrative events. Each new scene has a source event or material political development, an owner, actual alternatives and a consequence. No new release justified by event count alone.

## 2. Terminology and stock integration contracts

| Name | Actual use |
|---|---|
| BOP | Balance of Power: `UPC_power_balance`, enthusiasm/realism, not a legal-democracy score. |
| GFA | Guangdong Farmers' Association (localisation also uses singular possessive), Peng's movement. |
| CMC | Canton Merchant Corps; distinguish the armed body from the Chamber of Commerce and individual businesses. |
| GIM | Internal prefix for gentry mechanics (e.g. `GXC_GIM_medium_effect`). |
| GIMA | Grain Industry Maintenance Association (Liangye Weichi Hui / 糧業維持會). GMIA is a typo, not a faction. |
| PIP, DSP, GRA | Public Interest Party, Democratic Socialist Party, Grand Republican Alliance. |

Keep existing faction effects, PP, state ownership, economic ideas, active missions, factory projects, global democratic enthusiasm and later BOP. Add only state not already represented. No fourth 30-point faction. No independent duplicate ideology system in the provincial phase. Use original localisation before adding an option or callback; show new costs and consequences in tooltips with the existing Bea turquoise accent distinct from purple Federalist and blue KMT colours.

## 3. State model and political authority

### Persistent political state

Retain existing Wong influence, agrarian trust, association organisation, labour trust, Peng confidence, gentry obstruction and merchant obstruction. Add Wong's confidence in the government and Chen's confidence in Wong as separate bounded values, and military distrust (or derive it from concrete incidents if an equivalent stock indicator suffices). Do not silently initialise over existing playtest values. Existing variables measured on a 0–100 scale remain clamped; all new values are provisional balance parameters.

Use flags/enumerated states rather than another relationship meter where possible:

- Office: independent, offered mandate, in cabinet, confidence crisis, resigned, removed; later head of government. Chen Xiru remains stock second-in-command until succession.
- Compact: unapproached, negotiations, provisional agreement, ratified, legal opposition, suspended, rupture. Opening truce: success/failure/not attempted and active/expired are separate historical/current facts.
- Legal institutions: draft, enacted, funded, enforcement underway, effective or suspended. Track county/state implementation separately. Never infer compliance from a completed focus.
- Employment and finance: offered, contracted, project started, completed/interrupted, recovery reviewed, liabilities outstanding/settled. Labour law, local enforcement and union political independence are separate.
- Agreements with Chamber, officers, provincial actors and foreign lenders: signed terms, expiry, compliance, breach; a press incident is not identical to loss of government confidence.

### Appointment and exit

Follow verified KR character registration and scripted `activate_advisor`/`deactivate_advisor` patterns, with `can_be_fired = no` where appropriate. Test fresh history registration and migrated saves, including full political-adviser slots. A protected appointment should not be manually purchasable; verify interaction between availability and scripted activation in the actual game. If that UI constraint cannot be met, a protected character-linked office spirit is a temporary fallback, not a claim the adviser bug has been fixed. Preserve Robert's mixed trait experiment unless explicitly rebalanced. The manual 150 PP price is obsolete if the role is entirely scripted.

At victory: if opening commitments support a viable bargain, Chen offers office, portfolio and agenda. If player declines or Wong refuses, keep independent activity. Later reform can earn reentry. Government may negotiate the agenda but cannot buy a person with PP. If confidence in either direction deteriorates, a dated ultimatum states concrete conditions and deadlines; resignation or lawful removal deactivates role, preserves past institutional outcomes and debts, and opens opposition activity. Military intervention requires a distinct crisis; not a routine method of dismissing a minister.

## 4. Finance: a real alternative to austerity

### Separate stocks from flow

PP pays for negotiating and administrative attention. Civilian factories committed for a duration represent project capacity. Do not charge all three resources for identical costs without explaining why. Introduce a compact, abstract budget-unit system: financing headroom, contracted public debt, outstanding family guarantees (a subset/exposure, not a second debt), and arrears. Existing PP-like loan/outlay variables are historical records. Private equity and technical assistance are not necessarily public liabilities. A signed guarantee is not identical to cash received; drawdowns and contingent guarantees need distinct states.

Provisional test scale: limited/full domestic employment package 3/6 debt units, 1/2 civilian factories for 90/120 days respectively, at most the existing 195–285 industrial days and up to 60 agricultural days if the applicable measures have actually been undertaken (reconfirm exact v0.0.4 combination during implementation; earlier prototype has a 150-day minimum when no merchant pact). A less ambitious programme must remain viable. PP costs should be reviewed after adding actual resource costs: do not keep the full 100+ PP borrowing penalty and then add a second equivalent financial penalty by default. Preserve historical PP charges on migration; no automatic refund or double spending. Finance acceptance does not grant immediate recovery or personal political reward.

Use stock project patterns: `GXC_wengjiang_hydroelectric_plant` and other Three Year Plan projects (40–50 PP, one civilian factory, 120 days), project availability guard, timed modifiers, completion and cancellation cleanup. Define explicit eligible stock project identifiers and paid-labour conditions. A compatible project credited to the programme is not duplicated as a new construction. Count relief works separately from long-term industrial investment. Split timer credits into commencement and actual completion, with one-shot flags; do not accelerate an expired mission or interpret `GXC.earlygame.201` as a successful recovery report. If recovery already happened, the project can still be worthwhile but does not retroactively reduce a timer.

Debt service: use a modest national/dynamic spirit burden reflecting outstanding debt and arrears. Proposed test bands +3/+6/+10% consumer goods *factor* (not absolute consumer goods share; verify game semantics). Periodic review every 90 days; one-factory repayment project for 30–60 days per budget unit or genuine fiscal savings. No automatic infinite compounding or daily negative PP trap. Report outstanding principal, guarantee exposure and remaining project commitments in the ledger. Debt and agreements persist across phase transition, office change, war interruption and save migration. A negotiated extension avoids immediate default but can reduce credit access. Record arrears separately. Family refuses additional guarantees when exposure or political risk becomes unacceptable.

### International capital — a new political and economic channel

Use geography and actual control rather than a hard-coded assumption that historical British colonial authorities govern every port. In the supplied snapshot Hong Kong (326) and Shanghai (743) start under LEC, Singapore (336) under GEA; ownership and political access can change. Trade can occur via private merchants without a diplomatic alliance. Private investors, banks, diaspora organisations and foreign governments are distinct counterparties. No automatic capital injection based on Wong's nationality or international reputation.

| Channel | Plausible instrument | Availability and risk |
|---|---|---|
| Hong Kong | Family underwriting, Chinese merchant syndicate, working-capital/export finance | Access to port and commercial networks; limited family liquidity; political and currency risks. |
| Shanghai | Commercial bank consortium, industrial equity, machinery credit | Legation trade/finance and later actual controlling government; financial distress, blockade or concession controversy can close channel. |
| Singapore / Nanyang | Overseas Chinese subscription to infrastructure/development bonds, trading networks | GEA or successor's circumstances, shipping access and investor confidence; diaspora interest is not unconditional. |
| German and other European contacts | Technical exchange, machinery suppliers, project credit | Black Monday, wartime restrictions, commercial terms; no Mitteleuropa alignment requirement. |
| Internationale | Cooperative and union contacts, technical or mutual-aid arrangements, where credible | Relationship with KMT and foreign policies; assistance may be unavailable or controversial. No forced political supervision. |
| American and other markets | Commercial credit, export orders, technical services | Stock `.304` already describes US merchants and banks; check US civil conflict and access. Not a fixed American state subsidy. |

Start with **one** playable external-finance negotiation (Hong Kong, with an alternative Shanghai/Nanyang consortium if access warrants). Give the player a choice of smaller domestic guarantees, transparent foreign project loan, private equity/technical partnership, or no deal. Conditions: acceptable access, genuine project, legal labour conditions, debt capacity, financial disclosure, no arrears or explicit refinancing terms. Use actual country/state conditions for feasibility and relevant trade/blockade/war triggers when implemented; audit LEC and GEA mechanics before scripting cross-tag actions. Other channels are expansion designs, not promised first-slice integrations.

Prefer derived credibility to another free-standing meter: current law/contract enforcement, published audited accounts, successful projects, debt-service record, relative stability, access to markets and port security. Wong's pre-existing reputation and family contacts permit an introduction or improve initial terms. Do not equate academic standing with sovereign creditworthiness. A loan buys project capacity or accelerates a funded project, not unconditional factories, PP or diplomatic recognition. Counterparty terms may include currency exposure, collateral on project revenue, limited ownership and dispute resolution under law; reject extraterritorial privileges, exclusive concessions or forced labour restrictions. If an offer is rejected, domestic recovery remains available. A foreign loan cannot retroactively finance an already paid project or be collected repeatedly by refreshing a decision.

## 5. Reconcile the existing industrial tree

The stock tree already permits rent caps + external investment: `GXC_a_model_for_the_nation` grants `GXC_peasant_and_free_trade_reform` for that combination. It does not permit the ordinary syndicate focus alongside external investment without altering its dependencies. Do not erase useful strategic trade choices; decouple the *legal status of labour* from that trade-policy choice.

| Stock anchor | Opt-in redesign |
|---|---|
| `.introgame.007` / `bea_gxc.30–32` | Negotiate actual emergency credit and employment terms in context of Mayor's empty coffers and mercenary wages; no cabinet authority before victory. |
| `GXC_initiate_economic_stabilisation`, `.introgame.400`, recovery missions | Establish crisis, active timers and project menu. Avoid free acceleration when not funded. |
| `GXC_begin_the_yuegui_three_year_plan` | Framework for projects and industrial/rural development; additional paid-work conditions and investment access if programme adopted. |
| `.earlygame.200` / `.201` | Rice transport/distribution and urban industrial hardship. Branch on actual programme and project results; no automatic success. |
| `GXC_promote_pearl_river_trade` | Common trade foundation; new optional commercial financing agreement. |
| `GXC_protect_trade_balance` / `GXC_continued_external_investment` | Preserve mutually exclusive macroeconomic orientation initially; an open-economy socialist route chooses external investment, with labour legislation independent of either. Selective protective regulation can coexist with investment. |
| `GXC_mobilise_the_guangzhou_syndicates`, `.241`, `.305` | Separate actual labour guarantees and union organisation from protectionism. Prefer a shared, conditional opt-in labour mechanism over unlocking an entire contradictory focus branch; reuse these scenes only once and as applicable. Preserve original branch reward for stock routes; if giving opt-in access to the focus itself, audit all its descendants and cap reward stacking. |
| `GXC_alliance_with_the_merchants`, `.242`, `.303` | Distinguish productive commercial partnership from Merchant Corps monopoly or impunity. Regulate labour and markets; tax reform can improve relations even while union politics antagonises particular merchants. |
| `GXC_facilitating_exports`, `.304` | Existing external investment opportunity; conditional reporting, exports and technical/commercial cooperation, not guaranteed factional patronage. |
| `GXC_simplify_tax_and_duties`, `.203`, `.301` | Offer alternative revenue settlement: abolish arbitrary tolls, broaden efficient taxes, phase out opium/gambling income, offset actual fiscal losses. Proportionate penalties and lawful dispute; opium conflict can become a real coalition issue. |
| `GXC_pare_military_spending`, `GXC_rein_in_expenditures`, `.701` | Distinguish savings from simple PP bonuses. Commit realised savings to employment/repayment or defence reserve; security threat and officer opposition condition available depth of cuts. |
| `GXC_a_model_for_the_nation` and economic cleanup | Require the actual relevant agrarian and industrial milestones; preserve one consistent final reward, not both trade branches or multiple advanced spirit tiers. |

The stock localisation of `.203` describes large shares of provincial revenue from gambling, consolidated excises and opium taxes. Treat these as in-world narrative constraints, not a calibrated budget to be pasted into a simulator. A tax cut can help merchants by removing duplicative levies, but a revenue replacement must be identified. Do not make all taxes, merchants or foreign capital uniformly good/bad. Actual fiscal changes and military retrenchment generate new supporters and opponents.

## 6. Agrarian compact and contested implementation

### Opening eligibility and follow-up

If at least one Wong opening intervention was accepted, a postwar meeting with Peng must be reachable even if the agrarian option was not taken or the truce failed. Success/failure modifies starting terms, distrust and confidence, not permanent eligibility. If the player rejected all Wong interventions, no privileged automatic meeting; subsequent meaningful reforms may reopen the possibility. Maintain a separate opt-in flag and count the actual interventions; do not infer rejection merely from a missing flag in an old save. Do not grant civil-war points again. Reconcile active ceasefire flags at victory and retain historical promises.

In the first month, negotiate recognition, safe passage, cessation of reprisals, tenancy protections, political activity and the disposition of armed groups. Peng can accept a provisional legal agreement, remain independent, refuse or demand further guarantees. Suspicion in the army begins immediately after mediation; successful nonviolence and observable results may reduce it. Respect independent peaceful organisation. No mandatory KMT alignment or automatic radical socialist government.

### Legal and administrative sequence

1. Introduce association registration and rights through cabinet/Assembly proceedings. Debate and objections occur automatically; legal recognition and its actual local enforcement differ.
2. Extend associations and organiser training across both provinces, using Peng's relevant Haifeng/PMTI/rural services themes. Voluntary associations elect their own officers. Guangxi and Guangdong have different institutional readiness; Peng is not an administrator automatically controlling both. Education and legitimate county institutions affect pace.
3. Legislate 37.5% rent ceiling, tenure, notice and dispute process. Local lower rents are possible; pass, amend, delay or reject. Connect the stock `GXC_land_rent_caps`, `.220/.221` and existing rural education and county government choices. A passed bill is not a national spirit upgrade.
4. Establish lawful civilian jurisdiction and disarmament/neutrality of private militias before compelling redistribution. Test enforcement against named landed and agrarian actors alike. GIMA may accept lawful safeguards and compensation or resist; resolve through cabinet and accountable institutions, not an abstract anti-gentry penalty.
5. Fund tribunals, cadastral capacity, cooperative credit and state-targeted implementation. Reuse/guard `China_land_reform_var` and shared 200-day state decision unlocked by Farmers' Bank; initialise a deliberate cost. Audit original generic and variant triggers/rewards and other routes; no free cost, duplicate state upgrade or irreversible lock. A state can have pending, partial, effective or suspended enforcement. Stock rural projects can count toward material requirements once.
6. Award rent-cap idea upgrades only after evidence of effective implementation. Gate `GXC_root_out_guangxi_banditry`, cooperative and final model/cleanup rewards too. Security suppression alone is not an agricultural success. Use state coverage/capacity thresholds, provisional in testing. Accelerated implementation possible through strong associations, available budget and negotiated cooperation; cannot skip legal safeguards.
7. Decide whether to pursue compensated land purchase or defer further redistribution. Bonds and possible equity are actual liabilities/assets, subject to credible revenue and debt service. Peng may press for faster progress; failure to fulfil agreed deadlines affects trust and his choice of political alignment. Preserve legal opposition as a viable outcome, not just collapse or cabinet loyalty.

Fix stock `.earlygame.224` phase-2-only reachability and the absent acceptance/rejection flag softlock. For opted-in route, use a dedicated phase-safe settlement state or guarded event changes across phases 2–3; never require a focus and an event that can no longer occur. On migration ask what historical agreement was actually reached if flags cannot establish it. Don't replay stock rewards. Existing completed rent caps in older saves require explicit reconciliation, not silent stripping or duplication.

## 7. Autonomous political conflict, press and succession

**Clocks:** use victory-relative scheduler with pending flags and cooldowns; begin within 3–10 days, first review within 30, concrete deadlines 60–90. Preserve stock 45-day victory sequence, later faction thresholds and BOP narratives; don't rely on phase-3 threshold events to create phase-2 politics. Important commitments generate consequences even if player never clicks a decision. Don't fire an incident twice via both scheduler and stock event. Faction support and active obstruction are different; reduce obstruction through credible settlement, not censorship or free PP loops.

| Incident | Political decision |
|---|---|
| Governor's mandate and Guangxi accounts | Executive authority, lawful investigation, cabinet obligations; .600/.603 context. |
| Generals' memorandum | Clarify Peng compact and budget reductions; evidence of compliance can reassure officers, concessions may reduce reform; refusal risks actual confidence crisis. |
| Haifeng deputation | GIMA claims, association legality and compensation; .646/.647 and .432's militia material as comparative source, not transplanting a KMT event without adaptation. |
| First unenforced judgment | County officials or protected landlord resist ruling; lawful enforcement, mediation, patronage exemption; concrete state progress and relationship effects. |
| Chamber withholds credit | Union guarantees, taxation, project repayments; clean accounts and reliable courts may unlock another financier; no automatic punitive capital flight. |
| The Dawn publishes evidence | Agnes decides independently; inquiry, denial, censorship and consequences; legitimate public criticism is not itself disloyalty. |
| Peng demands a decision | Past promises and actual organisation, viable external KMT, government policy; cooperation, independent opposition, rupture. |
| Confidence crisis / succession | Chen's mandate, Wong's political backing and military distrust; challenge or compromise. |

The Dawn provides a few consequential, cooldown-bound activities: publish/explain a concrete bill; investigate a specific incident; education/rural distribution; international introductions. Credibility depends on evidence and outcomes, not a guaranteed propaganda reward. Player cannot command a favourable editorial. Keep outside-office activities when Wong quits, and let Peng act independently. No unnecessary custom UI before these event/decision loops function.

`.earlygame.604`, `.306`, `.310`, `.midgame.640–641`, `.663`: articulate Wong as an independent popular-socialist voice, neither an obedient PIP appointee nor an intellectual DSP faction by default. Alliances and later party formation reflect realised mass organisation. Do not assign historical DSP defectors automatically. `.midgame.662` etc. should refer to actual prior incidents; BOP range is not proof of misconduct.

Succession `.midgame.620`: preserve four original candidates and their actual stock appointment effects. At low leverage Wong has no veto. At intermediate leverage and with credible cabinet/coalition support, she can oppose specific candidates or negotiate guarantees; not block everyone merely through a flag. At high influence, Chen confidence and sufficient allies, she becomes a conditional fifth candidate. High military distrust produces negotiation/confrontation rather than simply a hidden option. Candidate must be alive, present and eligible; appointment moves office/trait roles without double-counting buffs, retains finances/relationships, and may open portfolios for Peng or other agreed figures. Do not prematurely add this to first patch if core cabinet appointment fails. Later succession/HoG may justify new benefits and liabilities; no extra general or spy role merely for protagonist status.

## 8. Dynamic Peng and external politics

Use actual situation: CHI first-phase insurgency, viable bordering or nearby government, Nanjing under CHI control, displaced or defeated KMT, and actual subfaction/leadership once audited. Presence at Nanjing alone does not define ideology or military proximity. Foreign partners and KMT governments change over time. The existing `.57/.58` reports should become decisions with choices or direct political consequences, not automatic praise/trust bonuses. If a credible revolutionary alternative exists and government breaches the compact, pressure and possible defection increase; when KMT is defeated, Peng still has independent organisation and legal opposition as alternatives. Respect stock transfer logic for `GXC_peng_pai`, including alive/current nationality/other appointment checks. Audit `.680` and cross-tag transfers before implementing defection. No double Peng. No guaranteed suppression of later insurgency by opening ceasefire. Armed rupture and military coup require later explicit mechanics and tested state conditions; first slice may expose serious political standoff and exit without spawning a broken war.

## 9. Delivery sequence — stop at observable tests

| Milestone | Deliverable | Required verification |
|---|---|---|
| 0.0.5a: foundations | Fresh and migrated recruitment, protected event-driven appointment, separate confidence; victory scheduler, Peng compact reachable regardless of truce, migration and diagnostic logs. | Adviser actually visible/active; cannot manually hire/fire; resign/reenter works; no replay of opening points; .224 or dedicated talks reachable in phase 2/3. |
| 0.0.5b: productive reconstruction | Real employment projects, budget/debt ledger, 90-day review; one external capital negotiation; fiscal/military savings and independent labour choice on either trade path. | Factories occupied/released, recovery changes once, outstanding debt remains, loan terms matter, no free money or duplicate construction, project interruption safe. |
| 0.0.5c: agrarian struggle | Compulsory political aftermath, association legislation, state implementation, paid tribunals, one enforceable ruling; actual rent-cap/cooperative/final reward gates; autonomous gentry/army/Chamber opposition and specific Dawn investigation. | Ignore commitments and see consequences; successful and failed bills; cost variable set, one-time state rewards, high/low opposition changes real options; non-opt-in paths unchanged. |
| 0.0.5d: coalition depth | Expanded Peng organisation and opposition/cabinet alternatives, LKMT situation hooks, political identity and succession leverage, early union implementation, additional character scenes. | Peng not duplicated, conditions responsive to CHI/owner changes; rights and office persist appropriately; no succession double buffs; actual office consequences. |

These labels organise test slices, not commitments to a release date or total event count. If resources require it, build a thin vertical slice of b/c together (one works project and one tribunal case), rather than finish a full fiscal simulator before testing any politics. All major events use one-shot/pending guards; repeatable projects have unique incident/target keys, cooldown, completion, cancellation and migration handling. Logging must distinguish scheduled, delivered and resolved states; check `error.log` and `game.log`. Test in HOI4 using fresh and milestone saves; static checks alone never count as runtime validation.

### Additional regression cases

- Early truce accepted, refused, not attempted; player takes only labour or only employment option; all Wong options declined. No softlocks, no free opening points.
- Open investment + independent labour legislation; protectionist + independent labour legislation; no trade branch yet. Legal guarantees reachable without mutually exclusive focus bypass. Stock non-opt-in trade paths unchanged, advanced economic spirits not stacked.
- Domestic and external finance accepted/refused, lender access lost, default/extension, partial programme, insufficient factories, interrupted project and already expired recovery. No magical credit, avoid forced negative-PP debt spiral. Hong Kong/Shanghai/Singapore actual ownership changes should not create nonexistent-government references. Distinguish debt from equity and family guarantee.
- Tax simplification relieves merchants, but removal of opium/gambling revenue needs replacement; military cuts in secure and insecure contexts. State costs and political feedback visible.
- High enthusiasm with actual legal failures, low enthusiasm with lawful opposition. No automatic equation of BOP and democratic institutions.
- Old v0.0.4 save with stock rent reward, skipped Peng event or unpaid recorded expenditure. Migrate explicitly and log choices, preserve user-edited adviser trait, no retroactive duplication. Existing saves do not establish external credit commitments that were never negotiated.

## 10. Authoring and repository discipline

Keep the programme as the normative writing reference and the integration index as the technical source. Each scene packet: original loc key/description and options; who holds what office and why meeting occurs; read flags and pending stages; player alternatives; actual cost/outcome and follow-up; conditional variants for office, local conditions, prior decisions and external situation. Narrative prose is provisional until Robert rewrites or approves it. Do not silently invent the KRTL biography or surviving international status. The family files establish plausible access to Hong Kong and Southeast Asian trade networks and bank relationships in the successful timeline; not their size or availability in KRTL 1936.

Use current `bea-gxc` as the eventual base; verify current HEAD and author edits before code. Keep `Bea_KR/documentation/` and changelogs, descriptors and authored trait intact. No new ZIP layered from stale sources. Future implementation should be reviewable against the branch, with separate commits for changes and tests. This document is not a commit or an implementation. Suggested location: `Bea_KR/documentation/KR_Bea_v0.0.5_Implementation_Plan_Revised.md` and companion programme alongside it.

## Source anchors and limits

- Supplied KR snapshot: `common/national_focus/GXC focus (Liangguang).txt` ~3908–4520 (Pearl River trade, mutually exclusive orientation, syndicates/merchants, final economic consolidation); `localisation/english/KR_country_specific/GXC - Liangguang l_english.yml` ~2148–2233 and `.earlygame.200–203`, `.241–242`, `.301–310`, `.701`, `.midgame.620`, `.640–665`; `common/scripted_effects/GXC effects (Liangguang).txt` (faction hooks); `common/bop/UPC.txt`; `common/decisions/01 China decisions.txt` (state land reform); state histories `326 - Hong Kong.txt`, `743 - Shanghai.txt`, `336 - Singapore.txt`. Ownership verified in snapshot, not guarantee of continued in-game access. Full LEC/GEA/CHI finance and diplomacy audits remain required before detailed cross-tag mechanics.
- Project source and adaptations documented in companion programme. The political/financial proposals are not historical quantitative claims. All thresholds, budget units, timing and costs require balance testing. No current branch write, runtime validation or game implementation accompanies this revision.
