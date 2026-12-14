# Build a French rental inspection app next

**The answer.** Build an iPhone app for the French *état des lieux*, the move-in and move-out inspection report that a landlord and tenant must make together. Of all the gaps checked, it is the best "empty market" in a paying country for you. The law creates the need, people already pay high prices, the current apps are stale, tiny or badly rated, and you can build it fully on the phone in native French. If you would rather sell in English to the US, the best choice is an independent pool and hot-tub chemistry app. One correction: **the earlier tip that France's *examen civique* app market was empty is now wrong** (details below).

How to read the numbers: all ratings, prices and update dates come from Apple's public App Store data, queried on **14 December 2026**. **Real revenue figures are almost all missing.** The only ones found are third-party estimates. So "proof they pay" here means prices, places in the top-grossing charts and rating counts, not income. For scale, the median app earns about **$72 a month** one year after launch, and a North American download is worth about $0.55 after 60 days against $0.33 in Europe ([RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps/)).

## The top 5 empty markets in paying countries

### 1. France: état des lieux (rental inspection report). The pick
- **Who and where:** private landlords, small agencies and furnished-let hosts in France. France has about **5.09 million private landlords**, 76% of them individuals ([UNPI](https://unpi.org/files/UNPI_-_Communiqué_du_17_avril_2025.pdf)). The report is mandatory and may be fully electronic, with minimum content set by decree 2016-382 ([ANIL](https://www.anil.org/documentation-experte/analyses-juridiques-jurisprudence/analyses-juridiques/analyses-juridiques-2016/modalite-detablissement-de-letat-des-lieux-et-prise-en-compte-de-la-vetuste)). Belgium and French-speaking Switzerland come later.
- **Proof they pay:** **Tadam** sits at **#97 in France's top-grossing Business chart** with only 6 ratings, even though it has not been updated in 24 months. Its users complain about paying **€44–49 a month** ([FR Business chart](https://itunes.apple.com/fr/rss/topgrossingapplications/limit=200/genre=6000/json); [Tadam reviews](https://itunes.apple.com/fr/rss/customerreviews/id=1462515520/sortBy=mostRecent/json)). **nockee** sells reports at **€5.99 each**, or 5 credits for €19.99 ([App Store](https://apps.apple.com/fr/app/id1570016331)).
- **Who serves it now, and why they are weak:** nockee (180 ratings, 4.83★) is the only solid app. The others are stale or poor. "Etat des lieux facile" has 2 ratings and no update since October 2024. "EDL App" has 2 ratings, 1★, and a review calling it "extremely complicated… badly translated". CheckLock has 6 ratings ([lookup](https://itunes.apple.com/lookup?id=6470184707,990917668,6752252466,1633888681&country=fr)).
- **What you'd build:** room-by-room checklist following the decree, timestamped photos, meter readings and keys, two signatures on screen (PencilKit), a PDF made on the phone, and an entry-vs-exit comparison. Back up through iCloud, with no server of your own.
- **Price:** about €6.99 per report and €24.99 for 5, plus a yearly plan for multi-unit landlords at around €79.99.
- **Main risk:** most landlords need it rarely (64% rent only one home), and nockee is good. You must win on clarity and a legally solid report.

### 2. France: nanny (assistante maternelle / nounou) payroll helper for parents
- **Who and where:** parents who directly employ a childminder in France. One count is **938,220 parents** employing 247,010 childminders ([Assemblée nationale](https://www.assemblee-nationale.fr/dyn/17/questions/QANR5L17QE1329.pdf)). The childcare benefit (CMG) rules changed in September 2025 ([CAF](https://www.caf.fr/allocataires/actualites/actualites-nationales/reforme-du-cmg-la-foire-aux-questions)).
- **Proof they pay:** PAM charges **€8.99/month or €59.99/year** ([App Store](https://apps.apple.com/fr/app/id1543623702)). Nounou Time charges €29.99/year ([App Store](https://apps.apple.com/fr/app/id6752036022)).
- **Who serves it now:** PAM has 121 ratings and **no update since March 2022**, and reviewers say "very limited and expensive". Payer sa Nounou has 44 ratings. The official Pajemploi app is rated 3.99★ ([search](https://itunes.apple.com/search?term=assistante+maternelle&country=fr&entity=software&limit=25); [PAM reviews](https://itunes.apple.com/fr/rss/customerreviews/id=1543623702/sortBy=mostRecent/json)).
- **What you'd build:** contract setup, A/B week schedules, absences, overtime, paid leave, a monthly "amount to declare" sheet, and iCloud sharing between both parents.
- **Price:** €4.99/month or €39.99/year.
- **Main risk:** payroll rules are easy to get wrong. Also, 5 of the top 10 results for "salaire nounou" are new apps ([search](https://itunes.apple.com/search?term=salaire+nounou&country=fr&entity=software&limit=25)).

### 3. US and Australia: independent pool and hot-tub chemistry
- **Who and where:** about **10.4 million US home pools** and about 5.5 million hot tubs ([Pool Magazine](https://www.poolmagazine.com/industry-news/understanding-the-u-s-pool-market-in-2026/amp/); [RubyHome](https://www.rubyhome.com/blog/swimming-pool-stats/)), plus Australia.
- **Proof they pay:** Pool Care by Swim University charges **$49.99/year** ([Swim University](https://www.swimuniversity.com/app/)). Pool Math charges $7.99/year but earns under $1K a month (third-party estimate, [Adapty](https://adapty.io/paywall-library/pool-math/)).
- **Who serves it now:** the leaders are chemical-brand apps. Clorox Pool (29,013 ratings) was last updated in January 2025 and does not support spas. Pool Math is rated 3.63★, and its reviews mention a useless free tier and lost data ([chrome-stats](https://chrome-stats.com/d/id1228819359)). Australia's top app, HY-CLOR, has 31 ratings at **2.58★**.
- **What you'd build:** a correct chemistry engine (free chlorine/CYA, "effects of adding"), pool plus spa, metric and imperial units, saltwater pools, logs and charts, and no account.
- **Price:** $29.99/year or $69.99 lifetime.
- **Main risk:** wrong dosing advice gets you 1-star reviews, you have no language edge, and the indie revenue proof is thin.

### 4. US: supervised-hours logbook for behaviour-analyst and counselling trainees
- **Who and where:** US trainees for the BCBA (behaviour-analyst certification) and for counselling and therapy licences (LPC, LMFT, LCSW). There are **85,587 BCBAs**, and 82,681 RBTs (registered behaviour technicians) were newly certified in 2025 ([BACB data](https://bacb.com/bacb-certificant-data)). The certification board (BACB) has retired its own tracker, and new fieldwork rules start **1 January 2027** ([BACB](https://bacb.com/?p=5281); [2027 rules](https://www.bacb.com/bcba-2027-requirements)). Texas counsellors need 3,000 supervised hours ([Texas BHEC](https://bhec.texas.gov/tbhec/supervision-faqs/)).
- **Proof they pay:** My LPC Hours charges $29.99/year. Trainees also buy paid Google Sheets trackers on Etsy ([Etsy](https://www.etsy.com/listing/4591160706)).
- **Who serves it now:** every iOS tracker has 0–25 ratings.
- **What you'd build:** rule templates, monthly totals, supervision-percentage checks, on-screen signatures and a filled verification-form PDF.
- **Price:** $29.99/year or $49.99 "until licensed".
- **Main risk:** four new apps launched from September to December 2026, you will miss the 1 January launch date, and the rules differ by state.

### 5. Saudi Arabia and the Gulf: Arabic wedding planner
- **Who and where:** couples and families in Saudi Arabia, the UAE, Kuwait and Qatar. An average Saudi wedding cost about SR12,500 in 2022 ([Saudi Gazette](https://www.saudigazette.com.sa/article/621963)).
- **Proof they pay:** the only Arabic-first app, فرحتي, charges **SAR 14.99/month or SAR 149.99** for the full package, and users say they want a one-time price ([App Store](https://apps.apple.com/sa/app/id6760613549); [reviews](https://itunes.apple.com/sa/rss/customerreviews/id=6760613549/sortBy=mostRecent/json)).
- **Who serves it now:** فرحتي has 49 ratings and is missing guest-list features. In the UAE, every result has 0–1 ratings ([search](https://itunes.apple.com/search?term=%D8%AA%D8%AE%D8%B7%D9%8A%D8%B7+%D8%A7%D9%84%D8%B2%D9%81%D8%A7%D9%81&country=ae&entity=software&limit=25)).
- **What you'd build:** budget by item (mahr, gold, hall, dresses), separate men's and women's guest lists, vendor deposits and due dates, and sharing via iCloud.
- **Price:** a one-time wedding pass of SAR 99.99.
- **Main risk:** Gulf downloads earn much less (Middle East and Africa: $0.10 per install after 14 days, against $0.38 in North America, [RevenueCat](https://www.revenuecat.com/state-of-subscription-apps/)), and each couple needs the app only once.

## Looks empty but skip
- **France *examen civique*: no longer empty.** The French store now shows **24 apps**. The leader, Examen Civique avec Alice, has **about 1,837 ratings** after 11 months, and 3 rivals already offer Arabic ([Alice reviews](https://itunes.apple.com/fr/rss/customerreviews/id=6756502409/sortBy=mostRecent/json)). The earlier "empty market" tip is wrong.
- **Germany's citizenship test in Arabic:** the leaders lack Arabic, but 17 apps have 100+ ratings, the leader is free with 45,844 ratings, and no prices could be read ([reviews](https://itunes.apple.com/de/rss/customerreviews/id=1192572714/sortBy=mostRecent/json)).
- **Nordic, Austrian and Dutch civics tests:** they are empty of good apps, but each has only 5–15K takers a year and is already flooded by template publishers.
- **Simple "list with dates" trackers** (sourdough, gout, pet diabetes, hunting, education credits): 5–15 new clones each in 2026 ([example](https://apps.apple.com/app/id6755709217)).
- **Swiss health-insurance deductible (franchise) tracker:** nearly empty, but no paid app proves demand ([search](https://itunes.apple.com/search?term=franchise+assurance+maladie&country=ch&entity=software&limit=25)).
- **EU digital crop-spray register** (required from 1 January 2027): France promises a free government app ([Réussir](https://www.reussir.fr/articles/registre-phytosanitaire-ce-qui-change-au-1er-janvier-2027)).
- **UK electrical and gas certificate apps:** proven money, but strong, current incumbents (iCertifi has 6,970 ratings and was updated in December 2026, [lookup](https://itunes.apple.com/lookup?id=490104124&country=gb)).

## Check before building
- Read decree 2016-382 and confirm which fields and signatures make an electronic état des lieux valid.
- Install nockee and Tadam and note what they do badly. Check nockee's last update date and its prices yourself, because in-app prices could not always be read automatically.
- Check the search popularity of "état des lieux" in Apple Search Ads before writing code.
- Decide on per-report or yearly pricing for the first version, and plan iCloud backup so a lost phone does not lose legal records.
- If you choose the nanny app instead, have the payroll rules checked against the collective agreement and the 2025 CMG reform.
- Treat every revenue idea here as a guess. No measured income exists for any of these five niches.
