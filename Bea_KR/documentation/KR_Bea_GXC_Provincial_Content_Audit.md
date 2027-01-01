# GXC / Beatrice Wong — stock-content crosswalk
**Working research reference for 0.0.4; not an implementation patch.**

Basis: uploaded `kr.zip` and `Bea_KR_Opening_Prototype_0.0.3.zip`. This is a snapshot audit, not verification of the latest GitHub HEAD. Focus and event line numbers refer to stock files. Cost units are raw script values; not converted to days. Descriptions and option labels below are copied from the supplied localisation for private development. Effects are excerpts, not complete executable blocks; conditional effects can belong to other factions. Read the full event before editing.

## Design decisions proposed after the 0.0.3 playtest

- Keep the opening influence balance for now. Separate PP (political capacity) from credit commitments and expenditure; no monetary conversion. Avoid making access to basic political gameplay depend entirely on positive PP.
- Emergency employment is a short-term bridge into the Three Year Plan, not another plan or duplicate factory rewards. The Chamber must negotiate payroll retention against military obligations; make credit conditional and identify the debtor. The .201 timeout is a recovery-stage transition, not proof that all unemployment is resolved.
- Consolidate labour content: .241 is a live coal-rationing dispute, .305 is Chen’s bargaining doctrine, .625 is the political status of unions. Record these choices; transform BEA .43 into enforcement of an enacted guarantee, not a second decision to authorise unionism.
- .224 is the existing Peng agreement. Make BEA’s wartime promise relevant to its terms. Use new content for registration, tribunal jurisdiction, local enforcement and disputes rather than repeating the political agreement.
- Rent cap focus swaps to idea4a immediately. If we require implementation, condition that reward for the opt-in path only (retain stock for other paths), avoid broken idea transitions after the recovery timer or in downstream focuses. Audit every downstream reference before changing it.
- Opponents: CMC (merchant political bloc), GIM (gentry), YUE (army); use existing faction effects, and separate any active obstruction from popularity. No automatic armed uprising from parliamentary criticism.
- The Dawn is editorially independent, with Agnes at the helm; use existing press discourse .663 and merchant abuses .242 as anchors. Do not write the successful original-timeline 1923–24 coalition into KRTL as history. Earlier personal connections can survive the failed Federalist experiment.
- Add actual office/character, opposition, and narrative events next; national diplomacy and post-unification UPC remain deferred.

## Focus index

| Stock line | Focus | Cost | Direct event references (all conditional branches included) |
|---:|---|---:|---|
| 2644 | Initiate Economic Stabilisation (`GXC_initiate_economic_stabilisation`) | 4 | `GXC.introgame.400` |
| 2705 | Raise Miscellaneous Taxes and Levies (`GXC_raise_miscellaneous_taxes_and_levies`) | 4 | — |
| 2739 | Devalue the Liangguang Yuan (`GXC_manipulate_the_liangguang_yuan`) | 4 | — |
| 2775 | Bail Out Failing Industries (`GXC_bail_out_failing_industries`) | 4 | — |
| 2818 | Pare Military Spending (`GXC_pare_military_spending`) | 4 | — |
| 2870 | Begin the Yue-Gui Three Year Plan (`GXC_begin_the_yuegui_three_year_plan`) | 8 | — |
| 2909 | Simplify Tax and Duties (`GXC_simplify_tax_and_duties`) | 4 | `GXC.earlygame.203`, `GXC.earlygame.301` |
| 2950 | Rural Educational Effort (`GXC_rural_educational_effort`) | 5 | `GXC.earlygame.202` |
| 2980 | Expand Guangdong Universities (`GXC_expand_guangdong_university`) | 8 | `GXC.earlygame.251`, `GXC.earlygame.308` |
| 3017 | The Good Earth (`GXC_the_good_earth`) | 5 | `GXC.earlygame.307` |
| 3083 | Land-Rent Caps (`GXC_land_rent_caps`) | 8 | `GXC.earlygame.220`, `GXC.earlygame.221` |
| 3145 | Deal with the Peasants' Association (`GXC_negotiate_with_peasants_association`) | 4 | `GXC.earlygame.224` |
| 3173 | The Guangdong Cooperatives Plan (`GXC_the_guangdong_cooperative_plan`) | 8 | `GXC.earlygame.270` |
| 3224 | Form the Farmers Bank of Guangxi (`GXC_farmers_bank_of_guangxi`) | 4 | `GXC.earlygame.222` |
| 3253 | Root Out Guangxi Banditry (`GXC_root_out_guangxi_banditry`) | 8 | — |
| 3278 | Ambitious Water Control Projects (`GXC_ambitious_water_control_projects`) | 5 | — |
| 3362 | Promote Harmonious Land Cooperation (`GXC_promote_harmonious_land_cooperation`) | 8 | `GXC.earlygame.273` |
| 3418 | Ally with the Sugar Barons (`GXC_ally_with_the_sugar_barons`) | 4 | `GXC.earlygame.223` |
| 3445 | Intensify Wet Rice Production (`GXC_intensify_wet_rice_production`) | 5 | — |
| 3475 | Corvee Labour System (`GXC_corvee_labour_system`) | 5 | — |
| 3500 | Guangxi Infrastructure Development Scheme (`GXC_guangxi_infrastructure_devlopment_scheme`) | 8 | — |
| 3527 | Harness Southern Industrial Might (`GXC_harness_southern_industrial_might`) | 5 | `GXC.earlygame.300` |
| 3575 | Develop Guangdong's Rails (`GXC_develop_guangdongs_rails`) | 5 | `GXC.earlygame.302` |
| 3623 | Promote the Cement Industry (`GXC_promote_the_cement_industry`) | 8 | — |
| 3661 | Domestic Textile Industries (`GXC_domestic_textile_industries`) | 8 | `GXC.earlygame.309` |
| 3706 | Qiongya's Green Gold (`GXC_qiongya_green_gold`) | 5 | — |
| 3743 | The Wealth of the Hinterlands (`GXC_wealth_of_the_hinterlands`) | 5 | — |
| 3839 | Addressing the Urban Plight (`GXC_addressing_the_urban_plight`) | 5 | `GXC.earlygame.250`, `GXC.earlygame.290`, `GXC.earlygame.310` |
| 3907 | Promote Pearl River Trade (`GXC_promote_pearl_river_trade`) | 5 | `GXC.earlygame.240` |
| 3961 | Protect the Trade Balance (`GXC_protect_trade_balance`) | 8 | `GXC.earlygame.291` |
| 4023 | Mobilise the Guangzhou Syndicates (`GXC_mobilise_the_guangzhou_syndicates`) | 5 | `GXC.earlygame.241`, `GXC.earlygame.305` |
| 4058 | Nationalise Foreign Assets (`GXC_nationalise_foreign_assets`) | 5 | `GXC.earlygame.292`, `GXC.earlygame.306` |
| 4192 | Regional Fiscal Independence (`GXC_regional_fiscal_independence`) | 8 | — |
| 4218 | Seek Continued External Investment (`GXC_continued_external_investment`) | 8 | — |
| 4276 | Facilitating Cross-Border Exports (`GXC_facilitating_exports`) | 5 | `GXC.earlygame.304` |
| 4311 | Alliance with the Merchants (`GXC_alliance_with_the_merchants`) | 5 | `GXC.earlygame.242`, `GXC.earlygame.303` |
| 4406 | A Thriving Southeastern Entrepôt (`GXC_thriving_southeastern_entrepot`) | 8 | — |
| 4431 | A Model for the Nation (`GXC_a_model_for_the_nation`) | 8 | — |
| 5089 | Rein in Expenditures (`GXC_rein_in_expenditures`) | 3 | `GXC.earlygame.701`, `GXC.earlygame.702` |
| 5117 | Building a New Federalist Coalition (`GXC_building_a_new_federalist_coalition`) | 3 | — |
| 5147 | Reviving the Guangdong Constitution (`GXC_reviving_the_guangdong_constitution`) | 3 | — |
| 5164 | Democracy From The Bottom Up (`GXC_democracy_from_the_bottom_up`) | 3 | `GXC.earlygame.706` |
| 5183 | Canton Shows the Way (`GXC_canton_shows_the_way`) | 3 | `GXC.earlygame.707` |
| 5212 | An Educational Cornucopia (`GXC_an_educational_cornucopia`) | 3 | `GXC.earlygame.708` |
| 5240 | Intermixing of Triad and Tiandihui (`GXC_intermixing_of_triad_and_tiandihui`) | 3 | — |
| 5270 | A New Federalist Conference (`GXC_a_new_federalist_conference`) | 8 | `GXC.midgame.600` |
| 5310 | Managing Guangxi's Reconstruction (`GXC_managing_guangxis_reconstruction`) | 3 | — |
| 5347 | Laying Down the Law in Liangguang (`GXC_laying_down_the_law_in_liangguang`) | 3 | — |

## Focus descriptions and prerequisites

### Initiate Economic Stabilisation — `GXC_initiate_economic_stabilisation` (L2644)
As the Year of the Rat dawned, many hope the year would bring prosperity and stability but the cascading impact of the global economic meltdown has caused severe a downturn in China. While Guangdong's industrial sectors are bruised, Guangxi's rural economy has been devastated by falling exports and domestic overproduction. We must move quickly to slow the economic free fall.

- Direct events: `GXC.introgame.400`

### Raise Miscellaneous Taxes and Levies — `GXC_raise_miscellaneous_taxes_and_levies` (L2705)
"Miscellaneous Taxes and Levies" is a common euphemism for the Guangdong government's creative means of raising further taxes while avoiding unpopular land taxes, a product of regular government financial shortfalls due to chronic corruption and heavy military spending. With our coffers quickly running dry, we must generate a new slate of governmental revenue streams lest we face bankruptcy.

- `prerequisite = { focus = GXC_initiate_economic_stabilisation }`

### Devalue the Liangguang Yuan — `GXC_manipulate_the_liangguang_yuan` (L2739)
To maintain our regional independence and in defiance of central government efforts, Liangguang has long had a de facto currency of its own, which has quickly depreciated in value. Vested financial interests have warned against playing games with its value, however more enterprising "experts" suggest we begin using various financial tactics to dig us out of financial ruin and protect our government's integrity.

- `prerequisite = { focus = GXC_initiate_economic_stabilisation }`

### Bail Out Failing Industries — `GXC_bail_out_failing_industries` (L2775)
Across the last decade, various Liangguang economic programs worked to industrialise the region, with varying effect. The heart of this effort has been in Guangzhou, and many companies (both private and government-run) are on the verge of shuttering their doors. A concentrated effort to save them and reassure business leaders must be made, lest we lose our industrial advantage over our rivals.

- `prerequisite = { focus = GXC_initiate_economic_stabilisation }`

### Pare Military Spending — `GXC_pare_military_spending` (L2818)
As part of Lu Rongting's efforts to protect against Sun Chuanfang's encroachments and also bring other Yue-Gui warlords to heel, Liangguang has become heavily militarised. In his dogged pursuit of military parity with Sun, the army has grown severely bloated and inefficient. Much of the money flows into the pockets of the various generals and bandit leaders to keep them loyal. They will have to make sacrifices in these dire times.

- `prerequisite = { focus = GXC_initiate_economic_stabilisation }`

### Begin the Yue-Gui Three Year Plan — `GXC_begin_the_yuegui_three_year_plan` (L2870)
Canton (Guangzhou) has long prospered because of its exclusive access to foreign trade. The Canton System carved a southern economy partially independent of the rest of China, to our strategic advantage. Nonetheless, the northern warlords prevailed over us thanks to our infighting and their foreign aid. To survive, we must join together Yue (Guangdong) industrial might and Gui (Guangxi) material resources.

- `prerequisite = { focus = GXC_raise_miscellaneous_taxes_and_levies focus = GXC_bail_out_failing_industries focus = GXC_manipulate_the_liangguang_yuan focus = GXC_pare_military_spending }`

### Simplify Tax and Duties — `GXC_simplify_tax_and_duties` (L2909)
The people are crushed under the weight of burdensome taxation, as competing factions and interest groups extort overlapping fees. This stifles trade, causes severe unrest, and strengthens local tyrants at the expense of the provincial government. We must streamline taxation, abolish special duties and tax farming, balance the budget and bring everything under the control of the provincial treasury.

- `prerequisite = { focus = GXC_begin_the_yuegui_three_year_plan }`
- Direct events: `GXC.earlygame.203`, `GXC.earlygame.301`

### Rural Educational Effort — `GXC_rural_educational_effort` (L2950)
The call of various reformist intellectuals across China to eradicate illiteracy must not go unheeded. Whether it be the slums in Guangzhou or the farthest reaches of Guangxi, every child ought to have access to a primary school education - if not for their sake for the advancement of the nation. Teachers are in short supply, money is thin, but our determination to build new school buildings is limitless.

- `prerequisite = { focus = GXC_begin_the_yuegui_three_year_plan }`
- Direct events: `GXC.earlygame.202`

### Expand Guangdong Universities — `GXC_expand_guangdong_university` (L2980)
Guangdong is home to several large-scale education facilities, though many have fallen into neglect thanks to the ongoing warlord era. We must mobilise the patriotic students and thinkers of the province, investing what wealth we can into scholarships, grants, and other educational programs to get an edge over our rivals. A new age dawns, and we will be ready for the challenge.

- `prerequisite = { focus = GXC_rural_educational_effort }`
- Direct events: `GXC.earlygame.251`, `GXC.earlygame.308`

### The Good Earth — `GXC_the_good_earth` (L3017)
Life in the Chinese countryside continues to be plagued by poverty and strife as the Chinese nation turns a new page away from its agrarian past. Guangxi has it worse of the two Guangs, with its rugged terrain, fewer available capital, and rampant banditry. The leading theorists disagree about the direction the province must take - mirroring the continued disagreements between intellectuals across the nation.

- `prerequisite = { focus = GXC_begin_the_yuegui_three_year_plan }`
- Direct events: `GXC.earlygame.307`

### Land-Rent Caps — `GXC_land_rent_caps` (L3083)
Many farmers do not own the land they endlessly till throughout the year. The most common form of tenancy is fixed payment in kind, then share cropping, and cash rental the least common. Share cropping arrangements often require a 50/50 split, and renters are often charged 10-20% of land value. Payment is often expected even during blights. Regulations capping rent at 37.5% and requiring six months notice before eviction will protect our farmers from extortion.

- `prerequisite = { focus = GXC_the_good_earth }`
- `mutually_exclusive = { focus = GXC_promote_harmonious_land_cooperation }`
- Direct events: `GXC.earlygame.220`, `GXC.earlygame.221`

### Deal with the Peasants' Association — `GXC_negotiate_with_peasants_association` (L3145)
The Peasants' Associations organised by Peng Pai and other agrarian socialists have long been a thorn to the side of the revolving door of governments in Liangguang, befuddling even ostensibly leftist ones. Still, while governments have come and go, the peasants and their struggles remain. To show our commitment, we must work with the honest ones in good faith, and sideline the radical factions.

- `prerequisite = { focus = GXC_land_rent_caps }`
- Direct events: `GXC.earlygame.224`

### The Guangdong Cooperatives Plan — `GXC_the_guangdong_cooperative_plan` (L3173)
Guangdong has been home to several attempts at creating a workable rural cooperatives programme, an attempting to organise farmers into workable economic units. The Guangdong Cooperative Commission has been authorised to take the lead in the latest iteration of this plan, though the priority must be national integration, even if it means sacrificing village autonomy for the sake of unification.

- `prerequisite = { focus = GXC_negotiate_with_peasants_association }`
- Direct events: `GXC.earlygame.270`

### Form the Farmers Bank of Guangxi — `GXC_farmers_bank_of_guangxi` (L3224)
Farmers live in a cycle of perpetual debt, taking on loans in the spring in hopes of reaping a fruitful harvest in the fall. To alleviate their plight, a farmer's bank will be created to lend money to rural granaries and farmers, accepting grain as collateral. Credit Offices for the Common People are to developed by shopkeepers under government regulation to facilitate rural business. We will not leave our farmers behind.

- `prerequisite = { focus = GXC_negotiate_with_peasants_association }`
- Direct events: `GXC.earlygame.222`

### Root Out Guangxi Banditry — `GXC_root_out_guangxi_banditry` (L3253)
A campaign against the bandits, the vile men who rob and bully the hard-working peasants of the land, will commence at once. Guangxi will be divided into twelve militia regions, with district magistrates given wide discretionary powers to root out these vagrants. These militias will patrol the roads and villages, while our security forces root out the hills and mountains. Guangxi will be a home to bandits no more.

- `prerequisite = { focus = GXC_farmers_bank_of_guangxi }`

### Ambitious Water Control Projects — `GXC_ambitious_water_control_projects` (L3278)
Guangxi receives heavy rainfall annually, its inconsistency causes both droughts or flooding. Deforestation due to slash and burn agriculture has worsened floods, and some 80% of farmlands we have tested show excessive acidity caused by soaked roots of vegetation throwing off carbon dioxide. If we are to turn this farmer's bane into a boon, we must undertake massive provincial water control projects.

- `prerequisite = { focus = GXC_land_rent_caps focus = GXC_promote_harmonious_land_cooperation }`

### Promote Harmonious Land Cooperation — `GXC_promote_harmonious_land_cooperation` (L3362)
The solution to the crushing poverty in the countryside is not redistribution, which only creates chaos and makes everyone equally poor. Rather, we must create local public capital for the benefit of all people. Village finances must go into building granaries, dikes, holding pools, fish ponds, and markets for the benefit of the people, and expropriation limited only to the untilled lands of absentee owners.

- `prerequisite = { focus = GXC_the_good_earth }`
- `mutually_exclusive = { focus = GXC_land_rent_caps }`
- Direct events: `GXC.earlygame.273`

### Ally with the Sugar Barons — `GXC_ally_with_the_sugar_barons` (L3418)
Feng Rui, a local sugar magnate, has drafted a plan for five new sugar districts, each equipped with three factories. Heavy regulations will squeeze out any rivals, ensuring our government and its allies will have an effective monopoly. The sugar trade is expected to be immensely profitable as we secure distributors across the entire Yangtze region including the competitive and lucrative Shanghai market.

- `prerequisite = { focus = GXC_promote_harmonious_land_cooperation }`
- Direct events: `GXC.earlygame.223`

### Intensify Wet Rice Production — `GXC_intensify_wet_rice_production` (L3445)
The College of Agriculture of National Guangxi University and Guangxi Agricultural Experimentation Station have done great work in increasing wet field rice yields. This included promotion of new seed strains imported from Guangdong and also the introduction of potatoes, a nutritious crop which can be planted during the autumn and winter while rice fields normally lay fallow.

- `prerequisite = { focus = GXC_promote_harmonious_land_cooperation }`

### Corvee Labour System — `GXC_corvee_labour_system` (L3475)
The passage of the "Regulations Regarding Compulsory Labour Service on Public Projects in Villages and Wards" shall give local governments the authority to draft people for a maximum of 20 days' labour annually. In doing so, we effectively turn villages into cooperatives, allowing them to mobilise the people for national reconstruction. Through mutual sacrifice, we build a shared future.

- `prerequisite = { focus = GXC_intensify_wet_rice_production }`

### Guangxi Infrastructure Development Scheme — `GXC_guangxi_infrastructure_devlopment_scheme` (L3500)
Perhaps the most visible sign of our commitment to Liangguang's reconstruction is our mass road and highway building projects, both Guangxi and Guangdong each are expected to exceed all other provinces except perhaps Shandong. Built primarily through corvee labour or by mobilising the unemployed, it has had the added benefit of aiding in our bandit suppression efforts, to the delight of the locals.

- `prerequisite = { focus = GXC_intensify_wet_rice_production }`

### Harness Southern Industrial Might — `GXC_harness_southern_industrial_might` (L3527)
The industrial portion of our Three Year Plan calls for the creation of a solid foundation for industrialisation by ambitious projects including the construction of 24 new factories in Guangdong as well as additional industrial infrastructure such as hydroelectric plants, iron and steel mills, and even fuel refineries, as well as training a large modern industrial workforce capable of staffing these new projects.

- `prerequisite = { focus = GXC_begin_the_yuegui_three_year_plan }`
- Direct events: `GXC.earlygame.300`

### Develop Guangdong's Rails — `GXC_develop_guangdongs_rails` (L3575)
The lack of railroads has long forced Liangguang to depend on the river for transportation. While that is unlikely to change in the near future, it is vital that we develop efficient transportation infrastructure where we can, particularly along the Guangzhou-Hankou line. Moreover, we must break ground in local highway projects, helping us clear out bandits and allow for greater economic integration.

- `prerequisite = { focus = GXC_harness_southern_industrial_might }`
- Direct events: `GXC.earlygame.302`

### Promote the Cement Industry — `GXC_promote_the_cement_industry` (L3623)
Guangdong already has a fairly established cement industry in Guangzhou, Henan, and Xicun thanks to municipal construction projects guaranteeing a stable market, so further capital investment is thankfully not needed. That said, we can place heavy de facto duties on foreign cement and requiring the use of local cement, ensuring the industry's profitability as we "cement" the Three Year Plan's legacy.

- `prerequisite = { focus = GXC_develop_guangdongs_rails }`

### Domestic Textile Industries — `GXC_domestic_textile_industries` (L3661)
Cloth and yarn represents the single highest import in Guangxi, and nationalist figures in both Guangdong and Guangxi have called for an expansion of domestic light industry to meet these needs rather than continue to rely on foreign purchases. A government sponsored Meilu Linen Goods Factory has been mired by delays. With further funding and attention, one final push will complete this project.

- `prerequisite = { focus = GXC_develop_guangdongs_rails }`
- Direct events: `GXC.earlygame.309`

### Qiongya's Green Gold — `GXC_qiongya_green_gold` (L3706)
Qiongya is an extremely resource rich island, home to reserves of iron, tungsten, copper, gold, silver, and other valuable metals on top of various cash crops. Its capture by the Kuomintang during the 1920s was an extensive boom to Sun's fledging government. We must make the most out of the island, providing extensive investment and tapping into its material wealth to fuel our growing industrial base.

- `prerequisite = { focus = GXC_develop_guangdongs_rails }`

### The Wealth of the Hinterlands — `GXC_wealth_of_the_hinterlands` (L3743)
The mountains of Guangxi and its history of poverty and banditry has long prevented the exploitation of its vast mineral reserves. But the growing needs of our war machine and the consolidation of control our Three Year Plan brings us deeper into the provincial hinterlands. We will build the necessary infrastructure and investment to open up what was once seen as an inaccessible backwater to the rest of China.

- `prerequisite = { focus = GXC_qiongya_green_gold }`

### Addressing the Urban Plight — `GXC_addressing_the_urban_plight` (L3839)
The suffering of Guangzhou's poorest have not gone unnoticed. Although genuine care and alms giving does exist, many see the city's poor as a resource to be exploited and even small acts of aid politicised. Various political actors both left and right have worked either with or to subvert the dominance of the Ten Charitable Halls but it is time now for our government to act on its own initiative.

- `prerequisite = { focus = GXC_harness_southern_industrial_might }`
- Direct events: `GXC.earlygame.250`, `GXC.earlygame.290`, `GXC.earlygame.310`

### Promote Pearl River Trade — `GXC_promote_pearl_river_trade` (L3907)
The Pearl River is the economic lifeblood of Liangguang, bringing trade up and down the river for centuries. At the end sits the Pearl River Delta, home to major export cities such as Guangzhou (Canton), Hong Kong, and Macau. The wealth this has generated has created prosperity, but an unequal one. Despite this, we must push onwards to connect our two provinces to each other and the world.

- `prerequisite = {`
- Direct events: `GXC.earlygame.240`

### Protect the Trade Balance — `GXC_protect_trade_balance` (L3961)
For too long, the Chinese people have been exploited by Western Imperialists and their Comprador lackeys. From their coastal concessions, they extract the wealth of the land, leaving us to suffer in poverty. We must reverse the trade balance and build self-sufficiency. We can start by promoting simpler dress and a more disciplined lifestyle for our people as we gear up for a long economic campaign.

- `prerequisite = { focus = GXC_promote_pearl_river_trade }`
- `mutually_exclusive = { focus = GXC_continued_external_investment }`
- Direct events: `GXC.earlygame.291`

### Mobilise the Guangzhou Syndicates — `GXC_mobilise_the_guangzhou_syndicates` (L4023)
Guangzhou is a centre of union activism in China thanks to its relatively high industrialisation, sympathetic government factions, and its history as the cradle of the Chinese Syndicalist movement. Their revolutionary, anti-concessionist fervour, if correctly mobilised and controlled, is essential to our efforts to organise the workers and check the power of the Merchant Corps' thugs.

- `prerequisite = { focus = GXC_protect_trade_balance }`
- Direct events: `GXC.earlygame.241`, `GXC.earlygame.305`

### Nationalise Foreign Assets — `GXC_nationalise_foreign_assets` (L4058)
With the world's attention shifting away from China and a growing sense of unease among investors about the future prospects of their investments, many have chosen to liquidate their investments in face of Black Monday. But they cannot as easily move physical capital, and we shall ensure that we purchase integral Guangzhou infrastructure at a fair price...with a little "help" from the government as needed.

- `prerequisite = { focus = GXC_protect_trade_balance }`
- Direct events: `GXC.earlygame.292`, `GXC.earlygame.306`

### Regional Fiscal Independence — `GXC_regional_fiscal_independence` (L4192)
While it would be impossible for us to achieve true autarky, we have come a long way in keeping our province on sound economic footing while avoiding over-dependence on outside, subversive actors. Foreign treaties and their unfair trade terms continue to be subverted by our de facto tariffs, as we dare the wretched imperialists to enforce them now. Anyone that trades with us must do it on equal terms.

- `prerequisite = { focus = GXC_mobilise_the_guangzhou_syndicates }`
- `prerequisite = { focus = GXC_nationalise_foreign_assets }`

### Seek Continued External Investment — `GXC_continued_external_investment` (L4218)
Provincialism has long been a bane of Chinese development. Despite the fact that the vast majority of experts aiding us in economic reconstruction in Liangguang are from outside the two provinces, even those from within a province are sometimes seen as foreigners. We must work to integrate the best of what Chinese and foreign ideas have to offer, propelling Liangguang to modernity.

- `prerequisite = { focus = GXC_promote_pearl_river_trade }`
- `mutually_exclusive = { focus = GXC_protect_trade_balance }`

### Facilitating Cross-Border Exports — `GXC_facilitating_exports` (L4276)
We must build and expand our profitable relationship with the concessions, particularly Hong Kong and Macau. Although the trade terms thus far have been largely unequal, we will make the most of it to ensure a more prosperous future for our people. Furthermore, we must take down trade barriers between our two provinces, further opening up the Pearl River as an economic artery to our heartland.

- `prerequisite = { focus = GXC_continued_external_investment }`
- Direct events: `GXC.earlygame.304`

### Alliance with the Merchants — `GXC_alliance_with_the_merchants` (L4311)
The Yue Merchants have banded together in their Guangzhou Chamber of Commerce, investing heavily into their militias out of fear of socialist radicals and bandit raids. But this not only destabilises our security but also cuts into their profits. The Provincial Government and the bourgeoisie must work together as partners, so that we can generate wealth that will lift all people in Liangguang.

- `prerequisite = { focus = GXC_continued_external_investment }`
- Direct events: `GXC.earlygame.242`, `GXC.earlygame.303`

### A Thriving Southeastern Entrepôt — `GXC_thriving_southeastern_entrepot` (L4406)
The central problem plaguing China is that there simply was not enough wealth for everyone. The warlords, bandits, and socialists all fought for the scraps, tearing each other and the nation apart while plunging China into a spiral of destruction and poverty. The true way out of China's malaise is and was to promote peace and build rather than destroy. Through our efforts, we have brought Liangguang together to create an island of prosperity amidst China's anarchy.

- `prerequisite = { focus = GXC_facilitating_exports }`
- `prerequisite = { focus = GXC_alliance_with_the_merchants }`

### A Model for the Nation — `GXC_a_model_for_the_nation` (L4431)
The people of China, long disappointed by the continued failures of the Beiyang central government, look far and wide in desperation for hope. In our two provinces, vastly different though they may be, we have created a new vision for the future. A model for change. A blueprint for prosperity. As we turn the page from the Three Year Plan and go forward, no matter what destiny has in store history will remember the accomplishments we have made in Liangguang.

- `prerequisite = { focus = GXC_root_out_guangxi_banditry focus = GXC_guangxi_infrastructure_devlopment_scheme }`
- `prerequisite = { focus = GXC_wealth_of_the_hinterlands }`
- `prerequisite = { focus = GXC_regional_fiscal_independence focus = GXC_thriving_southeastern_entrepot }`

### Rein in Expenditures — `GXC_rein_in_expenditures` (L5089)
In the Warlord Era troop numbers have skyrocketed to sheer insane levels. Provincial Warlords have spent considerable amounts of their budget on merely maintaining or growing their militaries. The arms race between the North and South Zhili nearly resulted in the bankrupting of the nation, and opened further concessionism. By reducing the military budget, we can allocate more to civilian affairs and local reforms.

- `prerequisite = { focus = GXC_the_second_return_to_canton }`
- Direct events: `GXC.earlygame.701`, `GXC.earlygame.702`

### Building a New Federalist Coalition — `GXC_building_a_new_federalist_coalition` (L5117)
Building a revitalised Federalist China is not a task worthy of short order. The once grand Federalist coalition of the early 1920s constituted multiple provinces, and had the intellectuals of China in its grasp. Yet it fell apart in the mid 1920s, and plummeted even further after the Zhili proved Unification by Subjugation to be the true way forward. However, not all is lost, and with Governor Chen's return, perhaps the Federalist Project shall see the light of day.

- `prerequisite = { focus = GXC_rein_in_expenditures }`

### Reviving the Guangdong Constitution — `GXC_reviving_the_guangdong_constitution` (L5147)
The Guangdong Constitution of Chen's last Governorship instituted local democracy on a level never before seen within China. With local village and district level committees, reforms were implemented to allow greater autonomy for policing, self-governance, and elections. The civil and military branches were separated, and Chen's "Bottom Up" plan crafted three branches of county government; local assemblies, local judiciaries, and local magistrates.

- `prerequisite = { focus = GXC_building_a_new_federalist_coalition }`

### Democracy From The Bottom Up — `GXC_democracy_from_the_bottom_up` (L5164)
City and village magistrates are the keystone of building the new Federalist democracy. For every district constitutes a county, and they constitute a province. The magistrate must be tasked with suppressing local evildoers, punishing gentry, enforcing compulsory education, promoting local industries, and establish local militias. As for their appointment? They must be curated by having a trusted official travel from county to county, building up a portfolio.

- `prerequisite = { focus = GXC_reviving_the_guangdong_constitution }`
- Direct events: `GXC.earlygame.706`

### Canton Shows the Way — `GXC_canton_shows_the_way` (L5183)
Governor Chen has long been out of the true seat of power of Guangdong, with the city being swept up by Chen Lianbo and the Merchant Corps since 1927. Finally returning to power proper in the province after a tenure on the backbenches, it is necessary for Chen to transfer the centre of power of the Yue Army from Haifeng unto Canton. Revitalising the city and modernising it, alongside a few backroom deals, the Yue Army shall never be ejected.

- `prerequisite = { focus = GXC_rein_in_expenditures }`
- Direct events: `GXC.earlygame.707`

### An Educational Cornucopia — `GXC_an_educational_cornucopia` (L5212)
Through the establishment of an independent executive and budgetary system, and the abolishment of the Department of Education in lieu of an independent Provincial Education Committee, it is hoped that Guangdong shall transform into a hub of intellectualism and forward thinking applications. Of course, financing such endeavours will necessitate a portion of stable revenues such as taxes on tobacco and spirits, and at minimum 20% of the provincial budget.

- `prerequisite = { focus = GXC_canton_shows_the_way }`
- `prerequisite = { focus = GXC_building_a_new_federalist_coalition }`
- Direct events: `GXC.earlygame.708`

### Intermixing of Triad and Tiandihui — `GXC_intermixing_of_triad_and_tiandihui` (L5240)
Perhaps an unknown quality of the Public Interest Party is its origins in the Hongmen Overseas Chinese Community. With individuals such as Guan Wensen and Chen Xiaoyue sent to Southeast Asia to generate support for the party, the intermixing of the traditional Fujianese Tiandihui with the Cantonese Triad has become ingratiated with the Party. Largely gaining the reputation of the "Party of Overseas Chinese", we can only hope to pull on such a moniker.

- `prerequisite = { focus = GXC_canton_shows_the_way }`
- `prerequisite = { focus = GXC_managing_guangxis_reconstruction }`

### A New Federalist Conference — `GXC_a_new_federalist_conference` (L5270)
At the height of the Federalist Movement in the early 1920s, the leading Federalist intellectuals, warlords, and other leaders gathered together in various cities to debate the merits of provincial autonomy, constitutionalism, and national reunification. Though unsuccessful at the time, we can spark renewed discussion by hosting a new conference in Guangzhou.

- `prerequisite = { focus = GXC_canton_shows_the_way }`
- `prerequisite = { focus = GXC_building_a_new_federalist_coalition }`
- `prerequisite = { focus = GXC_managing_guangxis_reconstruction }`
- Direct events: `GXC.midgame.600`

### Managing Guangxi's Reconstruction — `GXC_managing_guangxis_reconstruction` (L5310)
A travesty of the Warlord Era and of the Trouble in the Twin Provinces, Guangxi has been devastated by war and bloodshed. With the power of the Old Guangxi Clique seemingly broken for the third time, the societal structure of the province has been ruptured. However, Guangxi itself was a highly militarised province before the recent struggle, and reamins as such. With the Old Guangxi remnants folding into Chen's government, let us begin the time of healing.

- `prerequisite = { focus = GXC_rein_in_expenditures }`

### Laying Down the Law in Liangguang — `GXC_laying_down_the_law_in_liangguang` (L5347)
To reconstitute order in the chaos following the League Collapse, it is absolutely necessary to control Liangguang's policing and judiciary. Through the expansion of the number of districts and local courts, preferential utilisation of local militia rather than state troops, establishment of a modern police force and police academy alongside new prisons focused on rehabilitation, we shall revolutionise justice within China.

- `prerequisite = { focus = GXC_managing_guangxis_reconstruction }`

## Event catalogue — original descriptions, choices and effect excerpts

Includes direct focus hooks, economic mission outcomes, opening events, conference/debate, faction and enthusiasm events, and one-hop provincial follow-ups. Not all events fire in a single playthrough. Options and descriptions may be conditional.

### Zhang Junmai and the Politicised Army — `GXC.earlygame.112` (L4424)

**GXC.earlygame.112.d**
With increasing efforts to reform, restructure, and modernise the military, many of the government's initiatives have received some spotlight attention in the media. Most recently there has been the rather heavily publicised case of Zhang Junmai, and his writings on the merits and faults of both the present reform efforts for the Federalist military, and the legacy of the National Revolutionary Army of which the former aims to emulate. Starting his piece, published in the party periodical, Zhang addresses the present situation of the once famed and renowned National Revolutionary Army, considering its downfall on the conclusion of the Northern Expedition not to be due to lack of merit, or inherent weakness in its organisational structure, but with German Intervention.

Considering the circumstances, Zhang even hypothesises that without Germany's landing at Guangzhou and the utter failure of the 1st and 4th Army to alleviate its capture, perhaps the Kuomintang would've managed to unite the nation. Praising the NRA for its great successes in triumphing against the majority of the warlord forces, Zhang draws up the strengths of the NRA to be in the heavily politicised academic curriculum in Whampoa, the subsequent absolute dedication of Whampoa cadets to the party's ideology, and its immeasurable popular support and discipline. Of course, Zhang levies none of these compliments onto the Kuomintang itself.

Advocating for increased politicisation of the army, and the construction of true adherents to Democratic ideology, Zhang's periodical has met much praise in ex-Kuomintang circles, yet much debridement in the cliques of the Old Federalists. The most notable opponent of such an initiative is none other than the core of the Yue Army, Ye Ju and his associates. Stipulating that such a move could result in an army holding the Republic at gunpoint for some sort of lofty ideal, or even a similar cult to that of the Guofu based around Chen Jiongming.

- **And what next? Tutelage?** (`GXC.earlygame.112.a`)
  - `GXC_YUE_medium_effect = yes`
  - `GXC_PIP_small_effect = yes`
  - `GXC_GIM_small_effect = yes`
- **Dedication to ideology prevents the excesses of warlordism.** (`GXC.earlygame.112.b`)
  - `GXC_DSP_medium_effect = yes`
  - `UPC_add_enthusiasm_medium_effect = yes`

### The Rice Glut — `GXC.earlygame.200` (L4682)

**GXC.earlygame.200.d**
The aftershocks of Black Monday continue to reverberate across Liangguang. While the government struggled to put a lid over the initial crisis and the people managed the best they could, the disaster laid bare many of the core issues festering within our agriculture sector. Perhaps most concerning is the horrific underutilisation of provincial land and fixation on cash crop development which has compounded into Guangxi one of the most economically deprived provinces of China.

There is no place where this is more apparent than in the current rice glut plaguing the province, where in a tragically ironic turn of events some villages suffer from famine while others a glut of un-exportable rice. The certain cause of this crisis seems to be the poor quality of roads within Guangxi. For many years there existed but one motor road between Nanning to Wuming, said to lead directly to the personal residence of Lu Rongting for his own consumption.

In the post Northern Expedition environment, Guangxi authorities had worked to build 1000 miles of new highway whilst also operating several new bus lines from Guigang to Nanjing to Wuzhou. These subsequent road building initiatives had great promise but most have been mismanaged, unfunded, or generally inconsistent in implementation. Even now, many of our districts and villages remain disconnected by road, still relying upon an inefficient yet intricate system of inter-village ox, horse and handcart paths to help peasants move their grain from motor roads to distant markets.

All of this has compounded into the sluggish transport of vitally needed grains from the fields to the tables. [ROOT.GetLeader] and others within the government promise this year will be the last agricultural crisis the people will ever see, swearing they will ensure the completion of the long-promised highway constructions programs and moreover that this is but the first step in a permanent solution to the rural plight.

- **We must grease the wheels of progress!** (`GXC.earlygame.200.a`)
  - `add_political_power = -30`
  - `GXC_NGX_medium_effect = yes`
  - `GXC_GFA_medium_effect = yes`
  - `GXC_SAF_large_effect = yes`
  - `GXC_SAF_medium_effect = yes`
  - `GXC_CMC_medium_effect = yes`
- **Change is coming, but we must conserve our political capital.** (`GXC.earlygame.200.b`)
  - `add_political_power = 15`
  - `GXC_WHC_large_effect = yes`
  - `GXC_PIP_small_effect = yes`
  - `GXC_DSP_small_effect = yes`
  - `GXC_GIM_medium_effect = yes`
  - `GXC_YGF_medium_effect = yes`
  - `GXC_CMC_medium_effect = yes`

### The Strife of Guangzhou — `GXC.earlygame.201` (L4771)

**GXC.earlygame.201.d**
The crippling effects brought on by the tragedy of "Black Monday" have finally materialised. With our once meagre developing economy having been shattered by the collapse of the Berlin Stock Market, [ROOT.GetLeader]'s government is left to pick up the pieces. The devastation continues: factories and shops close, workers continue to be discarded to the streets, basic necessities remain out of reach of many. The arteries pumping blood into our economic capital of Guangzhou falter, and the heart bleeds. The ever present economic inequality has only worsened since the crash.

It was not always like this. The Cantonese system, which forced foreigners to trade exclusively through the Pearl River Delta, made the region fabulously wealthy. But the traumatic forcible opening of Chinese markets by foreign imperialism, declining central government authority and the aftershocks of the Xinhai revolution shattered the old status quo.

The power jockeying by various factions within Liangguang over the years has only added to the uncertainty by siphoning funding, manpower, and government attention to support the revolving doors of governments built atop it. The National Protection Alliance, the Kuomintang, the Federalists, the Merchant Corps, and even the Old Guangxi Clique have at various points made Guangdong their home base. All exploiting the local economy to finance their military campaigns, Canton finds its light snuffed out.

Reports are rising of urban tensions, with class strife between merchants and proletariat as well as nationalist conflict tearing at the very foundation of Canton's identity. However not all is lost, leading bureaucrats have strived to resolve these pressing issues through the implementation of a revolutionary "Yue-Gui" plan, an ambitious three year plan aimed at revitalising failed industries and finding a lasting solution to our economic troubles. But as they begin to roll out the Yue-Gui plan, many wonder what shape it will take.

- **A careful partnership with industry leaders, financiers, and traders.** (`GXC.earlygame.201.a`)
  - `add_stability = 0.05`
  - `GXC_RCF_medium_effect = yes`
  - `GXC_WHC_medium_effect = yes`
  - `GXC_CMC_medium_effect = yes`
  - `GXC_GIM_medium_effect = yes`
  - `GXC_CMC_large_effect = yes`
- **A nationalist programme aimed at lessening Liangguang's dependence on outsiders.** (`GXC.earlygame.201.b`)
  - `add_war_support = 0.05`
  - `GXC_NGD_medium_effect = yes`
  - `GXC_PPP_medium_effect = yes`
  - `GXC_PIP_medium_effect = yes`
  - `GXC_YUE_medium_effect = yes`
  - `GXC_YGF_large_effect = yes`

### Youth Education Programme — `GXC.earlygame.202` (L4851)

**GXC.earlygame.202.d**
Despite Liangguang's comparatively modern appearance and influx of wealth, education of the populace has remained a difficult mountain to climb. Despite the formation of modern educational methods within newly funded schools, these efforts remained largely directed towards urban areas and the metropolitan population. To truly bring Liangguang into the 20th century, we must strive to not only enlighten those within our cities, but simultaneously those within the rural areas - particularly in Guangxi. However, both funding and teachers are in drastic short supply and yet illiteracy seems likely to persist another generation.

To remedy this, some radical if unfailingly down-to-earth leaders in Guangxi have advocated for a completely new multi-stage approach, away from the traditional approaches of the intelligentsia. Firstly each village and ward will be required to turn one of their local temples into a primary school, or otherwise build a new one with community contribution. This will broadly expand education opportunities to the masses, as every settlement will have the capacity to teach their young. Secondly a new secondary school system will be established to offer a parallel academic curriculum to that of traditional secondary schooling. Instead of academic subjects aimed at preparing students for elitist universities, this new system will provide a more practical set of courses and subjects. Three year courses covering the sciences, including social sciences alongside natural sciences. This would simplify the mostly literature biased subject matter of current secondary schools and produce generations of future workers capable of progressing in the world.

Whilst there are pragmatic voices within our government that raise valid issues such as the lack of teaching staff, or overriding the nurturing of future intellectuals, other officials are aware of the dire situation in the provinces, and see that decisive action is needed.

- **Implement such a grand initiative!** (`GXC.earlygame.202.a`)
  - `GXC_PPP_medium_effect = yes`
  - `GXC_RCF_medium_effect = yes`
  - `GXC_DSP_medium_effect = yes`
  - `GXC_PIP_medium_effect = yes`
  - `GXC_YGF_small_effect = yes`
  - `GXC_DSP_medium_effect = yes`
  - `GXC_PIP_medium_effect = yes`
- **Alas, we cannot spare the resources.** (`GXC.earlygame.202.b`)
  - `GXC_NGX_medium_effect = yes`
  - `GXC_NGD_medium_effect = yes`
  - `GXC_GIM_medium_effect = yes`
  - `GXC_YUE_medium_effect = yes`
  - `GXC_SAF_medium_effect = yes`
  - `GXC_CMC_medium_effect = yes`

### The Tax Incentive — `GXC.earlygame.203` (L4932)

**GXC.earlygame.203.d**
For as long as one can remember, Liangguang has lamented the various extortionate taxes burdened on to its citizens. With lack of stability and central control, many local warlords or bandits have applied overlapping fees that bleed the peasants and elites alike of their wealth. Naturally, the provincial government (much less the central government) sees close to none of this currency flowing into their treasury, with most of these levies ending up in the pockets of local despots and their thugs.

The provincial government is not free from blame however, as they too have fallen to various exorbitant methods to extract revenue from the population. These include the euphemistically named "Defence Fund" tax (levied on gambling) which contributes to 20% of tax revenue and the "Consolidated Tax" which introduced excise duties on rolled tobacco, flour, cotton yarn, matches and cement which makes up 33% of tax revenue and 30% of total provincial revenue. There is also the "Opium-Suppression Tax" producing 28% of all taxes and 25% of total provincial revenue, alongside various other minor taxes on salt, wine, stamps and additional customs duties.

The implementation of all of these assorted taxes and duties has led to a bureaucratic nightmare, and general inefficiencies in our markets. Two options have presented themselves to our revitalised government. One camp presents the ability to utilise the rather... creative methods currently in place to extract revenue further, of course streamlining wherever they can and stamping out the local warlord taxes to reduce the strain on the government. The other option is to instead utilise a more pragmatic approach, exorcising all unnecessary taxes, combining what remains, eradicating the warlord taxes and ensuring the process is swift like water. While neither disagree on streamlining the bureaucratic elements, the final choice remains with [ROOT.GetLeader] on his idea of a better Liangguang.

- **If you can't beat them...** (`GXC.earlygame.203.a`)
  - `add_political_power = 25`
  - `add_stability = -0.03`
  - `GXC_NGX_medium_effect = yes`
  - `GXC_PPP_medium_effect = yes`
  - `GXC_GIM_medium_effect = yes`
  - `GXC_CMC_small_effect = yes`
  - `GXC_SAF_small_effect = yes`
  - `GXC_CMC_medium_effect = yes`
  - `GXC_SAF_medium_effect = yes`
- **We must ease the burden.** (`GXC.earlygame.203.b`)
  - `add_political_power = 10`
  - `add_war_support = -0.02`
  - `GXC_EDC_medium_effect = yes`
  - `GXC_RCF_medium_effect = yes`
  - `GXC_DSP_medium_effect = yes`
  - `GXC_PIP_medium_effect = yes`
  - `GXC_YGF_large_effect = yes`

### Guangxi's Crossroads — `GXC.earlygame.220` (L5018)

**GXC.earlygame.220.d**
Straddled between Yunnan and Guangdong province, Guangxi province has a history stretching back as far as Chinese history. Sometimes called the Mountain Kingdom (shan-guo), mountainous ranges sprawl throughout the entirety of the province. Because of this, the province is home to many unique subcultures isolated by their unforgiving surroundings. Sporting only a few rich agricultural areas such as Yulin, Guangxi is one of China's poorest provinces, with the only consolation being its natural beauty. Indeed, Guangxi's beautiful landscape attracted many writers and artists, garnering a reputation for unorthodoxy.

Coalescence of mountain poverty, apathy from Beijing, and a tradition of liberty with a heterodox messianic ideology created the spark for a conflict deadlier than the Weltkrieg, the Taiping Rebellion. Guangxi was the first of many provinces to be swept up by revolutionary fervour of the Heavenly King. Though Hong's crusade ended in disaster, Guangxi remained much the same: a province strife with poverty and riddled with banditry. Some of these bandits and former Taiping fighters crossed the border into French Vietnam, creating headaches for Paris for the latter half of the 19th century.

The opening of the west river jolted the province from its isolation into a new world of republicanism and militarism. Today, Guangxi's navigation and commerce is heavily dependent on rivers due to a lack of railroads, with 95.5% of the province's exports flowing downstream to Hong Kong and Canton. The economic woes of the province have not gone unnoticed, with one of the goals of the three-year plan being ending Guangxi's poverty. However, there are disagreements on why poverty exists in Guangxi. The prevailing theory among intellectuals is that deep-seated economic inequality is the cause, however many commercial leaders have argued that the true cause of the poverty is the province's failure to utilise available arable land and its vast mineral riches.

- **A fascinating question of the day.** (`GXC.earlygame.220.a`)

### Roading Building Competitions — `GXC.earlygame.221` (L5032)

**GXC.earlygame.221.d**
With the Guangxi reconstruction project in full swing, we are already experiencing its boon. The most successful part of the project is the infrastructure initiative, which has seen so many roads built in Guangxi that it is now third only to Guangdong and Shandong in terms of numbers of roads. One downside though is that most of the construction benefited military needs of the government instead of the economy. In conjunction with the Guangxi infrastructure project, the Guangdong government has built the first major highway network system in Guangdong. These roads have helped greatly with our efforts in curtailing banditry throughout the two guangs, to the delight of the locals.

The government has also taken to organising road-building competitions. In the Yongning Experimental Subdistrict (Yongning Shi Yan Chu), various village militia units compete with each other on road building projects. The results have borne great fruit for our efforts in transportation modernisation. Now, the people of Guangxi can avoid having to use slow boats on rivers to travel into the interior. Guangxi rivers are notoriously unreliable, dropping around 50 to 60 feet in the west during the winter, only to rapidly grow to great heights in mid March and peak by June.

Despite all this progress, the people have seen little change to their financial circumstances. Corvee labour and unemployed men provided much of the working force for the Guangxi reconstruction project, and many suffered from abuse. New surveys indicate that desperate poverty and backwardness is still rampant, and although the Guangxi government is aware, only time will tell if they intend to remedy the situation with drastic measures.

- **We will improve conditions for those poor workers!** (`GXC.earlygame.221.a`)
  - `add_political_power = -30`
  - `add_war_support = 0.03`
  - `GXC_PPP_medium_effect = yes`
  - `GXC_EDC_small_effect = yes`
  - `GXC_DSP_medium_effect = yes`
  - `GXC_PIP_small_effect = yes`
  - `UPC_add_enthusiasm_small_effect = yes`
  - `GXC_DSP_medium_effect = yes`
  - `GXC_YGF_medium_effect = yes`
- **Those men should be thankful to receive any work at all!** (`GXC.earlygame.221.b`)
  - `add_political_power = 10`
  - `GXC_NGX_medium_effect = yes`
  - `GXC_WHC_small_effect = yes`
  - `GXC_CMC_large_effect = yes`
  - `UPC_sub_enthusiasm_medium_effect = yes`
  - `GXC_CMC_medium_effect = yes`
  - `GXC_SAF_medium_effect = yes`

### Granary System — `GXC.earlygame.222` (L5119)

**GXC.earlygame.222.d**
The current Guangxi credit system, much like the province's terrain, is coarse, rough, and irritating. Guangxi farmers have to compete with the economic power of grain wholesalers, giving them little control over market price. Wholesalers could buy at harvest, wait until spring and sell for double the price. Typically, there are three types of credit arrangements. The first one is the borrowing of cash. However, cash loans are exceedingly rare. Another credit arrangement was the selling of agricultural futures. However, the most common type of credit arrangement was the borrowing of grains, typically seed grain. Regardless, the general consensus among farmers is that the interest rates are too high - some 20-50% per year. Six year loans charge a full year's interest at 30%.

In an attempt to control supply, the local government had tried to set up a granary system that bought grain during times of glut and sold during times of scarcity. In today's Guangxi, this system is archaic and poorly run. Provincial regulations stipulated that if a person wished to sell land, they first had to try to sell it to the village government. Granaries were supposed to be built near road systems, but encountered three major stumbling blocks.

Firstly, the government lacks the funds to support such a system, as much of the allocated funds are redirected towards military spending. Secondly, the system lacks trained personnel to maintain the system, in part due to the low funding. Thirdly, the system is not properly understood by the general population of Guangxi, so they do not partake in the system. Perhaps in the future Guangxi will have a fair system of grain production, but today it remains only a far flung hope of the idealistic.

- **We will begin improvements on the Granary System immediately.** (`GXC.earlygame.222.a`)
  - `add_political_power = -30`
  - `add_stability = 0.03`
  - `GXC_EDC_medium_effect = yes`
  - `GXC_GFA_medium_effect = yes`
  - `GXC_GIM_large_effect = yes`
  - `GXC_DSP_small_effect = yes`
  - `GXC_PIP_small_effect = yes`
  - `GXC_PSC_small_effect = yes`
  - `GXC_YGF_medium_effect = yes`
- **The system is ancient, we should allocate resources to better projects.** (`GXC.earlygame.222.b`)
  - `add_political_power = 10`
  - `GXC_NGX_medium_effect = yes`
  - `GXC_PPP_medium_effect = yes`
  - `GXC_CMC_medium_effect = yes`
  - `GXC_YUE_medium_effect = yes`
  - `GXC_CMC_medium_effect = yes`
  - `GXC_SAF_medium_effect = yes`

### Sugar Industry Schemes — `GXC.earlygame.223` (L5204)

**GXC.earlygame.223.d**
Black Monday has hit our economy hard, but it also has opened up many opportunities for us to capitalise on. [GXC.GetLeader] hatched a plan to buy necessary equipment at reduced prices, from the Honolulu Iron Works in the USA and the Skoda Works Company in Austria-Hungary. However, there are even greater schemes to be hatched. Several cunning ministers have approached [GXC.GetLeader] with an even more devious plan to buy and sell tons of sugar for a huge profit. They suggest that this be done before the refineries from the three-year plan are finished with construction.

They propose that we buy copious amounts of sugar in Hong Kong and then load it up on Huo Zhiting's Liangguang Heyi Company anti-opium smuggling vessels to bypass customs, and then sell at an inflated price in Guangdong. This will be followed by an increase in duties on imported sugar to encourage local growth with loans to protect the domestic market, in conjunction with an ironic crackdown on smuggling. This would greatly increase our coffers, but will [GXC.GetLeader] stoop down to this level of financial banditry?

- **Is the sky blue?** (`GXC.earlygame.223.a`)
  - `add_political_power = 25`
  - `GXC_NGD_medium_effect = yes`
  - `GXC_CMC_medium_effect = yes`
  - `GXC_GIM_medium_effect = yes`
  - `UPC_sub_enthusiasm_small_effect = yes`
  - `GXC_CMC_medium_effect = yes`
  - `GXC_PSC_medium_effect = yes`
- **Even I have my limits...** (`GXC.earlygame.223.b`)
  - `add_political_power = 10`
  - `GXC_EDC_small_effect = yes`
  - `GXC_PPP_small_effect = yes`
  - `GXC_DSP_small_effect = yes`
  - `GXC_PIP_small_effect = yes`
  - `UPC_add_enthusiasm_medium_effect = yes`
  - `GXC_YGF_large_effect = yes`

### Dealing with the King of Peasants — `GXC.earlygame.224` (L5280)

**GXC.earlygame.224.d.1**
In the ever budding revolutionary battlefield of China, insurgencies, bandits, revolutionary movements, they all ebb and flow as the times flow ever onwards. Similarly, the glorious revolutionary struggle waged by Song Qingling, Deng Yanda and the rest of the MinGan Insurgency was not the sole source of discontent against despondent warlord rule, for there were parallel hubs of radical peasant agitation throughout China.

After the tragic catastrophe that was the 1932 Shanghai Uprising, the burgeoning Chinese Socialist movement was critically wounded, limping towards retreat and seclusion, in an effort to regain strength and numbers. The most well renowned of these reclusive hubs — perhaps in part due to the LKMT connection within Paris and London — was the MinGan Insurgency, boasting the aforementioned dual Provisional Action Committee members, alongside famed servicemen like Li Jishen.

Having been a Kuomintang movement through and through, their connection and influence within their home province of Guangdong was comparatively paltry, as all of their potential supporters are consistently challenged by the militant agrarian Peng Pai, who largely cut off all contact with MinGan and its affiliated cells in order to focus entirely on cultivating and developing his own revolutionary movement, the Guangdong Farmers' Association, with its hubs in the Southwest.

With his new grasp on power, [ROOT.GetLeader] has embarked on a mission to reconnect the two revolutionary movements, KMT and GFA, in order to yield a mutually beneficial agreement of unity and support. With [ROOT.GetLeader]'s deputies having successfully managed to arrange a stream of communication with the dubiously named "King of the Peasants", he can only hope that his solicitation of support will bear fruit.

**GXC.earlygame.224.d.2**
In the ever budding revolutionary battlefield of China, insurgencies, bandits, revolutionary movements, they all ebb and flow as the times flow ever onwards. Similarly, the futile revolutionary struggle waged by Song Qingling, Deng Yanda and the rest of the MinGan Insurgency was not the sole source of discontent against the perceived injustices of present China, for there were parallel hubs of radical peasant agitation throughout the nation.

After the catastrophe that was the 1932 Shanghai Uprising, the burgeoning Chinese Socialist movement was critically wounded, limping towards retreat and seclusion, in an effort to regain strength and numbers. The most well renowned of these reclusive hubs — perhaps in part due to the LKMT connection within Paris and London — was the MinGan Insurgency, boasting the aforementioned dual PAC members, alongside famed servicemen like Li Jishen.

Having been a Kuomintang movement through and through, their connection and influence within their home province of Guangdong was comparatively paltry, as all of their potential supporters are consistently challenged by the militant agrarian Peng Pai, who largely cut off all contact with MinGan and its affiliated cells in order to focus entirely on cultivating and developing his own revolutionary movement, the Guangdong Farmers' Association, with its hubs in the Southwest.

In the eyes of the government, the difference between Peng Pai and MinGan is practically negligible, both carry the same qualities of a violent, cultish, mass movement that pose a considerable threat to our primarily gentry powerbase. Yet, the plight of the rural peasant is important to numerous Chinese intellectuals who call for moderate rural reform. However China is a nation in which moderatism cowers in the wake of radicalism, and on both sides of the issue, Landlord and Peasant, the moderates capable of compromise are not as numerous as the intellectuals like to believe.

- **We can come to an arrangement.** (`GXC.earlygame.224.a`)
  - `add_political_power = 25`
  - `GXC_GFA_large_effect = yes`
  - `GXC_PPP_medium_effect = yes`
  - `GXC_GPA_medium_effect = yes`
  - `add_popularity = { ideology = radical_socialist popularity = 0.07 }`
  - `GXC_DSP_medium_effect = yes`
  - `UPC_ext_enthusiasm_medium_effect = yes`
  - `add_popularity = { ideology = radical_socialist popularity = 0.07 }`
  - `add_stability = -0.03`
- **There can be no lasting peace.** (`GXC.earlygame.224.b`)
  - `add_political_power = 10`
  - `GXC_WHC_medium_effect = yes`
  - `GXC_NGD_medium_effect = yes`
  - `GXC_SAF_medium_effect = yes`
  - `GXC_YUE_medium_effect = yes`
  - `GXC_CMC_medium_effect = yes`
  - `GXC_SAF_small_effect = yes`
  - `GXC_YGF_small_effect = yes`

### Trade Fair in Liuzhou — `GXC.earlygame.240` (L5375)

**GXC.earlygame.240.d**
When China came into increasing contact with the west, the Imperial Government in Beijing saw fit to enact a policy known as the Canton System for the purposes of controlling trade with the west. This occurred by funnelling all trade to the city of Guangzhou, leaving all trade in the city being controlled by Chinese merchants. These merchants became known as Hangs (Hongs), operating their trading enterprises from a neighbourhood outside Guangzhou known as the Thirteen Factories. During the reign of Qianlong, the Hangs were sanctioned as a monopoly known as the Gongxing (Cohong), after which the Guangdong Customs Supervisor (Hu Bu/Hoppo) and Viceroy of the Two Guangs supervised foreign trade under the Gongxing.

The Canton System was abolished upon the signing of the Treaty of Nanjing, which would see China open up trade with the west. Although this marked the end of the Cantonese System officially, Guangzhou remained as an important trading port. The city has retained economic relevance all the way through the latter half of the 19th century, and even past the Xinhai Revolution. In 1929, the Guangxi government opened a trade fair in Liuzhou, a city bordering the Pearl River. A Bureau of Exports was also established with 500,000 Yuan, balancing exports and imports. With the Three Year Plan in full swing, many have begun to debate the trade policies which would be best for the two provinces. Some say that the province should focus on exports, which would continue Guangzhou's trade dominance in the region. Others have theorised a new more autarkic future for the province's future in order to prevent western imperialists from leaching from our natural wealth.

- **The future of Canton hangs in the balance.** (`GXC.earlygame.240.a`)

### Unions Mobilise — `GXC.earlygame.241` (L5389)

**GXC.earlygame.241.d**
Although organising Guangzhou's workers has been greatly effective at countering the Merchant Corps and their cabal of greedy fools, the syndicates have acted as a double edged sword. In order to meet the goals of the Three Year Plan, the government has begun coal rationing so that essential projects can receive necessary resources. This has not gone unnoticed by the workers, who see the government as neglecting the people of Liangguang. The Syndicates of Guangzhou have been particularly aggravated, orchestrating a large protest against the government of [GXC.GetLeader].

Although unlikely to do any major damage to the city, the protestors have been a nuisance to our state owned businesses, preventing the flow of commerce. The military has drawn up plans to squash the protest through force, presenting their solution to [GXC.GetLeader]. While this would end the protest quickly, it would also hurt relations with the workers and lower our legitimacy to the common people. Some government officials have advised [GXC.GetLeader] to simply allow the protest to run its course. This solution would help with the government's efforts in increasing popular support, but our businesses would suffer for a longer period of time. The government awaits [GXC.GetLeader]'s decision.

- **Commander, I don't want these stunted protestors in my sight again!** (`GXC.earlygame.241.a`)
  - `add_stability = -0.05`
  - `GXC_NGD_medium_effect = yes`
  - `GXC_NGX_medium_effect = yes`
  - `GXC_SAF_small_effect = yes`
  - `GXC_YUE_medium_effect = yes`
  - `GXC_CMC_small_effect = yes`
  - `UPC_sub_enthusiasm_large_effect = yes`
  - `GXC_SAF_large_effect = yes`
  - `GXC_CMC_large_effect = yes`
- **Leave them be, they'll get tired eventually...** (`GXC.earlygame.241.b`)
  - `add_popularity = { ideology = syndicalist popularity = 0.07 }`
  - `GXC_EDC_small_effect = yes`
  - `add_popularity = { ideology = syndicalist popularity = 0.07 }`
  - `GXC_DSP_medium_effect = yes`
  - `UPC_add_enthusiasm_small_effect = yes`
  - `add_popularity = { ideology = syndicalist popularity = 0.07 }`
  - `GXC_DSP_medium_effect = yes`

### Merchant Affairs — `GXC.earlygame.242` (L5448)

**GXC.earlygame.242.d**
The streets of Guangzhou bustle with life. Everyday, foreign traders enter the city, bringing more wealth to our streets. Clearly the government's efforts at developing a reformed Cantonese System have already borne fruit. However, there is a cost to this flow of wealth. Business is mostly conducted by the Merchant Corps, who have begun to resemble the Gongxing monopoly of the Imperial era. What's more, [GXC.GetLeader]'s alliance with Chen Lianbo has emboldened the Merchant Corps. Many rich merchants have begun their own turf wars on the streets vying for dominance with their rivals. Caught in the crossfire are smaller merchants and the common people. Powerful merchants have raised prices of essential goods to extortionist levels, much to the chagrin of the poor.

Worse yet, some corrupt businessmen have even begun to push around smaller government officials. This has pushed the Guangdong Assembly to call Chen Lianbo, leader of the Merchant Corps, to answer for the various abuses committed under his watch. Chen has apologised for allowing the merchant guilds to grow out of control, but has only made vague promises to keep turf wars to a minimum and end the bullying of smaller government officials. Many have called upon [GXC.GetLeader] to punish the Merchant Corps for their insolence to make sure this doesn't happen again. Others push [GXC.GetLeader] to let Chen Lianbo leave with nothing more than a slap on the wrist, so that the Merchant Corps and the Liangguang government can continue their close cooperation which has already brought much wealth into the two Guangs. After great deliberation, [GXC.GetLeader] makes up his mind.

- **Chen Lianbo may be a greedy merchant, but he's our greedy merchant!** (`GXC.earlygame.242.a`)
  - `add_political_power = -35`
  - `GXC_NGD_large_effect = yes`
  - `GXC_CMC_large_effect = yes`
  - `UPC_sub_enthusiasm_large_effect = yes`
  - `GXC_CMC_large_effect = yes`
- **The Merchant Corps must be curtailed immediately!** (`GXC.earlygame.242.b`)
  - `remove_ideas = GXC_merchant_alliance`
  - `GXC_WHC_medium_effect = yes`
  - `GXC_RCF_medium_effect = yes`
  - `GXC_PPP_medium_effect = yes`
  - `GXC_DSP_large_effect = yes`
  - `GXC_GIM_large_effect = yes`
  - `GXC_SAF_medium_effect = yes`
  - `GXC_YGF_medium_effect = yes`
  - `GXC_PSC_medium_effect = yes`

### Hall of Benevolence — `GXC.earlygame.250` (L5533)

**GXC.earlygame.250.d**
"First, make sure that the folks have food to eat; second, make sure that they have enough to eat; and third, make sure that they eat well" - Chen Jitang on good governance.

Pioneering our reform efforts on assisting our populace in these dire times, the Guangdong government has set forth on absorbing the various local private charities operating within Guangdong into the provincial government's structure, feeling that they were too independent in operation and insufficient in application to effectively aid the populace. In tandem with these moves, he has also administered the preparation of a "social welfare bureau", aimed at providing welfare, alongside cultural and moral education reinforcement to the populace.

Within this crusade to return responsibility to the citizenry, the governor has also developed a Three-Year Plan of "Rectification" and "Reconstruction" in which his provincial government cooperates with various organisations - such as the Guangzhou Municipal Relief Institute - to help the poor, old and infirm, implement military training, and mandatory moral training to all. The governor has even gone as far as to implement three free provincial government clinics, aimed at shopkeepers, peddlers, boat people, alongside six additional hospitals, and has begun assisting unemployed emigrants. More controversially, the governor has implemented a "Honour Confucius, Study the Classics" social instruction campaign, intended to ensure an orderly and well functioning society of morality.

Some within the party fear that by making such moves, no matter how benevolent, the governor is circumventing the National Government itself. Some even claim this is all a blatant power play to cement Chen Jitang's role within the daily life of those in Guangdong. However, a lot of his initiatives have done true good for the populace, and there is growing support within the party to champion such resourcefulness, for the greater good of the people.

- **This is overstepping the boundary, no?** (`GXC.earlygame.250.a`)
  - `GXC_EDC_small_effect = yes`
  - `GXC_WHC_small_effect = yes`
  - `GXC_RCF_small_effect = yes`
- **Support such initiative!** (`GXC.earlygame.250.b`)
  - `GXC_NGD_medium_effect = yes`
  - `GXC_NGX_medium_effect = yes`

### National Sun Yat-sen University — `GXC.earlygame.251` (L5562)

**GXC.earlygame.251.d.1**
$GXC.earlygame.251.intro$

The university's revival has received broad support from the party, many of who had played crucial roles in its original incarnation. Zou Lu for example was the original principal, while Hu Hanmin (the General Councillor) was entrusted by Sun to read out the university motto and conduct the opening ceremony. Discussions about its future leadership however remains open.

Zou Lu would represent a return of the university to its original leadership, a staunch ally of Hu Hanmin within the Western Hills clique and senior member of the Kuomintang. On the other hand, Zhu Jiahua has been put forward by more conservative factions as a continuation of the university's existing faculty leadership, a geologist of great repute, relatively neutral Republican political opinions except for his noted Germanophilia. Lastly, Wang Kunlun has been put forward by those who suggest the university needs a new direction. A longtime friend of Sun Fo with extensive academic prowess, he would likewise be a fitting principal though many question his ideological loyalties.

However it may be, [Root.GetLeader] fully understands the great weight on such a decision, for he is not just deciding the future of Chinese students, but also that of the political machinations behind the scenes.

**GXC.earlygame.251.d.2**
$GXC.earlygame.251.intro$

Education for the masses is seen as an integral part of the Kuomintang platform, though as the party weighs the University's future leadership internal politics has quickly seeped into the equation. Noted educator Xu Chongqing, has served in various education positions throughout his lengthy career, his prospects buoyed by his close ties to Tan Pingshan and the Provisional Action Committee. Meanwhile French-educated and famed administrator, Zhang Yun has received support from the local branches of the Reorganisation Comrades Association, offering a stable and careful hand on the wheel. Finally is noted scholar, poet, and Reconstruction Faction member Wang Kunlun; longtime friend of Sun Fo, and with extensive academic prowess, he would make a fitting principal for the institution - albeit some question his ideological commitment.

However it may be, [Root.GetLeader] fully understands the great weight on such a decision, for he is not just deciding the future of Chinese students, but also that of the political machinations behind the scenes.

- **Xu Chongqing.** (`GXC.earlygame.251.a`)
  - `GXC_GPA_large_effect = yes`
- **Zhang Yun.** (`GXC.earlygame.251.b`)
  - `GXC_PPP_large_effect = yes`
- **Wang Kunlun.** (`GXC.earlygame.251.c`)
  - `GXC_RCF_large_effect = yes`
- **Zou Lu.** (`GXC.earlygame.251.e`)
  - `GXC_EDC_medium_effect = yes`
  - `GXC_WHC_medium_effect = yes`
- **Zhu Jiahua.** (`GXC.earlygame.251.f`)
  - `GXC_NGD_medium_effect = yes`
  - `GXC_NGX_medium_effect = yes`

### Guangdong Cooperatives — `GXC.earlygame.270` (L5635)

**GXC.earlygame.270.d.1**
Across the international world, various nations have implemented so-called "Cooperative Programs", as an alternative method of managing the economy. In such programs, individuals in a community collaborate and associate voluntarily to meet their common economic, social and cultural needs through a democratically-controlled enterprise. At its most revolutionary state, this can be in the ideology of Syndicalism, and is instrumental in nations like France and Britain.

However, one should note that in the case of Western European coops, they claim and adhere to a policy of self-serving whilst being self-reliant. This is in opposition to the proposed Chinese concept of a cooperative, in which they must serve the broad national interests first, before local ones, as espoused by Dr. Sun Yat-sen.

With the Chinese peasantry deemed incapable of producing spontaneous, natural cooperatives by the government, an official programme of implementation has been drafted by [ROOT.GetLeader]'s government. With the main aim being the dismantling of the power of the "local bullies and evil gentry", Guangdong governor Chen Jitang, being one of the programme's greatest proponents, has put his full political weight behind a radical implementation of cooperatives, being used to educate locals, and provide their emancipation.

As espoused by Chen, "Cooperativism is a form of socialism but one which employs healthy methods to improve society and peaceful means to eliminate all the faults of capitalism". However the holdouts in the New Guangxi clique push back against any considerations of a complete upending of the social order, calling for a moderated plan focused on cultivating more pragmatic cooperatives, such as transport.

**GXC.earlygame.270.d.2**
Across the international world, various nations have implemented so-called "Cooperative Programs", as an alternative method of managing the economy. In such programs, individuals in a community collaborate and associate voluntarily to meet their common economic, social and cultural needs through a democratically-controlled enterprise. At its most revolutionary state, this can be seen in the ideology of Syndicalism, and is instrumental in nations like France and Britain.

However, one should note that in the case of Western European coops, they claim and adhere to a policy of self-serving whilst being self-reliant. This is in opposition to the proposed Chinese concept of a cooperative, in which they must serve the broad national interests first, before local ones, as espoused by Dr. Sun Yat-sen.

With the Chinese peasantry deemed incapable of producing spontaneous, natural cooperatives by the government, an official programme of implementation has been drafted by [ROOT.GetLeader]'s government. With the main aim being the dismantling of the power of the "local bullies and evil gentry", Guangdong governor Chen Mingshu, being one of the programme's greatest proponents, has put his full political weight behind a radical implementation of cooperatives, being used to educate locals, and provide their emancipation.

As espoused by Chen, "Cooperativism is a form of socialism but one which employs healthy methods to improve society and peaceful means to eliminate all the faults of capitalism". However the holdouts in the New Guangxi clique push back against any considerations of a complete upending of the social order, calling for a moderated plan focused on cultivating more pragmatic cooperatives, such as transport.

- **Perhaps the measured approach is best.** (`GXC.earlygame.270.a`)
  - `GXC_WHC_medium_effect = yes`
  - `GXC_RCF_small_effect = yes`
  - `GXC_NGX_small_effect = yes`
  - `GXC_RCF_medium_effect = yes`
  - `GXC_NGX_medium_effect = yes`
  - `country_event = { id = GXC.earlygame.271 days = 60 }`
- **Break the power of the Gentry!** (`GXC.earlygame.270.b`)
  - `GXC_NGD_large_effect = yes`
  - `GXC_GFA_medium_effect = yes`
  - `GXC_GPA_small_effect = yes`
  - `GXC_PPP_small_effect = yes`
  - `country_event = { id = GXC.earlygame.272 days = 60 }`

### Transport Cooperatives — `GXC.earlygame.271` (L5691)

**GXC.earlygame.271.d**
No matter what implementation, the concept of coops has been espoused by Dr. Sun and other Kuomintang theorists as being much needed assistance in fulfilling the 6 local government objectives of the Tutelage phase of the National Revolution, for the steady implementation of a cooperative programme is but the first step to fostering a national consciousness capable enough to participate in elections.

With the ultimate decision to pursue a more moderate course in our creation of a native Chinese cooperative programme, the government has followed the system of steps as called for by proponents within the New Guangxi Clique. With such action, there has been a rather unequal distribution of funds towards transport cooperatives, due to their capacity to allow for broader integration of railroads across provinces, ultimately considered a priority for the military.

This is not without backlash, as the peasantry throughout the provinces clamber and call for a focus on credit, consumer and production coops to satisfy their own needs, as opposed to those of the soldiery, with certain masses of peasantry deeming this tyranny and resisting government efforts to establish more cooperatives.

- **The peasants don't know what's good for the nation.** (`GXC.earlygame.271.a`)
  - `GXC_NGX_large_effect = yes`
- **Transport can wait, the alms of the people come first.** (`GXC.earlygame.271.b`)
  - `GXC_EDC_large_effect = yes`
  - `GXC_GFA_small_effect = yes`
  - `GXC_GPA_medium_effect = yes`
  - `GXC_PPP_small_effect = yes`

### Cooperatives and Communism — `GXC.earlygame.272` (L5728)

**GXC.earlygame.272.d**
A crisis has hit the streets of Liangguang, with riots unheard of. Appearing on the walls of all major cities are slogans announcing that "Cooperativism is nothing but Communism", that "Cooperatives are simply old Peasant associations", and that "Cooperative activists are really Communists!", with such dastardly claims mobilising the populace against what is ultimately, a nonexistent boogeyman.

Whilst the government cannot ascertain as to who the perpetrators are, although many point fingers at various local capitalist powers within Guangdong, the actual implementation of the "radical" cooperative programme is not as it seemed. Prioritising stability as much as possible, it ultimately aimed for a smooth transition of power from the "local bullies and evil gentry" towards the common populace, however the expansion of the cooperative movement has obviously met its striking opposition.

With a combined broad distrust from organised labour, fearing the loss of their industrial jobs towards cooperative labour, and merchants alongside monopoly capitalists, fearing the loss of control over their profits or distribution networks, many within the government have been calling for the programme to be toned down in order to soothe opposition. Others however, are of the mindset that if the gentry believe that coops are Communism, why not give it to them? Pushing for our institutions to double down, and prioritise the removal of their powerbase above all else.

- **Tone down the cooperative movement, in face of backlash.** (`GXC.earlygame.272.a`)
  - `GXC_NGD_large_effect = yes`
- **Baseless accusations, cooperatives are the future!** (`GXC.earlygame.272.b`)
  - `GXC_PPP_large_effect = yes`

### Bai Chongxi on Agricultural Reforms — `GXC.earlygame.273` (L5750)

**GXC.earlygame.273.d**
As espoused by Bai Chongxi: "It seems that if economic problems are not solved, then no other types of problems may be solved. It may be observed how important is the question of economics!", and whether [ROOT.GetLeader] cares to admit it or not, the man is right in this regard. Critical to all functions of governance is that of the economy, for it directly dictates the splendor of the people, and wealth of the nation.

To continue onwards, Bai believes that in the ancient days of China, Confucian sages discounted economics, refusing to discuss "li" (profit), only "tao te" (the way of virtue). However in those days, China was self-sufficient, and the study of economics could be ignored in favour of moral principles, with the first ancient scholar to concern himself with economcs to be Xunzi. Further arguing that the West in the 19th century revolved everything around the influence of economics, this has only increased with the recent developments in Germany, France and Russia.

This technological interpretation of Chinese poverty rather than a distributional view has seen a series of oppostional statements from most leftist scholars, albeit has also witnessed recognition with the theories of J. Losing Buck, who argued that the cause of village poverty in China was that there was too high a ratio of labour to land. 80% of Chinese farms are too small to be economical even under Chinese conditions, and that the introduction of mechanised labour saving devices would create even greater excesses of labour in which the economy was not equipped to absorb.

- **Bai might be onto something.** (`GXC.earlygame.273.a`)
  - `GXC_NGX_large_effect = yes`
  - `country_event = { id = GXC.earlygame.274 days = 60 }`
- **The nation however, must truly be westernised.** (`GXC.earlygame.273.b`)
  - `GXC_RCF_medium_effect = yes`
  - `GXC_EDC_medium_effect = yes`
  - `GXC_PPP_medium_effect = yes`
  - `GXC_RCF_medium_effect = yes`
  - `country_event = { id = GXC.earlygame.275 days = 60 }`

### Cattle Industry and Increased Production — `GXC.earlygame.274` (L5788)

**GXC.earlygame.274.d**
With the government's emphasised trust in Bai Chongxi's efforts and beliefs for agriculutral reform, he had been given the go ahead recently to implement a series of native programs within Guangxi provinces as an initial test case for eventual action across the nation. Through tumultuous research, Bai settled on emulating a successful cattle breeding programme implemented in the neighbouring Philippines, with the aim of rapidly increasing cattle numbers, and therefore production within the cattle industry.

Through the hiring of an expert Rodier alongside his Filipino assistants, and the use of specialised veterinary training institutes, Bai's special cattle breeding programme has seen a remarkable increase in numbers of bovines during its initial phases. However critics raise concerns about the applicability of such a programme on a mass scale, outside of its highly controlled environment.

- **Ingenious methods, Bai!** (`GXC.earlygame.274.a`)
  - `GXC_NGX_large_effect = yes`
- **Novel programme, hardly applicable however.** (`GXC.earlygame.274.b`)
  - `add_political_power = 10`
  - `GXC_WHC_medium_effect = yes`
  - `GXC_GFA_small_effect = yes`
  - `GXC_GPA_small_effect = yes`
  - `GXC_RCF_small_effect = yes`

### Land Reclamation Efforts — `GXC.earlygame.275` (L5821)

**GXC.earlygame.275.d**
Rebuffing New Guangxi's attempts to follow their initiatives in agricultural reform, the government's chosen policy of full Westernisation efforts has seen a series of experimental agricultural stations being setup throughout the provinces, ultimately to demonstrate land reclamation in the hopes of encouraging province-wide reclamation efforts.

Alas, such initiatives have seen limited success as of recent, mostly being attributed to the incompetency of Party bureaucrats in actually mobilising the provincial populace to follow through with such initiatives. Such lack of success has seen vitriol from the likes of New Guangxi, insisting that their programs would've yielded far more success, however some within the government insist on staying steadfast and resilient, ironing out the issues for future implementation.

- **Incompetency or not, we must push forward.** (`GXC.earlygame.275.a`)
  - `GXC_EDC_small_effect = yes`
  - `GXC_RCF_small_effect = yes`
  - `GXC_WHC_small_effect = yes`
  - `GXC_PPP_medium_effect = yes`
  - `add_political_power = -20`
- **Vindication of New Guangxi's methods!** (`GXC.earlygame.275.b`)
  - `GXC_NGX_medium_effect = yes`

### Common People's Palace — `GXC.earlygame.290` (L5858)

**GXC.earlygame.290.d.rkmt**
$GXC.earlygame.290.intro$

A commentator in "Modern Canton" described how "the spacious entrance and lobby appeared more like the entrance to some school, and in fact the general external appearance of the brick and concrete building itself with its verandahs gave the fleeting impression of a mansion for aristocrats rather than a dormitory for workmen," describing the majestic nature of these projects, taking special note of the relief farms which include "a plentiful supply of vegetables of all kind, including rice, beans, melon, sugar cane and pineapples" while sheep, cattle, pigs, chicken, and ducks were raised as well. They also noted that the rattan carpentry and bamboo workshops were already in operation, though more were expected.

Despite the grandeur, not everyone has been convinced. Critics charge that those actually receiving housing have mostly been military men and that these facilities mostly serve as a glorified barracks for Guangdong clique loyalists. The admission policies so far have also favoured students and those returning from studies abroad, credited as helping revive Guangzhou but hardly the "Common People" these buildings are supposed to serve. Many have demanded that the admissions policies be revised to allow the actual common people a place to live.

**GXC.earlygame.290.d.lkmt**
$GXC.earlygame.290.intro$

The reality, as it often was under rightist rule, was less glamorous. "The real Common People's Palace", according to a contributor to the popular Qicui Guanzhu magazine, "is to be found on the side walks, underneath the verandahs of the city's buildings. That's the only place which is rent-free, spacious, and well ventilated." Indeed, as our new government takes inventory of these mass housing blocs, reviews of records of those who did receive housing indicated that most were soldiers affiliated with Chen Jitang's army or students returning from abroad. Despite being billed as a resource for the poor, the admissions policy had been strategically structured to only allow those deemed valuable by the government. Needless to say, the outrage has been intense, especially by proletarian activists, however uprooting the status quo is no easy feat either.

- **A happy army is a loyal army!** (`GXC.earlygame.290.a`)
  - `add_war_support = 0.05`
  - `GXC_NGD_medium_effect = yes`
  - `GXC_PPP_medium_effect = yes`
- **New minds, new China!** (`GXC.earlygame.290.b`)
  - `add_political_power = 25`
  - `GXC_EDC_small_effect = yes`
  - `GXC_WHC_small_effect = yes`
  - `GXC_RCF_small_effect = yes`
  - `GXC_RCF_medium_effect = yes`
- **We must help the common man!** (`GXC.earlygame.290.c`)
  - `add_stability = 0.03`
  - `GXC_PPP_medium_effect = yes`
  - `GXC_GPA_medium_effect = yes`

### Guangxi Tariff Plan — `GXC.earlygame.291` (L5921)

**GXC.earlygame.291.d**
In order to protect the fragile Guangxi economy, the New Guangxi Clique has emphasized self-sufficiency and petitioned their Guangdong counterparts to aid them in their quest for balancing the trade deficit. Of particular importance to the landlocked province is the agricultural sector, which make up the bulk of their exports, though they have also been keen on cultivating a local industrial base as well.

A trade bureau has been established in Wuzhou to regulate imports and enforce quality control on exports. Heavy tariffs have been implemented on many imports and in some cases (like luxury items) they have been outright banned. Efforts of foreign concessionists to enforce treaty stipulations have been largely bypassed by central government inaction and also heavy taxation on Chinese distributors who sold foreign goods, causing outside cigarettes and alcohol to disappear from the shelves.

In order to bolster domestic production, protectionist economic policies have been mixed with private-public joint-enterprises that have provided tax concessions and subsidies to these businesses. Much of this programme has been funded by the mass export of tung oil, which makes up nearly a third of Guangxi's exports along with mining products. Every household in Guangxi has been ordered to plant ten tung seedlings per able-bodied man every year, with county tung committees ensuring compliance.

Not every sector has been as thoroughly controlled as agriculture and industry however. Critics of this heavy-handed government intervention point out that the mining industry laments under such management, despite comprising a substantive part of regional revenue. The government has previously taken to a lighter hand, selling licenses to private companies for tin and manganese as well as largely leaving the rest to private ventures. Many have suggested modelling further economic reconstruction around this model instead.

- **The best things in life are made in China!** (`GXC.earlygame.291.a`)
  - `GXC_NGX_medium_effect = yes`
  - `add_political_power = -15`
- **Soften our approach, We can't solely rely on our own resources.** (`GXC.earlygame.291.b`)
  - `add_political_power = 10`
  - `GXC_RCF_medium_effect = yes`

### Disagreements on Tariffs — `GXC.earlygame.292` (L5953)

**GXC.earlygame.292.d**
Guangdong province traditionally has depended on foreign exports for its wealth, and so trade policy is a very delicate matter in Cantonese politics. In order to raise money for the government, a host of new tariffs have been put in place by Chen Jitang, known as the "special taxes on foreign agricultural products and miscellaneous items". While on paper it a tariff on foreign-made goods, in practice, it has also led to the taxation of goods from other provinces in China outside of Guangdong.

This provision is especially contentious because it breaks from the Kuomintang's nationalist rhetoric, and has been denounced by other Governors both outside and inside the Kuomintang sphere as selfish and even secessionist. The Guangdong government has defended themselves by saying that only products that have foreign-made components or raw materials have been taxed, and that they are merely defending Chinese industry from foreign economic imperialism. He has turned to many sentiments expressed by Chinese nationalists and leftists who have historically called for an aggressive crackdown on foreign trade flowing through Hong Kong and Macau, hoping to place pressure on foreign concessions to seek their return to Chinese rule.

Others however have noted that customs officers have disproportionately focused their efforts on driving out goods that resemble products made in Guangdong, and that soybeans produced from Manchuria have also been taxed, and have thus labelled Chen as an opportunist. Some have even indicated that Chen Jitang and his cronies extensively benefit from these policies, enriching their New Guangdong clique at the expense of the merchants.

- **Let us mount a campaign against foreign concessionism!** (`GXC.earlygame.292.a`)
  - `GXC_NGX_medium_effect = yes`
  - `GXC_EDC_medium_effect = yes`
- **Lets carry on with the status quo.** (`GXC.earlygame.292.b`)
  - `GXC_NGD_large_effect = yes`
- **We can't discriminate our fellow countrymen!** (`GXC.earlygame.292.c`)
  - `GXC_WHC_large_effect = yes`

### Rebuilding Finances — `GXC.earlygame.300` (L5986)

**GXC.earlygame.300.d**
As China marches on past the Zhili decade and chaos once again returns to the shores of the Middle Kingdom, Guangdong finds itself a modicum of stability with Governor Chen Jiongming's return to power. Chen's first reign as governor of Guangdong saw him establish many complex political programmes to promote his ambitions, and the Governor has wasted no time in working to rebuild the old order. For any warlord regime in this tumultuous period, having stable finances is a cornerstone of success, and Chen has made securing his financial situation top priority with a number of financial reforms. Much government bureaucracy has been streamlined and slashed in the name of efficiency and the audit department has been restored.

Chen has quickly extended a hand of cooperation to the Guangdong Provincial Bank, an institution established by him to help the transition from Imperial Taels to Republican dollars back in 1910. In order to secure stability for banking notes, Chen Jiongming has once again signed an agreement with the Hong Kong Banking Corporation, though this has caused notable unrest in the population. Chen has also called upon Chen Xiru to help him secure foreign loans from a slew of powers and openly published the agreements, a first in Cantonese history. Kuomintang agitators greatly protested the move, denouncing Chen as an agent for foreign interests.

In times past, Chen could count on the financial reliability of the British Government for support, but with their fall, the Federalist Governor finds himself sorely lacking in foreign backers. Without reliable foreign aid, Chen has increasingly considered cutting military spending, though such a move would undoubtedly cause unrest in the army, whose ranks already house many unreliable actors. Irrespective of military spending, Chen has also reformed the salt administration to increase revenue, which he plans to use to repay his government's loans.

- **We'll go ahead with military cuts as well.** (`GXC.earlygame.300.a`)
  - `add_popularity = { ideology = social_liberal popularity = 0.03 }`
  - `add_political_power = 15`
- **Yeah, let's not offend our allies already...** (`GXC.earlygame.300.b`)
  - `add_popularity = { ideology = authoritarian_democrat popularity = 0.03 }`
  - `UPC_sub_enthusiasm_medium_effect = yes`

### Excising the King of Vices — `GXC.earlygame.301` (L6013)

**GXC.earlygame.301.d**
One of the main hallmarks of Chen's first governorship was his total ban on gambling in 1920, met with cheers from the populace. Chen's administration was very strict on any attempt to set up a lottery, with the Governor forcing everyone to vote publicly and castigating everyone who supported it as being bought out. Later on in his first governorship, he formed the General Association for the Suppression of Gambling. The General Association established the death penalty for gamblers, closed brothels, and established heavy fines for opium. Although prohibition was never abolished even after Chen was forced out of Guangdong, it was really strictly enforced except when he was governor.

With Governor Chen back in charge and his financial reforms in full swing, he has wasted no time in restoring gambling prohibitions. Although Chen Lianbo has raised concerns to Governor Chen Jiongming regarding governmental revenue losses with the gambling ban, the latter defended the ban, explaining that the government's loss of revenue from gambling was meant to be balanced out with the salt tax reform, eliminating corrupt middlemen and cracking down on smuggling while promoting a free market to avoid prices from rising.

In order to promote a free market, Chen has divided salt producing districts into several monopolised "selling districts", designated Guangdong and provinces that import Guangdong salt as monopolised "buying districts" and within each buying district, designated a certain number of merchants who can trade freely at competitive prices. To him, this will allow buying and selling monopolies to freely do so against each other, reducing government run regulation. Although Chen Jiongming's reforms are far from universally acclaimed, few can say that his administrative reforms aren't a great improvement from the decade of anarchy.

- **The Governor knows best!** (`GXC.earlygame.301.a`)
  - `add_political_power = 15`

### China's Plunge into Modernity — `GXC.earlygame.302` (L6032)

**GXC.earlygame.302.d**
One of China's most famous exports, silk, has recently been under increased scrutiny from the Governor. Hoping to promote the silk industry of Guangdong, Governor Chen has ordered all counties in Guangdong to establish a forestry management office, and reestablished the inspection office for raw silk and a Centre for the Production of Seed Silkworm. On top of silk, Chen has also looked to promote coffee, rubber, and tropical fruit farms. Recently, he had a canning factory opened in Guangzhou, and has seen to establishing Whampoa as a deep water port once again.

Chen even hopes to establish a major stock exchange in Guangzhou, inviting Chinese merchants from Hong Kong, Shanghai, and Guangzhou to participate in developing one. Formerly in disrepair in the decade of anarchy, Chen has restored the Industrial and Commercial Products Exposition. In order to police the growing commerce in Guangdong, he restored the authority of the Association of Chambers of Commerce of Guangdong, which he first set up in March 1922.

One of the dreams of the Governor is to establish a provincial railway system, and he has seen to the continual development of previously built highways from Huizhou and Zhangmutou and set up the East River District Highway Authority. In order to modernise the Canton-Hankou railway, he has sought out the Germans for another loan. On top of railroad modernisations, he has seen to the modernisation of Guangzhou itself. Many old walls have been torn down, and new business centres and public parks are being built in their wake. The Guangdong people will truly remember this as a period of prosperity.

- **Guangdong is being rebuild one step at a time!** (`GXC.earlygame.302.a`)
  - `add_political_power = 20`

### Ending the Age of Anarchy — `GXC.earlygame.303` (L6053)

**GXC.earlygame.303.d**
To avoid the utter chaos of the decade of anarchy once again, refining the administration has been top priority for Chen Jiongming's government. His regime has already outlined several plans to streamline the provincial government, restructure the county governments, and implement a system for evaluating the performance of county magistrates.

Chen laid out similar plans during his first governorship, but now with Guangdong fully under his control, he may finally enact his full vision without Kuomintang or Guangxi reprisal. In order to stabilize the paper currency, improve tax collection, control expenditure, and achieve a balanced budget, Chen has continued his post Sun-split strategy of courting the gentry and elites, so that they may collaborate with Guangzhou on matters of finance.

Of course, no stability can truly be achieved without enforcement or the support of the peasantry, and Chen has seen to it that the Department of Industry adopt a new economic policy to investigate ways to develop the mining industry, put idle land into cultivation, promote the industrial arts to provide employment, and cooperate with local farmers. On the matter of public security, Chen has seen to the immediate extension of the police force to every corner of the province and established police academies to train qualified personnel.

- **May Guangdong remain ever stable!** (`GXC.earlygame.303.a`)
  - `add_stability = 0.05`
  - `add_political_power = 15`

### Washington's Favoury — `GXC.earlygame.304` (L6072)

**GXC.earlygame.304.d**
With Governor Chen's attempts to establish Guangzhou as a friendly port to all traders, many Americans have found themselves in the city, some for commercial opportunities, and others simply to escape from the chaos back home. Although Chen has not publicly declared his government to be inspired by the American Federal System, his administration has increasingly gained the reputation of being Americophilic, with many American journalists noting such. Conversely, his government is also regarded as being hostile to the Franco-British Syndicalist governments which funded his Kuomintang rivals.

His government is also noted as being increasingly hostile towards Tokyo despite the presence of pro-Japanese figures such as Chen Lianbo in its higher echelons, no doubt a product of increasing Japanese influence in Dongbei and an increase of tensions across Asia. Although the United States has fallen into anarchy not too dissimilar to Guangdong's dark decade following the Northern Expedition, Chen has found American merchants and banks to remain fairly reliable and friendly, and many expect the US to find a friend in Guangzhou once the dust settles back home.

- **We in China, like you, want a better world and we must have it!** (`GXC.earlygame.304.a`)

### Collective Bargaining — `GXC.earlygame.305` (L6101)

**GXC.earlygame.305.d**
Chen Jiongming, though an idealist at heart, has always had a complicated relation to the labour movement. Although supportive of unionism, Governor Chen has opposed politicians using the labour movement for political capital, telling Chen Duxiu it should remain for the time being a "labour education movement" during the latter's time in Chen Jiongming's administration. With Chen attempting to once again strengthen the leftist flank in his political alliance structure, socialist inspired strikes by unions has Chen Jiongming opt for negotiation, calling for everyone to come together as one big family "seeking compromise, mutual aid, and mutual understanding in order to achieve progress."

Chen's government is no stranger to dealing with strikes, with Huang Yanpei once describing the Guangdong government's approach as three pronged. Firstly, the Guangdong government has fostered labour unions but sternly cautioned them against using strikes to settle labour grievances. Secondly, it has tried to eliminate illiteracy amongst the labour force by establishing evening schools in factories. Thirdly, Chen's government has attempted to negotiate via direct relations with the leadership of the Machinery Workers Union, led by anarchists Li Dexuan and Zhu Jingli, who are willing to once again work with Chen's government after a decade of suppression by Chen Lianbo.

When the Hong Kong Seamen's Union launched a major strike in 1922 which spread into Guangzhou, Chen established the Cereal Relief bureau to import rice from Huizhou and Guangxi to prevent profiteering. Afterwards, Chen was able to mediate the dispute between the strikers and the British. Ultimately, Chen's goal has been that unions should stay apolitical and focused on economics only, though such a sentiment is unlikely to be achieved in the short term.

- **A true hero of the working class and the people of Guangdong!** (`GXC.earlygame.305.a`)
  - `GXC_PIP_medium_effect = yes`
  - `UPC_add_enthusiasm_small_effect = yes`
- **A People's Revolution whittled away by the velvet glove...** (`GXC.earlygame.305.b`)
  - `GXC_DSP_small_effect = yes`
  - `add_popularity = { ideology = radical_socialist popularity = 0.03 }`
  - `UPC_sub_enthusiasm_small_effect = yes`

### Kneecapping the Revolution's Engine — `GXC.earlygame.306` (L6129)

**GXC.earlygame.306.d**
One of the major visionaries of a new Free China, Zhang Junmai has outlined his plan to develop the nation and save it from the social revolution of the Kuomintang. First, China's economy must not repeat the history of European Capitalism. Socialisation of enterprises has to begin with railroads and mines, and be administered by a joint organisation of government, technicians, and consumers.

A mixed economy should be pursued, but China must be careful that it isn't one that isn't basically run by apparatchiks at the expense of the poor's ability to enjoy equality of human happiness, as "the evils that arose would certainly be more numerous than private ownership and capitalism" in his mind. Expropriation should also be carried out by purely legal means, not syndicalist expropriation, with compensation for nationalised properties and in an orderly way.

On the matter of money in politics, Zhang has pushed for banks and large industries to be heavily taxed and prevented from using their wealth to influence politics. For foreign banks, Zhang has pushed for them to be eliminated altogether, alongside all foreign economic influence in China. On the subject of land, Zhang believes newly developed commercial ports and lands should be municipalised and uncleared land should not be administered and developed by individuals.

Although a supporter of land nationalisation in theory, Zhang has cautioned against just giving it to the peasants because it would merely change from large private property to small private property. Although a critic of workers' councils in German factories on account of them failing to represent the workers, Zhang has nonetheless pushed for their gradual establishment in Chinese factories.

Regardless, Zhang views them as a stepping stone and the start of a constitutional organisation of the factories. To many in Guangdong, Zhang's ideas have already seen many taken to them in earnest and the Governor himself finds himself considering them.

- **A brilliant man with a daring plan to heal the nation!** (`GXC.earlygame.306.a`)
  - `GXC_DSP_large_effect = yes`
- **He merely parrots the ideas of the German SPD!** (`GXC.earlygame.306.b`)
  - `GXC_PIP_medium_effect = yes`
  - `UPC_sub_enthusiasm_medium_effect = yes`

### Reform in the Paint of Revolution? — `GXC.earlygame.307` (L6155)

**GXC.earlygame.307.d**
To many, Chen Jiongming represents an alternative on the left to the Kuomintang, without the radicalisation and vanguardism they have been prone to. However, many would instead regard Chen Jiongming's Federalist Movement as intrinsically conservative and reformist, and thus not a true alternative to the revolutionary Kuomintang. Chen's anarchist allies, who represent the leftist flank of his movement, have been noted for their gradualist attitudes, seriously putting into question the revolutionary aspect of the Federalists. For Chen himself, the anarchists that inspired him "featured the Tolstoyan idea of rural self-rule and the Kropotkinian concept of mutual aid, projected a moderate, gradualist path towards social and political transformation."

Even Marxists within the Federalist Movement such as Chen Duxiu, Li Dazhao, and Bai Jianwu were known to be partially inspired by Liang Qichao, who was the father of China's reformists. By Chen's second governorship, the likes of Chen and Li had already thrown in decisively with the Kuomintang, depriving the Federalists of its leftist credentials even more. Zhang Shizhao, a major liberal figure in Beijing, has been regarded as being all about "compromise politics," while Zhang Taiyan supported federal self-governance, rejecting the nation-state and believed it to be a uniquely Chinese destiny.

Chen's other allies have not helped this image either. When the Zhili Clique defeated Fengtian in 1921, Chen and other Federalists extended a hand to the centralist Jade Marshal, hoping that his nationalist credentials would make him amenable to their ideas. Wu's protégé went further in adopting provincial self rule for his League of Eight Provinces in order to ingratiate himself with the local elite of Eastern China, thus bringing federalism into direct association with the Zhili, now considered the arch reactionaries of the nation. Chen has much work to do if he plans on forging a more revolutionary image for his movement.

- **Our Movement is more revolutionary than the despotic KMT!** (`GXC.earlygame.307.a`)
  - `GXC_DSP_medium_effect = yes`
  - `add_popularity = { ideology = radical_socialist popularity = 0.01 }`
  - `UPC_add_enthusiasm_small_effect = yes`
- **Nothing wrong with a reputation for reform...** (`GXC.earlygame.307.b`)
  - `GXC_PIP_medium_effect = yes`
  - `GXC_GIM_small_effect = yes`
  - `GXC_YUE_small_effect = yes`
  - `add_political_power = 25`

### Education by a Social Democrat — `GXC.earlygame.308` (L6184)

**GXC.earlygame.308.d**
An educator at heart, Zhang Junmai has spent most of his career teaching. The National Institute of Political Science which he set up was founded in 1924 with the help of local Zhili governors and figures including Sun Chuanfang, and staffed its faculty with many foreign educated staff. Zhang's philosophy was to achieve a middle ground between emulation and rejection of Western education. While at the National Institute, Zhang declared that there were two ideas in political philosophy, being government by men and government by law. To him, China mastered the first while the West mastered the second. Zhang argued that China must seek a middle ground in the two for its new government system, as neither will work on its own for the reorganisation of China.

For the goals of the National Institute, he adopted the policies of cultivating the ability to organise in its student body and an objective study of Western political systems. To promote organisational skills, he looked to teach students self-governance by granting them a measured degree of autonomy. To teach western political thought, he established four departments of politics, economics, sociology, and international relations. To him, the National Institute's aim was not only the teaching of knowledge, but "to produce good men and to formulate sound systems and programmes which will be the basis of the future reformation and reconstruction" of China.

- **Liang Qichao's successor indeed!** (`GXC.earlygame.308.a`)
  - `GXC_DSP_small_effect = yes`
- **Who does this statist think he is?** (`GXC.earlygame.308.b`)
  - `UPC_add_enthusiasm_small_effect = yes`

### Free Business in a Free China — `GXC.earlygame.309` (L6213)

**GXC.earlygame.309.d**
Guangdong has long been a haven for businessmen and merchants, and Chen Jiongming's government has no shortage of business interests. General Weng Shiliang, whilst initially an officer in Chen's Guangdong Army, found a successful business career after semi-retirement from the military and politics. Presiding over the Huizhou Pingtan Sugar Factory, Weng has made his fortune and his interest in politics only dwindles as he ages.

Chen's old friend Zhou Xingnan's business exploits are also well known. During his time with Chen's army, Zhou found himself working on Fujian's infrastructure to help the military campaign. After returning to Guangdong in 1920, Zhou did much of the same in Huizhou as he did in Zhangzhou. When Chen's forces were repulsed from Guangdong, Zhou found himself in Xiamen again, and spent the next decade building roads and parks.

Another one of Chen's associates, Chen Xiru was heir to his father Chen "Prince of Business" Fang's sugar business. Chen donated heavily to the early revolutionary cause of the Tongmenghui, and fell in with Chen Jiongming later in life. In the early 20s, Chen became manager Douglas Steamship Company in Hong Kong and the director of the Sino-Japanese Bank in Hong Kong.

Yin Ji, a Hunanese born graduate of Guangzhou Military Academy, initially served with the Old Guangxi Clique before being forced out due to xenophobia and found himself in service to Hong Zhaolin instead. After leaving the military, Yin retired to his hometown in Guiyang and engaged in charity and public welfare.

Chen Lianbo, well known to all, was born into a wealthy business family and made his fortune from the silk industry and insurance. Rising above the other merchants in Guangzhou, Chen led the Merchant Corps in defence against the Kuomintang, and controlled Guangdong for a decade after. Even now having ceded power to Chen Jiongming, Chen Lianbo continues to be prominent in both business and politics.

- **Men with skills to make a new China!** (`GXC.earlygame.309.a`)
  - `GXC_PIP_medium_effect = yes`
  - `GXC_CMC_medium_effect = yes`
- **Let's not sell our nation to businessmen...** (`GXC.earlygame.309.b`)
  - `add_political_power = 15`

### March of a Tempered Radical — `GXC.earlygame.310` (L6239)

**GXC.earlygame.310.d**
While much of the socialist movement in China has been influenced by Russian-style bolshevism, Kropotkin's anarchism, and French syndicalism, Zhang Dongsun found himself drawn to English guild socialism. Initially drawn to mass democracy, Zhang promoted these ideas in the new republic. However, Yuan centralisation of power and dictatorial tendencies pushed Zhang to instead look for a backbone for the republic so that it could foster a strong modern state. Zhang became interested in state socialism derived from the Fabian society, which refuted capitalism based on the living conditions of the working class and advocated collectivism through state ownership and social legislation.

What drew Zhang particularly to Fabianism was its political elitism, which would stay with him for the rest of his political career. The chaos of the early republic led him, Liang Qichao, and Zhang Junmai to believe in political reformation led by modern intellectuals like themselves. Zhang finally took the plunge into guild socialism when Bertrand Russell came to China in 1920 on the invitation of Liang and Zhang. Writing that the socialist state could slip into tyranny should it amass too much power, Russell criticised the Bolshevik Revolution in Russia as a dictatorship only of the Communist Party and not of the proletariat.

Also a critic of the Russian Revolution, Zhang Dongsun praised the moderate socialism which Russell preached, and applauded the balance between industrial unions and the state to ensure the greatest amount of freedoms to labourers and encourage their political participation whilst also putting necessary constraints on them. Russell ended up abandoning his hopes of achieving guild socialism in China, leading Zhang to regard him as not properly understanding China. Emancipated from following orthodox Western thought, Zhang began formulating his own theories on guild socialism to prove its feasibility in China.

- **What a bunch of utopian nonsense!** (`GXC.earlygame.310.a`)
  - `GXC_PIP_small_effect = yes`
  - `GXC_GIM_small_effect = yes`
  - `GXC_YUE_medium_effect = yes`
- **Bolshevism ran so we could walk?** (`GXC.earlygame.310.b`)
  - `add_popularity = { ideology = radical_socialist popularity = 0.03 }`
  - `GXC_PIP_medium_effect = yes`

### Zhang Dongsun's Theory of Socialism — `GXC.earlygame.311` (L6271)

**GXC.earlygame.311.d**
While an early supporter of the CSP, Zhang left the group after realising it was to become a group dedicated to French syndicalism and became increasingly insurrectionist. Working with Liang, Zhang promoted a moderate view of socialism, following Marxist historical materialism but rejecting insurrectionism, as revolution as China currently was would lead to soldiers and bandits rising up in its name rather than labourers and unions. Thus, China had to first facilitate development and create a class of "bourgeois gentlemen" (shengsheng jieji), who would be the backbone of an industrialised modern nation. They would form an elite group and provide strong leadership to expel western imperialism.

As factories continue building, education becoming more accessible to the poor, and socialist propaganda being more widespread, the Chinese working class would be robust enough to balance out the power of the bourgeois gentlemen class and call for socialism. Guild socialists would then take root, with them promoting a balanced socialist democracy that would represent all of society. Industry would be operated by shop stewards and self-governing workers, while the state apparatus could remain in the hands of the elite. Recognising that as an agrarian state, the majority of the population were peasants and landlords, and defenders of the status quo. Zhang recognised that as China's population was mostly peasants and landlords who would defend the status quo and be a bulwark of conservatism, he instead looked to factory workers as his socialist pillar. Through socialist education, the urban masses could become the bedrock of a new socialist society.

- **Guild Socialism with Chinese Characteristics?** (`GXC.earlygame.311.a`)
  - `GXC_DSP_large_effect = yes`
- **A real socialist would not reject class struggle!** (`GXC.earlygame.311.b`)
  - `add_popularity = { ideology = radical_socialist popularity = 0.03 }`
  - `add_popularity = { ideology = syndicalist popularity = 0.03 }`

### Educator of the South — `GXC.earlygame.313` (L6328)

**GXC.earlygame.313.d**
Zhang's time in the National Institute ended in 1932 when he was purged by Sun Chuanfang for his leftist sympathies following the Shanghai Uprising, and he went to Guangzhou, where he founded the Xuehai Institute alongside Zhang Dongsun, with acquiescence from Chen Lianbo. Chen wanted to train talent for his regime, and often butted heads with Zhang Dongsun, with the latter nearly leaving for Beijing, but was persuaded to stay by Zhang Junmai. In the Xuehai Institute, Zhang sought to revive China's national culture in education, lamenting that new age Chinese institutions had dropped its former emphasis on morality, which to him had its uses.

Thus, he promoted the idea of self-cultivation alongside absorbing the best from Western Knowledge. Zhang declared that "our institute does not cling to the old nor does it chase after the new. It desires to simultaneously develop and enhance the strong points of China and the West in order to make up for the deficiencies of the present universities." With Chen Jiongming's recent elevation to the Governorship, Zhang has proposed developing a new Institute in Guangzhou, known as the Institute of National Culture which will be his magnum opus of education, to push forward his goals of morality and learning. Zhang does not wish for his new Institute to be government-run, but it will certainly be a boon for Chen's administration to have the learned youth flock to Guangzhou and seek a career in his halls.

- **The Institute of National Culture will pioneer a new age for China!** (`GXC.earlygame.313.a`)
  - `GXC_DSP_large_effect = yes`
  - `UPC_add_enthusiasm_small_effect = yes`
- **Isn't Xuehai enough for Zhang?** (`GXC.earlygame.313.b`)
  - `add_political_power = 15`

### The Federalists Seize Liangguang — `GXC.earlygame.600` (L7471)

**GXC.earlygame.600.d**
Despite many doubts, the Federalist demise proved to be exaggerated. Chen Jiongming rallied the Guangzhou government's disparate warlord forces, despite the lukewarm support of the city establishment, and overcame Guangxi's warlords and Kuomintang insurgents to restore order to not only his native Guangdong but also Guangxi. For his efforts, he has been rewarded with mastery over the two provinces and a chance to realise his old dream of a Federalist China.

His supporters in Guangdong are ecstatic, even if there are questions about what will happen next. Chen is able to draw support from a broad base that includes his Yue Army loyalists, the gentry and merchant elite, the Guangdong Provincial Assembly, various warlords, and liberal intellectuals. His election to the Governorship, though under dubious circumstances, is now assured as the assembly reconvenes and is expected to extend his term indefinitely.

For Guangxi, the mood is much darker. The Guangdong Army effectively won the war by seizing Nanning and allowing allied warlord bands (many of which were recent defectors) to take other cities as the Old Guangxi Clique collapsed. While all now kowtow to Guangzhou, the prevailing expectation is that Chen will not be able to maintain his hold over Guangxi for long. The sacking of major Guangxi cities by vengeful Guangdong troops and their allies has cast a cloud on their victory.

As Chen works to gather support for a new rival government in southern China, he is expected to confront a dilemma - the same Federalism that won him so much support will prove to be an obstacle for leaving Liangguang for elsewhere.

- **All Forward under the Lawyer General!** (`GXC.earlygame.600.a`)
  - `custom_effect_tooltip = tooltip_white_line`
  - `custom_effect_tooltip = tooltip_white_line`
  - `custom_effect_tooltip = tooltip_white_line`
  - `custom_effect_tooltip = characters_will_be_recruited`
  - `custom_effect_tooltip = characters_will_be_retired`
  - `swap_ideas = {`
  - `set_country_flag = GXC_phase_2_begins_flag`
  - `custom_effect_tooltip = focus_tree_will_change_tt`

### The History of Chinese Federalism — `GXC.earlygame.602` (L7626)

**GXC.earlygame.602.d**
Federalism in China was tied to late Qing-era political decentralisation. The Xinhai Revolution saw the emergence of the rival Beiyang and Guangzhou Governments. However, neither were able to break the deadlock and both began to lose their grip on their allied provinces. Fears of being dragged into the violent civil war caused regionalism and distrust of central authority that manifested in a desire for provincial autonomy.

This phenomenon also had feudal roots. Ming and Qing dynasty scholars have argued that the concept of protecting local autonomy to check tyrannical central power could be traced as early as the ancient Zhou Dynasty, using it to justify protections for their own intellectual autonomy from imperial control. This concept reemerged during Kang Youwei and Liang Qichao's Hundred Day Reforms, which included local self-strengthening programs and the formation of 21 Provincial Assemblies in 1909.

By the 1910s, the concept of the Warlord (Junfa) emerged, perhaps derived from the Japanese word Gunbatsu - the Marxist interpretation of Japanese military cliques. An almost intrinsically derogatory term, given intellectual calls to separate military and civilian power, extensive dialogue between intellectuals, warlords, and politicians continues to blur the line. These new intellectuals embraced the traditional Confucian role of the literari, teaching and advising political leaders, but also engaged with the masses, labour relations, and public education, making them indispensable to local militarists.

Federalism then, could be seen as a product of this dialogue. Proponents claimed it was an attempt to peacefully reunite the provinces stuck in a military quagmire. Opponents denounced it as an attempt by southern warlords to legitimise their power and divide the nation. The first wave of Federalism fizzled out in the 1920s, but with the nation once again divided, it seems that China is seeing a rebirth of Federalism.

- **An idealistic project for national unity and democracy.** (`GXC.earlygame.602.a`)
  - `GXC_PIP_medium_effect = yes`
  - `GXC_DSP_medium_effect = yes`
- **A practical ideology for a divided, warring nation.** (`GXC.earlygame.602.b`)
  - `GXC_YUE_medium_effect = yes`
  - `GXC_GIM_small_effect = yes`
  - `GXC_CMC_small_effect = yes`
  - `GXC_SAF_small_effect = yes`

### The Occupation of Guangxi — `GXC.earlygame.603` (L7658)

**GXC.earlygame.603.d**
The end of the Liangguang civil war was a complete reversal of fortunes between Guangdong and Guangxi, the latest of a series of conflicts between the twin provinces. Months later, Guangxi remains devastated and under Guangdong occupation while Guangxi leaders negotiate a return to the self-government they were promised. In August 1921, Guangdong forces occupied Nanning, ending the Second Yue-Gui War after a stunning counterattack. Chen Jiongming issued a four-point proclamation to minimise reprisals against the Guangxi population.

1. The war is directed against the Guangxi militarists, not against the people of Guangxi. Enemy troops are welcome to join our forces.
2. We are helping the Guangxi people to establish democratic rule and therefore should treat them as brothers.
3. Every plant and every tree in Guangxi belongs to the people of Guangxi and should not be touched. Fair prices should be strictly asked and paid in buying or selling goods and foodstuff.
4. Our past successes depended on the help given us by the local populace. We will be welcomed by the Guangxi people if we act in the normal civilised way.

Despite this, there was considerable looting and brutality during the occupation as Guangdong soldiers took their revenge. Sun Yat-sen appointed educator Ma Junwu as Governor and the Guangxi Provincial Assembly was restored, but Guangdong control was always effectively nominal outside of Nanning and the Guangdong Army retreated within the year amid tensions between Chen and Sun. Shortly after, armed bands nominally aligned with Guangzhou fought among themselves and Lu Rongting for power.

Chen Jiongming is determined to avoid a repeat of the situation, but this is no easy task. Discipline by the Yue Army has broken down the further away from home they have marched. Meanwhile, Guangxi Generals such as Liu Zhenhuan and Lin Hu, despite their rivalries, have exploited the moment to demand control over reconstruction.

- **Guangxi ought to be governed by their own leaders, lest we be branded hypocrites.** (`GXC.earlygame.603.a`)
  - `GXC_SAF_large_effect = yes`
  - `add_war_support = 0.03`
- **We will reconstruct Guangxi the right way this time!** (`GXC.earlygame.603.b`)
  - `GXC_YUE_medium_effect = yes`
  - `add_war_support = -0.05`

### Rise of the Chinese Centre Left — `GXC.earlygame.604` (L7688)

**GXC.earlygame.604.d**
The Chinese centre left has long been overlooked relative to the more conservative Beiyang republic and the revolutionary Kuomintang. Made up of progressive and liberal intellectuals, they have spent most of the Xinhai Revolution and ensuing years on the sidelines, allying with various "reformist" warlord patrons in hopes of getting some of their ideas implemented.

In Liangguang, the Federalist movement has given birth to a small but growing centre-left wing. Chen Jiongming is the sponsor of the Public Interest Party, a Cantonese-based political party with a platform centred on Federal democracy; civil rights; free enterprise with social harmony between classes; political transparency; and the abolition of the unequal treaties, the PIP is an outgrowth of the more liberal wing of Chen's supporters.

Parallel to the PIP the China Renaissance Society led by Zhang Junmai. Zhang and intellectuals like him believe in a cultural, intellectual approach to democracy - he does not believe that Chinese political parties ultimately need a mass following. Instead, as part of "China's Cultural Tomorrow," he argued that the Chinese are distinct from Europeans and Indians by their concern for human relationships, and therefore they should use that advantage as the basis for a new culture. That new culture was to be the bedrock of a new political and economic system.

Both groups have taken inspiration from reformist socialism, but had a violent break with their revolutionary cousins, arguing instead that socialism must be implemented in each country according to their own conditions. For the PIP, inspired by anarchist writers, they believe that villages ought to be the testing ground for developing local self-governance and the transformation of society to one with social harmony. Men like Zhang Dongsun and Luo Longji on the other hand splintered from the CSP, though retained a belief in the need for a proactive role mobilising the masses.

- **By promoting self-governance from the village level, we will build a new culture.** (`GXC.earlygame.604.a`)
  - `GXC_PIP_medium_effect = yes`
- **Through culture and human relationships, we can build a new village system.** (`GXC.earlygame.604.b`)
  - `GXC_DSP_medium_effect = yes`

### Chen Jiongming's Demilitarisation Plan — `GXC.earlygame.701` (L7710)

**GXC.earlygame.701.d**
Chen Jiongming's victory in the Liangguang Civil War has brought some economic stability, but the war has also drained Guangzhou's coffers. This is a very familiar problem to Governor Chen, who spent much of his earlier stints as Governor cleaning up the financial mess left behind by Sun Yat-sen and often lost power as a result. If there is any consolation, this time the situation is not quite as bad - the war was over before too much devastation could be wrought.

Still, the same dilemma that divided Sun and Chen in the 1920s has returned, but only he now remains to decide its resolution. In the past, Chen wanted to reduce military expenditures by disbanding half of the 120,000 or so troops they had at the time, arguing that only 4 divisions were needed for Guangdong's contribution to national defence. He sought to use the money for local reforms which he believed would ultimately allow for national reforms after negotiations with Beiyang. Sun on the other hand had a quixotic dream for national unification from the top down, and was desperate for money to fund his Northern Expedition.

The Kuomintang's Northern Expedition failed utterly, but that is of little solace to the burgeoning Liangguang government. Political negotiations with Beiyang fell through in the brief period it was attempted, and the Zhili proved it was possible to unite China by force. As Chen Jiongming weighs the merits of making cuts to military expenditures, it is understood that his loyal Yue Army would be spared from the bulk of it.

However, his allied warlord armies (especially those that defected at the end of the war), nervously await their fate. The main units in question however are the prized divisions of the old Liangguang order, often built along Western lines. While their weapons may ultimately be replaced (though most will be taken home by departing soldiers or sold on the black market), the cohesion and training of these troops will be missed.

- **Sun was wrong to rob the people for his vain quest.** (`GXC.earlygame.701.a`)
  - `add_war_support = 0.10`
  - `GXC_YUE_large_effect = yes`
- **But having quality divisions is needed to protect the people.** (`GXC.earlygame.701.b`)
  - `GXC_SAF_mega_effect = yes`

### A New Governor for Guangxi? — `GXC.earlygame.702` (L7754)

**GXC.earlygame.702.d**
Guangxi's reconstruction is ongoing, and according to Federalist principles local elections (usually decided by local elders) are to be held for the assemblymen. After elections, the Guangxi Provincial Assembly will finally resume operations. When it does, it will elect a new Governor, who ostensibly will be an equal partner to Governor Chen.

In practice, it is understood that Guangzhou will be calling the shots in Nanning. Chen's Yue Army will effectively decide which of the Guangxi legislators will be allowed to return to their seats, and which incumbents will "not seek re-election." Most Guangxi leaders who remain are seeking to play ball with their new overlords anyhow.

Left to their own devices, the assembly would probably choose either Liu Zhenhuan and Lin Hu. Liu Zhenhuan is an ambitious warlord who long dreamed of ruling Guangxi. The well educated officer came to blows with Lu Rongting in the 1910s, looking down on the newly appointed Governor as little more than a bandit. As a result, he ended up spending the majority of his career ironically in Guangdong, leading his band of Guangxi soldiers and allying on-and-off with Chen Jiongming. Liu believes himself to be the natural choice for Guangxi, and to keep up with the appearance of democratisation, he has made inroads with the FCDP.

Lin Hu was a triumvir of the Young Guangxi Faction that ruled Liangguang after Lu Rongting's death. A former ally of Chen Jiongming, he entered negotiations with Chen as his forces moved into Guangxi, with the expectation he and the old Guangxi establishment would be left in control of the province in exchange for their submission.

A dark horse candidate is Yin Ji, a Hunan-born Yue Army officer that once served in Lu Rongting's government but was ultimately forced out of the Guangxi Clique in 1917 due to their xenophobia.

- **Liu Zhenhuan was promised the position after all.** (`GXC.earlygame.702.a`)
  - `GXC_DSP_medium_effect = yes`
  - `GXC_SAF_medium_effect = yes`
  - `add_war_support = 0.03`
- **Lin Hu will ensure a stable transition to Federalism.** (`GXC.earlygame.702.b`)
  - `GXC_SAF_large_effect = yes`
  - `GXC_YUE_small_effect = yes`
  - `add_war_support = 0.05`
- **Yin Ji is a loyalist we can trust to oversee the reconstruction.** (`GXC.earlygame.702.c`)
  - `GXC_YUE_large_effect = yes`
  - `GXC_PIP_small_effect = yes`
  - `add_war_support = -0.05`

### Liu Zhenhuan's Rule over Guangxi — `GXC.earlygame.703` (L7791)

**GXC.earlygame.703.d**
Guangxi has spent the better part of the last year or so under Governor Liu Zhenhuan, who has ruled with the endorsement of Chen Jiongming, exerted power through his "Guangxi Army" loyalists (a term that initially arose because they were Guangxi soldiers operating in Guangdong, and now made redundant), and has bridged the divide between the Guangxi establishment's desire for a native with some independence and the Guangdong's desire to exert control over Guangxi.

Liu was the son of a wealthy family and educated in a traditional manner, and was said to be generous, hospitable and chivalrous. He got his start in the Xinhai Revolution as a Tongmenghui member, fighting as a militia commander in Linzhou under his cousin Liu Guxiang. His cousin rose up for the losing side of the Second Revolution, and was betrayed by Shen Hongying, so Liu Zhenhuan was forced to flee to Hong Kong with a small band of loyalists. He was able to slowly rebuild his forces in Guangdong, and spent the 1920s as an independent actor, bouncing between allegiances to different factions in Guangzhou until he was finally defeated by the Kuomintang in 1925.

His exile in Hong Kong saw him spend much of his fortune feeding his opium, prostitution, and gambling addictions. Thankfully for him, the situation changed before he could waste all of it, and in 1928 he was commissioned by Chen Lianbo to raise an army to resist Guangxi domination. He never abandoned his dream to rule over Guangxi, and was finally rewarded by the Federalist government

Liu's rule over Guangxi has not quite been what his patrons wanted. A colourful figure who retains many of his vices, he nevertheless has expanded civilian rule in the province - leaning on his ties to old Political Science Clique bureaucrats and FCDP intellectuals. He has leveraged his alliance with the Yue Army to keep the Old Guangxi warlords suppressed, but has utilised Guangxi's spirit to keep Guangzhou at a distance.

- **Liu is quite adept at maintaining his own power.** (`GXC.earlygame.703.a`)
  - `GXC_SAF_medium_effect = yes`
  - `UPC_sub_enthusiasm_medium_effect = yes`
- **His PSC ties have brought some liberalism into Guangxi.** (`GXC.earlygame.703.b`)
  - `GXC_CMC_medium_effect = yes`
  - `UPC_ctr_enthusiasm_medium_effect = yes`
- **The DSP has been courting him to expand their influence.** (`GXC.earlygame.703.c`)
  - `GXC_DSP_medium_effect = yes`
  - `GXC_SAF_small_effect = yes`
  - `UPC_add_enthusiasm_small_effect = yes`

### Guangxi Drifts Away Under Lin Hu — `GXC.earlygame.704` (L7823)

**GXC.earlygame.704.d**
Unwilling or perhaps unable to afford a prolonged occupation of Guangxi, the Yue Army largely pulled out of the province in favor of leaving allied Guangxi General Lin Hu to be elected Governor. The establishment favourite and a member of the old Young Guangxi triumvirate, little has changed in Guangxi over the years as a result.

Lin has been a career soldier, starting as a civilian participant in Lin Yongfu's Black Flag Army in Taiwan resisting Japanese occupation. A soldier under Huang Xing during the Xinhai Revolution, Lin steadily rose through the ranks of the Old Guangxi Clique. After a disastrous defeat in the First Yue-Gui war, Lin Hu was forced to resign and go into exile. A year later, he returned at Chen Jiongming's (his former enemy) invitation to help resist Sun Yat-sen but they were ultimately beaten.

He spent 1923-1925 briefly eclipsing Chen in Eastern Guangdong, becoming the nominal leader of the United Forces Office which sought to align with Beiyang against the rising Kuomintang, and was even named Governor of Guangdong for a spell. His forces were destroyed in the battle of Mianhu, forcing him to flee to Shanghai. Ma Ji's return to Guangxi gave him an opening to return to power and he once more found himself under Lu Rongting's command.

With his independent history, Lin largely does not need Chen Jiongming for power after his initial election, and he has mostly steered Guangxi inwards - only nominally taking directives from Guangzhou. This might be for the best in some regards: a docile, isolationist Guangxi may be less of a threat than an actively defiant one and puts Guangdong in the driver's seat. Still, Chen hopes to at least coax some cooperation out of Lin.

- **Lin Hu continues to rehabilitate old Guangxi figures to support his independence.** (`GXC.earlygame.704.a`)
  - `GXC_SAF_large_effect = yes`
  - `UPC_sub_enthusiasm_large_effect = yes`
- **Chen Jiongming is able to pressure him into military coordination.** (`GXC.earlygame.704.b`)
  - `GXC_YUE_medium_effect = yes`
  - `GXC_SAF_medium_effect = yes`
  - `UPC_ctr_enthusiasm_medium_effect = yes`
- **Lin Hu's retreat into isolation has empowered the Guangdong establishment.** (`GXC.earlygame.704.c`)
  - `GXC_SAF_large_effect = yes`
  - `GXC_GIM_large_effect = yes`

### The Death of Governor Yin Ji — `GXC.earlygame.705` (L7855)

**GXC.earlygame.705.d**
Governor Yin Ji, appointed by the Guangdong Clique to oversee the completion of Guangxi's Reconstruction, has died of illness. A bright and ambitious young man born to a poor Hunan family, he entered military service under Chen Zhaotang (a subordinate of Viceroy Cen Chunxuan) and fought rebels in Guangxi. He became a favourite of Chen, which allowed him to attend the Guangzhou Military Academy in 1905. There he befriended Deng Keng, but surrendered rather than fight during the Second Revolution.

He then became a soldier under Lu Rongting during the National Protection War. He and his troops entered Guangxi while marching behind Lu Rongting's forces on the way to Changsha, and after Yuan Shikai's death Yi was sent as Lu's emissary to negotiations with President Li Yuanhong. By then however, the Guangxi Clique began to distrust him as a non-Guangxi native and he was sidelined.

Yi then entered the service of the Guangdong Army, serving under Hong Zhaolin. An apparently popular officer while stationed in Chaomei, he nevertheless came into conflict with Hong and was forced to leave. During the 1920s, both the Beiyang and Guangzhou governments courted him and he decided to side with Chen Jiongming but his rivalry with Hong forced him to retire even before 1925.

As governor, he has been a reliable administrator, noted for his public works and charity projects which has helped him shore up his position despite being an outsider. He was still reliant on Yue Army support to maintain his rein, but this was decreasing by the time he suddenly died of illness.

His death leaves little excuse for the Yue Army to maintain their occupation, with reconstruction mostly complete the Guangxi establishment has sought to elect Lin Hu as his replacement. General Liu Zhenhuan would likely be the closest thing to extending the status quo, though Chen Qiyou and PIP leadership have proposed Lei Rongke, the civilian PIP mayor of Nanning installed.

- **Alright, it seems Guangxi is ready for Federal rule under Lin Hu.** (`GXC.earlygame.705.a`)
  - `GXC_SAF_medium_effect = yes`
  - `UPC_sub_enthusiasm_medium_effect = yes`
- **With our help General Liu could win the election and complete the mission.** (`GXC.earlygame.705.b`)
  - `GXC_YUE_medium_effect = yes`
  - `GXC_DSP_small_effect = yes`
  - `UPC_add_enthusiasm_small_effect = yes`
- **Lei Rongke will be the symbol of a new, brighter future for Guangxi.** (`GXC.earlygame.705.c`)
  - `GXC_PIP_medium_effect = yes`
  - `UPC_add_enthusiasm_medium_effect = yes`

### The Election of County Magistrates — `GXC.earlygame.706` (L7887)

**GXC.earlygame.706.d**
The County Magistrates are an essential part to Chen Jiongming's vision of Federalism. Serving as the Executive Branch of each county, Chen put special emphasis on their training and selection - tasking them with suppressing "local evildoers", resolving gentry-peasant disputes, enforcing compulsory education, promoting the local economy, managing local militias, and implementing political reforms.

This programme is hardly unique to Chen, indeed leaders across the national and the political spectrum have emphasised the county's role in the nation's revival. They all have encountered similar problems: corruption, incompetence, and a lack of funding for training and oversight. Chen has sought to address this by having trusted officials go from county to county to conduct audits and crack down on the practice of grain tax-farming schemes.

As Chen attempts to revitalise the magistrate system across Liangguang, a familiar debate has followed. Initially, Chen had sought the direct election of magistrates but in 1920 he ended up implementing a compromise system where county assemblies would nominate a list of three candidates who the Governor would then choose from. The election of county magistrates, traditionally appointed by the Governor, was nevertheless unprecedented at the time. There were quite a few accusations of electoral fraud, which Chen deferred to the newly empowered local judiciary (Fanyu county in particular gained notoriety for declaring elections invalid twice in a row) to resolve, but the Federalists viewed the elections as a success despite difficulties caused by war (Chen was in Nanning on a campaign)

In 1920, an attempt to implement direct elections was shot down by Chen's allies in a tight assembly vote. In the leadup to these fresh county elections, a new movement to implement direct elections has emerged. If implemented, its proponents say it would be a victory for democracy, but some argue that it will simply empower local elites.

- **How can a Governor away on military campaigns select our magistrates?** (`GXC.earlygame.706.a`)
  - `GXC_GIM_medium_effect = yes`
  - `GXC_SAF_small_effect = yes`
  - `GXC_DSP_small_effect = yes`
- **With electoral fraud an issue, surely the Governor ought to have some say?** (`GXC.earlygame.706.b`)
  - `GXC_YUE_medium_effect = yes`
  - `GXC_PIP_small_effect = yes`
  - `GXC_CMC_small_effect = yes`

### The Guangzhou City Government — `GXC.earlygame.707` (L7913)

**GXC.earlygame.707.d**
In 1921, Chen Jiongming penned the Guangzhou provisional city charter, placing the city directly under the Provincial Government. The city was to be led by a 7 person executive committee headed by the mayor and 6 commissioners for finance, safety, education, health, public works, and utilities. A 30 person municipal advisory council was also to be created with 10 appointed by the governor, 10 elected by the public, 3 by the chamber of commerce, 3 by labour organisations, and 1 each by educational, medical, engineering, and legal professional groups.

The mayor was supposed to be elected democratically, but the commissioners were to be appointed by the governor upon advice by the mayor - controversial among many democrats who wanted the committee fully elected. Chen Jiongming however argued that this system was hardly unprecedented and in any case the provisional charter was to be a five year teaching tool: afterwards they could always revise it.

The Provincial Assembly raised objections to charter however, passing its own version of the charter and expressed frustration over being treated as "if they were five years behind their compatriots in rural counties (who were allowed to elect their magistrates) with respect to political awareness and intelligence." Despite these protests, Chen pressed on and implemented his charter regardless.

The subject ultimately rendered moot. Across the next 15 years, there was never a democratically elected Mayor - Chen appointed Sun Yat-sen's son Sun Fo as Mayor, the KMT regime appointed their own mayors, and then the Germans appointed Chen Lianbo, who remains the incumbent. Chen Jiongming has promised the mayor stability, but his erstwhile ally Zhang Junmai has emerged as a vocal critic of the system, arguing that since the Mayor and Commissioners all appointed, they are all basically bureaucrats. He has demanded elections for the entire committee and council, ruffling feathers even if Mayor Chen himself is likely to win reelection.

- **We already made a deal with Chen Lianbo and the municipal government.** (`GXC.earlygame.707.a`)
  - `GXC_CMC_large_effect = yes`
  - `GXC_YUE_medium_effect = yes`
  - `add_stability = 0.03`
- **A revision to the city charter is a decade overdue.** (`GXC.earlygame.707.b`)
  - `add_political_power = -25`
  - `add_war_support = 0.03`
  - `GXC_DSP_medium_effect = yes`
  - `GXC_PIP_medium_effect = yes`

### Democratic Education in Liangguang — `GXC.earlygame.708` (L7940)

**GXC.earlygame.708.d**
Perhaps Chen Jiongming's proudest accomplishment during his rule in the 1920s was the establishment of an independent educational system. Chen opposed the KMT's party-ification of education and the late Qing reformers' efforts to imitate Meiji Japan's system, arguing that "education is basic to the reconstruction of a nation. Under normal conditions, a healthy nation should devote considerably more than half of its annual expenditures to education...every penny we save will be returned to the public for the reform of education."

The traditional department of education was abolished in favor of a nonpartisan provincial educational committee tasked with developing and managing a provincial educational system. The committee was to include four gubernatorial appointments and four elected by the Presidents and Professors of higher educational institutions and despite the controversial influence of syndicalists like Chen Duxiu, the Governor viewed the project as a success.

To ensure its financial independence, he and the committee sought to raise money for an endowment but failing to do so they instead settled on allocating a portion of stable revenues such as tobacco, spirits, and land deeds taxes to fund provincial education. The provincial constitution even included a section that said no more than 30% of the annual budget could be spent on military affairs and at least 20% had to be spent on education.

Zhang Junmai and his allies have praised these efforts, but have also expressed the need of democratic education. They argue that the Chinese race is democratic by nature but needs reinforcement to appreciate political democracy rather than benevolent dictatorship, a need greater than combating illiteracy. Taking a quasi-religious tone, these intellectuals and men like them have made it their mission to "enlighten the masses", even comparing themselves to early Christians in their perseverance.

- **Well surely teaching democracy is part of civics?** (`GXC.earlygame.708.a`)
  - `GXC_DSP_medium_effect = yes`
  - `add_war_support = 0.03`
- **We ought to keep education strictly non-partisan.** (`GXC.earlygame.708.b`)
  - `add_political_power = -25`
  - `GXC_PIP_medium_effect = yes`

### Warring Factions in Eastern Guangdong — `GXC.introgame.002` (L135)

**GXC.introgame.002.d**
Eastern Guangdong has severely fragmented over the years, never quite healing from the conflicts of the 1920s. The furthest from the Young Guangxi Faction's centre of power in Nanning and bordering both the League and the MinGan insurgency, the Young Guangxi Faction's grip is weakest there, allowing for local factions to swell in size.

To the northeast is Shen Hongying and his Shen Army Faction, ruling from the city of Shaoguan. An ambitious Old Guangxi Clique warlord installed by Sun Chuanfang as Governor of Guangdong, he lost the power struggle for Liangguang with the Young Guangxi Faction of the Old Guangxi Clique in 1932 and was ejected from his traditional base in Guilin.

Shen now manages two loyalties. Forced to bend the knee to Lu Rongting's sons Lu Yuguang and Ma Ji, he retains considerable autonomy thanks to the patronage of Marshal Sun who uses him to retain influence over Liangguang during the Southern Zhili's power struggle with the North. Ma Ji, for his part, was a former lieutenant of Wu Peifu, successfully brokering an alliance with the North for his father to counteract the South. This proxy battle has prevented League forces from re-entering Guangdong, but the lack of cooperation has also allowed MinGan insurgents (who do not respect provincial borders) to infiltrate the area.

To the southeast are a string of Old Guangdong Clique (Yue Army) warlords, hostile to both Old Guangxi factions. Mayor Chen Lianbo recruited the exiled Chen Jiongming, former Governor of Guangdong, to raise an army to protect Guangzhou's autonomy, and Chen once again proved adept at gathering forces around his native Haifeng county. Chen has decided to remain mostly in Guangzhou as a Senator, leaving Ye Ju to manage this coalition of Yue warlords, including Yang Kunru of Huizhou and Hong Zhaolin in Chaomei. They are hardly alone however, with socialist peasants under Peng Pai and his Farmer's Association continuing to fight a brutal insurgency against the Yue-aligned gentry.

- **Lu Yuguang has arrived in Shaoguan to soothe tensions with Shen.** (`GXC.introgame.002.a`)
- **Chen Jiongming tours the southeast to rally Yue Army loyalists.** (`GXC.introgame.002.b`)
- **Peng Pai sends messengers to MinGan to coordinate operations.** (`GXC.introgame.002.c`)

### Anti-Concessionist Violence in Canton — `GXC.introgame.003` (L186)

**GXC.introgame.003.d**
The ZheGan railway project, meant to be the ultimate showpiece of Sino-German cooperation, has utterly backfired. The AOG moved to consolidate control over many smaller railroads with the help of corrupt Zhili officials, giving them de facto control over what was supposed to be an equal partnership and prompting massive anti-concessionist protests around the country. This has triggered a greater wave of dissent across the nation as the Chinese people's repressed discontentment over economic inequality, Zhili authoritarianism, and continued foreign imperialism exploded into the open.

In Guangzhou, this has manifested in attacks against the merchants, who are seen as compradors for foreign conglomerates. The merchant elite, who have ruled Guangzhou since the German withdrawal in 1928 have called on Mayor Chen Lianbo to deploy his so-called Merchant Corps to restore order in the city. This paramilitary, initially formed to protect merchant interests from roving warlords and revolutionaries in the city, were reformed and turned into Chen's enforcers.

While effective in breaking up smaller strikes, the turmoil engulfing the city has not been seen since the 1925 Canton-Hong Kong Strike. The Kuomintang, Chinese Syndicalist Party, and various anarchist groups are said to be stoking unrest through their agents in urban unions, but the tremendous outpouring of fury against foreign concessions indicates much deeper-rooted anger than all of them combined could muster on their own.

Anti-concessionist beliefs extend to the intellectual class as well. Progressives and other members of the centre-left, most notably the Chinese Renaissance Society and the Public Interest Party, have also denounced the AOG. Dissatisfied with the reactionary warlords and conservative merchant government, they have begun to call for peaceful but decisive reforms in the Chinese political system. Their influence provides a distinct tug on student groups, pulling against more radical voices.

- **The radicals' demands for armed revolution inflame the masses.** (`GXC.introgame.003.a`)
- **The reformers' calls for measured changes take root among the protesters.** (`GXC.introgame.003.b`)

### Black Monday Devastates Canton — `GXC.introgame.007` (L358)

**GXC.introgame.007.d**
The precise cause of Black Monday is being debated and will probably be an extremely contentious topic in history books, but what is indisputable is the devastation it has wrought on the global economy. With the American economy still sluggish, the collapse of yet another vital Chinese trade partner has caused the shares sold at the Shanghai Stock Exchange to plunge in value.

Guangzhou (often referred to as Canton by Westerners) has been severely affected by the crisis. The so-called "Canton System" basically funneled all of China's exports through Guangzhou for a century, and while the bulk of international trade has since moved north to Jiangnan, the collapse of exports has nevertheless caused deleterious effects up and down the Pearl River.

Already dealing with simmering unrest, the collapse of the economy has knocked over a major pillar of stability in Guangzhou. Wealthy Cantonese merchants and business tycoons often use their lavish wealth to fund major charities and public projects in Guangzhou, and with them forced to cut back on their patronage, public unrest is multiplying. The workers, many already on strike in protest of concessionist policies, are now on the border of revolt as factories, dockyards and banks close. Students too, fearing for their economic future, see little point in returning to their classrooms after weeks on the streets protesting, further unsettling political stability in the city.

Most concerning for Chen Lianbo's "Merchant Government" however, is the impact the plummeting budget will have on their military. The Canton Merchant Corps, even after expansion, was never truly enough to do more than police the city. Fearing a second Guangxi occupation after the German withdrawal in 1928, Chen rushed to hire a slate of mercenaries, ex-warlords, and ultimately even KMT defectors to form an army to defend Guangzhou and outlying areas from warlords and socialist insurgents. Without money, he will have little to keep them loyal.

- **The Merchant Corps will simply have to step up and defend the city.** (`GXC.introgame.007.a`)
- **The Merchants will need to cough up money for the common good.** (`GXC.introgame.007.b`)

### Turning Point in Guangzhou — `GXC.introgame.010` (L481)

**GXC.introgame.010.d**
Whatever sense of law and order previously held in Guangzhou has bottomed out. With news of Chen Mingshu and Li Zongren's advances quickly making rounds across the two provinces, radical sleeper cells have awakened. KMT and CSP-backed strikers have paralysed the city in an eruption of rioting, joined by students and other protesters taking to the streets.

As the rabble begins to push back police forces, the Merchant Corps militia, and even military forces deployed against them, KMT sympathisers within the Guangdong Army have begun to plot against the government. At the centre of the conspiracy is Chen Jitang, a right-wing Cantonese regionalist who had defected to the winning side all those years ago and now must find common ground with the socialist agitators he betrayed.

Elsewhere in the city, Mayor Chen Lianbo was hoping to receive a show of support when he convened the Provincial Assembly but found himself walking into another headache. He was met by Senator Chen Jiongming, who demanded the floor immediately - brushing aside decorum and his political rival: Political Science Clique affiliated politician, former gubernatorial candidate, loose ally of Mayor Chen, and now Speaker of the Assembly Lin Zhengxuan.

Senator Chen's "proposal", is to have him be elected once more as Governor by the assembly and using that power he will secure the province amid the chaos. He promises to respect the power of the assembly and a host of other democratic reforms in exchange for the Mayor's endorsement, but to Mayor Chen, the "offer" may as well be at gunpoint. Though the Senator has long retired from military affairs, it is well known that he commands the loyalty of a large segment of the Guangdong Army - who are certainly on the move anyway at this point.

With bullets flying in all directions, neutral and opportunistic officers are likely trying to figure out which side is the strongest. There is little time to waste for any side, though negotiations are expected to be dragged out.

- **Chen Jiongming is named Governor by a divided assembly and a reluctant Mayor.** (`GXC.introgame.010.a`)
  - `custom_effect_tooltip = GXC.introgame.010_UPC_tt`
  - `set_country_flag = GXC_introminigame_choose_UPC_side_flag`
- **Chen Lianbo, seeing the assembly deadlocked, leaves to reassert control on his own.** (`GXC.introgame.010.b`)
  - `custom_effect_tooltip = GXC.introgame.010_NPA_tt`
  - `set_country_flag = GXC_introminigame_choose_NPA_side_flag`
- **Chen Jitang rapidly orchestrates an armed putsch amid stalled assembly negotiations.** (`GXC.introgame.010.c`)
  - `custom_effect_tooltip = GXC.introgame.010_KMT_tt`
  - `set_country_flag = GXC_introminigame_choose_KMT_side_flag`

### The Liangguang Economic Outlook — `GXC.introgame.400` (L2340)

**GXC.introgame.400.d**
In the aftermath of Black Monday, a collection of leading Liangguang scholars, economists, and bankers have presented their grim but honest report to [GXC.GetLeader], outlining the rapidly worsening economic situation in the two provinces. Heading the commission are leading educator and former diplomat Zhu Jiahua as well as bankers Zhang Gongquan and Chen Lianzhong, three of the largest names in Guangzhou politics.

The two provinces have hardly had time to recover from the fighting during the early warlord era, enjoying just four years of relative calm after Lu Rongting established his hegemony in 1932. Banditry and piracy was rampant, forcing local towns, gentrymen, and merchants to expand militias, draining local coffers and reducing commerce. With the cost of doing business rising and exports falling from the Great Depression, the economy was especially vulnerable to further downturns.

Black Monday has hit Guangdong's silk industry particularly hard, already struggling from the impact of the Great Depression on China. At the start of the decade, there were hundreds of silk firms employing over two million workers. Now, there are fewer than a hundred and all but half a dozen are on the verge of bankruptcy. The rapid decline in a traditional Chinese industry is seen by some as an indictment of the emotionless materialism of capitalism, and others as a symbol of Chinese backwardness.

The societal impact of Black Monday has also been severe. Average incomes in Guangdong (a comparatively wealthy province) have plunged to nearly a third of what they were in 1930 and are worsening. Families are said to be selling excess children and unemployed young men are joining bandit groups and "bandit" insurgencies. Anti-Concessionist, anti-capitalist, and anti-establishment sentiments have been on the rise, threatening further social chaos.

- **The banditry plaguing the interior must be stopped!** (`GXC.introgame.400.a`)
- **It is time to condemn the foreign capitalists who exploit us!** (`GXC.introgame.400.b`)
- **We must save Guangdong's traditional industries!** (`GXC.introgame.400.c`)

### The Guangzhou Federalist Conference — `GXC.midgame.600` (L14740)

**GXC.midgame.600.d**
With Liangguang now firmly under Chen Jiongming's thumb, the Governor has turned his attention to national matters. Inviting Federalist figures from across the nation, Chen and his allies have made their ambitions clear to the entire nation: to rebuild the seemingly dead Federalist movement and establish a new national government in Guangzhou.

This Conference is somewhat of a spiritual successor to the series of Federalist conferences held in the 1920s, most notably during Hunan's Constitutional drafting in 1920, and the 1922 "Conference on Public Affairs" in Shanghai held by various civic organisations.

Relative to Guangdong, Chen himself hosted two conferences in Shantou in 1924. The May conference revolved around handling the Kuomintang and included representatives from the Anhui, Zhili, and northern Federalist factions. The second, in November, was grimmer in tone - held after the Merchant Corps incident and included representatives from Jiangxi, Hunan, Fujian, and Yunnan. There, the fateful decision not to attend the 1925 Beijing Reunification Conference and to launch an ultimately doomed campaign against Guangzhou was made. And of course, the Public Interest Party was founded in San Francisco in 1925 in a separate conference.

Thus, conferences such as these have had a sizable impact on the historical Federalist movement, and this one will likely be no different. Hosted under the banner of the "Grand Republican Alliance", most of the parties in attendance are Liangguang based: Zhang Junmai's DSP, Chen Lianbo's AACSG, and of course Chen Jiongming's PIP. Whether deliberately or not, other Federalist groups such as Tang Jiyao's People's Government Party, Chu Fucheng's Zhejiang Autonomy Movement, Zhao Hengti's People's Renewal Society, Xiong Kewu's Provincial Federal Autonomy Preparation Office, and various independent Federalists like Zhang Taiyan sent observers but were instead sidelined by Chen.

- **Truly a moment for Chen Jiongming to shine!** (`GXC.midgame.600.a`)
  - `GXC_YUE_medium_effect = yes`
  - `GXC_PIP_medium_effect = yes`
  - `GXC_GIM_medium_effect = yes`
- **A show of unity by all Federalists left in China!** (`GXC.midgame.600.b`)
  - `GXC_DSP_medium_effect = yes`
  - `GXC_CMC_small_effect = yes`
  - `GXC_SAF_small_effect = yes`
  - `GXC_PIP_small_effect = yes`
  - `UPC_add_enthusiasm_medium_effect = yes`

### The Guangzhou Federalist Government — `GXC.midgame.601` (L14781)

**GXC.midgame.601.d**
The Federalist Movement, which most thought had faded into irrelevance after the early 1920s, has returned. Led by Guangdong Warlord Chen Jiongming and his "Grand Republican Alliance" of various Federalist parties, they have gathered various intellectuals and representatives from southern provinces to Guangzhou for several weeks of discussion. While the debate is expected to be lively, the outcome is foregone: at the end of it "Governor" Chen Jiongming will become "President" Chen Jiongming of a new rival government in the south. How long this one will last will likely be determined on the battlefield.

- **Our representatives there will keep an eye on the situation.** (`GXC.midgame.601.a`)
- **A secessionist movement rears its ugly head.** (`GXC.midgame.601.b`)
- **A brilliant success for Chen Jiongming!** (`GXC.midgame.601.c`)

### Chen's National Reconstruction Plan — `GXC.midgame.602` (L14820)

**GXC.midgame.602.d**
The first major topic discussed was Chen Jiongming's Plan for National Reconstruction. Largely similar to the one he published in May 1922, on the eve of war between him and Sun Yat-sen, it outlines a moderate Federalist future for China - especially compared to radicals like Zhang Taiyan who sought the effective dismantling of the central government.

Modelled after the American government, Chen's republic would share power between the provinces (which would remain the same as the current ones). The provinces would elect senators to present provincial interests, and a house of representatives would be drawn from local bodies to represent the interests of the people. The central government will have exclusive domain over the military, national security, and foreign relations, but provinces will not be responsible for supporting armies and military and civilian administration will be strictly separated. Finances would be divided between the central government and provincial governments, and responsibilities over the judiciary, education, industry and communications are to be decided at a later date.

The most radical departure from his 1922 is how to achieve their goal. At the time, Chen proposed three steps for unification. First, that all provinces should commit to achieving that Federalist vision. They would then send representatives to a conference to draft a final version. Finally, reunification would then be achieved through the voluntary creation of a Federation. He also proposed Sun Yat-sen and Duan Qirui as the top candidates for President and Vice President (Translator's Note: Chen took pains to avoid using the title of President, preferring the use of Chief Executive, but for ease we will exclusively use President).

The failure of negotiations in 1923 and unification by force in 1927 largely discredited that approach, and all can agree force of arms will likely be required. And everyone knows who is the top candidate for President in [GetYear].

- **This plan will surely encourage the cooperation of the provinces!** (`GXC.midgame.602.a`)
  - `GXC_PIP_medium_effect = yes`
  - `GXC_SAF_small_effect = yes`
  - `UPC_add_enthusiasm_small_effect = yes`
- **It is high time that we woke up to the reality of China's situation.** (`GXC.midgame.602.b`)
  - `GXC_YUE_medium_effect = yes`
  - `UPC_sub_enthusiasm_medium_effect = yes`

### The DSP's Ten Point Programme — `GXC.midgame.603` (L14847)

**GXC.midgame.603.d**
The DSP, other groups, and various independents who recently joined the GRA (most of them veterans of the Federation of Chinese Democratic Parties which sought to encourage democracy from within the Zhili government in the early 1930s), drafted a Ten Point Programme for the new Guangzhou Federalist Government. Opening with a preamble about unity, the points include vows to:

1. Resist foreign imperialism and totally recover China's territorial integrity - opposing compromise with foreign powers.
2. Realise the spirit of multi-party democracy and prepare for the drafting of a constitution.
3. Strengthen internal unity and resolve inter-party conflict.
4. Assist the GRA in executing their Plan for National Reconstruction.
5. Firmly establish unity of national authority and properly divide central and local power.
6. Ensure the armed forces belong to the nation and are loyal to it rather than military or regionalist cliques, and prevent its use to resolve domestic disputes.
7. Carry out rule of law and protect the people's freedoms of life, property, and person from illegal punishments.
8. Respect intellectual and academic freedom, particularly of legal speech, publication, assembly, and associations.
9. Emphasise non-partisanship in the military, schools, the government, and public finances. Officials should be selected on the basis of moral character and ability.
10. Vigorously carry out economic, administrative, and supervisory reforms to promote economic reconstruction.

There has been some debate over its pending publication. Drafted by an independent, Zhang Junmai and other DSP leaders have hesitated in publishing the entirety of the 10 Points, fearing some of it may cause the Yue Army and other Warlords to view them as a threat. But many of the more idealistic independents demand it be published in full lest they walk out. A compromise has been proposed, which is to publish it anonymously under the defunct FCDP label.

- **The authorities be damned, let them know what we stand for!** (`GXC.midgame.603.a`)
  - `GXC_DSP_large_effect = yes`
  - `UPC_add_enthusiasm_large_effect = yes`
- **Hiding behind anonymity, the democrats raise their points in full.** (`GXC.midgame.603.b`)
  - `GXC_DSP_medium_effect = yes`
  - `GXC_CMC_medium_effect = yes`
  - `UPC_ctr_enthusiasm_medium_effect = yes`
- **Pragmatic self-censorship allows for stability and diplomacy.** (`GXC.midgame.603.c`)
  - `GXC_YUE_medium_effect = yes`
  - `GXC_PIP_medium_effect = yes`
  - `UPC_sub_enthusiasm_medium_effect = yes`

### Federalist Flags and Symbols — `GXC.midgame.604` (L14882)

**GXC.midgame.604.d**
While the Guangzhou Federalist Government officially flies the Five Races Under One Union Flag of the 1911 Republic, for easier identification, party flags often fly alongside it. Like most things with the Federalist movement, even the flag did not come easily.

While in exile in Japan, Tongmenghui leaders began debating over a party flag. Two of the finalists were the White Sun, Blue Sky, and Wholly Red Earth flag (a modification of Lu Haodong's design) and the blue, white and red "Jing" flag designed by Liao Zhongkai. The "Jing" character (which resembles a tic-tac-toe board) is the symbol of the traditional well-field system in China - for every eight plots of individually owned land, the middle ninth one would be tilled for the common good (or the local lord). Centuries later, it became a symbol of communicable solidarity.

Sun Yat-sen strongly supported the White Sun, Blue Sky flag and demanded its adoption - triggering a bitter, prolonged fight between the exiled revolutionaries. In the end, the issue was tabled though Sun would end up adopting the White Sun as his party flag. For his opponents within the Tongmenghui, the incident became symbolic of Sun's early authoritarianism. The Federalists would ultimately adopt the Jing Flag - the PIP (and now the GRA) would adopt it as their party flag and Chen Jiongming would use a variant for his Marshal's flag.

The Democratic Socialist Party also adopted a flag with the Jing symbol. A "bright red, pure white, and iron black" party flag with a green Jing emblem at its centre, the red is said to represent warm compassion, white for openness and social justice, and black for firm will and discipline. The green Jing symbol represents the well fields, "which are the kind of socialist system inherent in our country", with green symbolising peace. Thus, they say, the flag embodies the party's goal to realise moderate socialism.

- **An uplifting symbol of human solidarity that transcends millennia.** (`GXC.midgame.604.a`)
  - `UPC_add_enthusiasm_large_effect = yes`
- **A tragic story about how easily people are torn apart by petty disputes.** (`GXC.midgame.604.b`)
  - `UPC_sub_enthusiasm_large_effect = yes`

### Constitutionalism Among the Federalists — `GXC.midgame.605` (L14906)

**GXC.midgame.605.d**
Constitutionalism is another major pillar of the Federalist movement, though throughout Chinese it has not necessarily been synonymous with democracy. Chinese jurists have had a long, proud legal tradition including concepts such as "Xianfa", an ancient generic term for rules and laws before it became synonymous with "Constitution", and "Fa Tong" (lit. "law succession") which referred to rules set by a dynasty's founder which continued to be passed on through generations until the dynasty's end.

Constitutionalism was first embraced in the 1890s by the late-Qing reformists who sought to strengthen Qing institutions against foreign imperialism. They envisioned the Constitution as a set of rules that governed both rulers and their subjects, binding them together. Men like Liang Qichao made a major push for a constitutional monarchy in 1908, drafting a Meiji-style constitution, establishing provincial assemblies and limited elections and sparking decades of debate.

The 1911 Beiyang Republic began with a French 3rd Republic-inspired provisional constitution which sought to create a parliamentary republic. It was largely ignored by the increasingly powerful Presidents starting with Yuan Shikai, who in 1914 replaced it with a "New Constitutional Pact" that made him President for life. Not long after, he would attempt to make himself Emperor. His successor, Duan Qirui's attempt to redraft the provisional constitution triggered the Constitutional Protection War in 1917. In 1923, Cao Kun passed a significantly more liberal constitution, with guarantees for civil rights and blending centralisation and federalism, something renewed in 1929. But in both cases, the constitution was ignored when inconvenient.

Various provincial constitutions have been drafted in the south, though few were successfully implemented. Still, the dream of a constitutional government lives on, a point emphasised by conservative elements.

- **A lasting constitution is the only way that China can be brought to peace.** (`GXC.midgame.605.a`)
  - `GXC_CMC_medium_effect = yes`
  - `GXC_GIM_medium_effect = yes`
  - `UPC_ctr_enthusiasm_medium_effect = yes`
- **Respect for the constitution is the bedrock for Chinese Democracy.** (`GXC.midgame.605.b`)
  - `GXC_DSP_medium_effect = yes`
  - `GXC_PIP_medium_effect = yes`
  - `UPC_add_enthusiasm_medium_effect = yes`
- **We fight for a constitutional future, but must be practical about it until then.** (`GXC.midgame.605.c`)
  - `GXC_YUE_medium_effect = yes`
  - `GXC_SAF_medium_effect = yes`
  - `UPC_sub_enthusiasm_medium_effect = yes`

### Warlords, Regionalists, and Federalists? — `GXC.midgame.606` (L14942)

**GXC.midgame.606.d**
The third major component of the Federalist Movement gathered in Guangzhou are the Regionalists. While opponents of Federalism have long charged that the ideology is but a front for warlords to justify their defiance of the central government, the reality was and continues to be nuanced. Just as not every Federalist is a warlord, not every warlord is a Federalist.

While the idea of respecting provincial autonomy may be appealing to many provincial warlords, building a Federal government is controversial. China has traditionally been a centralist state in theory, even if in practice the autonomy of distant provinces has given rise to the proverb "Heaven is high and the emperor is far away." Federalism, particularly the more decentralist variants floated by Federalist thinkers, is seen by some as dividing the country - tantamount to treason.

Many warlords are ironically nationalistic or at least use nationalistic rhetoric, and ultimately desire a strong central government they are aligned with (if not a direct part of) and see themselves as agents for that government. Others are bound by personal or party loyalty and unwilling to defect to an unproven movement. To them, autonomy is a temporary (albeit indefinite) one, earned by their fidelity during uncertain times.

Among the Federalist warlords, many sincerely do believe that Federalism is the only way to truly repair China. Befitting of such a decentralised movement, plenty have come into violent conflict with one another - belying the notion of a unified Federalist front. Federalist ideas have been incorporated into other factions as well, further muddying the waters.

Among Chen Jiongming's government, not all of them are interested in fighting a war in the name of Federalism. Many Cantonese figures follow Chen due to personal ties while many warlords obey him due to his dominance over the south, but see little benefit in waging an offensive war.

- **May Chen Jiongming preserve the peace at home.** (`GXC.midgame.606.a`)
  - `GXC_CMC_large_effect = yes`
  - `UPC_ctr_enthusiasm_medium_effect = yes`
- **We hope that Chen Jiongming continues to respect our autonomy.** (`GXC.midgame.606.b`)
  - `GXC_SAF_large_effect = yes`
  - `UPC_sub_enthusiasm_medium_effect = yes`

### The Conference Closes — `GXC.midgame.607` (L14968)

**GXC.midgame.607.d**
As the Guangzhou Federalist Conference comes to a close, it is clear that the Federalist movement rests on three pillars: Democracy, Constitutionalism, and Regionalism. For the idealistic democrats, the Guangzhou Federalist Government is their chance to finally achieve some semblance of representative democracy in China. For the Constitutionalists, they are pinning their hopes on Chen Jiongming, a lawyer and long-time member of the Guangdong Provincial Assembly, to implement and respect a constitution once in power. For the regionalists, Federalism will ensure the voice of the locals will not be drowned out on a national level.

The Federalist movement has a spectrum of figures, some extremely vocal about their ideals while others much more pragmatic in their dealings. At the end of the day however, the new Guangzhou Federalist Government is expected to operate more or less the same way the old Guangdong government did. Chen Jiongming has gone from Governor to President after a conference vote with little opposition, the aging Cantonese businessman and revolutionary Chen Xiru (his de facto deputy) will likely become Governor of Guangdong.

While the Conference continues to try and define Federalism, beneath the varnish the government is held together by the might of the Yue Army, the Guangzhou bureaucracy, and aligned gentry magistrates. Like most warlords, Chen Jiongming is the indispensable centre of a web of personal connections and though he tries to cloak it with local assemblies and parliamentary process (whether for benevolent or manipulative reasons is up to interpretation), his word ultimately is the last one.

Still, that probably is still better than many warlords in China. And with how easily the theorists and thinkers are distracted or become out of touch with the reality on the ground, perhaps a strong hand is what is needed to keep the movement together and moving forward.

- **The magistrates and bureaucrats are what keep Guangdong going.** (`GXC.midgame.607.a`)
  - `GXC_GIM_medium_effect = yes`
  - `UPC_ctr_enthusiasm_medium_effect = yes`
- **The Yue Army and its officers keep the various warlords in line.** (`GXC.midgame.607.b`)
  - `GXC_YUE_medium_effect = yes`
  - `UPC_sub_enthusiasm_medium_effect = yes`

### Chen Xiru Passes Into the Night — `GXC.midgame.620` (L14996)

**GXC.midgame.620.d**
Though elected Governor by the Guangdong Provincial Assembly shortly after Chen Jiongming was sworn in as President of the Guangzhou Federalist Government, Chen Xiru never had the chance to take up the post. The elderly Cantonese gentleman passed away last night after a long battle with illness, having spent his last energies aiding Guangdong's reconstruction.

Chen Xiru was the heir to a wealthy overseas Chinese trader, and after growing up in Guangdong he started school in Hawaii before attending Yale. While in America, he became classmates with Sun Yat-sen and a friend of Tang Shaoyi, two men whose paths he would continue to cross into the Xinhai Revolution. He and his brother Chen Gengyu inherited his father's business empire, and they used it to sponsor various political factions in the new Republic.

Well respected within Cantonese circles, Chen Xiru was appointed by Chen Jiongming as civilian governor during the June 16th incident. His tenure was brief, and he fled into exile with Chen Jiongming to Hong Kong. Disillusioned, he nevertheless stuck by Chen in the name of protecting Guangdong. His elder son Chen Yongshan was also a Yale graduate and he served in the Yue Army, becoming director of Shijing Arsenal. In 1924, he was assassinated by a sniper in Macau. Chen's empire will likely be inherited by his surviving children.

Who will take his place as Governor of the Federalist government's most vital province is now an open question. With the DSP lacking the institutional power to run a credible campaign, President Chen is expected to nominate and easily get elected an insider. Vying for the job are two of his secretaries. Ma Yuhang has experience in diplomacy and finance, and is seen as the favourite of the Yue Army. Chen Qiyou has been tasked with organising the PIP. Less popular candidates include Qiu Jingyun, Chen Jiongming's advisor Chen Gongshou, a merchant leader seen as Chen Lianbo's proxy.

- **Ma Yuhang is one of Chen's older, better established protégés.** (`GXC.midgame.620.a`)
  - `GXC_YUE_large_effect = yes`
  - `UPC_ctr_enthusiasm_medium_effect = yes`
- **Chen Qiyou is younger and has more ties with the GRA.** (`GXC.midgame.620.b`)
  - `GXC_PIP_large_effect = yes`
  - `UPC_add_enthusiasm_medium_effect = yes`
- **Qiu Jingyun was the President's own mentor and continued counsel.** (`GXC.midgame.620.c`)
  - `GXC_GIM_large_effect = yes`
  - `UPC_sub_enthusiasm_medium_effect = yes`
- **Chen Gongshou would allow an outside voice while keeping matters in house.** (`GXC.midgame.620.e`)
  - `GXC_CMC_medium_effect = yes`
  - `GXC_DSP_small_effect = yes`
  - `GXC_GIM_small_effect = yes`
  - `UPC_ext_enthusiasm_medium_effect = yes`

### Chen Jiongming's Men — `GXC.midgame.621` (L15047)

**GXC.midgame.621.d**
Chen Jiongming commanded a wide range of friends, allies, and personal connections - something that has propped up his government and given life to his Federalist movement. But even as more join and his government expands, his core support network remains largely the same.

At the centre of his powerbase is his control over the Yue Army. The successor of his Xun Army (named after Huizhou), the Yue Army has evolved to something more than just a military force. Many of his top officers were also among his earliest followers, and their fidelity over the decades has given him a degree of security others lack. Of course, their loyalty has not been without question. While officers like Ye Ju and Ma Yuhuang, stood by Chen to the bitter end, officers like Xiong Lue, Weng Shiliang, Luo Xianxiang, and brothers Zhong Xiunan and Jingtang were willing to seek employment elsewhere.

And loyalty does not preclude independent action - after the June 16th Incident Chen Jiongming claimed the coup was plotted without his involvement: a dubious claim but supported to an extent by his multiple "retirements" where he would leave his army and they would operate seemingly without his direct management. Men like Hong Zhaolin, Yang Kunru, and Huang Dawei either were independent warlords to begin with or set up their own fiefdoms under him.

Chen Jiongming's civilian allies are similarly diverse, though virtually all of them share roots in the "Haifeng Clique" of early Chen Jiongming disciples from his home county. The various gentrymen (including his blood relatives) who backed Chen, such as Qiu Jingyun and Chen Yuebo, formed the Grain Industry Maintenance Association which has expanded as Chen's influence did. Various students that Chen organised in his early days like Chen Qiyou and Chen Yansheng, with the help of Hongmen and diaspora connections, have evolved into the Public Interest Party - an attempt at creating a modern political party to advance the Federalist movement.

- **The Yue Army will always be first and foremost.** (`GXC.midgame.621.a`)
  - `GXC_YUE_large_effect = yes`
- **The Public Interest Party will be Chen's legacy.** (`GXC.midgame.621.b`)
  - `GXC_PIP_medium_effect = yes`
  - `UPC_add_enthusiasm_medium_effect = yes`
- **Chen was born a gentryman-scholar, and remains one.** (`GXC.midgame.621.c`)
  - `GXC_GIM_medium_effect = yes`
  - `UPC_sub_enthusiasm_medium_effect = yes`

### The Makeup of the DSP — `GXC.midgame.622` (L15080)

**GXC.midgame.622.d**
The Democratic Socialist Party traces its roots (as do most non-Kuomintang, reformist parties) to the teachings of Liang Qichao, the late Qing dynasty reformist and Beiyang founding father. Some older members also are drawn from the various exile study associations at the turn of the century; many were former Political Science Clique affiliated moderates like Xu Fulin and Lin Zhengxuan.

At its centre is Zhang Junmai, a Liangist educated in Germany (where he first was inspired by the German SPD), and who has tried to consolidate power within the party around himself. Ideologically he has attempted to synthesise Eastern philosophy with Western political ideas (particularly Social Democracy), to limited effect.

Zhang views the party more as an intellectual elite (the successor to his National Renaissance Society) than a mass movement, hoping to influence policy through connections to intellectuals and warlords. The NRS's mission was to awaken China's national consciousness, harmonise society, and allow for the free development of the individual through the power of the nation and they have a history of collaborating with warlords like Sun Chuanfang, Chen Jiongming, and now they are said to be courting various regional warlords under Chen. Zhang also had a brief dialogue with the Young China Party (another Liangist splinter group) leaders such as Li Huang and Zeng Qi in the 1920s.

His fears of becoming a mere armchair intellectual and his authoritarian efforts to control his party has caused many of his peers to resent him and the party to shrink to mostly himself, his students, and a support base of foreign trained educators and middle-age moderates. Liberals like Luo Longji and socialists like Zhang Dongsun have bemoaned this trend, hoping for the DSP to adopt a more grass-roots friendly approach to propagating their beliefs. They have sought to capitalise on anti-concessionist trends, with leaders such as Zhu Qinglan and Luo Wengan speaking out against Japan and Germany.

- **Zhang Junmai, like Liang before him, is the movement's guiding hand.** (`GXC.midgame.622.a`)
  - `add_political_power = 25`
  - `GXC_DSP_medium_effect = yes`
  - `UPC_ctr_enthusiasm_medium_effect = yes`
- **By educating the warlords, the DSP can concretely influence policy.** (`GXC.midgame.622.b`)
  - `add_stability = 0.03`
  - `GXC_DSP_small_effect = yes`
  - `GXC_SAF_small_effect = yes`
  - `GXC_YUE_small_effect = yes`
  - `UPC_sub_enthusiasm_medium_effect = yes`
- **A modern party requires mass appeals to nationalism and socialism.** (`GXC.midgame.622.c`)
  - `add_war_support = 0.03`
  - `GXC_DSP_large_effect = yes`
- **The DSP's wide range of connections allows it to build a working coalition.** (`GXC.midgame.622.e`)
  - `GXC_DSP_medium_effect = yes`
  - `GXC_CMC_medium_effect = yes`
  - `UPC_add_enthusiasm_medium_effect = yes`

### Old vs New Federalists — `GXC.midgame.623` (L15126)

**GXC.midgame.623.d**
The Federalist movement can be broadly divided into two groups of factions, those mostly founded and active prior to the Zhili unification and those whose mindsets were molded afterwards.

The original federalist movement active in the early 1920s was shaped by the civil war and the seemingly intractable divide between North and South. With the provinces drifting apart from one another and with no military unification in sight, the emphasis of this early phase of Federalism was on finding a diplomatic solution to the crisis. Federalism in this era was focused on bringing constitutional democracy locally, with the aspiration of the provinces reuniting through a negotiated federation.

The Zhili's successful unification after the Northern Expedition changed that calculus, and with national reunification no longer in doubt (at least on paper) and the Cao Kun constitution promising a federal division of power and democratic reforms (also on paper), the later Federalist movement shifted towards liberalising Beiyang on a national level. Regionalism began to be heavily criticised as unpatriotic amid threats of foreign imperialism and synonymous with the warlord era, causing the provincial autonomy aspect of Federalism to be de-emphasised in favor of implementing democracy and constitutionalism.

The PIP and DSP were both founded after 1928, and their leaders were active in both eras of the Federalist movement. However, Chen Jiongming and his allies are more tied down to the powers that be and are more regionally based, causing the PIP to appeal more towards the first camp. For Zhang Junmai and his allies, their lack of institutional power and the geographic dispersal of their members has seen the DSP trend towards the latter. They also have a freer hand in calling for radical changes to the socio-economic system since they are not weighed down by the practical realities of ruling. Both sides are expected to find additional allies as the Federalist government expands.

- **The Old Federalists stay true to the original purpose of the movement.** (`GXC.midgame.623.a`)
  - `GXC_PIP_medium_effect = yes`
  - `GXC_YUE_medium_effect = yes`
- **The New Federalists reflect changing values among Chinese intellectuals.** (`GXC.midgame.623.b`)
  - `GXC_DSP_medium_effect = yes`
  - `UPC_add_enthusiasm_medium_effect = yes`

### Finding Funding for the DSP — `GXC.midgame.624` (L15153)

**GXC.midgame.624.d**
While socialists have long dreamed of a society that no longer needs money to function, at least for this era the DSP will need funding to survive. Scraping together a living has always been a concern for the intellectual class; they often had to be either independently wealthy, prolific and famous enough as writers to gain a decent following or most likely receive the patronage of powerful people. As a consequence, political newspapers in China have frequently sprouted up and ceased publication as political tastes change.

Being an intellectual(s) publishing a (likely transient) newspaper is one thing, but being an organised political party is another. The Federation of Chinese Democratic Parties learned this the hard way, with the loose coalition struggling to finance themselves, much less pay for the Federation. Only Huang Yanpei of the CNDCA seemed to actually pay money for the FCDP, with the others being perennially cash-strapped.

That was during peacetime. With a renewed era of conflict, many intellectuals are struggling to make ends meet, much less pay party dues or purchase party magazines. The PIP is effectively supported by Chen and his wealthy supporters, and the GRA operates as an extension of the PIP. The DSP has become effectively the only other true political party in the Alliance (though various interest groups like the AACSG endure) in part because it does have enough funding to continue operating continuously.

This is certainly helped by Zhang Junmai's extremely wealthy family. His brother Zhang Gongquan serves as the general manager of the Bank of China - one of the two largest in the nation. His sister Zhang Youyi is also a prominent businesswoman who has aided her brother in managing DSP finances.

Of course, the FCDP was also notorious for taking money from slush-funds from various warlords hoping to undermine the central government. Whether or not the DSP has continued that practice remains to be seen, though Zhang has been seen meeting with plenty.

- **Who would have ever thought socialists and bankers could get along?** (`GXC.midgame.624.a`)
  - `GXC_DSP_medium_effect = yes`
  - `GXC_CMC_medium_effect = yes`
  - `UPC_ctr_enthusiasm_small_effect = yes`
- **There is nothing wrong with discussing politics with local politicians.** (`GXC.midgame.624.b`)
  - `GXC_DSP_small_effect = yes`
  - `GXC_SAF_medium_effect = yes`
  - `UPC_sub_enthusiasm_medium_effect = yes`

### Labour Issues Linger in Liangguang — `GXC.midgame.625` (L15182)

**GXC.midgame.625.d**
Though the Kuomintang and other revolutionaries were routed during the Liangguang civil war, the social and political tensions it caused endures. Socialist insurgents in the countryside have gone underground, organising armed cells that terrorise the local gentry. In the cities, radical unions have not stopped trying to disseminate anti-capitalist literature. Led by KMT and CSP agents, disputes between the workers and their bosses have led to accusations of deliberate sabotage.

There is some hope for Liangguang to turn to a new page. Many peasants and workers, exhausted by years of conflict, have begun to turn away from revolutionary agitation and accept the status quo. New, more moderate unions and peasant groups focused on solely economic benefits for their members have begun to organise and take the place of their radical predecessors.

But the healing process is slow, and some fear labour relations may take more than a generation to recover. For many of the gentry, merchants, and political elites independent unions are nothing but trouble and ought to be banned in favor of yellow unions. In better times, Chen Jiongming was able to negotiate with Guangzhou's (predominantly anarchist) unions to resolve a series of strikes in 1922. Chen, while supporting the formation of unions and peasant groups, insisted vaguely that they be a "labour education movement" for the time being, which seemed to mean apolitical and refraining from using striking to settle grievances. His government, in return, would help ensure labour and capital remain harmonious.

Though awkward at times, DSP activists have sought to realise their party's vision and capitalise on the KMT's demise by influencing these unions, spurred on by Zhang Dongsun who argued that in addition to political parties, different interest groups must form a civil opposition by pursuing their own beliefs without yielding to the government or each other. How and if they plan to control this energy is another question.

- **Moderate, apolitical organisations will help educate the workers.** (`GXC.midgame.625.a`)
  - `add_popularity = { ideology = syndicalist popularity = 0.03 }`
  - `add_popularity = { ideology = radical_socialist popularity = 0.02 }`
  - `GXC_PIP_large_effect = yes`
  - `UPC_ctr_enthusiasm_medium_effect = yes`
- **But politics and economics are linked, and we must organise for both!** (`GXC.midgame.625.b`)
  - `add_popularity = { ideology = syndicalist popularity = 0.05 }`
  - `add_popularity = { ideology = radical_socialist popularity = 0.03 }`
  - `GXC_DSP_medium_effect = yes`
  - `UPC_add_enthusiasm_large_effect = yes`
- **Only properly vetted organisations can exist if we are to have class harmony.** (`GXC.midgame.625.c`)
  - `GXC_YUE_large_effect = yes`
  - `GXC_CMC_medium_effect = yes`
  - `GXC_GIM_medium_effect = yes`
  - `UPC_sub_enthusiasm_large_effect = yes`

### Federalism in Practice — `GXC.midgame.626` (L15222)

**GXC.midgame.626.d**
In 1926, the exiled Chen Jiongming wrote "A Proposal for the Unification of China", a book written in a mix of Chinese vernacular and classical styles that sought to outline the PIP's philosophical vision for China.

He argued that China is so large that it would be impossible to have genuinely representative elections by popular vote. Instead, he argued that organisations rather than individuals ought to be the foundation of China's political system, combining trade groups (a novel concept) with the more traditional representation in government by geographic subdivisions.

Geographically, Chen stated that China should be divided into four subdivisions: the village, the district, the county or city, and the province. Each of the five levels of government would have an executive, a legislative, and judicial branch and the Federal government would coordinate between them.

Implementing this vision has proven more difficult in practice. Chen preaches the need for a "bottom-up" approach, organising villages and districts into elected and self-governing committees that could police and tax themselves. However, many seem to follow the letter of the law more than the spirit. Chen was correct that China is quite accustomed to self-governance, but local elections often continue to be controlled by the local elites and their independence makes it difficult for the Federal government to influence them to behave otherwise.

On a larger scale, Chen's hopes that Guangdong could be an example for other provinces to follow has fallen short of expectations as well. Even provinces like the neighbouring Guangxi have proven extremely stubborn in their ways, with local warlords resisting reforms that inconvenience them.

Trade groups have also been content to carry on as they did, though they have proven more susceptible to influence by the intellectual elite. The slower progress on Federalism has left many optimists aghast, wondering if this is all they could reasonably expect.

- **These things are the way they are for a reason.** (`GXC.midgame.626.a`)
  - `GXC_CMC_medium_effect = yes`
  - `GXC_GIM_medium_effect = yes`
  - `UPC_sub_enthusiasm_medium_effect = yes`
- **We must be willing to apply pressure to speed things along!** (`GXC.midgame.626.b`)
  - `GXC_YUE_large_effect = yes`
  - `UPC_ctr_enthusiasm_large_effect = yes`
- **Change takes time, and patience is a virtue.** (`GXC.midgame.626.c`)
  - `GXC_PIP_medium_effect = yes`
  - `GXC_DSP_medium_effect = yes`
  - `UPC_ext_enthusiasm_large_effect = yes`

### Four Diseases Plaguing China — `GXC.midgame.627` (L15258)

**GXC.midgame.627.d**
Zhang Dongsun's political beliefs evolved over time. Initially inspired by the French Revolution, Zhang believed that civilisations undergo three phases of development. The first was one built on religion, custom, and superstition, which was then replaced by civilisations of liberty, competition, individualism, and nationalism. The third and final would be one founded on socialism and cosmopolitanism, which made society the basis for thought and morality. China, then, was trapped between the first and second phases, but he hoped the "spring rain of the Great War had germinated the seeds of a new civilisation", and hoped to bask in the "sunshine of post-war revolutions".

Zhang began to retreat from more radical strands of socialism in favor of the more moderate guild socialism in the 1920s. Unlike many Western Marxists, Zhang became disillusioned with materialism, viewing socialism less on socioeconomic lens and more as a moral code and cultural orientation.

He diagnosed China as suffering from the four diseases of ignorance, poverty, soldier-banditry and foreign capitalism. Zhang argued for the need for the rise of a new class of capitalist financial lords (the "Caifa") to destroy or reform the warlords and build up China's economy. By this point, he had abandoned hope for a socialist world revolution, and instead believed China must undergo the same economic development the West did.

Still, he hoped that shortening the road to socialism could be possible still, even if there was no escaping the capitalist phase. He believed the workers would welcome this new bourgeoisie as they solve mass unemployment, and eventually this would allow for the formation of a strong proletarian class. This attitude drew significant criticism from syndicalists like Chen Duxiu, who castigated Zhang for belittling of the workers. But Zhang persisted, arguing that capitalism is mutually beneficial in the short term and would help import vital technologies China lacks.

- **Zhang Dongsun's views take root among many other intellectuals.** (`GXC.midgame.627.a`)
  - `GXC_DSP_large_effect = yes`
  - `GXC_CMC_medium_effect = yes`
  - `UPC_add_enthusiasm_medium_effect = yes`
- **Zhang is hated by conservatives and ridiculed by other socialists.** (`GXC.midgame.627.b`)
  - `GXC_YUE_large_effect = yes`
  - `UPC_sub_enthusiasm_large_effect = yes`

### The Federalist Civil Society — `GXC.midgame.628` (L15286)

**GXC.midgame.628.d**
A common belief across the Federalist movement is the need for civic groups independent of political parties and the government to represent specific societal needs and influence policy as outsiders. Indeed, the Beiyang political culture traditionally eschewed formal political parties, instead being organised around informal cliques that prized personal connections and individual respectability. Though some political parties such as the Progressive Party, Young China Party and in the Guangzhou scene the DSP and PIP have emerged - unlike Western parties they generally avoided mass movement in favor of serving as social clubs for like minded politicians. Many legislators continue to run as independents.

This has made scholarly and educational groups appealing, serving as a bridge between politicians and intellectual leaders. With no firm commitments required and individuals coming and going, groups like the Zhang Junmai's National Renaissance Society were able to exert their influence on culture, social discourse, and governance - a tradition the DSP continues.

Similarly, with many Chinese social and economic elites having ties abroad, the Chinese diaspora wields significant influence. Hongmen Societies funded the Tongmenghui and later aided in the formation of the PIP, in fact the PIP was formally established in San Francisco in the United States. Their exposure to foreign ideas and access to hard currency helps them shape developments at home.

Federalist scholars also speak highly of professional groups. These include agriculture, fishing, business, mining, education, legal, journalist, accounting, medical, and technical industries. Class tensions exist within these associations of course; with wealthier and specialised individuals tending to have great influence. The merchants and gentry have proven to be well organised in particular, leveraging their power to directly influence the government.

- **Our nation's thinkers help open our eyes to new possibilities.** (`GXC.midgame.628.a`)
  - `GXC_DSP_medium_effect = yes`
  - `UPC_add_enthusiasm_medium_effect = yes`
- **The diaspora helps expose our nation to new ideas.** (`GXC.midgame.628.b`)
  - `GXC_PIP_large_effect = yes`
  - `GXC_YUE_small_effect = yes`
- **Professionals remind us that society is more than soldiers and magistrates.** (`GXC.midgame.628.c`)
  - `GXC_CMC_medium_effect = yes`
  - `GXC_GIM_medium_effect = yes`

### Nationalism and Federalism — `GXC.midgame.629` (L15320)

**GXC.midgame.629.d**
Chinese leaders often found themselves trapped between their desire to protect and nurture their native regions with the growing popular desire for unity and nationalism in face of foreign threats. For Chen Jiongming, there was little contradiction in his love for Guangdong and the rising anti-concessionist nationalism in China. To him both were perfectly compatible, and he believed that the provinces ought to have primacy by default, especially when it comes to local matters.

Whereas many of his contemporaries believed the traditional state of Chinese affairs has always centred around the despotic Imperial Court, Chen wrote that the "totalitarian governments in China's past have been mostly ineffectual; the Chinese people were able to enjoy considerable freedom, and a strong tradition of self-government did exist in towns and villages across the land."

Though he acknowledged that human society cannot escape their political and economic environments, Chen argued that traditionally the government mainly focused on political affairs while the people's attention was on their own economic situation. Modern societies have moved in the opposite direction, with the people taking on greater self-government and the economy growing increasingly centralised. Thus, Federalism was simply realising and modernising the existing state of affairs, and he hoped for a utopian brand of internationalism in the distant future, where intellectuals peacefully transform mankind into a new world.

Nationalism also played a major role in the DSP, with Zhang Junmai making it one of the three main pillars of their party's programme. Responding to the same wave of Chinese nationalism, Zhang argued that a balance of Chinese nationalism at home and cooperating with the international legal/ethical order would protect China from foreign invasion. They saw nationalism as an instrument for which to transform Chinese society and guide the Chinese economy out of the binds of imperialism.

- **By empowering the provinces, we can build a modern democracy.** (`GXC.midgame.629.a`)
  - `GXC_PIP_medium_effect = yes`
  - `UPC_add_enthusiasm_medium_effect = yes`
- **Through the unity of the nation, we can rebuild China's strength.** (`GXC.midgame.629.b`)
  - `GXC_YUE_medium_effect = yes`
  - `GXC_DSP_medium_effect = yes`

### The Two Zhangs of the DSP — `GXC.midgame.640` (L15347)

**GXC.midgame.640.d**
While the DSP was initially founded by Zhang Junmai, Zhang Dongsun and others, Zhang Dongsun and Zhang Junmai have emerged as a dynamic duo in directing the party's platform. While the Zhangs co-lead the party without much conflict on account of their strong friendship, the two men have differing visions for a free China. Zhang Junmai for his part has become a strong proponent of German-style social democracy and Liangist statism.

However, Zhang Junmai does not believe that bottom-up democratic reforms can be achieved, rather the Chinese elite must implement such reforms. To him, not even universal education would remove the need for an elite, as politics requires "dedicated patriots" and "a few people with vision" in order for the nation to prosper. Zhang does believe that whatever unsavory acts are required to achieve democracy will be justified by the outcome, but has wavered on this point more and more.

Zhang Dongsun, on the other hand, finds his sympathies farther to the left of Zhang Junmai. A utopian believer of mutual aid and harmonious cooperation at heart, Zhang dreams of a gradual and peaceful implementation of socialism led by a "Bourgeois Gentlemen" political class.

This divide between the two Zhangs has led to many debates between the two, with much of it centred on how quickly to socialise the economy and the degree of inspiration China can pull from the Internationale. Both agree that China lacks a lot of industrialisation or a radicalised proletariat, being a rural nation. However, whether or not that means they should be taking a moderate or radical approach to things is the big question and fellow party members watch their debates closely. Ultimately, the debates between the two Zhangs are led by the different world views of the two men, with Zhang Junmai carrying the social-democratic tradition of the Germans, and Zhang Dongsun the British democratic socialist ideal, fused with the teachings of Liang Qichao.

- **The rural masses cry out for immediate reform against capitalism!** (`GXC.midgame.640.a`)
  - `GXC_DSP_medium_effect = yes`
- **The road to liberty must be walked with care, or we risk falling into the pit of tyranny.** (`GXC.midgame.640.b`)
  - `GXC_PIP_medium_effect = yes`

### Democracy Among Democratic Socialists? — `GXC.midgame.641` (L15382)

**GXC.midgame.641.d**
With every passing day, the DSP grows larger as more and more young idealistic Chinese join its ranks. While this is a good thing for the DSP, there is an attached negative. If there's one big thing a lot of leading DSP members believe, it's that the elite should be leading the country to their peaceful reform into socialism. While elitism is nearly universal among the intellectual and political class of China, such an outlook has led to negative ramifications for how the DSP is run.

Despite Zhang Junmai's hatred of the KMT's Democratic Socialism and Vanguardist ways of running things and his numerous critique of warlordist autocracy, he has earned a reputation for being two faced. Much like his mentor Liang Qichao, Zhang has an authoritarian streak when it comes to leading the party, only consulting an inner circle and often making rash decisions on behalf of the party without really getting wider input.

This has triggered many founding members like Chen Bosheng, Luo Longji, Jiang Yong, Pan Guangdan, and Fei Xiaotong to drop out of party affairs (if not from the party altogether), finding Zhang difficult to work with. Only Zhang Dongsun and Xu Fulin are considered to be Zhang's peers, with the remaining leadership of the party increasingly staffed by Zhang Junmai's students which further enables his autocratic tendencies.

Such authoritarianism and rule by decree within the party has led to many young members becoming disillusioned with Zhang's leadership, instead opting to instead create their own small organisations or join other democratic parties. Zhang Junmai is faced with the choice to either continue his centralisation of power within his party or start sharing power.

- **As our Party is to become the shepherd of the masses, I shall shepherd the DSP.** (`GXC.midgame.641.a`)
  - `add_popularity = {`
  - `GXC_PIP_medium_effect = yes`
- **Perhaps the Party ought to practice the ideal to which I preach...** (`GXC.midgame.641.b`)
  - `UPC_add_enthusiasm_small_effect = yes`

### Chen Jiongming, the Reformer? — `GXC.midgame.642` (L15421)

**GXC.midgame.642.d**
A statesman like no other, Chen Jiongming's initial plunge into Chinese politics saw him embrace many seemingly-conflicting ideologies in the name of rejuvenating the Chinese nation. Advocating a bottom-up, democratic, and peaceful political transformation underpinned and sustained by the principle of self-governance, Chen pushed back against the increasingly autocratic nature of Sun Yat-sen, and his burgeoning Kuomintang. Although a man of the people, Chen recognised that others would take power should he not, Chen has rationalised his continued use of the title of Commander in Chief.

Intrigued by radical utopian ideologies from the West, Chen became interested in Kropotkin's utopian anarchism. Using anarchist beliefs, he constructed his ideas of provincial self-governance through educational reform and rural reconstruction. It was through educational support that he met Wang Jingwei, with the latter striking up a strong friendship with Chen.

Chen only encountered more socialists through his educational work. He sought out Chen Duxiu in hopes of attracting reformist support for his educational policies, and placed him as the chair of the Guangdong Provincial Educational Association. Through his continued leftist alliance, Chen achieved renown as a progressive force. Although Chen Duxiu and Tan Pingshan ended up siding with Sun after the Chen-Sun split, the two men often thought about their choice and wondered if they sided with the wrong side.

After the 1922 Coup against Sun, Chen Jiongming saw much of his progressive alliance splinter in favor of the KMT. Despite this, he has begun working with the reformist left including the GRA groups and the DSP following his return. However, a common criticism for Chen's new leftist alliance is that the GRA is a corrupt association tainted by warlords, and the DSP is an elitist club with no mass appeal. It remains to be seen if Chen can wield this new coalition, or see it fall to the wayside as it did a decade ago.

- **The GRA defends provincial autonomy from the autocrats in Beijing!** (`GXC.midgame.642.a`)
  - `GXC_PIP_medium_effect = yes`
  - `UPC_sub_enthusiasm_medium_effect = yes`
- **The DSP fights for democracy, no matter the cost!** (`GXC.midgame.642.b`)
  - `GXC_DSP_medium_effect = yes`
  - `UPC_add_enthusiasm_small_effect = yes`

### The PIP Grows in Size — `GXC.midgame.643` (L15458)

**GXC.midgame.643.d**
The party of federalism and democracy, the Public Interest Party, has had a history extending far past its founding in 1925. Its origins lay in the history of its founder, Chen Jiongming. As a young man, Chen pursued a law career, before becoming infatuated with revolutionary republicanism. Founding the Zhengqi Society with his friends, he would preach his political ideals and promote the anti-Qing cause to his 30 students in Haifeng. Chen's political core would remain strong entering into the Republican Era, with many of his allies having their political start in the Aid-Fujian War.

The Party stands for Federal, Constitutional Democracy primarily, but also calls for the Abolition of Unequal Treaties, Peaceful Economic Reform, Social Progress and government transparency in the name of anti-corruption. Currently, the party is experiencing rapid growth, thanks to the efforts of Governor Chen. However, this increased size comes with an increased need to determine its own identity. Many of the new members are regionalists, who have been accused of using the party as a vehicle for warlordism by the nationalistic democratic wing. There are also quite a few ex-communists like Yan Xichun and Huang Dingchen in the young guard, who are seen as traitors.

Chen Jiongming's inner circle has come under increasing fire from various camps in the party for centralising authority as well. Chen Qiyou, his secretary and co-founder of the New Asia League Party, Datong Party, and finally the PIP and Chen Yansheng in particular seem to be Chen Jiongming's chief lieutenants, wielding great power within the party, to the envy of many. Other early followers like Chen Yaohuan and Chen Zhongyue were also early followers of Chen Jiongming from Haifeng. The large number of Chens have led to this faction being dubbed the Chen Clique (not all of them are blood-related to Chen Jiongming, despite their common home), but perhaps more accurately ought to be called the Haifeng faction.

- **This party needs the idealistic youth to chart its future!** (`GXC.midgame.643.a`)
  - `UPC_add_enthusiasm_small_effect = yes`
  - `add_stability = -0.03`
- **The party must learn to embrace new friends...** (`GXC.midgame.643.b`)
  - `add_political_power = 25`
- **A travesty of freedom to rely on these parasites...** (`GXC.midgame.643.c`)
  - `GXC_PIP_medium_effect = yes`

### Cantonese Liberalism in Government? — `GXC.midgame.644` (L15500)

**GXC.midgame.644.d**
After the Opium Wars, Hong Kong was ceded to the United Kingdom and has significantly influenced Cantonese political culture through the intermingling of British and Chinese political traditions. Though the colony lacked democratic representation under its Western masters, the wealthy Chinese elite were able to find ways to influence the local government through economic leverage which also bled into Guangzhou politics. Chen Lianbo and his circle of comprador elites represent the greatest of these mercantile powerbrokers, utilising their militias, political connections and conglomerates such as the HSBC Bank to control major arteries of Guangzhou political life.

In stark contrast is the Political Science Clique, a middling but present force in the South. With a mixed history developing as an independent strain of the main revolutionary-reformist diatribe, they have made multiple attempts to control successive Guangzhou governments. Maintaining a grudge against Chen Jiongming for his forced deposition of the Guangzhou PSC in 1921 (and the subsequent forcing of the rump assembly to vote him as Governor), their peak of power would be in the 1924 Beijing Coup, wherein Huang Fu became President of China.

Their influence declined significantly after 1925 but the PSC remnant maintains a significant presence in the North. However, their conservative-liberal grandstanding has left them without rudder or patron in the South. They cling on through the leadership of Lin Zhengxuan, a Speaker of the Guangdong Assembly that was deposed twice by Chen Jiongming - first in 1921 and more recently in 1936. They hope to survive through loose connections, both with the Yang Ximin-Liu Zhenhuan warlord alliance and famed banker (and brother of Zhang Junmai) Zhang Gongquan.

With these conservative Cantonese forces increasing in influence, both Chen Jiongming and Zhang Junmai are scrambling to find allies in the developing political sphere. The question is, who will come out on top?

- **The two Chens seal the deal!** (`GXC.midgame.644.a`)
  - `GXC_PIP_medium_effect = yes`
  - `GXC_YUE_small_effect = yes`
  - `UPC_sub_enthusiasm_medium_effect = yes`
- **Zhang aligns with the PSC.** (`GXC.midgame.644.b`)
  - `GXC_DSP_medium_effect = yes`

### The Governor and His Mayor — `GXC.midgame.645` (L15537)

**GXC.midgame.645.d**
In the ever shifting political dynamicism of [ROOT.GetNameDef] the rise of the ever increasingly dominant Liberal-Conservative wing of the political science has been a most surprising, and most concerning development, at least for the major parties of the China Democratic League and Grand Republican Alliance. Once at an epoch of his power following his institution by German negotiation in the chaotic interregnum of the Northern Expedition's collapse, Chen Lianbo was "the man" within Canton and the surrounding area. Through his clever tact, careful diplomacy, and demonstrable wealth, he was able to negotiate a string of alliances throughout various disparate factions to present a United Front against Old Guangxi dominance in the region.

After the 1924 Canton Merchant Corps Incident, Britain and British aligned merchants were still viewed by the KMT as loyal to Chen, even with his absolute driving out of the city, although the exact nature of said ties is heavily disputed. Nonetheless, reigning such contacts in, Chen would recruit the nigh retired Chen Jiongming to defend Guangzhou from marauding warlords and bandits post-Northern Expedition, and yet Mayor Chen would ultimately overplay his hand. Setting up his own dominoes, Jiongming merely needed to knock them down to find himself no longer the servant of Lianbo, but the present master. Or so is believed.

Ever on the rise once again, Lianbo has been increasingly favoured by Jiongming for political and financial support, to a degree unprecedented considering recent history. Guangzhou is a crucial city, and as Governor Chen sets forward on transforming the nation under the Federalist project, one cannot forget where it all started. The current situation provides itself as an opportunity: further integration fo the merchants into the Federalist movement, or the installing of direct loyalists into key positions to ensure loyalty and compliance.

- **Illusions of plutocracy beckon rulership of the elite...** (`GXC.midgame.645.a`)
  - `UPC_sub_enthusiasm_large_effect = yes`
- **We risk all pretenses of democracy by even considering Mayor Chen.** (`GXC.midgame.645.b`)
  - `GXC_PIP_medium_effect = yes`
  - `GXC_YUE_medium_effect = yes`
  - `add_political_power = -35`
  - `add_stability = -0.05`

### Chen Jiongming and the Chens of Haifeng — `GXC.midgame.646` (L15577)

**GXC.midgame.646.d**
The gentry have always played a major role in Chinese politics, managing and keeping order in the rural countryside and supplying successive dynasties with a steady supply of scholar-officials. Sons of the gentry who successfully passed the examination and became Mandarins were welcomed home with lavish praise and celebration by their village. Even when the Imperial Examination was formally abolished by late Qing reformers, in practice the classic gentryman scholarly bureaucrat ideal never faded, it merely evolved.

In Guangdong, the sympathy of the gentry to the revolutionaries played a major role in hastening the downfall of Qing Dynasty rule during the Xinhai Revolution. In the southeastern county of Haifeng, Chen Jiongming became their latest favourite son, rising in influence as a lawyer and reformer with his band of Haifeng Tongmenghui followers and being elected Deputy Governor in 1911. Throughout his career, Haifeng has been a major source of funds and followers, and a refuge when Chen was periodically forced into hiding.

The loyalty has been returned. The gentry of Haifeng have received favorable appointments under Chen Jiongming's rule. The extended Chen clan have often been the target of socialist propaganda - especially from their hated enemies in Peng Pai and his Haifeng Farmer's Association. Of particular note are the three influential Chen brothers who are likely cousins or kinsmen of Governor Chen.

Chen Dasheng was an early follower of Chen Jiongming and served as his Director of the Public Affairs Department before being assassinated in 1922. Chen Bohua was a Director of the Guangdong Education Department who later became a newspaper editor. Chen Yuebo was said to be the second most powerful man in Haifeng besides Chen Jiongming. He was the first to rally the gentry to form an association along with Chen Kaiting. As fierce opponents to land reform, their growing influence in the administration has damaged Chen's reputation among the peasants.

- **A Favourite Son and his Favourite County.** (`GXC.midgame.646.a`)
  - `add_political_power = 30`
  - `add_war_support = 0.03`
- **But surely they could be nicer to the peasants?** (`GXC.midgame.646.b`)
  - `add_political_power = -35`
  - `GXC_PIP_medium_effect = yes`

### The GIMA Expands in Size! — `GXC.midgame.647` (L15614)

**GXC.midgame.647.d**
The Grain Industry Maintenance Association's origins lay in the reaction of the gentry towards the Haifeng County Provincial Farmers' Association. Founded by Peng Pai to empower the peasantry and resist landlord excesses, the Association could count its membership in the tens of thousands. At this time, the small landlords of the landlord class who were afraid of trouble and anxious for food had long ago followed the resolution of the Farmers' Association that "up to three times the rent should be paid" and collected rent.

With the rest of the major landlords becoming increasingly reactionary, the county magistrate and Vice President of GIMA Wang Zuoxi, the head of the Defence Corps Lin Douwen, and the reviled gentryman Qiu Jingyun looked to restore the organisation of the Grain Industry Maintenance Association and held a meeting at the county office.

With Chen Jiongming not only taking control of all of Guangdong, but dominating Guangxi as well, the GIMA has grown quickly alongside its benefactor. With its influence across the two Guangs, the Maintenance Association has come into more and more conflict with the Guangdong Provincial Farmers' Association, the successor to the Haifeng Provincial Farmers' Association. As time passes, more and more gentry join the GIMA, and every strike against the socialist peasant movement yields more and more progress in rooting them out once and for all.

Only quasi-approved by Chen Jiongming, they have become a political liability as many reformers decry their influence. This has not gone unnoticed by the Democratic Socialist Party, with Zhang Dongsun particularly eager to seize on this issue with hopes of turning the DSP into a mass movement, though Zhang Junmai remains reluctant to damage their alliance with Chen Jiongming. Zhang would prefer that the party play a more passive role in the matter, focusing on urban and intelligentsia support, but this will effectively abandon rural reforms to the socialists.

- **We decry this instrument of gentry tyranny!** (`GXC.midgame.647.a`)
  - `add_popularity = {`
  - `add_stability = -0.3`
- **Never interrupt your opponent while he is making a mistake.** (`GXC.midgame.647.b`)
  - `UPC_sub_enthusiasm_large_effect = yes`
  - `add_political_power = 30`
  - `GXC_YUE_large_effect = yes`

### Chen Jiongming, Defender of Order — `GXC.midgame.648` (L15655)

**GXC.midgame.648.d**
Many would love to view Chen Jiongming as a man of the liberal world, of dedication to democratic traditions, egalitarianism, and of the Federalist movement. Shaking hands with the landowners, and the merchants, he would find himself similarly attempting to court the anarchists, the socialists, and the syndicalists. Influenced by western ideals of liberal democracy and national federalism, Chen's grandstanding and rallying would find himself a major Federalist leader of the South in the early 1920s, championing the cause as one of its most dominant military-political forces.

In his experiment turning to the left, Chen made peace with the infamous agrarian socialist and peasant hero Peng Pai and the Guangdong Farmer's Association. Similarly, he offered an olive branch to the World Society, and various anarchists in Fujian; appointed syndicalists like Chen Duxiu to education positions within his administration. Yet ultimately they would deceive him, side with Sun Yat-sen, and work against Chen in 1922.

Driven out of Guangzhou in 1923, Chen would subsequently drift towards the right. Strengthening his ties to the gentry, merchants, and Beiyang warlords, his armies centred around Eastern Guangdong would establish themselves as firm warlords. Aligning with the likes of Lin Hu, Hong Zhaolin, Deng Benyin, and the Canton Merchants' Corps, Chen's restoration to Haifeng would see his allies in the Haifeng Gentry return to power, and Chen's establishment as a force once more.

Continuing to dominate Chen's government in his new era of governance, he has largely been shaped as a conservative reformer, despite all pretenses of liberalism. Whilst not necessarily beneficial towards the morale of his democratic federalist movement, any attempts to tone down the government's ties to its key warlord, gentry, and merchant allies could destabilise his government.

- **\"The government remains dedicated to liberal democracy, as long as I'm here...\"** (`GXC.midgame.648.a`)
  - `UPC_sub_enthusiasm_medium_effect = yes`
  - `GXC_GIM_medium_effect = yes`
  - `add_political_power = -15`
- **We must improve upon our failures, no matter the cost.** (`GXC.midgame.648.b`)
  - `add_stability = -0.05`
  - `add_war_support = -0.03`

### The Dominance of the Yue Army — `GXC.midgame.649` (L15693)

**GXC.midgame.649.d**
The line of work of a warlord inevitably leads to contention, intrigues, and betrayals. Certainly Chen Jiongming is no stranger to such a fact. Having been a politician, warlord, commander, and statesman since the Xinhai Revolution, he has most certainly seen his fair share of strife. Fighting against the KMT, he has also clashed with warlords such as Long Jiguang, Fang Shengtao, and Lu Rongting. Conducted deals with the most powerful men in the country, such as Duan Qirui, and Wu Peifu. Crucially, he has made strong alliances and friendships with the likes of Zhao Hengti and Tang Jiyao, or Chen Lianbo, closer to home.

Throughout the latter half of his career however, he has scant been able to find truly reliable or dedicated subordinates. But the few he has acquired have formalised themselves into the Yue Army. Championing Chen's cause even in his darkest hour, the Guangdong Federalist's sword and shield has long been stewarded by one Ye Ju; courtesy name Ruoqing. Who stood by Chen when he went into self-exile, numerous times? Ye Ju. Who raised armies and organised coups even when Chen wavered? Ye Ju. And who has stood by Chen in every scenario? Ye Ju. Although of course, there are disputes about how independent Ye's actions have been from Chen's masterminding.

The Yue Army serves largely as Chen and Ye's political machine, the force exerting their ideological goals upon the nation. Composed of various civilian affiliates such as Huang Qiang, published sociologist and loyal follower of Chen, Ma Yuhang, Chen's secretary and financier who has known him since 1900. Weng Shiliang, mentor of Zhang Fakui, Yin Ji, friend of Deng Keng, and subordinate, later rival, of Hong Zhaolin, or even Zhong Jingtang, one of Chen's oldest friends and an ally of the GIMA All-in-all, Chen has amassed a surprisingly loyal following, yet many fear that his patronage network will merely serve to replace the warlords, instead of moving away from them.

- **\"In a world full of snakes, Ruoqing has been my only friend.\"** (`GXC.midgame.649.a`)
  - `add_war_support = 0.05`
- **How true can our commitment to democracy be, if we rule by the bullet?** (`GXC.midgame.649.b`)
  - `UPC_add_enthusiasm_small_effect = yes`
  - `add_political_power = 15`

### Deng Benyin, a Progressive Warlord? — `GXC.midgame.650` (L15735)

**GXC.midgame.650.d**
In the illustrious halls of Chen Jiongming's close allies, none prove themselves to be more independently minded than Qiongya Regionalist Deng Benyin. The "King of Qiongya" himself is not even native to the island, having been born in Datou Village in Guangdong, and only occupying the region in January 1921. Before this however, Deng was a humble subordinate of Chen, becoming a core member of the early Yue Army alongside the likes of Xiong Lue and Hong Zhaolin.

A vigorous, dedicated reformer, Deng would transform Qiongya from a backwater into a middling paradise. Expanding roads, building embankments, demolishing old abandoned architecture and rebuilding forts, he began to promote a synonymous form of "Federalism" for the Qiong people. Amassing his own independent Qiongya Clique, his role against the Old Guangxi Clique in 1921 would earn praise from Chen Jiongming. Forming the Eight-Subordinate Coalition Army, Deng expanded his territory into Guangdong following Chen's defeat.

Deciding to help neither Sun nor Chen in 1924, he would play a middle ground, continuing his "reforms" within Southern Guangdong. Increasing taxes and the labour service, he would issue currency en masse, enable gambling and opium, issue mineral rights in Qiongya, borrow 30 million dollars from the United States, and found the Southern Guangdong Industrial Bank in Haikou. With all of these additional funds, he would rapidly improve roads, ports, and infrastructure, and even attempt to turn his territory into Guangnan Province.

With his return following the Northern Expedition, Deng has certainly continued his progressive streak. However, many balk at Chen's support to Deng, considering that the "King" is ultimately a warlord in the classical sense - authoritarian and regionalist. Adding ammunition to the guns of his enemies, Chen's tolerating of men like Deng has proven itself an ample talking point amongst the opposition, albeit the removal of such a key ally could prove disastrous.

- **\"He has been far more loyal than any of you!\"** (`GXC.midgame.650.a`)
  - `UPC_sub_enthusiasm_medium_effect = yes`
- **Even \"reformist\" warlords are still oppressors of the people.** (`GXC.midgame.650.b`)
  - `add_war_support = 0.05`
  - `add_popularity = {`

### The Petty Warlords of Liangguang — `GXC.midgame.651` (L15787)

**GXC.midgame.651.d**
As Chen increasingly relies upon less than sparkling individuals to strengthen his movement, many have come to question the exact goals of the Guangdong Federalist project. Staffed with various warlords of prophetic diligence, or even blatant self-interest, Chen's United Provinces have become akin to a glorified cover for continuing warlord practice. With the likes of Qiongya warlord Deng Benyin standing tall with Chen, he has also seen other old warlord allies join his ranks once more, even amongst all of the new friends.

Lin Hu of the Old Guangxi Clique has long been a revolutionary sympathetic figure albeit not necessarily a Chen ally. Classmates with the famous Li Liejun and Cai E, Lin would ultimately walk a different path from his former friends. Collaborating with Xiong Kewu and others, Lin would ultimately find himself a subordinate of Lu Rongting after fighting in the National Protection War. A warlord to rival Chen himself, Lin has fought against Chen in the past, but has aligned himself to Chen since his return to power.

Similarly, Hong Zhaolin, another warlord of his own calibre, has found himself again with the likes of Chen. The local warlord of Chaomei, he was one of the most stringent activists against Sun Yat-sen, and fought fiercely on behalf of his master. Albeit, Hong's privyness to the criminal underworld are far from obscure, and it is well known that he runs an opium ring, with Deng Keng's murder being heavily linked to its discovery. Others of note include the likes of Liu Zhenhuan, a PSC revolutionary with a half-hearted commitment to democracy and federalism, or even Huang Dawei, another petty warlord of the region who formed the United Forces regime.

With so many petty local warlords attaching themselves to Chen's movement throughout his tenure as a politician, many of his critiques have brought to question if this is merely a pattern of circumstance and pragmatism, or the very core moving factor of the Federalist movement's identity.

- **A Movement of Federalists, or a Movement of Warlords?** (`GXC.midgame.651.a`)
  - `GXC_DSP_medium_effect = yes`
  - `add_stability = -0.05`
- **A few bad apples cannot spoil the whole bunch, right?** (`GXC.midgame.651.b`)
  - `UPC_sub_enthusiasm_large_effect = yes`

### Bitter Realism Engulfs the Movement — `GXC.midgame.660` (L15826)

**GXC.midgame.660.d**
There was never one single great event that suddenly caused it, and yet the feeling is almost universal across [GXC.GetNameDef]. That sense of bitter malaise, growing slowly but surely through a trickle of many, smaller incidents until even the greatest optimist has become utterly jaded.

There were some cases that are easy to pinpoint that led up to this point. Chen Gongshu and his Foshan Merchant Corps being accused of turning Zhangcha village into his own private fiefdom, implementing extrajudicial imprisonments and punishments in the name of their "autonomous association." Stories of local elections being overturned after allegations of widespread fraud, various abuses by the soldiers, and the uncaring behavior of the bureaucracy.

On a higher level, warlords big and small have begun to dominate the movement - leaving the authority of the central government in question. Powerful elites, whether they be in the government, army, gentry, merchants, or foreigners are openly flaunting court decisions, with the only recourse being bribes or turning to even bigger strongmen.

The worst of it however, is the feeling that nobody cares. That President [ROOT.GetLeader] and his men are too busy engaging in corruption and hoarding power to bother dealing with the mounting issues in China. That the intellectuals who so proudly championed Federalist ideals are too proud to admit they had been duped. That nothing has changed since 1911, and nothing ever will.

- **Maybe this is how Federalism always was, we were just too blind to see it.** (`GXC.midgame.660.a`)
  - `UPC_sub_enthusiasm_large_effect = yes`
  - `add_stability = -0.15`
- **It is not too late for things to change for the better, if only we would try!** (`GXC.midgame.660.b`)
  - `UPC_add_enthusiasm_mega_effect = yes`
  - `add_war_support = -0.15`
  - `add_political_power = -150`

### Infighting Devours the Reformists — `GXC.midgame.661` (L15855)

**GXC.midgame.661.d**
Sometimes it feels that every time the Federalist Movement takes one step forward, it ends up taking two steps back. And for the progressives and democrats who once flocked to this movement, [GXC.GetNameDef] is far behind where they should be.

The exact reasons why and solutions to this crisis of faith remains elusive. And for those looking to the past for solutions, they will find that history has not been very kind to reformists losing their momentum. Even in recent history, neither the United National Construction League nor the Federation of Chinese Democratic Parties had much unified direction in their brief existences, prone to infighting among their constituent groups which doomed them from having even a sniff at power.

The Grand Republican League Chen Jiongming assembled was supposed to change that, bringing together an alliance of democratic and constitutionalist factions to build a new Chinese republic. But no one seems to agree where it went wrong besides for that fact that for some imperceptible reason it has. Was it because President Chen failed to show strong enough leadership? Or because he was too strong? Was the opposition at fault because of their inability to check his excesses, or because they failed to let the government govern? Are the provinces failing to democratise for a lack of federal intervention, or an excess of it?

The cracks in the unity of the Federalist movement have begun to wear down the Grand Republican League, and more and more executive decrees by the President have begun to take precedence over the National Assembly. Perhaps more worrying is the democratic backsliding in the provinces, with local warlords and Yue Army military authorities often strong-arming provincial legislatures. One has to wonder if there is anything good in sight.

- **Federalism is beginning to lose its luster among the reformists.** (`GXC.midgame.661.a`)
  - `UPC_sub_enthusiasm_medium_effect = yes`
  - `add_stability = -0.10`
- **But maybe we can bring some of that shine back.** (`GXC.midgame.661.b`)
  - `UPC_add_enthusiasm_large_effect = yes`
  - `add_war_support = -0.10`
  - `add_political_power = -100`

### Gentry Abuses and the Yue Army — `GXC.midgame.662` (L15884)

**GXC.midgame.662.d**
The [GXC.GetAdjective] army is supposed to be a force of liberation, and the Yue Army is supposed to be an example not only on the battlefield, but also at home. Their behavior in suppressing rural insurgents have proven to be a sobering reality check for many, dampening views on the movement for many freshly initiated.

Chen Jiongming and his men are in many ways heavily tied to the Guangdong (particularly Haifeng County) gentry. Chen was born to a scholar-gentry family, and so were many of his top officers in both the military and government (many of whom are also part of his extended clan). The gentry have helped Chen quickly raise soldiers for his campaigns and maintain his grip on power - through their funds, their well-educated sons, and their control of major institutions. In return, Chen has rewarded them handsomely through appointments to favourable offices (particularly as rural magistrates, which has helped them legitimise and consolidate their power) and protecting them from socialist revolutionaries.

Chen, to his credit, has tried to broker a fair peace with rural activists like Peng Pai, at the very minimum for the sake of bolstering his reformist credentials. But in the end there is only so much he can deviate from what is perhaps his second most important powerbase behind the Yue Army.

How intertwined the two are may be illustrated by the case of the Zhong brothers, both Haifeng-born officials said to be in-laws with Chen Jiongming. Zhong Xiunan is older of the pair and co-founded the Haifeng Tongmenghui with Chen. Said to be an ex-anarchist, he served in both military and civilian roles - including as Haifeng's magistrate. Zhong Jingtang studied at the Seijo School in Japan to become a military officer and helped Chen Jiongming found the Haifeng Autonomous Newspaper. While stationed in Haifeng, they were the target of socialist propaganda, accused of conspiring with the local gentry in a litany of abuses against the local peasants.

- **The Zhongs are good men simply enforcing the law against bandits.** (`GXC.midgame.662.a`)
  - `UPC_sub_enthusiasm_small_effect = yes`
  - `add_stability = -0.05`
- **Maybe the Yue Army could show a kinder face to the people?** (`GXC.midgame.662.b`)
  - `UPC_add_enthusiasm_medium_effect = yes`
  - `add_war_support = -0.05`
  - `add_political_power = -50`

### The Ivory Tower and Mass Movements — `GXC.midgame.663` (L15913)

**GXC.midgame.663.d**
The Pearl River Delta has always been a relative safe-haven for political thought in China, with various intellectuals and activists who have run afoul Chinese authorities often deciding to flee to Hong Kong for shelter. The formation of the Legation Cities have tightened some controls on free press (particularly calls for colonial democracy and anti-concessionism), but relative to many areas in China Hong Kong and Guangzhou are considered a haven for political discourse. As a result, it was a popular centre of operations for various dissidents like those in the FCDP.

The proliferation of various newspapers, magazines and other publication companies (although often individually short-lived) suggest a lively political scene. The DSP for example is known to publish the weekly Zaisheng (Renaissance) and the outspoken daily Guojia Shehui newspapers. The FCDP had one called the Guangming (Light) newspaper, while the YCP's Hong Kong branch publishes the Tan Haideng. Chen Jiongming and his allies have been involved in a series of short-lived newspapers, starting with the Haifeng Autonomous Newspaper and the transient Ke (Assent) Newspaper. He also once contributed to the anarchist Minxing Ribao (Fujian Star Daily News) and the Marxist Guangdong Qunbao, though has stopped for obvious reasons. Even the gentry have published Lu'an Daily.

Translating words into mass appeal is something the reformists often struggled with, especially compared to the more successful revolutionaries in the KMT and CSP. Some of this, at least, has been self-inflicted. While the DSP for example claim their party's objective is to "awaken the common consciousness of the nation," Zhang Junmai has proven hesitant to embrace mass movement like his revolutionary socialist peers. His metaphysical discussions on synthesising Eastern and Western philosophy and spiritual values, while fascinating for his intellectual peers, has done little for his party's reputation as a group of elitists.

- **It might be worth reining in the press before they begin spreading dissent.** (`GXC.midgame.663.a`)
  - `UPC_sub_enthusiasm_medium_effect = yes`
  - `add_stability = -0.05`
  - `add_political_power = -50`
- **Maybe it is time we start to broaden our audience to the masses.** (`GXC.midgame.663.b`)
  - `UPC_add_enthusiasm_small_effect = yes`
  - `add_war_support = -0.05`

### The Democratic Movement Energises — `GXC.midgame.664` (L15942)

**GXC.midgame.664.d**
When the Guangzhou Federalist Government was first established, the gathered democrats, constitutionalists, and regionalists almost unanimously agreed that their goal would be the reformation of the promised 1911 Republic, which was corrupted by Beiyang reactionaries and revolutionary radicals.

As the Federalist Movement begins to grow, the unity of the different factions that make up it has begun to fray. For the various reform socialists, progressives, and even some of the left liberals, merely restoring Beiyang is no longer enough. With so many who have died and so many sacrifices being made, they have begun to envision a republic distinct from the old wheeling and dealing that characterised Beiyang at its best. They have begun to demand a democratisation not only of politics, but of society and the economy - a lofty goal for a government that has not even finished uniting China.

Their calls for change, and change now, have begun to clash with the various conservative republicans, the warlords, the bureaucrats and magistrates, and even the leaders of their own parties who often have a top-down style of decision making. For these men, promoting constitutionalism, regional autonomy, and protecting China's fragile institutions take priority and they fear the damage radical change may do. To them, the status quo within Federal borders is what they are fighting for in their quest to unite China, and anything further than that is reckless at best, internal sabotage at worst.

As the first group begins to gain ground, it has begun to alienate the second, threatening a split that divides even within parties and cliques. The millions of Federalists will need to collectively make a decision sooner or later on what precisely their movement wants.

- **Is not a constitutional, federal republic a dream worth fighting for?** (`GXC.midgame.664.a`)
  - `UPC_sub_enthusiasm_large_effect = yes`
  - `add_stability = -0.10`
  - `add_political_power = -100`
- **Dare we not dream of a society beyond bayonets and bribes?** (`GXC.midgame.664.b`)
  - `UPC_add_enthusiasm_medium_effect = yes`
  - `add_war_support = -0.10`

### Federalist Romanticism Fractures — `GXC.midgame.665` (L15971)

**GXC.midgame.665.d**
With Federalism at its peak nationwide, keeping the adherents of an intrinsically decentralised and democratic ideology manageable has become a significant challenge. Hope for democratic change has outpaced the government's ability to implement it. As the pressure and dialogue heads up, the movement has struggled to find a coherent message.

Some early Federalists like Zhang Taiyan and Chen Jiongming were anarchist inspired, with Zhang believing at the time that the national constitution, parliament and presidency were the "three most lethal poisons" in China because they would cause China into centralism or endless civil wars. He believed the American and German systems caused endless problems as they continued on a centralist trajectory, though rejected anarchists like the World Society for their excessive nationalism and social darwinism. Zhang rejected liberal democracy and capitalism in favor of Daoist and Buddhist influences and also inspired groups like the YCP and Federalists like Tang Jiyao.

Others like Zhang Junmai and Luo Longji generally favored the German and American approaches to liberal and social democracy, with Zhang actually being relatively mild in his critiques of Cao Kun's 1923 Constitution. While he felt it to be imperfect, the majority of his criticisms came from its execution rather than content. Zhang believed that authority and freedom were both indispensable and complementary to a nation with separate spheres of activity. The government ought to have enough authority to ensure efficiency and speed, but the people must have freedom in social and cultural matters. Zhang's most recent quest however, to build a "third type of government" that combines the strengths of dictatorships and parliamentary rule has raised eyebrows.

Most, like Chen Jiongming, find themselves somewhere in the middle - seeking a Federal republic with a balance between the central government and the provinces. Democracy, they hope, will slowly be built from there.

- **Through freedom people develop, and therein lies the source of a nation's strength.** (`GXC.midgame.665.a`)
  - `UPC_sub_enthusiasm_mega_effect = yes`
  - `add_stability = -0.15`
  - `add_political_power = -150`
- **Real self-governance will not be achieved from the top down, but from the bottom up!** (`GXC.midgame.665.b`)
  - `UPC_add_enthusiasm_large_effect = yes`
  - `add_war_support = -0.15`

## Source locations

- `common/national_focus/GXC focus (Liangguang).txt`
- `events/GXC events (Liangguang).txt`
- `localisation/english/KR_country_specific/GXC - Liangguang l_english.yml`
- `common/decisions/GXC decisions (Liangguang).txt` (recovery missions, L2736–2804)
- `common/ideas/GXC ideas (Liangguang).txt` (economic and authority modifiers)
- `common/bop/UPC.txt` (enthusiasm ranges and events)
- `common/scripted_effects/GXC effects (Liangguang).txt` (political faction effects)
