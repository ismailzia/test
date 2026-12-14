# Shortlist recheck (Dec 2026): five runner-up iOS niches for the third app

Scope: (a) tip / shift / mileage income tracker, (b) invoice and estimate maker, (c) debt payoff planner, (d) baby feeding / sleep / diaper log, (e) receipt and warranty keeper. Developer context: solo, Morocco, SwiftUI, on-device, Apple IAP only, no ads, no paid ads, Arabic / French / English, existing Centjot expense-tracker codebase (see 00_prior_research_and_developer_context.md).

**Method limits (read first).** In this session apps.apple.com and itunes.apple.com (App Store pages and the public Search API) were blocked, as were direct fetches of apprank.io, tinylog.app and entreprendre.service-public.gouv.fr. Every rating count and price below therefore comes from web-search snippets of third-party pages (comparison blogs, often written by competitors, and modelled revenue trackers), not from Apple's own pages. French-store (FR) rating counts could not be collected at all. To fill these gaps, allow apps.apple.com / itunes.apple.com in the session network settings and re-run. All revenue numbers are third-party **estimates** unless marked self-reported.

## 1. Who leads each niche now (apps, prices, ratings, revenue estimates)?

### Takeaway
Invoice makers and baby trackers have by far the most money at the top: modelled estimates are about $1M–$2.5M a month for Invoice Simple / Invoice Fly and $300K–$1.5M a month for Huckleberry. Mileage is led by funded companies plus a free giant (Stride). Tip tracking, debt payoff and warranty keeping are fragmented into many small, mostly free or one-time-purchase indie apps, and none has credible public revenue data.

### Cited Findings

**(a) Tip / shift / mileage**
- Mileage leaders and prices (2026, prices disagree between sources): Stride is free with no paid mileage tier and no trip cap; MileIQ about $13.99/month or $11.66/month billed yearly after 40 free drives; Everlance quoted at $8.99/mo or $69.99/yr (taxfile.ai), $10.99/mo or $89.99/yr (TrakMiles), and $12/mo or $120/yr (PennyLime), with a free tier capped at 30 trips/month; Gridwise Premium $9.99/mo or $107.99/yr (Gridwise's own blog), or Plus "from $9/mo billed annually, $14.99 monthly" per another source — [Gridwise vs Everlance vs Stride (Gridwise, vendor)](https://gridwise.io/blog/gridwise-vs-everlance-vs-stride); [taxfile.ai](https://taxfile.ai/blog/best-mileage-tracker-apps-for-gig-drivers); [TrakMiles](https://www.trakmiles.com/blog/best-mileage-tracker-apps-2026.html); [PennyLime](https://pennylime.com/blog/best-mileage-tracking-apps-gig-drivers-2026)
- Ratings (third-party, not Apple pages): MileIQ about 111,000+ ratings at 4.8; Gridwise 4.9 iOS per its own blog but 4.5 in another comparison; Everlance 4.7–4.8; Stride 4.6–4.8, and its listing claims 2.6 million users — [Everlance: Gridwise alternatives](https://www.everlance.com/alternatives/gridwise); [Gridwise blog](https://gridwise.io/blog/best-mileage-tracker-app); [iosapplists](https://iosapplists.com/everlance-vs-mileiq-vs-hurdlr-mileage-tracker/)
- Revenue **estimates**: Sensor Tower public page shows Everlance about 40K downloads and $100K revenue per month (snapshot about 313 days old, so about Feb 2026); Driversnote about 30K downloads and $100K/month (snapshot about 472 days old, so about Sept 2025) — [Sensor Tower Everlance](https://app.sensortower.com/overview/985378916?country=US); [Sensor Tower Driversnote](https://app.sensortower.com/overview/924418916?country=US)
- Tip-tracker apps found (2026): TipSee (old app, launched about 2013; its listing says Pro is free, but a competitor lists $4.99/mo, $24.99/yr, $0.99 remove ads); ServerLife (free income forecasting); Tip'd (free, no account, iOS 17+); Checkout: Server Tip Tracker (iOS 18.6+, handles midnight shifts and tip-outs); TipKeep ($7.99 / $24.99 / $39.99 lifetime, per a competitor's table); TipBud ($19.99 one-time); Server44 (free, optional Pro) — [TipMax "Best tip trackers" (Sept 2026, competitor)](https://www.tipmaxapp.com/answers/best-tip-trackers); [TipBud](https://tipbud.app/); [Server44](https://server44.app/); [TipKeep](https://tipjarapp.app/); [App Store: Tip'd](https://apps.apple.com/se/app/tipd-tip-tracker-for-servers/id6816242647?l=en-GB); [App Store: Checkout](https://apps.apple.com/ca/app/server-tip-tracker-checkout/id6759942669); [App Store: TipSee](https://apps.apple.com/us/app/tipsee-tip-tracker-app/id664659826); [App Store: ServerLife](https://apps.apple.com/us/app/serverlife-tip-tracker/id1098987860)
- No public revenue data for any tip-tracker app was found; the earlier study's "about $10K on fewer than 5K downloads" figure could not be re-verified.

**(b) Invoice and estimate maker**
- Invoice Simple (Zenvoice Inc., App Store id694831622): **estimate** about $2.0M/month ($24M/yr) in Sept 2026 per AppRank; about 122,700–123,000 US ratings at 4.87–4.9 (third-party, Sept–Nov 2026) — [AppRank (estimate)](https://apprank.io/invoice-simple-invoice-maker); [Billgami "8,000 reviews" comparison](https://www.billgami.com/compare/best-invoice-app); [invoicelinkapp (Nov 2026)](https://invoicelinkapp.com/best-invoice-apps-for-contractors)
- Invoice Fly (Labhouse Mobile, id1606911248): **estimate** $1M–$2.5M/month (AppSprint range) or about $2M/month (TrendApps); ratings quoted from 71,561 to 112K at 4.76–4.8, depending on source and date (Sept–Nov 2026) — [AppSprint (estimate)](https://appsprint.app/invoice-maker-invoice-fly-monthly-recurring-revenue); [TrendApps](https://trendapps.dev/app/ios/1606911248/); [Billgami](https://www.billgami.com/compare/best-invoice-app)
- Invoice Maker ▸ Estimate App (Tofu, id1314873764): Sensor Tower public page **estimate** 5K–50K downloads and $500K–$1M revenue last month (date unclear) — [Sensor Tower](https://app.sensortower.com/overview/1314873764?country=US)
- Joist: about 13,524 ratings at 4.74 — [Billgami Joist alternatives](https://www.billgami.com/compare/joist-alternative)
- Smaller or indie examples: Invio (Justin Kuhlman, freemium); Pro Invoice Tracker (yearly $59.99) — [App Store: Invio](https://apps.apple.com/us/app/invoice-maker-invio/id6758871214); [App Store: Pro Invoice Tracker](https://apps.apple.com/us/app/pro-invoice-tracker/id6752736635)
- French-store apps found: Invoice Simple (FR listing "Facture & Devis"), Bookipi (free, cloud), SpeedInvoice "Facture et devis" (€13.49/month after trial), Artinove (offline creation, announces e-invoicing), "Facture & Devis – Carré" (free plus IAP, claims compliance with the anti-fraud law), Espace Auto-Entrepreneur (free, adds auto-entrepreneur legal mentions automatically), Invoice24 (free). FR rating counts were not retrievable — [App Store FR: Invoice Simple](https://apps.apple.com/FR/app/id694831622); [Bookipi](https://apps.apple.com/FR/app/id1419627421); [SpeedInvoice](https://apps.apple.com/FR/app/id875169014); [Artinove](https://apps.apple.com/app/id828637130); [Carré](https://apps.apple.com/fr/app/id6447765319); [Espace Auto-Entrepreneur](https://apps.apple.com/fr/app/6760729838)

**(c) Debt payoff planner**
- Debt Payoff Planner & Tracker (OxbowSoft, id1009323715, on the store since about 2015): ranked US Finance #67 per appllama (revenue masked); price quotes conflict — $6.99/mo or $27.99/yr in one guide, "Pro from about $2–3/mo" in others, and a free tier of up to 10 debts — [appllama](https://appllama.io/apps/1009323715/debt-payoff-planner-tracker); [Toffee (vendor) blog](https://www.toffeefinance.com/blog/best-debt-snowball-and-avalanche-apps); [financeaidaily](https://financeaidaily.com/blog/best-debt-snowball-app-2026/)
- A weak **estimate** of $60K–$150K MRR for Debt Payoff Planner comes from a page that sells app templates, and it shows no data — [myapptemplates (low reliability)](https://myapptemplates.com/app-ideas/debt-payoff-planner)
- Undebt.it is the most-cited free option. It is web-only and can be added to the iPhone home screen — [financeaidaily](https://financeaidaily.com/blog/best-debt-snowball-app-2026/)
- New free or low-price iOS entrants in 2025–26: "Debt Snowball vs Avalanche" (Blas Apps, free, up to 10 debts), DebtBuddy (no subscription), Payback – Debt Tracker, "Debt Payoff Planner : Tracker" (id6744280524, $2.99/month after trial) — [App Store id6759359114](https://apps.apple.com/us/app/-/id6759359114); [DebtBuddy](https://apps.apple.com/us/app/-/id6751449771); [Payback](https://apps.apple.com/app/payback-debt-tracker/id6756201066); [id6744280524](https://apps.apple.com/us/app/-/id6744280524)

**(d) Baby feeding / sleep / diaper log**
- Huckleberry (id1169136078): basic logging free; Plus $11.99/mo or $68.99/yr; Premium $119.99/yr (some sources quote Plus at $9.99/mo) — [Pebbi comparison (competitor)](https://pebbi.co/blog/best-baby-tracker-apps); [Adapty paywall library](https://adapty.io/paywall-library/huckleberry/)
- Huckleberry revenue **estimates** vary 10×: Appto $300K–1M/month (Oct 2026); AppSprint $500K/month and 100K downloads (Nov 2026); Adapty $400K–800K/month; AppRank $600K/month and 200K downloads (Feb 2026); Trends.vc about $18M/yr (Sept 2026) — [Appto](https://appto.store/apps/huckleberry); [AppSprint](https://appsprint.app/apps/1169136078); [Adapty](https://adapty.io/paywall-library/huckleberry/); [AppRank](https://apprank.io/huckleberry-baby-child-6078); [Trends.vc](https://trends.vc/opportunities/companies/huckleberry)
- Nara Baby (Nara Organics, id1444639029): moved from free to paid. A paywall appeared around 8 Oct 2026: 7-day trial, then $9.99/month or $99.99 lifetime, with data read-only without a plan (one guide quotes $6.99–$9.99/mo and $49.99–$99.99 lifetime) — [Milk Diary vs Nara (competitor)](https://milkdiary.com/compare/milk-diary-vs-nara-baby); [Pebbi Nara vs Huckleberry](https://pebbi.co/blog/nara-vs-huckleberry-2026)
- Baby Tracker (Nighp): free with ads, $4.99 removes ads; one guide lists Plus at $5.99/mo or $49.99/yr. Napper Premium about $9.99/mo (unconfirmed) — [Pebbi](https://pebbi.co/blog/best-baby-tracker-apps)
- Many newer challengers market against these: Pebbi (free caregiver sharing), TinyLog, MyBaby, Feedright, MilkMode, Milk Diary, Kiri — [MyBaby compare](https://mybabyapp.io/compare/best-baby-tracker-apps); [Feedright](https://feedrightbabytracker.com/best-baby-tracker-apps/); [Kiri](https://saykiri.com/compare); [MilkMode](https://milkmode.app/blog/best-breastfeeding-timer-apps)

**(e) Receipt and warranty keeper**
- A wave of new 2026 iOS warranty apps (IDs 676xxxxxxx–679xxxxxxx point to 2026 launches): Warrio (Dong Zhu, on-device, 5 free items, one-time unlock, iOS 26.5+), WarrantyKeep (offline vault, iOS 26+), Covered, KeepSure (on-device OCR, iCloud), ReceiptScan, Warranty & Return Tracker, Omora (launched July 2026, free in DK/DE/AT/IE/NO/SE), Fyld (AI receipt reading), HomeProof (Vision OCR, insurance PDF, 20 free items) — [Warrio](https://apps.apple.com/us/app/warrio-warranty-tracker/id6781723698); [WarrantyKeep](https://apps.apple.com/hr/app/warrantykeep-warranty-tracker/id6782253244); [Covered](https://apps.apple.com/us/app/covered-warranty-tracker/id6761128957); [KeepSure](https://apps.apple.com/my/app/keepsure-warranty-tracker/id6793523988); [ReceiptScan](https://apps.apple.com/us/app/receiptscan-warranty-tracker/id6757991971); [Warranty & Return Tracker](https://apps.apple.com/us/app/warranty-return-tracker/id6762097465); [Omora](https://omora.app/); [Fyld](https://www.fyldapp.com/); [HomeProof](https://homeproofvault.com/)
- No revenue estimate was found for any warranty or receipt-keeper app; the only receipt-app figure was Receipt Pal (a cashback app on Android, about $5K/month modelled, "reported revenue: not found") — [Bumetric](https://bumetric.com/p/a:com.receiptpalapp.android)

**Market baseline**
- RevenueCat SOSA 2026: hard paywalls convert almost 6× better than freemium with similar retention (27% vs 28%); about 50% of paid conversions and 55% of 3-day-trial cancellations happen on Day 0; trials under 4 days rose to 46.5% of trials; about 72% of annual subscribers cancel in year 1 (vs about 56% in 2025, per one summary) — [RevenueCat benchmarks 2026](https://www.revenuecat.com/blog/growth/subscription-app-trends-benchmarks-2026); [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps-2026/); [heise](https://heise.de/-11310636)

### Inferences
- The top invoice and baby apps make about 10–100× more than the earlier study's "mid-size" figures, but they are owned by funded publishers (Zenvoice, Labhouse, Huckleberry Labs). The realistic comparison for a new solo entrant is the long tail, where no public data exists.
- Tip tracking and warranty keeping each have 5–10 near-identical indie apps launched in 2025–26 that are free or one-time purchase. Price anchors there are $0–$40 lifetime, which caps revenue per user.

### Gaps
- US and FR rating counts and last-update dates from Apple's own pages: hosts blocked in this session.
- No public revenue for any tip-tracker, debt-payoff (credible), or warranty app; no founder posts with MRR in these five niches were found on Reddit or Indie Hackers.
- Launch years are inferred from app IDs for most 2026 apps, not confirmed.

## 2. What changed in 2026 (entrants, Apple features, consolidation, price shifts)?

### Takeaway
The biggest 2026 changes: Nara Baby's free-to-paid switch in Oct 2026 (a migration window in baby tracking), a flood of on-device warranty apps, the French e-invoicing reform going live on 1 Sept 2026 (receiving; issuing from 1 Sept 2027 for micro-enterprises), and the IRS mileage rate rising to 72.5¢. No iOS 26/27 feature directly replaces any of the five niches. iOS 26 Wallet order tracking touches only order and shipping status.

### Cited Findings
- IRS 2026 business standard mileage rate is 72.5¢/mile (up 2.5¢), medical/moving 20.5¢, charity 14¢; depreciation component 35¢; announced 29 Dec 2025 (IR-2025-128, Notice 2026-10). The 2027 rate is normally announced in late December, so expect an announcement around now (Dec 2026) — [IRS newsroom](https://www.irs.gov/newsroom/irs-sets-2026-business-standard-mileage-rate-at-725-cents-per-mile-up-25-cents); [IRS Notice 2026-10](https://www.irs.gov/pub/irs-drop/n-26-10.pdf); [Journal of Accountancy](https://www.journalofaccountancy.com/news/2026/jan/business-standard-mileage-rate-increases-for-2026/)
- French e-invoicing: every business, micro-entrepreneurs included, must be able to **receive** e-invoices through a plateforme agréée (approved platform) from 1 Sept 2026; large and mid-size companies **issue** from 1 Sept 2026; SMEs and micro-entreprises **issue** and do e-reporting from 1 Sept 2027; VAT-exempt micro-entrepreneurs who invoice businesses are still covered; B2C sales go to e-reporting, not e-invoicing — [Dougs](https://www.dougs.fr/blog/facturation-electronique-auto-entrepreneur/); [Pennylane](https://www.pennylane.com/fr/fiches-pratiques/facture-electronique/obligation-pour-les-auto-entrepreneurs); [Sage](https://www.sage.com/fr-fr/blog/emission-facture-electronique-micro-entrepreneur/); [service-public (official, fetch blocked; cited via search)](https://entreprendre.service-public.gouv.fr/actualites/A18953?lang=fr)
- PLF 2027: on 3 Nov 2026 the Assemblée nationale adopted an amendment (I-3426) for a moratorium for micro, SMEs and farms, and identical amendments removing the platform-reception duty for non-VAT-registered businesses were reported. The whole PLF 2027 was then rejected by the Assemblée on 4 Nov 2026. As of early Nov no enacted text delays or exempts micro-enterprises; Senate amendments exist (I-678, I-2737), but their outcome was not found — [Gesticompta](https://gesticompta.com/facture-electronique-en-micro-entreprise-ou-en-est-la-reforme/); [comparatif-facture-electronique](https://www.comparatif-facture-electronique.fr/moratoire-facturation-electronique-plf-2027/); [LégiFiscal](https://www.legifiscal.fr/actualites-fiscales/4720-plf-2027-amendement-supprimerait-obligation-facturation-electronique-micro-entrepreneurs-assujettis.html); [Sénat Amdt I-678](https://www.senat.fr/amendements/2026-2027/155/Amdt_I-678.html)
- iOS 26 Wallet: Apple Intelligence reads order and shipping emails in Apple Mail and shows merchant, status and tracking number in Wallet. It is opt-in, works with Apple Mail only, needs an Apple Intelligence device, and was not yet available in Germany per heise. A fix arrived in 2026 (9to5Mac, Apr/May 2026) — [MacRumors](https://www.macrumors.com/how-to/ios-track-orders-apple-wallet/); [9to5Mac](https://9to5mac.com/2026/05/19/ios-26s-wallet-app-has-long-awaited-order-tracking-fix-heres-how-to-use-it/); [heise](https://heise.de/-10674856); [Engadget](https://www.engadget.com/apps/apple-wallets-ios-26-update-scans-your-emails-for-package-delivery-tracking-123054484.html)
- iOS 27 (WWDC June 2026): Wallet gets "Create a Pass"; Health adds perimenopause and menopause tracking; nothing found on Journal or Preview changes, infant tracking in Health, or invoicing — [MacRumors WWDC 2026 recap](https://www.macrumors.com/2026/06/08/wwdc-2026-recap/); [TechRadar](https://www.techradar.com/phones/ios/here-are-21-new-features-in-ios-27-that-apple-didnt-have-time-to-mention-during-its-wwdc-2026-keynote)
- Apple Foundation Models framework (iOS 26+): an on-device 3B model, free inference, offline, `@Generable` guided generation into Swift types, suited to "summarization, extraction, classification"; needs an Apple Intelligence device — [Apple Newsroom Sept 2025](https://www.apple.com/ca/newsroom/2025/09/apples-foundation-models-framework-unlocks-new-intelligent-app-experiences/); [Apple developer docs](https://developer.apple.com/documentation/foundationmodels.md)
- Nara Baby free-to-paid (paywall about 8 Oct 2026); per a competitor's count, 30 of the 50 most recent US reviews (late Oct to early Nov 2026) are 1-star about the paywall — [Milk Diary (competitor, unverified)](https://milkdiary.com/compare/milk-diary-vs-nara-baby)

### Inferences
- Receipt and warranty is the niche most exposed to Apple: Wallet now holds orders automatically, and the Foundation Models framework makes "AI reads your receipt on-device" a commodity feature (already advertised by KeepSure, Fyld, HomeProof).
- The French reform helps sell an invoicing app to French micro-entrepreneurs ("ready for 2027"), but an app with no server cannot be or connect to a plateforme agréée without a server or partner API. That breaks the developer's "nothing leaves the phone" promise for B2B invoices in France from Sept 2027, unless the law exempts non-VAT micro-entrepreneurs.
- The 2027 IRS rate announcement and the Jan–Apr US tax season are a near-term hook for (a), but only for the US market.

### Gaps
- Final outcome of the PLF 2027 debate on micro-entrepreneurs (late Nov to Dec 2026 votes, CMP) was not found.
- Morocco's DGI e-invoicing timeline and Gulf (UAE e-invoicing 2026–27, Saudi ZATCA Fatoora) were not researched in this pass. They matter for an Arabic invoice app.
- iOS 27 Wallet details beyond "Create a Pass" were not found.

## 3. Where are the gaps (complaints, weak keyword results, missing localizations)?

### Takeaway
The clearest openings are anger at Nara's paywall (baby), battery drain and missed trips plus Pro-gating (mileage), and subscription fatigue in invoice makers. Warranty keeping has no visible gap left for "private, on-device, one-time price" because 2026 entrants already claim it. No evidence was found of strong Arabic-language apps in any of the five niches, but that was not directly checked.

### Cited Findings
- Mileage complaints: missed or dropped trips (MileIQ gets the most accuracy complaints per a Reddit roundup), Everlance trips not starting unless the app is opened, Stride less polished with battery spikes and constant insurance-quote pushes, Gridwise using 22% battery in an 8-hour shift, and features like tax tools and receipt scanning being Pro-only — [trumile Reddit roundup](https://trumile.app/compare/best-mileage-tracker-reddit/); [Trendifacts battery tests](https://trendifacts.com/best-mileage-tracker-apps-drivers/); [iosapplists](https://iosapplists.com/everlance-vs-mileiq-vs-hurdlr-mileage-tracker/)
- Baby: Nara reviews call the paywall "a betrayal", "money-hungry and greedy", and report entries disappearing after saving; some users say they will switch to Huckleberry — [App Store CA reviews Nara](https://apps.apple.com/ca/app/nara-baby-pregnancy-tracker/id1444639029?see-all=reviews&platform=iphone); [Milk Diary](https://milkdiary.com/compare/milk-diary-vs-nara-baby)
- Baby: free caregiver sharing is the feature challengers push (Pebbi) — [Pebbi](https://pebbi.co/blog/best-baby-tracker-apps)
- Debt payoff: Debt Payoff Planner reviewers praise the visual progress and "no bank login", but say drag-and-drop ordering is hard and can freeze the app, and that "adding funding" is unclear — [App Store reviews id1009323715](https://apps.apple.com/us/app/debt-payoff-planner-tracker/id1009323715?see-all=reviews&platform=iphone)
- Invoice: a complaint aggregator exists for Invoice Simple ("what its users actually complain about"); content not retrieved — [App Imp](https://appimp.app/apps/invoice-maker-invoice-simple)
- Invoice keyword: 9 of the top 10 apps for "invoice maker" have the phrase in their names — [RespectASO business category](https://respectaso.com/aso/category/business/)
- French invoice apps already promise auto-entrepreneur legal mentions (Espace Auto-Entrepreneur), offline creation (Artinove) and anti-fraud-law compliance (Carré) — [Espace Auto-Entrepreneur](https://apps.apple.com/fr/app/6760729838); [Artinove](https://apps.apple.com/app/id828637130); [Carré](https://apps.apple.com/fr/app/id6447765319)

### Inferences
- For (a) the gap is a manual-first, battery-free tip and shift log with mileage as a simple add-on (odometer or trip entry), not another GPS auto-tracker. That avoids the top complaint class but gives up the "automatic" feature buyers pay MileIQ for.
- For (d) a "no subscription / one-time lifetime, private, works offline, Arabic + French" baby log could catch Nara refugees right now, but caregiver sharing is expected, which means CloudKit sharing.
- Arabic is the developer's likely edge in (b), (c) and (d); in (a) it has little value, because tipping and IRS mileage are US-centric.

### Gaps
- Review-level complaint mining from App Store pages (US and FR) was not possible (hosts blocked).
- No check was made of Arabic-store search results for "متتبع الرضاعة", "فاتورة", or "سداد الديون" (likely weak, but unverified).

## 4. How do users find these apps (keywords, seasonality, social)? Keyword strength?

### Takeaway
All five niches are search-driven. The only public ASO numbers found are for invoicing: "invoice maker" has popularity 62 and difficulty 75 (hard). Long-tail variants are easier ("invoice and estimate maker" 31/52; "mileage tracker for business" 29/46). Seasonality is clear for (a) and (c) (US tax season, January resolutions), and for French invoicing around the 1 Sept 2027 deadline.

### Cited Findings
- RespectASO estimates (1–100 scale): "invoice maker" popularity 62 / difficulty 75; "invoice app" 52/71; "invoice and estimate maker" 31/52; "mileage tracker for business" 29/46 — [RespectASO](https://respectaso.com/aso/category/business/)
- Apple publishes no search volume; popularity is visible only in Apple Search Ads, and third-party scores are not comparable across tools — [AppCompete](https://appcompete.com/); [Ascope](https://ascope.app/)
- A keyword analysis estimates about $99K/month of revenue flowing through the "invoice maker" keyword, and calls it hard for a new indie — [Peekaso](https://www.peekaso.app/keywords/invoice-maker)
- Indie-growth reference: HabitKit (solo) took 2.5 years to reach $10K MRR ($28K MRR, 562K downloads by Dec 2025, self-reported via a write-up) — [buildmvpfast](https://www.buildmvpfast.com/blog/602k-revenue-solo-indie-hacker-app-portfolio-breakdown-2026)
- Competitors in (a), (b) and (d) run SEO comparison blogs, which is a channel in itself (TipMax, Gridwise, Pebbi, TinyLog, Billgami, Milk Diary pages all rank in search) — [TipMax](https://www.tipmaxapp.com/answers/best-tip-trackers); [Pebbi](https://pebbi.co/blog/best-baby-tracker-apps); [Billgami](https://www.billgami.com/compare/best-invoice-app)

### Inferences
- (a) peaks Jan–Apr (US tax filing; new IRS rate). (c) peaks in January. (b) in France should rise in summer 2027 before 1 Sept 2027. (d) is steady (births) and spreads by word of mouth. (e) is weak and spikes after Black Friday and holidays.
- The French long tail ("facture auto-entrepreneur", "devis artisan") is probably easier than English "invoice maker", but this was not measured.

### Gaps
- No public popularity or difficulty for "tip tracker", "baby tracker", "debt payoff", "warranty tracker", or any French or Arabic keyword. To fill this, use AppCompete, Ascope or Astro (free or trial) with FR/US/SA/AE storefronts.
- No TikTok or short-video evidence was collected for any niche.

## 5. Buildability for this developer (solo, on-device, SwiftUI, IAP, Centjot reuse, legal hooks)

### Takeaway
(a) and (c) reuse Centjot most directly: money entries, categories, charts, CSV/PDF export. (e) is easy to build but has no edge. (d) is a new data model and needs CloudKit sharing for co-parents. (b) is easy as a US/Gulf PDF tool, but in France it collides with the 2027 e-invoicing platform requirement, which needs a server or partner.

### Cited Findings
- On-device AI is free and offline via the Foundation Models framework (iOS 26+, Apple Intelligence devices only); suited to extracting fields from receipts or parsing "logged 120 ml at 3am" type input — [Apple Newsroom](https://www.apple.com/ca/newsroom/2025/09/apples-foundation-models-framework-unlocks-new-intelligent-app-experiences/)
- Background GPS mileage tracking is the main source of complaints (battery, missed trips) even for funded teams — [Trendifacts](https://trendifacts.com/best-mileage-tracker-apps-drivers/); [trumile](https://trumile.app/compare/best-mileage-tracker-reddit/)
- IRS 2026 rate of 72.5¢/mile is the deduction figure a mileage log must apply; drivers may alternatively deduct actual costs — [IRS](https://www.irs.gov/newsroom/irs-sets-2026-business-standard-mileage-rate-at-725-cents-per-mile-up-25-cents)
- French micro-entrepreneurs must choose a plateforme agréée (to receive from 1 Sept 2026) and issue B2B e-invoices through it from 1 Sept 2027 — [Dougs](https://www.dougs.fr/blog/facturation-electronique-micro-entreprise/); [Pennylane](https://www.pennylane.com/fr/fiches-pratiques/facture-electronique/obligation-pour-les-auto-entrepreneurs)
- Paywall-first apps convert about 6× more than freemium (supports the developer's paid-only style) — [RevenueCat](https://www.revenuecat.com/blog/growth/subscription-app-trends-benchmarks-2026)

### Inferences
- (a) Tip/shift log: about 60–70% Centjot reuse (ledger, categories, reports, export). Add shifts and hourly rate, tip-outs, cash vs card, per-employer reports, and a manual or "start/stop trip" mileage log with the IRS rate × miles. A few weeks of work. A Schedule C–style PDF/CSV export is the tax-season hook.
- (c) Debt payoff: about 50% reuse. Snowball and avalanche amortization maths is simple and fully on-device. Arabic markets: interest-free (riba) debt to family is common, so a "debts owed and lent" angle may fit better than US credit-card payoff (inference, not researched).
- (b) Invoice: on-device PDF generation, client list and estimate-to-invoice conversion are easy. Mandatory French mentions (SIRET; "TVA non applicable, art. 293 B du CGI" for franchise-en-base) are template work. But French B2B issuance after Sept 2027 needs a platform API; Gulf/Saudi e-invoicing (ZATCA) likewise needs integration (not verified here).
- (d) Baby log: little Centjot reuse. Needs fast one-hand logging, timers, Live Activities and widgets, night mode, and two-parent sync via CloudKit shared zones. CloudKit is Apple's, not the developer's server, but "nothing leaves the phone" would have to be softened to "only your iCloud".
- (e) Receipt/warranty: VisionKit document scanner + Vision OCR + Foundation Models extraction + local notifications. One or two weeks of work, but identical to what 2026 entrants already sell.

### Gaps
- Exact share of Centjot code reusable: the Centjot repo was not inspected in this task.
- Morocco (DGI) and Gulf e-invoicing rules for an Arabic invoicing app were not researched.

## 6. Verdict per niche (year-one revenue for a new entrant, findability, fit)

### Takeaway
No niche is a clear winner. Ranked for this developer as the third app: **(a) tip/shift income log** is the best fit (code reuse, fast build, US tax-season hook) but has a low ceiling and no language edge. **(d) baby log** has the best timing (Nara backlash) and an Arabic/French edge but needs sync and new code. **(b) invoicing** has the highest ceiling but is the hardest to rank, and carries French regulatory risk to the no-server model. **(c)** is small. **(e)** should be dropped.

### Cited Findings
- Base rates: median app about $72/month one year after launch; 17% of new subscription apps reach $1K/month in 2 years (earlier study, RevenueCat 2026) — see 00_prior_research_and_developer_context.md; [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps-2026/)
- Invoice head keyword is hard (62/75) and its top revenue is concentrated in funded publishers ($1M–$2.5M/month estimates) — [RespectASO](https://respectaso.com/aso/category/business/); [AppRank](https://apprank.io/invoice-simple-invoice-maker); [AppSprint](https://appsprint.app/invoice-maker-invoice-fly-monthly-recurring-revenue)
- Baby leader Huckleberry: $300K–$1.5M/month estimates; Nara users unhappy since Oct 2026 — [Appto](https://appto.store/apps/huckleberry); [Milk Diary](https://milkdiary.com/compare/milk-diary-vs-nara-baby)
- Warranty niche saturated by about 9 new 2026 on-device apps — see Q1 (e) sources.

### Inferences
| Niche | Year-1 revenue for a new entrant (judgement, not data) | Findability | Fit for this developer | Notes |
|---|---|---|---|---|
| (a) Tip / shift / mileage | $100–$1.5K/mo by month 12 (unchanged from earlier study); upside only in US Jan–Apr | Medium: "tip tracker" long tail is reachable; "mileage tracker" is dominated by funded apps and free Stride | **High** for code (Centjot) and speed; **low** for languages (US-only need) | Launch by early Jan 2027 to catch tax season and the 2027 IRS rate; skip GPS auto-tracking at v1 |
| (b) Invoice / estimate | $100–$2K/mo; long tail could do better in FR if the reform drives search | **Hard** in English (62/75); FR long tail probably easier (unmeasured) | Medium: easy build, but French B2B e-invoicing from Sept 2027 needs a platform/server; no-server promise breaks | Watch PLF 2027 outcome; a "devis + facture B2C / pre-2027" app has a limited shelf life in FR |
| (c) Debt payoff | $50–$500/mo | Medium-low: small volume, January spike, many free entrants and free Undebt.it | Medium-high code reuse; Arabic "debts owed/lent" variant is unresearched upside | Low ceiling |
| (d) Baby log | $50–$1.5K/mo; Nara refugees are a time-limited window (late 2026 to early 2027) | Medium: "baby tracker" crowded with funded and free apps; Arabic/French is a plausible edge | Medium: new codebase, CloudKit sharing needed; strong fit with privacy/no-ads promise and lifetime pricing | Best "story" (privacy, no paywall bait-and-switch, Arabic) |
| (e) Receipt / warranty | $0–$300/mo | Low: flooded in 2026 with near-identical on-device apps; Wallet order tracking nibbles at it | High buildability, no differentiation | Drop |

- Overall suggestion for the report writer: if the goal is fastest-to-ship with reuse and a dated launch window, pick (a) (ship before mid-January 2027). If the goal is the developer's language edge and brand of privacy, pick (d). (b) is attractive only as a US / Gulf English–Arabic PDF invoice tool, or after the French micro-entrepreneur e-invoicing question is settled.

### Gaps
- All year-one figures above are analyst judgement built on the earlier study's ranges plus 2026 evidence; no niche-specific new-entrant revenue data exists publicly.
- FR and Arabic-store competition levels could not be measured (App Store hosts blocked).
