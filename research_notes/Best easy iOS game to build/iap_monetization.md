# IAP Monetization for Casual/Puzzle iOS Games (2025-2026), with a Focus on Small/Indie Developers

> Research method note: WebFetch could not reach any of the main sources in this session. appmagic.rocks, macrumors.com and gamedevreports.substack.com all failed DNS resolution because they are outside the session's network allowlist. Every finding below therefore comes from WebSearch result summaries and snippets, not from reading the full pages. Treat exact figures as "as reported by search snippets" and check them against the primary source before quoting them in a final deliverable. Many benchmark numbers come from vendor or agency blogs that conflict with each other, and the conflicts are flagged where they appear. Today's date is 2026-12-14.

## 1. Benchmark ARPDAU, payer conversion and LTV for casual/puzzle games (iOS vs Android)

### Takeaway
For a hybrid (ads + light IAP) casual puzzle game, the usual planning range is about **$0.05-$0.25 blended ARPDAU**. Ads-only casual games sit near **$0.01-$0.05**. Top IAP-led puzzle titles reach **$0.11-$0.31 IAP-only ARPDAU**. Typical payer conversion is **about 1-3% of users per month**. iOS users are worth **about 2-5x** Android users, and some lifecycle stages show up to 8x on ARPPU. No authoritative free iOS-only puzzle benchmark was found.

### Cited Findings
**ARPDAU**
- Genre guides give conflicting ARPDAU ranges for casual (puzzle, match-3):
  - $0.05-$0.15, with top performers at $0.20-$0.30 — [Juego Studio](https://www.juegostudio.com/blog/arpdau-benchmarks-by-game-genre)
  - $0.03-$0.10 for casual/puzzle, from a 2024-2025 reference set — [RevenueFlex](https://revenueflex.com/blog/arpdau-calculator-benchmark-guide/)
  - Casual ads-only $0.01-$0.05 versus casual hybrid (ads + light IAP) $0.08-$0.25 — [Galaxy4Games](https://galaxy4games.com/en/knowledgebase/blog/mobile-game-monetization-trends-2026-what-publishers-and-studios-should-track)
- An AdMob-focused 2026 benchmark lists US puzzle/casual ARPDAU at $0.07-$0.16 (no iOS split) — [RevenueLab](https://www.revenuelab.fyi/blog/admob-ecpm-benchmarks-2026)
- IAP-only ARPDAU for top puzzle titles in 2025, from Sensor Tower data via Naavik:
  - Gossip Harbor (merge) $0.31
  - Royal Match $0.17
  - Candy Crush Saga $0.11
  - The source notes that UA spend explains much of the gap. — [Naavik](https://naavik.co/digest/what-leading-match-3-and-merge-games-do-differently/)
- A Unity LevelPlay case study (Japanese studio Barows) reports +46.6% ARPDAU on iOS and +8.4% on Android for a match-3 game after a mediation switch. This is a vendor case study, not a benchmark. — [Unity](https://unity.com/resources/barows-levelplay)

**Payer conversion and ARPPU**
- AppsFlyer data, as cited by a secondary blog: only about 1.9% of mobile game users pay in a given month — [Moonetix](https://moonetix.com/academy/monetization/mobile-game-monetization-statistics) / [NextApp](https://blog.nextappinc.com/mobile-game-monetization-statistics/) (secondary)
- Casual payer conversion claims vary widely. One source says 2-5% of DAU, another says 0.5-1% is acceptable for most casual genres, and a third says "most games 1-3%" — [Playio](https://blog.playio.co/arppu-mobile-games); [Zorka](https://zorka.agency/blog/13-kpis-to-measure-your-mobile-game) (both secondary, conflicting)
- Casual puzzle ARPPU of $8-$15/month, attributed to GameAnalytics 2025 data. Mid-core strategy is $40-$90 and hardcore RPG more than $120. Not verified against GameAnalytics, whose 2025 report sits behind a lead form. — [Coinis glossary](https://coinis.com/glossary/average-revenue-per-paying-user)
- D90 IAP ARPPU for mobile games of roughly $7-$10 — [Playio](https://blog.playio.co/arppu-mobile-games) (the page has garbled data and an unverifiable date)

**iOS vs Android**
- Liftoff 2025 Casual Gaming Apps Report: average D30 ROAS for casual games in 2024 was **47% on iOS vs 15% on Android** — [Liftoff](https://liftoff.ai/2025-casual-gaming-apps-report/)
- AppMagic 2025 (strategy-genre data): App Store ARPPU was historically 4-5x Google Play, widening to up to 8x at some lifecycle stages in 2025 — via [AppMagic Monetization Report 2025 summary](https://gamedevreports.substack.com/p/appmagic-mobile-games-monetization)
- iOS users can out-earn Android users by up to 5x in revenue per user — [Galaxy4Games](https://galaxy4games.com/en/knowledgebase/blog/mobile-game-monetization-trends-2026-what-publishers-and-studios-should-track)
- RevenueCat data, as cited by a vendor blog: D60 revenue per install of $0.38 on iOS vs $0.14 on Android (about 2.7x). This covers subscription apps generally. — [vmobify](https://vmobify.com/blog/app-arpu-ltv-benchmarks) (secondary)
- AppMagic 2025: overall mobile game market revenue rose 3.5% YoY, and the **App Store drove growth** — [LinkedIn summary of AppMagic report](https://www.linkedin.com/posts/aslashcev_i-went-through-appmagics-60-page-mobile-activity-7399521308579106817-wr2g) (secondary)
- GameAnalytics 2025 top-quartile D1 retention (all genres): 31-33% on iOS vs 25-27% on Android — as cited by [Digital Minds BPO](https://digitalmindsbpo.com/blog/mobile-game-retention-benchmarks/) (secondary)

**Market size**
- Mobile puzzle IAP revenue was more than $10B in 2025 (+14% YoY), per Sensor Tower — [Naavik](https://naavik.co/digest/how-niche-subgenres-are-reshaping-the-mobile-puzzle-market/)
- AppMagic puts puzzle at $7.7B to $8.8B (+14.7% YoY). The sub-genres compare as follows:
  - Block Puzzle grew sharply
  - Sort and Fill & Organize grew
  - Merge grew +61%
  - Match-3 grew only about 5%
  - Source: [AppMagic Monetization Report 2025 PDF](https://appmagic.rocks/files/img-blog/EN_Monetization_Report_2025.pdf); [GameDev Reports summary](https://gamedevreports.substack.com/p/appmagic-mobile-games-monetization)
- Block Blast reportedly had 303M downloads in 2025, and the block-puzzle sub-genre grew 71% in H1 2025. This comes from a marketing-oriented guide and is unverified. — [Anything.com](https://www.anything.com/blog/mobile-game-app-ideas)

### Inferences
- For a solo-dev iOS puzzle game with little or no paid UA, a realistic planning range is **$0.03-$0.10 blended ARPDAU**. Reaching more than $0.15 usually needs a deep IAP economy (lives, boosters, fail offers, passes) and live-ops that small developers rarely sustain.
- Revenue scales with DAU. At $0.05 ARPDAU, 1,000 DAU is about $50/day (about $1.5K/month gross), and 10,000 DAU is about $15K/month.
- Being iOS-first is economically sound for an IAP-led casual game because of the 2-5x per-user revenue premium.
- One secondary source claims a 30-day LTV of about $3.60-$5.40 for casual puzzle games at $0.08-$0.12 ARPDAU and 15% D30 retention ([vmobify](https://vmobify.com/blog/app-arpu-ltv-benchmarks)). The arithmetic looks inflated: ARPDAU multiplied by cumulative active days over the first 30 days, typically about 6-10 days, gives roughly $0.50-$1.20. **Do not use that figure.**

### Gaps
- No primary, free, iOS-only puzzle benchmark (ARPDAU, conversion, LTV) for 2025-2026 was accessible. GameAnalytics, Sensor Tower and AppMagic full reports are gated or were unreachable.
- No reliable iOS-specific payer-conversion number for puzzle games was found.

## 2. Which IAP types work best in simple games, and typical price points

### Takeaway
In top hybrid-casual puzzle games, the biggest IAP earners are **contextual "fail/continue" offers at about $0.99-$4.99**, coin packs, boosters and extra lives. Live-ops games add a **$9.99 monthly season pass** (Royal Pass). For simple indie puzzle games, the dependable products are:
- **"Remove Ads" at $2.99-$4.99**
- hint/booster packs
- a supporter pack or premium unlock

Subscriptions (VIP) are a small but growing share of game revenue.

### Cited Findings
**Fail/continue offers (the #1 hybrid-casual puzzle IAP)**
- AppMagic's fail-offer analysis:
  - Color Block Jam's $4.99 "fail" offer generates more than 20% of total IAP revenue and is its top-earning purchase.
  - Screwdom's $4.99 "keep up" offer brings in about 14.5% of IAP.
  - Another snippet says a single fail offer drives about 33% of IAP revenue for one title.
  - Source: [AppMagic – Hybridcasual Puzzles: Turning Failure into Revenue](https://appmagic.rocks/blog/fail-offers) (snippets only; full page unreachable)
- AppMagic 2025 notes a trend toward **customizable offers**, where players assemble the bundle themselves. A summary says top titles are testing **$0.99 low-priced offers**. — [AppMagic report summary on LinkedIn](https://www.linkedin.com/posts/aslashcev_i-went-through-appmagics-60-page-mobile-activity-7399521308579106817-wr2g) (secondary, unverified)
- AppMagic's puzzle offer table includes $0.39, $0.99 and $1.99 entries up to $99.99, plus a "rookie starter pack" label. The text extraction is garbled, so price-to-offer mapping can't be confirmed. — [AppMagic PDF](https://appmagic.rocks/files/img-blog/EN_Monetization_Report_2025.pdf)

**Passes (Royal Match)**
- The Royal Pass is a one-time **$9.99** IAP per season — [trendapps.dev](https://trendapps.dev/app/ios/1482155847/)
- An analysis values its rewards at about $219 in coin-equivalent terms — [GameMakers](https://www.gamemakers.com/p/royal-matchs-219-battle-pass-secret)
- It unlocks at level 37 and has 30 reward steps over about a month — [Udonis](https://www.blog.udonis.co/mobile-marketing/mobile-games/royal-match-analysis)
- Royal Match earns mainly from extra lives, boosters and coins — [Udonis](https://www.blog.udonis.co/mobile-marketing/mobile-games/royal-match-analysis)
- Royal Match's 2025 revenue estimate is about $1.37B (Sensor Tower, first annual dip) — [Gamigion](https://www.gamigion.com/dream-games-monopoly-one-match-3-game-became-the-biggest-ad-buyer-in-mobile-gaming/). This conflicts with $1.75B from another tracker — [rec0ded88](https://rec0ded88.com/live-player-count/royal-match/).

**Remove Ads**
- Remove-ads listings on the App Store cluster at $2.99-$4.99:
  - 10x10 Matrix: $2.99 — [App Store](https://apps.apple.com/us/app/10x10-matrix/id964530031)
  - Word Search Journey: $4.99 — [AppRank](https://apprank.io/word-search-journey-puzzle-6220)
  - Art of Puzzles: tiers from $4.99 up to $29.99 — [AppRank](https://apprank.io/art-of-puzzles-jigsaw-games-9262)
- At scale, the ad-heavy puzzle game Outlets Rush made about $1.8M in iOS ad revenue vs about $10K in IAP. Its $5.99 remove-ads option is deliberately not promoted because ads earn more. — [Gamigion](https://www.gamigion.com/these-4-games-make-more-from-ads-on-ios-than-you-think/)
- An indie developer found that moving the remove-ads button to the **game-over screen** changed purchase behavior. This is old data (2018). — [Team Dare](https://www.darethemonkey.com/2018/04/02/increasing-in-app-purchase-revenue-2/)
- The claim that "remove ads is the most popular IAP in casual games" comes from a generic tutorial with no data. — [Generalist Programmer](https://generalistprogrammer.com/tutorials/phaser-game-monetization-guide) (weak)

**Indie IAP setups**
- Noodle Pop (indie iOS spatial puzzle) removed all ads in v1.0.4 and kept a **Supporter Pack + Hint Packs**. The developer's reasoning: without tens of thousands of DAU, ad eCPMs on a calm puzzle earn almost nothing. No revenue numbers were given. — [DEV Community](https://dev.to/clovercase_dev/why-i-removed-every-ad-from-my-ios-puzzle-game-noodle-pop-1pn1)
- Tare (indie puzzle) uses a single **$2.99 one-time unlock**, with no ads and no subscription — [Lagerland](https://lagerland.app/journal/puzzle-game-no-ads-one-purchase/)

**Subscriptions**
- RevenueCat's 2026 edition describes gaming subscriptions as structurally lower priced, at about **$4.99/month and $24.99/year** median. In the 2025 edition, gaming apps were among the most likely to use a pure trial strategy (34%). — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps); [RevenueCat SOSA 2025](https://www.revenuecat.com/state-of-subscription-apps-2025) (figures via search summaries)
- Gaming trial-to-paid conversion is weak:
  - 2024 edition: 30.8%
  - Later edition: 4.4% median for Gaming vs 9.1% for Business. This likely uses a different metric, so the two aren't comparable.
  - Over 90% of game trials are shorter than 4 days (2024 edition).
  - Source: [RevenueCat SOSA 2024](https://www.revenuecat.com/state-of-subscription-apps-2024); [vmobify](https://vmobify.com/blog/free-trial-conversion-rate)
- Subscriptions reportedly rose from about 4% to about 7% of revenue across games that also use IAP and ads. This is a market-wide estimate from a trade blog. — [GameTechMarket](https://gametechmarket.com/mobile-gaming-trends-2026/)

**Battle-pass statistics**
- A 2026 compilation of battle-pass statistics exists — [VoxBooster](https://voxbooster.com/blog/battle-pass-statistics-2026/). It was not reviewed in detail and is a secondary aggregator.

### Inferences
- **Recommended starter catalog for a simple iOS puzzle game:**
  1. Remove Ads at $2.99-$4.99, ideally bundled with a small hint/booster grant
  2. Hint/booster/coin packs at $0.99 / $2.99 / $4.99 / $9.99
  3. A contextual continue/fail offer ($0.99-$4.99) at the moment of failure, if the game has fail states
  4. A one-time starter pack ($0.99-$1.99)
  5. Optionally, later, a monthly pass at about $4.99-$9.99, or a VIP subscription at about $4.99/month (ad-free + daily coins)
- Passes, subscriptions and live-ops events take ongoing content work. They pay off only once there is a retained player base.
- Cosmetic themes/skins and level packs were barely covered by 2025-2026 sources. They are probably secondary earners in this genre.

### Gaps
- No source quantified the share of IAP revenue from Remove Ads, cosmetics/themes or level packs in puzzle games.
- No 2025-2026 data was found on VIP-subscription conversion rates specific to casual puzzle games.

## 3. Hybrid monetization: how rewarded ads, interstitials and IAP combine; IAP vs ads share for puzzle games

### Takeaway
Puzzle is the most ad-dependent game genre, accounting for about 53% of all game ad revenue. Hybrid-casual puzzle titles usually land at **about 45-70% IAP / 30-55% ads**. Sensor Tower's hybrid-casual puzzle and lifestyle figure is **59% IAP / 41% ads**. Small games without IAP depth skew heavily to ads, but ads pay meaningfully only at scale (tens of thousands of DAU). Rewarded video is the highest-eCPM format.

### Cited Findings
**Revenue mix**
- Sensor Tower: lifestyle and puzzle hybrid-casual is 59.0% IAP / 41.0% IAA. Hybrid-casual IAP reached $4.2B in 2025 (+20% YoY). Puzzle accounts for 53% of all game ad revenue, with arcade second at 13%. The top 10 games hold 11% of ad revenue vs 22% of IAP revenue, so IAP is more winner-take-all. — [Sensor Tower: Mobile Game Ad Monetization in 2026 (via GameDev Reports)](https://gamedevreports.substack.com/p/sensor-tower-mobile-game-ad-monetization) (snippet-level; some summaries conflict)
- Other mix estimates:
  - Puzzle/merge hybrids land near 45/55 IAP-to-ads — [GameGrowthAdvisor](https://gamegrowthadvisor.com/blog/2026-06-02-hybrid-monetization-mobile-games-iap-ads-guide-2026/)
  - Puzzle/logic at about 70% IAP / 30% ads — [MonetizationGuy](https://monetizationguy.com/articles/hybrid-monetization-ads-iap-subscription-decision)
  - Hybrids get about 20-50% of revenue from IAP — [Gamigion](https://www.gamigion.com/2025-hybridcasual-market-overview-with-real-data/)
- Case examples:
  - Cube Land (3D blast puzzle, Rotatelab): more than $19M lifetime IAP from 2.1M downloads, with ads close to half of total revenue — [Gamigion](https://www.gamigion.com/19m-in-iap-2-1m-downloads-how-rotatelab-turned-a-3d-blast-puzzle-into-a-silent-casual-cash-cow/)
  - A Unity puzzle game listed for sale: about 150K MAU, 65% ads / 35% IAP, about $2.2M trailing revenue, about $1.28M profit — [Acumenwire](https://acumenwire.com/p/mobile-puzzle-game-1-28m-profit-4-5m-asking-3-5x-multiple-5daf6812a337f5a7)
  - Outlets Rush: about $1.8M iOS ad revenue vs about $10K IAP — [Gamigion](https://www.gamigion.com/these-4-games-make-more-from-ads-on-ios-than-you-think/)

**eCPMs and ad formats**
- Tenjin/CAS.AI benchmark (Q2 2024, older data), US iOS: rewarded video $24.39 eCPM, interstitial $23.17. US Android: rewarded $30.25, interstitial $16.15. — via [Playio](https://blog.playio.co/mobile-game-ecpm-benchmarks-2026) / [Mistplay](https://business.mistplay.com/resources/mobile-ads-ecpm)
- RevenueLab 2026 AdMob benchmark, US puzzle/casual: rewarded $15-$22, interstitial $10-$15 — [RevenueLab](https://www.revenuelab.fyi/blog/admob-ecpm-benchmarks-2026)
- TopOn H1 2025: rewarded video is the top eCPM format. On iOS, rewarded, interstitial and splash show notably higher eCPMs. — [TopOn report](https://mores.toponad.com/reports/TopOn%20Global%20Mobile%20Games%20Monetization%20Report%20_%202025%20H1.pdf)
- Appodeal 2025: iOS has higher eCPMs, especially in North America and Europe — [Appodeal eCPM Report 2025](https://appodeal.com/wp-content/uploads/2025/03/Appodeal-The-Latest-eCPM-Report-2025.pdf)
- A casual puzzle game with 100K DAU makes about $5K-$30K/month from ads alone. The source is a guide with an odd "2027" title, so treat it with caution. — [MakeAnAppLike](https://makeanapplike.com/article/gaming/indie-game-monetization-subscriptions-ads-premium)

**Ads at small scale (indie experience)**
- An indie "Going Free" postmortem (older, about 2020): $1,301 total revenue, of which $1,118 came from ads and $183 from IAP (a VIP pack that included ad removal) — [Game Developer](https://www.gamedeveloper.com/business/going-free---post-mortem)
- Noodle Pop's developer: ad eCPMs earn "almost nothing" below tens of thousands of DAU — [DEV Community](https://dev.to/clovercase_dev/why-i-removed-every-ad-from-my-ios-puzzle-game-noodle-pop-1pn1)

### Inferences
- The standard hybrid stack for a simple puzzle game is:
  - rewarded video for hints, continues and double rewards
  - interstitials between levels after the first few levels, with frequency caps
  - a remove-ads IAP that removes interstitials but keeps opt-in rewarded ads
  - consumable IAP for players who want to skip the ads
- For an indie game at about 1-10K DAU, ads probably give a predictable baseline and IAP gives upside from a few whales. Paid UA is unlikely to pay back without a solid IAP layer, given Liftoff's 47% iOS D30 ROAS average.
- Ad revenue is less concentrated than IAP (top 10 hold 11% vs 22%), so ads are relatively friendlier to long-tail and indie titles.

### Gaps
- No clean iOS-only, US-only, puzzle-only eCPM benchmark for 2025-2026 was found. Vendor sources conflict on whether iOS or Android leads on rewarded.
- The Sensor Tower 59/41 split could not be read in full. Some write-ups give conflicting H1 2025 totals.

## 4. Apple fees and rules: Small Business Program, StoreKit 2, subscriptions, US external links, EU DMA

### Takeaway
**Small Business Program commission**
- A small developer with under $1M in prior-year proceeds pays a **15% commission** on paid apps and IAP. They must enroll.
- Auto-renewing subscriptions are 15% after the first year in the standard program.

**US external purchase links**
- Since the **April 30, 2025** Epic ruling, US apps may link out to web checkout. Apple currently charges **0%** on those purchases.
- The **9th Circuit (Dec 11, 2025)** said Apple may eventually charge a "reasonable" cost-based commission and limit how prominent the links are.
- In **Aug 2026** Apple proposed **5% for Small Business Program developers and 15% for others**. As of the latest found reporting, the district court had not set the rate.

**EU**
- Apple announced revised terms in **Aug 2026**, effective **Oct 1, 2026**. They introduce a 5% Core Technology Commission (CTC) for apps distributed outside the App Store and drop the earlier initial acquisition fee and store services fee. Search snippets of Apple's newsroom give conflicting App Store rates.

### Cited Findings
**Small Business Program**
- Eligibility: up to $1M in proceeds in the previous calendar year, giving a reduced 15% commission on paid apps and IAP of digital goods. Proceeds are net of Apple's commission and taxes and are pooled across associated developer accounts. If a developer passes $1M in the current year, the standard 30% applies to future sales. A developer can re-qualify the year after falling back below $1M. — [Apple Developer – Small Business Program](https://developer.apple.com/app-store/small-business-program/); [Apple Newsroom, Nov 2020](https://apple.com/newsroom/2020/11/apple-announces-app-store-small-business-program)

**US external purchase links (Epic v. Apple)**
- **April 2025:** Judge Yvonne Gonzalez Rogers barred Apple from charging any commission on purchases made through external links in US apps. She also barred restrictions on link styling and "scare screens." Apple then updated its US guidelines to allow links to its developers' own websites. — [GSMArena](https://www.gsmarena.com/apple_banned_from_monetizing_and_restricting_external_payment_links_in_apps_in_the_us-news-67609.php); [TechCrunch, May 2, 2025](https://techcrunch.com/2025/05/02/apple-changes-us-app-store-rules-to-let-apps-redirect-users-to-their-own-websites-for-payments)
- Before the ruling, Apple's link-out program charged 27% (12% for small businesses), and almost no developers used it — [MacRumors, Dec 11, 2025](https://www.macrumors.com/2025/12/11/apple-app-store-fees-external-payment-links/); [9to5Mac, Jan 2024](https://9to5mac.com/2024/01/16/apple-revises-us-app-store-rules-to-let-developers-link-to-outside-payment-methods-but-it-will-still-charge-a-commission/)
- **Dec 11, 2025 Ninth Circuit ruling:** the court upheld the contempt finding but said Apple may charge a commission limited to "costs that are genuinely and reasonably necessary for its coordination of external links… but no more," plus some IP compensation. Apple may also bar links from being more prominent than IAP options. The case was remanded to the district court to set the rate. — [Justia – Epic v. Apple, 9th Cir. No. 25-2935](https://law.justia.com/cases/federal/appellate-courts/ca9/25-2935/25-2935-2025-12-11.html); [Fenwick](https://www.fenwick.com/insights/publications/ninth-circuit-largely-upholds-ruling-in-epic-v-apple); [MacRumors](https://www.macrumors.com/2025/12/11/apple-app-store-fees-external-payment-links/)
- **2026:** Apple petitioned the Supreme Court. The Supreme Court denied Apple's request to stay the district court proceedings, which forced Apple to disclose its proposed rates. — [SCOTUS docket filing, Aug 12, 2026](https://www.supremecourt.gov/DocketPDF/25/25-1311/418814/20260812134307741_2026-08-12%20SCOTUS%20-%20Application%20for%20Stay%20of%20District%20Court%20Proceedings%20w%20Apps.pdf)
- **Aug 2026 proposal:** Apple asked the court for commissions of 5% to 15% on external-link purchases: **5% for Small Business Program apps, 15% for standard apps**. Epic called this "far outside" the court's guidance and said it would appeal anything above 0%. — [TechCrunch, Aug 14, 2026](https://techcrunch.com/2026/08/14/apple-proposes-to-take-a-15-cut-of-purchases-made-outside-the-app-store/); [AppleInsider, Aug 13, 2026](https://appleinsider.com/articles/26/08/13/apples-latest-commission-rates-for-external-app-store-purchases-havent-satisfied-epic)
- Apple's own filing indicates its commission on link-out purchases stays at zero until the district court sets a new rate. No final rate had been found as of Dec 2026. — via [SCOTUS filing](https://www.supremecourt.gov/DocketPDF/25/25-1311/418814/20260812134307741_2026-08-12%20SCOTUS%20-%20Application%20for%20Stay%20of%20District%20Court%20Proceedings%20w%20Apps.pdf); see also Apple's [FY2026 10-K](https://www.sec.gov/Archives/edgar/data/0000320193/000032019326000026/aapl-20260926.htm)
- Background on how external purchase rules developed for Apple and Google — [Frankfurt Kurnit (fkks)](https://technologylaw.fkks.com/post/102mp7y/update-your-app-external-purchase-developments-for-apple-google)

**EU (Digital Markets Act)**
- In 2024-2025 the European Commission found that Apple's steering rules and the €0.50 per-install Core Technology Fee fell short of DMA compliance — [European Commission](https://digital-strategy.ec.europa.eu/en/news/commission-sends-preliminary-findings-apple-and-opens-additional-non-compliance-investigation); [EC April 2025](https://digital-strategy.ec.europa.eu/en/news/commission-closes-investigation-apples-user-choice-obligations-and-issues-preliminary-findings)
- **Aug 2026 Apple Newsroom announcement**, effective Oct 1:
  - It eliminates the initial acquisition fee and store services fee.
  - It replaces the per-install Core Technology Fee with a **5% Core Technology Commission** on digital transactions in apps distributed **outside** the App Store.
  - Snippets give **conflicting App Store rates**. One says "26%" for IAP. Another says "15% for the vast majority of developers including Small Business Program." Link-out/alternative payment rates are given as 20% / 15%, with 10% for program members.
  - Source: [Apple Newsroom (UK), Aug 2026](https://www.apple.com/uk/newsroom/2026/08/apple-announces-changes-for-apps-in-the-european-union/) (snippets inconsistent; verify on Apple's developer site)
- The June 2025 EU interim terms (2% initial acquisition fee, 5% or 13% store services fee tiers) could not be confirmed by search in this session.

**StoreKit 2 and subscriptions**
- No StoreKit 2-specific 2025-2026 policy changes were found in this session's searches.

### Inferences
- A solo developer should enroll in the Small Business Program right away: 15% instead of 30% doubles the margin gain on every dollar.
- **US web checkout** is currently commission-free and may later cost about 5% for small businesses if Apple's proposal is adopted. After payment-processor fees of about 3-5%, it beats the 15% IAP rate. However, in-app link-out adds friction and usually converts worse than native IAP. For a low-ticket casual game (purchases of $0.99-$4.99), the savings are modest and probably not worth the engineering and UX cost early on. It matters more for larger packs or subscriptions.
- EU terms are in flux, so most indie developers should just use standard App Store IAP in the EU.

### Gaps
- The final US link-out commission rate is not set as of the latest found reporting (Aug 2026 proposal stage).
- Exact EU App Store commission rates under the Oct 2026 terms are inconsistent in the snippets; verify them on developer.apple.com.
- StoreKit 2 / Advanced Commerce API / subscription-rule details (such as 15% after year one, offer codes and win-back offers) were not researched in depth.

## 5. Case studies: indie/solo devs with meaningful revenue from simple iOS puzzle games

### Takeaway
Credible, recent, numeric indie case studies for simple iOS puzzle games (sort, Sudoku, word, block, tile-match) were **not found** in searchable sources. The verifiable examples are either small studios with large revenue or tiny indie results. Base rates for indie apps are low: most earn under $100/month.

### Cited Findings
**Small studios with large revenue**
- Cube Land (Rotatelab, 3D blast puzzle): more than $19M lifetime IAP from about 2.1M downloads, with ads close to half of total revenue. A small studio, but not solo. — [Gamigion](https://www.gamigion.com/19m-in-iap-2-1m-downloads-how-rotatelab-turned-a-3d-blast-puzzle-into-a-silent-casual-cash-cow/)
- A Unity mobile puzzle game listed for acquisition: about 150K MAU, 65% ads / 35% IAP, about $2.2M trailing revenue, $1.28M profit, about $4.5M asking price. A business listing, not a verified postmortem. — [Acumenwire](https://acumenwire.com/p/mobile-puzzle-game-1-28m-profit-4-5m-asking-3-5x-multiple-5daf6812a337f5a7)

**Small indie results**
- "Going Free" postmortem (older, about 2020, paid to free): total $1,301, of which $1,118 was ads and $183 IAP. Players reacted negatively to adding IAP to a formerly paid game. — [Game Developer](https://www.gamedeveloper.com/business/going-free---post-mortem)
- A designer-turned-developer's solitaire game reportedly earned about $10K/month in ad revenue. Self-reported and undated. — via [Anything.com](https://www.anything.com/blog/mobile-game-app-ideas) (unverified)
- Noodle Pop, Tare and Prism Forge are recent indie iOS puzzle games that publish their monetization reasoning but no revenue figures — [DEV Community](https://dev.to/clovercase_dev/why-i-removed-every-ad-from-my-ios-puzzle-game-noodle-pop-1pn1); [Lagerland/Tare](https://lagerland.app/journal/puzzle-game-no-ads-one-purchase/); [Loredan Substack](https://loredan.substack.com/p/no-in-app-ads-works-offline-what)

**Base rates for indie apps**
- Most indie apps earn under $100/month from the stores (estimated). Among apps earning $1K+/month, the median is about $3,500/month. — [DEV Community – analysis of 931,000 indie apps](https://dev.to/appsupa/solo-app-developer-income-what-931000-indie-apps-really-earn-3797)
- Subscription apps have about a 4.6% chance of reaching $10K/month within two years — [Indie Maker List](https://indiemakerlist.com/research/how-much-do-indie-hackers-make/)

**Market context for niche sub-genres**
- Niche puzzle sub-genres (screw/sort/jam/block) are reshaping the puzzle market. These hybrid-casual hits come mostly from mid-sized studios. — [Naavik](https://naavik.co/digest/how-niche-subgenres-are-reshaping-the-mobile-puzzle-market/); [AppMagic Q1 2025 hybridcasual top 10](https://appmagic.rocks/blog/hybridcasual-q1-2025)

### Inferences
- Realistic expectations for a solo developer's simple iOS puzzle game without paid UA: hundreds to low thousands of dollars per month if it finds an organic niche. Breakout outcomes ($10K+/month) need either viral or ASO success or a UA-funded hybrid economy.
- The best available evidence suggests a lean IAP catalog (remove-ads + hints + supporter pack), with rewarded ads added only once DAU is meaningful.

### Gaps
- No verified 2025-2026 solo-developer revenue numbers were found for Sudoku, word, sort, block or tile-match iOS games. Reddit threads (r/iOSProgramming, r/gamedev, r/IndieDev) and Indie Hackers did not appear in search results. Fetching them directly might surface examples, but WebFetch was blocked for several domains in this session.
