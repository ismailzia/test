# Emerging iOS app niches for a solo developer (late 2026)

Researched 2026-12-14. Scope: new niches for app #3, outside the classic list already studied (finance tracker, prayer-lock blocker, tip/mileage, invoice, debt payoff, baby log, receipt keeper). Developer constraints are in `00_prior_research_and_developer_context.md`: SwiftUI, data stays on the phone, no server, Apple IAP only, no ads or paid ads, Arabic/French/English.

**Tooling limits (read first):** web fetches to revenuecat.com, apple.com (Newsroom), macrumors.com, ppc.land and superframeworks.com failed because this session's network does not allow those hosts. Facts from those sites come from search-result snippets or secondary coverage, not from the full pages. Most revenue numbers below are **self-reported by founders** on media shows or blogs. None are audited unless marked "verified (TrustMRR)".

---

## 1. What iOS 26 / iOS 27 added that small developers can build on, and who won by adopting it early

### Takeaway
iOS 27 (WWDC, June 8, 2026) is mostly an AI and intents release: Foundation Models gains image input, on-device OCR/barcode tools and **free Private Cloud Compute model access for Small Business Program developers**, plus Siri/Spotlight intent and entity schemas and widgets you can configure through App Intents. The best-documented indie win from a *recent* API is still iOS 26's **AlarmKit**: one push-up alarm app reportedly reached $50K/month within four months.

### Cited Findings
- iOS 27 developer betas shipped June 8, 2026. The Foundation Models framework now works with any model that conforms to the Language Model protocol (Apple's own, or cloud models such as Claude and Gemini). New pieces: Dynamic Profiles, which swap models, tools and instructions mid-session, and an Evaluations framework — [Apple Developer, What's new in iOS 27](https://developer.apple.com/ios/whats-new/); [Apple Newsroom June 2026 (search snippet)](https://www.apple.com/ie/newsroom/2026/06/apple-aids-app-development-with-new-intelligence-frameworks-and-advanced-tools/)
- Foundation Models in iOS 27 accepts **multimodal prompts** (images with text). The model can call on-device **Vision tools (OCR and barcode readers)** directly — [Apple Developer, What's new in iOS 27](https://developer.apple.com/ios/whats-new/)
- "Apple Foundation Models on Private Cloud Compute" is available **with no cloud API cost** to App Store Small Business Program members with fewer than 2 million first-time downloads — [Apple Developer, What's new in iOS 27](https://developer.apple.com/ios/whats-new/); [Apple Small Business Program page](https://developer.apple.com/app-store/small-business-program/)
- New **Core AI** framework: a Swift API for loading and running custom models entirely on-device — [Apple Developer, What's new in iOS 27](https://developer.apple.com/ios/whats-new/)
- App Intents/Siri: **entity schemas** add app content to the Spotlight semantic index so Siri can surface it with attribution. **Intent schemas** let people act on content in natural language. The **View Annotations API** maps on-screen views to entities. There is also an App Intents Testing framework — [Apple Developer, What's new in iOS 27](https://developer.apple.com/ios/whats-new/)
- WidgetKit: widgets can be customized **via App Intents** and styled dynamically. Apple also refreshed materials, typography and tab/navigation bars (the Liquid Glass line continues) — [Apple Developer, What's new in iOS 27](https://developer.apple.com/ios/whats-new/)
- Media: new **Music Understanding framework** (on-device audio analysis across six dimensions). New **NowPlaying framework** links playback to the Lock Screen, Control Center, Dynamic Island and CarPlay — [Apple Developer, What's new in iOS 27](https://developer.apple.com/ios/whats-new/)
- Apple's iOS 27 "What's new" page does not list new AlarmKit, HealthKit, Screen Time, Wallet or Live Activities APIs. Those remain the iOS 26-era APIs — [Apple Developer, What's new in iOS 27](https://developer.apple.com/ios/whats-new/)
- **Early (push-up alarm app):** reportedly >200,000 downloads in 2026 and over **$50,000/month within four months** of launch. The alarm feature was added about 19 days after launch and built on iOS 26 **AlarmKit**. Self-reported via profile/case-study pages — [yespress.io](https://yespress.io/early-push-up-alarm-app-50000-month); [superframeworks case study (snippet only)](https://superframeworks.com/case-study/erly)
- Early launched alongside a wave of AlarmKit mission-alarm rivals (Awake, Wayk, Pushy) — [superframeworks (snippet)](https://superframeworks.com/case-study/erly); a 2026 roundup tests 7 "mission alarm" apps — [byebed.com](https://byebed.com/blog/best-mission-alarm-apps-2026/)
- AlarmKit has practical setup traps (no explicit entitlement, which causes device-provisioning confusion). One app using it went live August 27, 2026 — [KeyAlarm blog](https://ltng.jp/keyalarm/blog/alarmkit-in-practice); AlarmKit with Live Activities developer notes — [voidstern.net](https://voidstern.net/archives/4108)
- Foundation Models indie example: **Refruna: AI Reflection** journal runs all AI on-device and sells for **$6.99 one-time** because there is no inference cost (no revenue disclosed) — [DEV Community](https://dev.to/woojinlim530/how-i-built-a-100-on-device-ai-reflection-journal-with-apples-foundation-models-framework-zero-29ef)
- Apple says AI-featured apps in the top 100 grew billings 4× faster than other top-100 apps (2025 ecosystem study) — [Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/app-store-tops-1-4-150002925.html) (via search snippet)
- **Apple Design Awards 2026 (June 2026)** winners include small, design-led utility apps: **Moonlitt: Moon Phase Tracker** (Flipping Hues, Interaction), **Tide Guide: Charts & Tables** (Condor Digital, Visuals & Graphics), **grug** by Ocho (daily wisdom in a playful format, Delight & Fun) and **Guitar Wiz** by Bijoy Thangaraj (spoken guitar instruction, Inclusivity) — [Apple Newsroom (search snippet)](https://www.apple.com/newsroom/2026/06/apple-reveals-winners-of-the-2026-apple-design-awards/)
- **App Store Awards 2026 (announced December 3, 2026):** iPhone App of the Year = **(Not Boring) Camera**. Other winners: Mockup (iPad), Things 3 (Mac), Bevel (Apple Watch), Letterboxd (Apple TV). **Hearing Buddy** (Krager Labs) won a Cultural Impact award — [MacDailyNews](https://macdailynews.com/2026/12/03/apple-reveals-the-winners-of-the-2026-app-store-awards/); [gadgetreview](https://www.gadgetreview.com/apples-2026-app-store-awards-name-17-winners-across-six-platforms). 45 finalists were named November 18, 2026, including ElevenReader — [9to5Mac](https://9to5mac.com/2026/11/18/apple-announces-2026-app-store-award-finalists/)

### Inferences
- The biggest **new economic** change for a no-server solo developer is free PCC Foundation Models for small developers, together with image input and on-device OCR. AI features that used to need a paid cloud API (and broke the "no server" promise) can now ship at $0 marginal cost. Strictly, PCC is Apple's cloud. Pure on-device processing still keeps the "nothing leaves the phone" promise, and PCC is presented as private but is not on-device, so the privacy copy must be precise.
- The pattern that works is to adopt a new API **within weeks** of it opening (Early did this with AlarmKit). The iOS 27-era openings are intent/entity schemas (Siri/Spotlight surfacing), widgets configured through App Intents, and multimodal Foundation Models. The AlarmKit window opened in 2025 and is now crowded.
- Apple's 2026 award picks (Moonlitt, Tide Guide, grug, Guitar Wiz, Hearing Buddy, Not Boring Camera) reward **single-purpose, design-heavy, accessible apps**. That is a featuring path that needs no ad budget.

### Gaps
- Could not open Apple's Newsroom press release or WWDC26 session pages for HealthKit, Screen Time, Wallet, watchOS 27 or Live Activities changes (apple.com host blocked). The developer page lists none of these for iOS 27.
- No verified revenue for any app built mainly on iOS 27 APIs. iOS 27 shipped in September 2026, too recently for founder reports.
- Early's figures are single-source and self-reported.

---

## 2. Indie apps launched 2025–2026 with meaningful revenue ($2K–$50K/month)

### Takeaway
Credible recent indie wins cluster in **fitness logging, habit/self-improvement, mission alarms, faith/inspiration content, and simple business utilities**. Nearly all grew through short-form video or community, not ASO alone. Every number below is founder-reported unless marked verified.

### Cited Findings
- **Early** (push-up alarm, AlarmKit): >$50K/month in 4 months, >200K downloads in 2026 (self-reported) — [yespress.io](https://yespress.io/early-push-up-alarm-app-50000-month)
- **Maxed AI** (strength workout logger with AI programming; sleep/nutrition/supplement tracking): about $14K–$15K/month run rate about 6 months after launch. **$24.99/year**, upfront paywall (self-reported, Starter Story, October 2026, via secondary summary) — [Stork summary](https://www.stork.ai/blog/how-one-ai-fitness-app-hit-14k-a-month); [Starter Story listing (search snippet)](https://podsized.io/podcasts/starter-story/episodes/this-app-makes-41kmonth-starter-story-a2d952c6-b3de-40e4-9d0c-208f0d354f1b)
- **Calistree** (calisthenics app with a feature-rich free tier): $20K/month (self-reported, Starter Story, date not confirmed) — [Starter Story](https://www.starterstory.com/stories/calistree-com)
- Fitness category ceilings: **Hevy** reported $160K MRR; **Gravl** reported >$400K/month (self-reported) — [Starter Story Hevy](https://www.starterstory.com/hevy-breakdown); [Gravl episode summary](https://rosetta.to/u/starterstory/how-i-built-it-400k-month-mobile-app-gravl)
- **Wakes** (AI manifestation app): about $30K/month and $140K so far in 2026 (self-reported, Starter Story, August 2026) — [podsized Starter Story listing](https://podsized.io/podcasts/starter-story/episodes/this-app-makes-41kmonth-starter-story-776a7c4a-2971-4313-9dcf-65358185443e)
- **Christian subscription app (solo founder "Mau")**: $20K/month (self-reported, Starter Story, January 2026) — [Starter Story](https://www.starterstory.com/mou)
- **QR digital restaurant menu (solo, "Joe")**: >$41K/month (self-reported, Starter Story, September 2026). It is a B2B web-hosted product — [podsized listing](https://podsized.io/podcasts/starter-story/episodes/this-app-makes-41kmonth-starter-story-fd9550f1-f1fa-40e7-ab96-9ea0105dc331)
- **"Simple viral app" (Jake)**: $50K/month in 4 months via marketing from day one (self-reported, Starter Story, July 2026) — [Starter Story](https://www.starterstory.com/stories/this-insanely-simple-app-makes-50k-month)
- **HabitKit** (solo habit tracker): about $28K MRR in January 2026, up from $15K/month in November 2024, at low prices (self-reported on Indie Hackers, via secondary blog) — [getappniche](https://getappniche.com/guides/ios-app-success-stories); [theswiftk.it](https://theswiftk.it.com/blog/zero-to-10k-mrr-indie-ios-app)
- **Habit Pixel**: 8 months to $1K MRR after a spring 2025 launch (self-reported) — [getappniche](https://getappniche.com/app-revenue-case-studies)
- **twodo couples bucket list** (iOS): $812 MRR, 304 active subscriptions, $13,047 all-time (**verified (TrustMRR)** via payment-provider link) — [TrustMRR](https://trustmrr.com/startup/twodo-couples-bucket-list?metric=mrr)
- An unnamed iOS fitness/wellness listing on TrustMRR shows $67K MRR (verified, but the listing text may be mismatched; TrustMRR pages sometimes show another app's description) — [TrustMRR search snippets](https://trustmrr.com/startup/top10)
- Reddit r/iOSProgramming reality check: self-reported indie incomes range from a net loss to about $12K–$15K per year — [rushilo](https://rushilo.com/blog/how-much-indie-apps-make-per-month); [bigideasdb](https://bigideasdb.com/how-much-money-do-apps-make)

### Inferences
- The $10K–$50K examples share three traits: (1) an emotional or identity hook (discipline, faith, manifestation, fitness), (2) a hard paywall or upfront paywall, and (3) short-form video or community distribution. Pure-ASO utilities with no hook rarely appear at this level.
- Several hits (Early, Maxed AI) are **newer, sharper versions of crowded categories** (alarm, workout log). A crowded category with a fresh angle and a new API beats an empty category.
- The QR-menu and "viral" cases do not fit the no-server, no-ads rules and are listed only for context.

### Gaps
- Could not open original X/Indie Hackers/Reddit posts. Figures come through Starter Story listings and secondary summaries (some AI-generated, e.g. stork.ai).
- No 2025–2026 indie revenue data specific to Arabic- or French-language markets was found.

---

## 3. Which categories are growing fastest (RevenueCat 2026, Appfigures, Apple)

### Takeaway
RevenueCat's 2026 report (115K+ apps, >$16B revenue) shows a winner-take-most market: the top 10% grew 306% year over year while the middle grew about 5%. **Gaming** had the highest share of new apps reaching $10K MRR (9%). **Education, Productivity, Travel, Shopping and Business** were the hardest categories to break into. Appfigures' 2026 monthly lists cover only giants and show AI apps rising in downloads.

### Cited Findings
- RevenueCat SOSA 2026 covers 115,000+ apps and >$16B revenue — [MicroGaps summary](https://www.microgaps.com/gaps/indie-app-cross-platform-subscription-revenue-dashboard); [RevenueCat report page](https://www.revenuecat.com/state-of-subscription-apps-2026/) (not fetchable here)
- Top 10% of apps grew revenue 306% YoY; top 25% grew 80%; middle about +5%; bottom quartile −33% — [9to5Mac, March 4, 2026](https://9to5mac.com/2026/03/04/new-report-looks-into-the-sustainability-of-the-subscription-app-market-for-2026/); [ppc.land via search snippet](https://ppc.land/the-app-middle-class-is-dying-and-revenuecats-data-shows-exactly-how-fast/)
- 9% of new gaming apps reached $10K MRR, the best rate of any category, though gaming's top-quartile 1-year revenue ($552/month) is below business and education — [ppc.land via search snippet](https://ppc.land/the-app-middle-class-is-dying-and-revenuecats-data-shows-exactly-how-fast/)
- Hardest categories to break into: Education, Productivity, Travel, Shopping, Business — [9to5Mac](https://9to5mac.com/2026/03/04/new-report-looks-into-the-sustainability-of-the-subscription-app-market-for-2026/)
- Appfigures: the top 10 apps earned about $1.2B–$1.5B net per month through 2026. AI took three of the top-ten download spots in April 2026 — [Appfigures Jan 2026](https://appfigures.com/resources/insights/most-downloaded-highest-earning-apps-january-2026); [Appfigures April 2026](https://app.appfigures.com/resources/insights/most-downloaded-highest-earning-apps-april-2026)
- AI-featured top-100 apps grew billings 4× faster than other top-100 apps (Apple-cited study, 2025) — [Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/app-store-tops-1-4-150002925.html)

### Inferences
- With the developer's distribution limits, **Health & Fitness and Lifestyle (self-improvement, faith, inspiration)** look like the best non-game bets. They match the founder-reported wins in section 2, and RevenueCat did not list them among the "hardest" categories.
- Education and Productivity are on RevenueCat's "hardest" list, so an education or productivity app needs an unusually strong hook.

### Gaps
- Could not get RevenueCat's per-category growth ranking, revenue per install, or trial-conversion tables (host blocked). The report writer should treat "fastest growing category" as **not established by this research**.
- No Appfigures "top indie earners 2026" list was found.

---

## 4. Categories absorbed by iOS 27 or saturated (avoid)

### Takeaway
No reliable list of apps "Sherlocked" by iOS 27 turned up beyond the earlier study's list (AI chat/writing, photo calorie counting, bill splitting, AI photo erasers, pass wallets). New risks found here: **mission/push-up alarms** (a 2025–26 gold rush with many clones) and **general AI chat wrappers**. Free on-device and PCC models make "AI as the feature" worthless as a differentiator.

### Cited Findings
- A commentary piece argues iOS 27 is the most aggressive round of absorbing third-party features yet, without naming apps (opinion) — [Medium](https://medium.com/p/b71a30ccbdd0)
- Mission-alarm rivals Awake, Wayk and Pushy launched alongside Early, and a 2026 roundup lists 7 such apps — [superframeworks (snippet)](https://superframeworks.com/case-study/erly); [byebed.com](https://byebed.com/blog/best-mission-alarm-apps-2026/)
- AFMChat-style on-device chat apps are tutorial projects, so the barrier to entry is near zero — [DEV/GitHub topic](https://github.com/topics/apple-foundation-models)
- Reported (not confirmed) iOS 27 keyboard autocorrect that suggests alternative words, Grammarly-like — [MacRumors rumors round-up (snippet)](https://macrumors.com/2026/06/03/ios-27-app-rumors/)

### Inferences
- Avoid: generic AI chat or writing apps; anything whose only value is "AI summarizes X" (Apple Intelligence already does it system-wide); plain journaling, since Apple has had a Journal app since iOS 17.2 (training knowledge, not re-verified here); and plain mission alarms unless clearly differentiated.
- Keep the earlier avoid list.

### Gaps
- MacRumors/MacStories iOS 27 feature lists could not be fetched, so there is no verified list of which built-in iOS 27 features replace which app categories.

---

## 5. Candidate shortlist (fit to a solo SwiftUI developer, on-device, IAP, AR/FR/EN)

### Takeaway
Seven candidates, ranked by evidence strength × fit. The strongest evidence is for a **fitness logger built around Live Activities/Watch** (#1) and a **discipline alarm reusing Falah's AlarmKit code** (#2). The best featuring path is a **design-led lunar/Hijri sky utility** (#3). Competitor and price details marked *(inferred)* come from the developer's domain knowledge, not from sources fetched in this session. Verify them in the App Store before building.

### Cited Findings (evidence behind each candidate)
1. **Bodyweight/calisthenics or strength workout logger with a rest-timer Live Activity, Watch app and widgets.** Evidence: Maxed AI about $14K/month at $24.99/year — [Stork](https://www.stork.ai/blog/how-one-ai-fitness-app-hit-14k-a-month); Calistree $20K/month — [Starter Story](https://www.starterstory.com/stories/calistree-com); Hevy $160K MRR — [Starter Story](https://www.starterstory.com/hevy-breakdown); Bevel won Apple Watch App of the Year 2026 — [MacDailyNews](https://macdailynews.com/2026/12/03/apple-reveals-the-winners-of-the-2026-app-store-awards/). There is also a $67K-MRR verified fitness listing on TrustMRR (identity uncertain) — [TrustMRR](https://trustmrr.com/startup/top10).
2. **Discipline/"earn your wake-up" alarm with AlarmKit missions**, aimed at students, exam season and Fajr-adjacent users in French/Arabic. Evidence: Early >$50K/month (self-reported) — [yespress.io](https://yespress.io/early-push-up-alarm-app-50000-month). Crowding evidence — [byebed.com](https://byebed.com/blog/best-mission-alarm-apps-2026/).
3. **Design-led lunar/sky utility (moon phases plus Hijri month and crescent-visibility timing) with widgets, Lock Screen and Live Activity.** Evidence: Moonlitt (moon phase tracker) and Tide Guide won Apple Design Awards in June 2026 — [Apple Newsroom (snippet)](https://www.apple.com/newsroom/2026/06/apple-reveals-winners-of-the-2026-apple-design-awards/).
4. **Daily-wisdom or inspiration card app** (proverbs, quotes or reflections; for example Arabic, Amazigh and French proverbs with translation) with interactive widgets configured through App Intents. Evidence: grug (daily wisdom) won ADA Delight & Fun 2026 — [Apple Newsroom (snippet)](https://www.apple.com/newsroom/2026/06/apple-reveals-winners-of-the-2026-apple-design-awards/); Wakes (manifestation) about $30K/month — [podsized](https://podsized.io/podcasts/starter-story/episodes/this-app-makes-41kmonth-starter-story-776a7c4a-2971-4313-9dcf-65358185443e); Christian subscription app $20K/month — [Starter Story](https://www.starterstory.com/mou).
5. **Private on-device AI "reflection/coach" for a specific situation** (for example exam-stress reflection or a gym-session debrief), not general journaling. Evidence: Refruna at $6.99 one-time with all AI on-device — [DEV](https://dev.to/woojinlim530/how-i-built-a-100-on-device-ai-reflection-journal-with-apples-foundation-models-framework-zero-29ef); free PCC models for small developers — [Apple Developer](https://developer.apple.com/ios/whats-new/).
6. **Accessibility-first utility** (for example a hearing, low-vision or spoken-instruction helper for a single task). Evidence: Hearing Buddy won App Store Award Cultural Impact 2026 — [MacDailyNews](https://macdailynews.com/2026/12/03/apple-reveals-the-winners-of-the-2026-app-store-awards/); Guitar Wiz won ADA Inclusivity 2026 — [Apple Newsroom (snippet)](https://www.apple.com/newsroom/2026/06/apple-reveals-winners-of-the-2026-apple-design-awards/).
7. **Couples shared-goals / bucket-list app** using CloudKit sharing (no own server). Evidence: twodo at $812 MRR verified — [TrustMRR](https://trustmrr.com/startup/twodo-couples-bucket-list?metric=mrr). The evidence shows only small demand.

### Inferences (per-candidate assessment)

| # | Niche | Target users | Competitors & weaknesses *(inferred unless cited)* | Typical price | Discovery channel | Build difficulty (1 dev, SwiftUI, on-device) | AR/FR/EN fit | Why a new small app can win now |
|---|---|---|---|---|---|---|---|---|
| 1 | Calisthenics/strength logger + Live Activity rest timer + Watch | Gym-goers 18–35, home/bodyweight trainers | Hevy, Strong, Gravl, Calistree, Maxed AI. Leaders are English-first; few have polished Arabic RTL; AI is often cloud-based | $24.99–$39.99/yr (Maxed $24.99 cited) | TikTok/Reels form videos, ASO "workout log"; Watch featuring (Bevel precedent) | Medium: HealthKit write, Watch target, Live Activities, SwiftData | Strong: large gym culture in Gulf/Morocco/France; Arabic-first logger is rare *(inferred)* | Free on-device or PCC models make AI programming free to run; Live Activity rest timer plus Watch is a visible quality edge |
| 2 | Discipline alarm (AlarmKit missions: push-ups via camera pose, Quran ayah, math, walking) | Students, exam season (bac in June), oversleepers, Fajr risers | Early, Awake, Wayk, Pushy, Alarmy. English-first and crowded | Early-style weekly/annual (prices not retrieved); developer rule: $29.99–$39.99/yr | TikTok "I can't snooze" videos; ASO in FR/AR is less contested *(inferred)* | Low–medium: AlarmKit already used in Falah; Vision pose detection on-device | Good: FR/AR listings are thin *(inferred)* | Reuses Falah's AlarmKit code; localized markets are less crowded. Risk: crowded in English and overlaps Falah's Fajr alarm |
| 3 | Lunar/Hijri sky utility (moon phase, Hijri date, crescent sighting window, widgets, Ramadan countdown Live Activity) | Muslims tracking Hijri months; photographers; astronomy/moon fans | Moonlitt (ADA winner), Deluxe Moon, Hijri calendar apps (mostly bundled inside prayer apps) | $2.99–$4.99 one-time or $9.99–$19.99/yr *(inferred)* | Apple featuring (design), Ramadan seasonal search, widgets showcase | Medium: astronomy math (moon phase/crescent visibility, computed offline), widget design polish | Excellent: Arabic is native to the topic; Ramadan 2027 starts about Feb 8 | Apple rewarded moon/tide utilities in 2026. A Hijri/crescent angle is distinct from both Moonlitt and the saturated prayer-times apps. Weakness: no paying-demand data found |
| 4 | Daily proverb/wisdom card + interactive widget (Darija/Arabic/Amazigh/French proverbs, explained) | Diaspora (France/Belgium), learners, nostalgia/culture audience | grug (ADA), Motivation/I am-style quote apps (English-first) | $19.99–$29.99/yr or lifetime *(inferred)* | TikTok/Instagram proverb clips (content as marketing), ASO "proverbes arabes", widgets | Low: content plus widgets plus App Intents widget configuration | Native fit: unique cultural content the developer can write | Content moat that English studios cannot copy cheaply; App Intents-configured widgets are new in iOS 27 |
| 5 | Niche on-device AI reflection coach (exam stress, post-workout debrief) | Students, athletes | Refruna ($6.99), Rosebud/Day One (cloud); Apple Journal (free) | $6.99 one-time or $19.99–$29.99/yr | ASO "private journal no account"; privacy angle | Low–medium: Foundation Models plus SwiftData | Good if prompts are localized; on-device model language support for Arabic needs checking | Free model access removes cost. Risk: Apple Journal plus Apple Intelligence absorb generic journaling, so it must be situation-specific |
| 6 | Accessibility single-task tool | Hard-of-hearing, low-vision, older users | Hearing Buddy (award winner), Be My Eyes (free) | Varies | Apple editorial featuring (Cultural Impact / Inclusivity) | Medium–high: audio/vision APIs, careful UX testing | Medium | Apple actively features this area. Revenue evidence is absent and users are price-sensitive |
| 7 | Couples shared goals / bucket list (CloudKit share) | Couples, newlyweds | twodo ($812 MRR verified), Paired, Lovewick | $3–$8/month *(inferred)* | TikTok couples content | Medium: CloudKit sharing is tricky | Good | Low ceiling per evidence; lowest priority |

**Overall ranking for this developer:** #1 fitness logger (strongest money evidence, Watch/Live Activity quality edge, Arabic gap) > #4 proverb/wisdom widgets (cheap to build, unique cultural moat, video-friendly) > #3 Hijri/lunar sky utility (featuring and Ramadan timing, weak money evidence) > #2 discipline alarm (strong evidence but crowded and overlaps Falah) > #5 > #6 > #7.

### Gaps
- No App Store review mining or download estimates (Appfigures/Sensor Tower are paywalled; not fetched) for competitors in candidates 3, 4 and 7. Competitor weaknesses and price points marked *(inferred)* need verification.
- Whether Apple's on-device Foundation Model handles Arabic well was not verified. This affects candidates 1 and 5.
- No evidence was found on paying demand for Hijri/lunar apps as standalone products (most are bundled inside free prayer apps).
- Early's prices were not retrieved.
