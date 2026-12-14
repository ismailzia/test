# Best-paying App Store countries for a small non-game iOS app (as of December 2026)

Scope: which App Store countries pay most for non-game apps (in-app purchases and subscriptions), what earns there, and which of them a solo Moroccan developer (Arabic, Darija, French, good English; SwiftUI; Apple IAP only; no ads; on-device) can serve. Research date: 2026-12-14.

Method notes for the report writer:
- RevenueCat's State of Subscription Apps 2026 (SOSA 2026, published March 2026, 115K+ apps, $16B+ revenue, data for 2025) was read in full from revenuecat.com. All RevenueCat numbers below are **self-reported platform data from RevenueCat customers** (an SDK sample, biased toward subscription apps), not market-wide estimates.
- Adapty, Apple Newsroom PDFs, Sensor Tower PDFs (investgame.net), appy.to and StatCounter pages **could not be opened in this session** (host blocked by the session's network settings). Numbers from those sources are taken from search-result summaries of them and are marked "via search summary". They should be re-checked against the original if the host is allowed later.
- Original data gathered in this session (2026-12-14) from Apple's public iTunes feeds: top-grossing charts for 19 storefronts (`https://itunes.apple.com/{cc}/rss/topgrossingapplications/limit=100/json`), genre top-grossing charts for 9 storefronts × 6 genres, and `https://itunes.apple.com/lookup?id=…&country=…` for local prices and rating counts. These are snapshots of one day.
- Regional buckets in RevenueCat: North America = US, Canada. Western Europe = UK, Germany, France, Spain, Italy, Netherlands, Sweden, Norway, Finland, Belgium, Austria, Switzerland, Denmark, Ireland, Portugal, Luxembourg, Liechtenstein, Iceland, Monaco, Malta. Asia-Pacific = Japan, South Korea, Australia, New Zealand. MEA = Saudi Arabia, South Africa, UAE, Egypt, Nigeria, Kenya, Turkey. IN/SEA = India, Indonesia, Thailand, Philippines, Vietnam, Malaysia, Singapore — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps/)

## 1. Which countries lead in non-game App Store spending, and in revenue per download / per user?

### Takeaway
The US is in a class of its own by total spending (about $33.6B on non-game apps in 2025, estimate) and has the highest revenue per install. Japan, the UK and Germany come next by total size. Per person, Switzerland, the Nordics, the Netherlands, Australia/New Zealand and Canada match or beat the US in what each paying subscriber is worth, but they are small. Saudi Arabia and the UAE are growing fast but convert and pay at roughly "MEA" levels, well below North America and Western Europe.

### Cited Findings
**Market totals (third-party estimates)**
- 2025 global non-game in-app purchase revenue ≈ $85.6B (+21% YoY), passing games ($81.8B) for the first time; growth driven by generative AI, social, video streaming and productivity. Estimate, Sensor Tower State of Mobile 2026 — [TechCrunch on Sensor Tower SoM 2026](https://techcrunch.com/2026/01/21/consumers-spent-more-on-mobile-apps-than-games-in-2025-driven-by-ai-app-adoption) ; [PR Newswire release](https://tools.prnewswire.com/en-us/live/20823/release/20260121EN66586)
- Social Media, Streaming Movies & TV and Dating remain the largest non-game IAP sources; only ~$3.5B of the non-game growth was generative AI (Olivia Moore, a16z, quoted in SOSA 2026). Estimate — [9to5Mac on SoM 2026](https://9to5mac.com/2026/01/21/sensor-towers-state-of-mobile-2026-tiktok-dominates-ai-apps-surge-games-lose-ground/) ; [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- Top IAP markets 2025: US, mainland China, Japan; US ≈ $59–60B (all apps incl. games), more than China and Japan combined (Sensor Tower estimate, via eMarketer summary) — [eMarketer](https://www.emarketer.com/content/genai-social-apps-drive-non-gaming-app-revenues-past-gaming)
- Appfigures estimate: US 2025 app spending $55.5B (+18.1%), of which $33.6B on non-game apps (+26.8%). Estimate, via search summary — [Mobiloud summary of Appfigures](https://www.mobiloud.com/blog/mobile-app-market-statistics/); [CoinLaw summary](https://coinlaw.io/app-revenue-statistics/)
- 2024 country levels (all apps incl. games, Sensor Tower estimate via search summary): Japan ≈ $18B, South Korea ≈ $7B, UK ≈ $5B, Germany ≈ $5B; UK and Germany each ≈ 4% of global revenue in 2024 — [Sensor Tower SoM 2025 (scribd copy)](https://www.scribd.com/document/819628320/Sensor-Tower-State-of-Mobile-2025-En). Older data (2024); 2025 non-game per-country values not found.
- Q4 2025 IAP growth YoY: UK +18%, Germany +20%, France +28%; Europe the fastest-growing major region (+23%); non-game apps $22.8B IAP in Q4 2025 (+18%). Sensor Tower Q4 2025 Digital Market Index, via search summary — [Sensor Tower DMI Q4 2025](https://files.gameindustrylibrary.com/documents/sensor-tower-digital-market-index-q4-2025.pdf)
- GCC: in-app purchase revenue growth led by UAE (+46%) and Saudi Arabia (+43%) — Bidease × Sensor Tower commissioned report, growth rates only (no absolute values), via search summary — [mid-east.info](https://mid-east.info/gcc-app-revenue-grows-at-nearly-twice-the-global-pace-as-competition-for-gcc-app-users-intensifies-bidease-and-sensor-tower-report-finds/)
- Apple-funded study: App Store ecosystem billings and sales 2025 — US $453B, China $562B, Japan $52B. These include physical goods/services sold through apps (e.g., ride hailing, retail), so they are **not** comparable to digital-goods spend. Self-reported/commissioned — [Apple Global App Store Ecosystem 2025 (PDF)](https://www.apple.com/newsroom/pdfs/Apples_Global_App_Store_Ecosystem_and_Its_Growth_2025.pdf) (PDF not openable here; via search summary)

**Revenue per install (RPI), by user geography — RevenueCat SOSA 2026 (self-reported platform data, 2025)**
- Day-14 median RPI: North America $0.38; Asia-Pacific $0.28; Western Europe $0.25; Latin America, MEA, ROW ≈ $0.10; IN/SEA $0.08 — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- Day-60 median RPI: North America $0.55 (top quartile > $1.39; P90 $3.19); Europe $0.33; IN/SEA $0.11; LATAM closer to Europe than IN/SEA — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- App Store vs Google Play D60 RPI: global median $0.42 vs $0.16; North America iOS $0.65 (top tier $1.47); IN/SEA iOS $0.15. iOS premium holds in all seven geographies — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps/)

**Value per paying user (realized LTV per payer) — RevenueCat SOSA 2026 (self-reported)**
- By user geography, Year-1 realized LTV per payer (median): Western Europe $26.64; North America $26.07 (top quartile > $46); IN/SEA $19.32; "NA, APAC and Western Europe make up Tier 1." Month-1: Western Europe $17.89, North America $17.02, IN/SEA $10.59. "Europe spends more per payer, but converts at a lower rate." — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- By store and geography, Y1 RLTV: Western Europe $26.47 (iOS) / $27.08 (Play); global App Store $23.38 — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- By developer HQ (not user location): North America $32, Western Europe $25, global $23, IN/SEA $14; MEA is the only developer-HQ region with negative median MRR growth (−9.7%) — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps/)

**Country-level subscriber LTV — Adapty State of In-App Subscriptions 2026 (self-reported, 16K+ apps, $3B+ gross revenue, 2025 data; via search summaries, original not openable)**
- Median one-year subscriber LTV: Switzerland $28.5 (highest globally), Qatar $27.5, Israel $27.0, Iceland $23.9, UK $23.6, Japan $23.4, Canada $20.9, US $19.9 — [Adapty SOIS 2026](https://adapty.io/state-of-in-app-subscriptions-report/); [Adapty fastest-growing markets 2026](https://adapty.io/blog/fastest-growing-app-markets-2026/); [RocketShip HQ summary](https://www.rocketshiphq.com/adapty-subscription-app-benchmark-2025-summary/)
- Adapty calls the Gulf cluster (Qatar, UAE, Saudi Arabia) "a premium LTV opportunity with low refund risk" (no Saudi/UAE values found) — [Adapty fastest-growing markets 2026](https://adapty.io/blog/fastest-growing-app-markets-2026/) (via search summary)
- Region share of subscription revenue on Adapty, 2025: North America 55.6%, Europe 21.3%, APAC 9.9%, LATAM 6.9%, MEA 6.2% — [ppc.land on Adapty 2026](https://ppc.land/95-of-app-subscription-revenue-goes-to-top-10-adaptys-2026-benchmark-report/)
- Norway, Denmark, Sweden, Australia, Saudi Arabia, UAE individual LTV values: not found in accessible text.

**Original proxy: rating counts of five indie productivity/habit apps per storefront (iTunes lookup, 2026-12-14)**
| Storefront | Things 3 (paid $9.99 US) | Streaks (paid $5.99 US) | Bear (subscription) | Structured (freemium sub) |
|---|---|---|---|---|
| US | 28,191 | 27,360 | 6,883 | 170,020 |
| Germany | 6,039 | 3,619 | 1,198 | 40,109 |
| UK | 4,319 | 4,237 | 1,290 | 30,418 |
| Canada | 3,217 | 3,443 | 807 | 25,290 |
| Japan | 3,132 | 3,792 | 964 | 9,176 |
| Australia | 2,447 | 2,970 | 593 | 15,039 |
| France | 2,307 | 822 | 758 | 22,765 |
| Netherlands | 1,689 | 753 | 317 | 7,679 |
| South Korea | 1,414 | 2,647 | 1,137 | 5,642 |
| Switzerland | 1,207 | 587 | 217 | 4,915 |
| Sweden | 670 | 830 | 234 | 3,028 |
| Austria | 634 | 403 | 116 | 3,376 |
| Belgium | 543 | 257 | 113 | 4,076 |
| Norway | 406 | 338 | 95 | 2,012 |
| New Zealand | 361 | 451 | 92 | 1,798 |
| Denmark | 360 | 288 | 71 | 1,379 |
| Ireland | 244 | 252 | 88 | 1,564 |
| Finland | 209 | 181 | 90 | 1,045 |
| Saudi Arabia | 139 | 160 | 50 | 6,122 |
| UAE | 132 | 75 | 54 | 2,400 |
| Qatar | 21 | 15 | 8 | 413 |
| Kuwait | 18 | 20 | 7 | 451 |
| Morocco | 8 | 5 | 7 | 1,064 |
Source: Apple iTunes Lookup API, `https://itunes.apple.com/lookup?id=904237743&country=XX` (Things 3), id 963034692 (Streaks), 1016366447 (Bear), 1499198946 (Structured), queried 2026-12-14. Rating counts are per-storefront and cumulative over each app's life.

### Inferences
- Using approximate populations (my figures, not sourced), Things 3 ratings per million people are roughly: Switzerland ~134, Netherlands ~94, Australia ~91, US ~83, Canada ~78, Germany ~72, Norway ~72, Austria ~69, New Zealand ~68, UK ~63, Sweden ~63, Denmark ~60, Ireland/Belgium ~46, Finland ~37, France ~34, Korea ~27, Japan ~25, UAE ~13, Saudi Arabia ~4. Streaks (English-centric, paid) gives a similar order with Australia (~110), NZ, Canada, US and Sweden on top. This supports: **per person, the paid-productivity audience is densest in Switzerland, the Netherlands, Australia/NZ, North America, the German-speaking countries and the Nordics; France is about half the density; Japan/Korea are large in absolute terms but lower per capita for Western indie apps; Saudi/UAE are an order of magnitude lower for paid upfront apps** (but much better for freemium apps: Structured has 6,122 Saudi ratings vs 139 for Things).
- RPI and conversion matter more than LTV per payer for a tiny app: Western Europe's payers are worth as much as North American ones, but fewer downloads pay, so a Western European download is worth ~60% of a North American one (D60 RPI $0.33 vs $0.55).
- MEA (incl. Saudi/UAE) D14 RPI (~$0.10) is about a quarter of North America's; Gulf countries probably sit above the MEA average (bucket includes Egypt, Nigeria, Kenya, Turkey), but no source isolates them.

### Gaps
- No accessible 2025/2026 source gives non-game consumer spending per country (or per iPhone user) for Switzerland, Nordics, Netherlands, Australia, Saudi Arabia, UAE individually. The Sensor Tower State of Mobile 2026 PDF has a country chart but could not be opened (investgame.net blocked).
- Adapty country LTV values for Norway, Denmark, Sweden, Australia, Saudi Arabia, UAE not retrieved (adapty.io blocked).
- Apple's ecosystem study per-country "digital goods" split not retrieved (apple.com blocked).

## 2. Subscription conversion rates and annual revenue per payer by region

### Takeaway
North America converts best (download-to-paid D35 median 2.8%, trial-to-paid 34.2%); Asia-Pacific (Japan, Korea, Australia, NZ) is close behind; Western Europe converts somewhat lower (trial-to-paid 29.7%) but pays slightly more per payer. MEA/LATAM trial-to-paid sits around 20–23%. A hard paywall and a yearly plan as the main offer raise revenue per install far more than country choice does.

### Cited Findings
All RevenueCat SOSA 2026, self-reported platform data, 2025 — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- D30 download-to-trial (median): North America 7.1% (top quartile > 15%); Asia-Pacific 5.7%; Western Europe 5.0%; IN/SEA, LATAM, MEA, ROW 3.0–3.7%.
- Trial-to-paid (median): North America 34.2% (top quartile > 47.9%); Asia-Pacific 31.9%; Western Europe 29.7%; LATAM, MEA, ROW ~20–23%; IN/SEA 15.2%. Another passage gives MEA at 19.5%.
- D35 download-to-paid (median): North America 2.8% (top quartile > 6.0%); Asia-Pacific 2.4% (top quartile > 5.1%); global 2.0%; IN/SEA 0.7%. (Developer-HQ cut: North America 2.6%, Western Europe 2.0%, IN/SEA 1.4%.)
- Speed: 63.5% of MEA payers convert on Day 0 vs 44.2% in North America; Western Europe has the longest tail (21.2% convert in week 6+).
- Renewals: monthly 1st renewal North America 55%, Western Europe 55%; yearly 1st renewal North America 26%, Western Europe 28%; weekly 1st renewal North America 55% vs Western Europe 42%.
- iOS vs Android: D35 download-to-paid 2.6% iOS vs 0.9% Google Play; Health & Fitness leads iOS at 3.5%, Education 3.1%, Business 3.0%, Gaming 1.3%. Trial-to-paid is nearly equal across stores (~32.5%).
- App Store dependence: in every geography 66–75% of projects take >80% of revenue from the App Store; North America 75.1%; MEA 70.3% (MEA "mirrors North America" on iOS dependence).
- Paywall design: hard paywall D35 trial-to-paid 10.7% vs freemium 2.1%; D60 RPI $3.09 vs $0.38 — [RevenueCat blog summary of SOSA 2026, 2026-03-19](https://www.revenuecat.com/blog/growth/subscription-app-trends-benchmarks-2026)
- Plan mix: yearly-dominant apps D60 RPI $0.46 vs monthly $0.29, weekly $0.32, lifetime $0.24 — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- Trials: 17–32-day trials convert at 42.5% median vs 25.5% for <4-day trials; 55.4% of 3-day-trial cancellations happen on Day 0 — [RevenueCat blog 2026](https://www.revenuecat.com/blog/growth/subscription-app-trends-benchmarks-2026)
- Annual plans: ~72% of annual subscribers cancel in year 1 (2026 data), 35% of annual cancellations in month 1 — [RevenueCat blog 2026](https://www.revenuecat.com/blog/growth/subscription-app-trends-benchmarks-2026)
- Category Y1 realized LTV per payer (median): Health & Fitness $35.64, Business $35.48, Productivity $24.95, Education $22.82, Gaming $11.22 — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- Typical small-app outcome: median monthly revenue one year after launch ≈ $72 (top quartile > $429, top 10% > $2,574); Photo & Video median $124, Travel $35; only 4.6% of new apps reach $10K/month in two years — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- Adapty (via secondary summary): North American weekly-trial users convert 14.5% install-to-trial, 60.5% reach first renewal — [RocketShip HQ summary of Adapty 2026](https://www.rocketshiphq.com/adapty-subscription-app-benchmark-2025-summary/)

### Inferences
- Order of value per download for a subscription app: North America > Asia-Pacific (in RevenueCat's bucket, Australia/NZ and Japan) > Western Europe >> LATAM ≈ MEA ≈ ROW > IN/SEA.
- For this developer, a hard paywall (or near-hard with trial) and a yearly lead plan multiply revenue per install more (5–8×) than moving from Western Europe to the US (~1.7×).
- MEA's fast Day-0 conversion suggests Gulf buyers decide immediately; a strong first-session paywall matters there.

### Gaps
- No public per-country conversion rates (e.g., Switzerland vs Norway vs Saudi) found; only regional buckets.

## 3. iPhone market share per country (where iOS users are the majority)

### Takeaway
iOS has a majority of mobile web traffic in the US, Canada, Japan, Australia, Denmark, Switzerland and Sweden (roughly 55–65%), about half in the UK, and a minority in Germany (~28–36%) and France (~35%). Saudi Arabia is ~42% (volatile); the UAE figure is disputed. All figures are StatCounter mobile web page-view shares (not device ownership), mostly via secondary roundups.

### Cited Findings
- Japan: iOS 60.51% (Sept 2026) / 63.59% (July 2026) — [Mobiloud](https://www.mobiloud.com/blog/android-vs-ios-market-share/); [SQ Magazine](https://sqmagazine.co.uk/iphone-vs-android-statistics/) (StatCounter-based, via search summary)
- Denmark: iOS 62.6% (Jan–Sep 2026) — [SQ Magazine](https://sqmagazine.co.uk/iphone-vs-android-statistics/) (via search summary)
- Australia: iOS 65.3% (Aug 2026) or 62.2% (Jan–Sep 2026) — [Mobiloud](https://www.mobiloud.com/blog/android-vs-ios-market-share/); [Digital Applied](https://www.digitalapplied.com/blog/mobile-os-market-share-2026-ios-vs-android) (via search summary)
- US: iOS 59.8% (Jan–Sep 2026) vs 53.59% (Sept 2026 alone) — sources disagree — [SQ Magazine](https://sqmagazine.co.uk/iphone-vs-android-statistics/); [Mobiloud](https://www.mobiloud.com/blog/android-vs-ios-market-share/)
- Switzerland: iOS ~56.7% (Jan–Sep 2026); Sweden: iOS ~55.1% (Jan–Sep 2026) — [xtendedview](https://xtendedview.com/iphone-vs-android-users-statistics/) / [SQ Magazine](https://sqmagazine.co.uk/iphone-vs-android-statistics/) (via search summary)
- UK: iOS 46.88% (Sept 2026) or 50.4% (Oct 2025–Sep 2026 average) — via search summary of the above roundups
- Germany: iOS 27.63% (Sept 2026) or 35.5% (Jan–Sep 2026); France: iOS 34.5% (Jan–Sep 2026) or 36.3% (Aug 2026) — via search summary of the above roundups
- Saudi Arabia: iOS 42.03% (Oct 2026, StatCounter); appy.to notes Saudi iOS share swung 20.8%–52.3% during the year — [StatCounter Saudi Arabia](https://gs.statcounter.com/os-market-share/mobile/saudi-arabia); [appy.to](https://appy.to/blog/iphone-android-huawei-share-by-country) (via search summary)
- UAE: StatCounter shows iOS 17.94% (Nov 2026), but vendor blogs claim 55–60% — conflicting; StatCounter's UAE number looks anomalous — [StatCounter UAE](https://gs.statcounter.com/os-market-share/mobile/united-arab-emirates); contradicted by [wahmitech.ae](https://wahmitech.ae/blog/ios-first-or-android-first-uae-enterprise-launches) (via search summary)
- Canada, Norway, Netherlands: no 2026 value surfaced in searches.

### Inferences
- Even where iOS is a minority (Germany, France), iOS users carry most subscription revenue: 66–75% of RevenueCat projects in every region get >80% of revenue from iOS ([RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps/)). So iOS share matters less than wealth for an iOS-only developer; it mainly scales the reachable audience.

### Gaps
- Primary StatCounter pages were not opened (only search summaries); Norway, Netherlands, Canada, Kuwait, Qatar 2026 values not found. The UAE figure is unresolved.

## 4. Which non-game categories earn most in the top paying countries

### Takeaway
Overall top-grossing charts in every paying country are led by big-company AI (ChatGPT, Claude, Grok), video/social, dating and streaming — not reachable by a solo dev. Inside the genre charts, the categories where small/indie-style apps still appear in the top 25 are: **Health & Fitness** (calorie, running, cycle, sleep), **Finance** (budgeting, invoice makers, mileage/vehicle logbooks, portfolio trackers), **Utilities** (phone cleanup, VPN, QR, TV remote), **Education** (language learning, driving-theory tests, exam prep). Productivity charts are dominated by AI assistants and mail/cloud apps.

### Cited Findings
**Top-100 grossing (all apps), count by category, 2026-12-14** — Apple RSS top-grossing feed `https://itunes.apple.com/{cc}/rss/topgrossingapplications/limit=100/json` (feed returns max 100), normalized by category ID:
| Country | Games | Entertainment | Photo & Video | Productivity | Lifestyle | Health & Fitness | Education | Utilities | Finance | Business |
|---|---|---|---|---|---|---|---|---|---|---|
| US | 30 | 19 | 11 | 6 | 6 | 4 | 2 | 2 | 0 | 2 |
| UK | 35 | 15 | 10 | 10 | 7 | 5 | 1 | 2 | 0 | 1 |
| Germany | 37 | 15 | 8 | 9 | 3 | 4 | 3 | 1 | 1 | 1 |
| Switzerland | 35 | 17 | 9 | 9 | 6 | 4 | 4 | 1 | 0 | 2 |
| France | 33 | 18 | 8 | 6 | 8 | 4 | 2 | 2 | 0 | 1 |
| Netherlands | 33 | 17 | 8 | 8 | 10 | 6 | 2 | 1 | 0 | 1 |
| Belgium | 34 | 15 | 8 | 7 | 9 | 6 | 2 | 2 | 1 | 2 |
| Norway | 38 | 20 | 8 | 7 | 5 | 4 | 1 | 2 | 0 | 1 |
| Sweden | 40 | 18 | 7 | 8 | 5 | 4 | 2 | 2 | 0 | 1 |
| Denmark | 38 | 20 | 7 | 7 | 6 | 5 | 2 | 3 | 1 | 1 |
| Australia | 31 | 18 | 9 | 6 | 6 | 6 | 1 | 2 | 0 | 3 |
| Canada | 34 | 18 | 9 | 8 | 5 | 6 | 1 | 2 | 0 | 2 |
| Japan | 54 | 14 | 5 | 6 | 1 | 0 | 2 | 0 | 0 | 0 |
| South Korea | 55 | 19 | 7 | 4 | 2 | 0 | 1 | 1 | 0 | 0 |
| Saudi Arabia | 38 | 19 | 9 | 9 | 5 | 0 | 0 | 2 | 2 | 3 |
| UAE | 28 | 19 | 9 | 15 | 5 | 1 | 1 | 4 | 1 | 4 |
- #1 non-game grossing app is ChatGPT in every storefront checked except Saudi Arabia and UAE (TikTok #1, ChatGPT #2); Claude by Anthropic is in the top ~12 in most storefronts; MBC Shahid, OSN+ and TOD by beIN (Arabic streaming/sports) rank high in Saudi/UAE — same feed, 2026-12-14.
- Japan and Korea top-grossing are >50% games and their non-game slots are webtoons/manga (Piccoma, LINE Manga, Naver Webtoon), LINE/Kakao and streaming — same feed.

**Genre top-grossing (top 10 of top 25), 2026-12-14** — `https://itunes.apple.com/{cc}/rss/topgrossingapplications/limit=25/genre={id}/json`
- Health & Fitness: US — MyFitnessPal, LADDER, Flo, Strava, Peloton, Calm, Hume Health, Hatch Sleep, MacroFactor; Germany/Switzerland — Yazio, komoot, Flo, Strava, Zwift, Napper, Runna; Norway — Strava, Flo, Lifesum, Runna, Napper (baby sleep), MIA Health; Japan — Asken (calorie), Luna Luna (period), sleep/alarm apps, Calomil; Saudi Arabia — Calorie Counter, MyFitnessPal, Flo, StepsApp, Mezan ميزان, Wagiff (quitting); France — Strava, Flo, Yazio, Foodvisor, GOWOD.
- Finance: US — MileIQ, TradingView, Rocket Money, Copilot, YNAB, Monarch, EveryDollar; UK — TradingView, Splitwise, MileIQ, Budget Planner (Snoop), Invoice Maker Simple, Freebie Invoice Maker, Mileage Tracker by Driversnote, YNAB, Sage Sole Trader; Australia — Vehicle Logbook by Driversnote, TradingView, Easy Invoice Maker, Splitwise, QuickBooks Self-Employed, Buddy budget, invoice makers, YNAB; Norway — TradingView, YNAB, Abbovakt (subscription tracker), Mileage Tracker by Driversnote, two "Budget Planner" apps, Gimi (pocket money); Germany — Finanzguru, bonify, TradingView, Accountable (self-employed), Outbank, Splitwise, Parqet, Fahrtenbuch (Driversnote logbook); Switzerland — TradingView, Seeking Alpha, ellexx, Splitwise, Magic Heidi (invoicing), Parqet; France — Finary, TradingView, Kakeibo (budget), Facture facile (invoices), Linxo; Saudi Arabia — TradingView, Sahm, TickerChart, Investing.com, OutCap "يحسب صرفك" (Arabic spending tracker), Drahim; Japan — MoneyForward ME, freee (tax filing), Zaim, Moneytree.
- Utilities (all markets): phone storage cleaners (Cleanup, Swipewipe, Cleaner Kit), VPNs (NordVPN, ExpressVPN, Proton), Norton, QR scanners, TV remotes; US also Robokiller/Burner; Saudi Getcontact/caller ID; Japan QR readers and antivirus.
- Lifestyle: dating dominates everywhere (Tinder, Hinge, Bumble, Raya, Feeld); smart-home camera apps (Tapo, Arlo, Wyze); Saudi Arabia — Muslim marriage apps (AlKhattaba, Muzz, Melkah), Aqar real estate; Japan — fortune-telling chat apps, family album; Norway — Knitandnote (knitting).
- Education: Duolingo #1 everywhere; then language-speaking AI apps (Speak, Praktika, Learna), Simply Piano, Quizlet, PictureThis; driving-theory test apps rank in UK (2 apps), Switzerland (iTheorie), Norway (Teoriprøven), France (Code de la route ×2); exam prep (Japan TOEIC/Eiken, Australia PTE).
- Productivity: ChatGPT, Claude, Grok, Gemini, Perplexity, Gmail, Dropbox, WeTransfer, Plaud; mail portals GMX/WEB.DE in Germany; Notta (transcription) in Japan; CamScanner in US/Saudi/France.
- RevenueCat category economics (self-reported): Health & Fitness has highest month-1 RLTV ($24.23) and Y1 RLTV ($35.64); Health & Fitness and Utilities take >100 days median to reach $10K MRR; median yearly price Education $44.99, Health & Fitness $39.94 — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps/)

### Inferences
- Indie-reachable earning niches recurring across paying countries: (a) self-employed money admin — invoice makers, mileage/vehicle logbooks (tax-driven: UK, Australia, Norway, Germany, US), (b) budgeting (YNAB-style, Kakeibo in France, Abbovakt in Norway, OutCap in Saudi), (c) calorie/fitness tracking (crowded, giants), (d) driving-theory tests (country-specific content, needs local rules), (e) phone cleanup utilities (crowded, aggressive weekly plans).
- Saudi finance/lifestyle charts show Arabic-first local apps (OutCap, Mezan, Wagiff, AlKhattaba) earning — evidence that an Arabic-native listing can rank in Saudi grossing charts.
- Japan's grossing leaders are Japanese-made local apps (Asken, MoneyForward, Luna Luna); Western indie apps rarely chart there without deep localization.

### Gaps
- Grossing ranks give no revenue figures; Sensor Tower/Appfigures per-app revenue estimates were not retrievable for these apps here.
- Charts are a single-day snapshot (2026-12-14, pre-holiday).

## 5. Which paying countries can he serve with English, French, Arabic — and is AI translation worth it?

### Takeaway
With his own languages he can natively cover: US, UK, Canada (EN + FR), Australia, New Zealand, Ireland (EN); France, Belgium, Switzerland-Romandie, Luxembourg (FR); Saudi Arabia, UAE, Qatar, Kuwait (AR + EN). German (Germany, Austria, German-Swiss), Dutch, Nordic languages, Japanese and Korean would need translation. Many apps ship English-only listings in the Nordics and Netherlands (high English proficiency), but evidence (mostly vendor case studies) suggests localized listings lift store conversion roughly 15–40%.

### Cited Findings
- Localized screenshots for Japan raised store conversion 36% in a SplitMetrics A/B test (Zimad, a game; ~7 years old) — [SplitMetrics case study](https://splitmetrics.com/customers/zimad-app-store-screenshots-localization/)
- AppTweak figure (secondary): apps localizing screenshots see up to 26% higher conversion in non-English locales; vendor roundups cite 15–40%; one claims +128% downloads for fully localized listings (unverified, outlier) — [appscreens.com](https://appscreens.com/blog/app-localization-download-lift); [screencraftapp.com benchmarks 2026](https://screencraftapp.com/blog/app-store-screenshot-conversion-benchmarks-by-category-2026); [asoagency.io](https://asoagency.io/blogs/translate-app-screenshots-for-new-localization) (vendor sources, via search summary)
- In Japan, Mojo found a long scrolling paywall with strong social proof and a Free-vs-Pro comparison beat its US-style paywall by >20% — paywall design, not only language, differs by market — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- Japanese/German/French/Swiss grossing charts show local-language listings for nearly all top apps (e.g., "Yazio: Kalorien Zähler", "Facture facile", Japanese-titled Asken/Zaim) — Apple RSS genre feeds, 2026-12-14 (see section 4).
- English-titled indie apps rank in Norway's finance top 10 ("Budget Planner", "Mileage Tracker by Driversnote", "YNAB"), but Abbovakt (Norwegian name) is also there — same feed.

### Inferences
- Native coverage gives him the US (largest market) plus UK/CA/AU/NZ/IE (high per-capita payers) in English, France/Belgium/Romandie in French, and the Gulf in Arabic: together this covers most of the money outside Japan/Korea/Germany.
- German is the highest-value translation (Germany + Austria + most of Switzerland; Germany is the #2 storefront by ratings for Things 3 and Structured). Dutch and Nordic come next by per-capita value but are small; many users there accept English apps. Japanese has large spend but needs deep cultural localization and a different paywall style — lowest priority for him.
- AI translation (e.g., Claude) of strings + App Store metadata is cheap and Apple allows separate keywords per localization; the risk is unnatural phrasing in screenshots/paywall. A practical route: machine translate, then have one native speaker review the store listing and paywall only. (Inference; no controlled study of machine vs human translation for app listings was found.)

### Gaps
- No rigorous (non-vendor) study of localized-listing uplift for small non-game apps, and no data on machine vs human translation quality impact.

## 6. Practical: price points per country and VAT

### Takeaway
Apple auto-generates local prices from a base country; on the same tier, Switzerland, Norway, Sweden, Denmark, Australia, NZ, Canada, Japan, Korea and the Gulf show higher local nominal prices (e.g., $9.99 → CHF 9.00, 129 NOK/SEK, 89 DKK, A$14.99, NZ$19.99, ¥1,500, ₩17,000, SAR/AED 39.99). Euro and pound prices are tax-inclusive (VAT 19–25%), so developer proceeds per sale in Europe are lower than the sticker price suggests; US prices exclude sales tax. Median subscription prices are ~$9.99 monthly / $39.99 yearly in North America and Western Europe.

### Cited Findings
- Local prices for the same base product, 2026-12-14 (iTunes lookup): Things 3 = US $9.99; CA $12.99; UK £9.99; DE/FR/NL/BE/AT/FI/IE €9.99; CH CHF 9.00; NO 129 kr; SE 129 kr; DK 89 kr; AU $14.99; NZ $19.99; JP ¥1,500; KR ₩17,000; SA SAR 39.99; AE AED 39.99; QA QAR 39.99; KW $9.99; MA $11.99. Streaks = US $5.99; UK £5.99; euro €6.99; CH CHF 5.00; NO/SE 79 kr; DK 49 kr; AU $9.99; NZ $9.99; JP ¥1,000; KR ₩9,900; SA SAR 24.99; AE AED 22.99 — [iTunes lookup Things 3](https://itunes.apple.com/lookup?id=904237743&country=ch); [iTunes lookup Streaks](https://itunes.apple.com/lookup?id=963034692&country=ch)
- Median subscription prices by user geography: monthly $3.75 (IN/SEA) to $9.99 (North America); yearly $18.32 (IN/SEA) to $39.99 (North America); Western Europe yearly $39.44 (App Store $40.12) and highest weekly ($7.03); Asia-Pacific weekly $6.49 but monthly App Store $6.69; MEA App Store yearly median $27.22 — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- Dominant price architecture: $4.99–$6.99 weekly, $7.99–$9.99 monthly, $29.99–$39.99 yearly; median yearly rose from $31.60 to $34.80 YoY; high-priced apps Y1 RLTV $62.19 vs low-priced $10.69 — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- Adapty pricing index: UK, France, Germany, Italy, Spain index ~1.2× the US subscription price; Netherlands 1.62×; India 0.6×; Turkey 0.7× (other Adapty text says 0.29×, unreconciled); Europe overtook North America as most expensive region on annual, monthly and weekly plans. Self-reported, via search summary — [Adapty SOIS 2026](https://adapty.io/state-of-in-app-subscriptions-report/); [Adapty Pricing Index](https://adapty.io/app-subscription-pricing-index/)
- Apple price/tax mechanics: developers choose a base storefront and Apple computes equivalent local prices; Apple periodically re-equalizes prices and proceeds after VAT/FX changes (e.g., Jan 2026: Finland, Lithuania, Russia 20%→22% VAT, Kazakhstan 12%→16%; Dec 2026: Botswana, Colombia, Egypt, Rwanda, Türkiye). Auto-renewable subscriptions are excluded from automatic equalization unless the developer changes them — [pricepush.app 2026 guide](https://pricepush.app/blog/apple-2026-pricing-tax-changes-in-app-purchases); [ASO World Dec 2026](https://asoworld.com/en/blog/apple-app-store-price-tax-changes-five-markets-december-2026/); [mirava.io](https://www.mirava.io/blog/apple-app-store-price-tiers-how-they-work-2026) (secondary, via search summary)

### Inferences
- Because euro prices include VAT (e.g., ~19–21% in Germany/France/NL, 25% in Nordics; general knowledge, not sourced here), a €9.99 sale yields fewer proceeds than a $9.99 US sale (US tax added on top). Switzerland's lower VAT (≈8%, general knowledge) means CHF prices keep more for the developer.
- Pricing tip: set the base country to the US and then manually raise prices in Switzerland, Norway, Denmark and the Netherlands for subscriptions (Adapty finds Netherlands 1.62× US and Europe 1.2× tolerated); keep Gulf at the auto-equalized SAR/AED levels; don't discount Western markets.

### Gaps
- Exact current VAT rates and Apple's per-country proceeds table (App Store Connect "Pricing and Availability") not retrieved from a primary source.
- No Switzerland/Norway/Japan-specific price index values from Adapty found.

## Proposed ranked shortlist (synthesis for the report writer)
This ranking combines: total spend (Sensor Tower/Appfigures estimates), RevenueCat region RPI/conversion, Adapty country LTV, the indie rating-density proxy above, iOS share, and his language fit. It is an inference, not a sourced ranking.

| Rank | Country | Why | Language route | Key facts |
|---|---|---|---|---|
| 1 | United States | Biggest non-game spend ($33.6B 2025, Appfigures est.), highest RPI (NA D60 $0.55; iOS $0.65), best conversion (trial-to-paid 34.2%) | English (native-quality) | iOS ~54–60%; $9.99/mo, $39.99/yr medians |
| 2 | United Kingdom | ~4% of global IAP (2024), +18–24% growth in 2025; LTV $23.6 (Adapty) > US; finance top-grossing has invoice/mileage indie apps | English | iOS ~47–50%; £ prices incl. 20% VAT |
| 3 | Canada | LTV $20.9 (Adapty) > US; same NA conversion bucket; high indie rating density | English + French (both native for him) | CA$12.99 for a $9.99 tier |
| 4 | Australia (+ NZ) | APAC bucket RPI D14 $0.28 > W. Europe; highest Streaks/Things rating density; finance chart full of invoice/logbook apps | English | iOS ~62–65%; A$14.99 / NZ$19.99 for $9.99 tier |
| 5 | Germany (+ Austria, German Switzerland) | 2nd-largest storefront for indie productivity apps by ratings; ~4% of global IAP; +20% growth Q4 2025 | Needs German (AI translation + review) | iOS only ~28–36%; €9.99 incl. 19–20% VAT |
| 6 | Switzerland | Highest median 1-yr LTV globally ($28.5, Adapty); highest indie rating density per capita | French (Romandie) natively; German for the majority | iOS ~57%; CHF 9.00 for $9.99 tier; low VAT |
| 7 | France (+ Belgium, Luxembourg) | Large market, +28% IAP growth Q4 2025; Europe prices ~1.2× US (Adapty); lower indie density than Germany | French (native) | iOS ~35%; €9.99 incl. 20% VAT |
| 8 | Netherlands | High indie rating density; Adapty price index 1.62× US; English widely accepted | English OK, Dutch better | iOS share not found |
| 9 | Nordics (Norway, Sweden, Denmark) | W. Europe LTV, high iOS (DK ~63%, SE ~55%), English-tolerant; small | English OK; local language optional | 129 NOK/SEK, 89 DKK per $9.99 tier; ~25% VAT |
| 10 | Saudi Arabia + UAE (+ Qatar, Kuwait) | Fast IAP growth (+43%/+46%), Qatar LTV $27.5 (Adapty), Arabic-first apps chart in Saudi finance/health; but MEA RPI ~$0.10 and trial-to-paid ~20%; paid-upfront density very low | Arabic + English (native) | Saudi iOS ~42% (volatile); UAE disputed; SAR/AED 39.99 per $9.99 tier |
| (later) | Japan, South Korea | Huge spend, high LTV (Japan $23.4), iOS ~60% in Japan; but local apps dominate and need deep localization and a different paywall style | Japanese/Korean needed | ¥1,500 / ₩17,000 per $9.99 tier |
