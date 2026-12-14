# Localization gaps in rich non-English App Stores (December 2026)

All App Store data below was collected on **2026-12-14** from the public iTunes Search API (`https://itunes.apple.com/search?term=…&country=XX&entity=software&limit=25`), the customer-review RSS feed (`https://itunes.apple.com/XX/rss/customerreviews/id=ID/sortBy=mostRecent/json`) and apps.apple.com product pages (for in-app purchase prices). Rating counts are **per storefront** (the count in that one country), not worldwide. "Upd" = `currentVersionReleaseDate`. "LOC" = the app declares the target language in `languageCodesISO2A`.

Method notes, needed to read the numbers:
- 42 proven niches × 19 storefront/language pairs (US-en; FR/BE/CH/LU/CA in French; DE/AT/CH/LU in German; NL and BE in Dutch; DK, NO, SE, JP; SA/AE/KW/QA in Arabic) = 840 searches, plus ~70 culture-specific searches.
- Gap score = (how big the niche is in the US, relative to the median US niche) ÷ (ratings of the local top-10 apps that are localized, updated in the last 12 months and rated ≥4.3, relative to the median niche in that store). Higher means "strong in the US, weak locally". It is a screening tool only; many high scores were keyword artifacts (the translated word is not what locals type), so every opening below was checked by hand.
- Size of each store (median sum of ratings of the top 10 results per niche, 2026-12-14): US 467,197; JP 190,674; DE 46,844; FR 40,478; CA (French query) 27,942; SE 10,746; NL 10,700; DK 7,172; BE-fr 4,897; CH-fr 4,770; SA 4,630; NO 4,136; CH-de 3,705; AT 3,420; BE-nl 2,759; AE 456; LU-de 353; KW 345; LU-fr 299; QA 126 (own calculation from the API queries).
- `languageCodesISO2A` is declared by the developer and can mislead: some Arabic-only apps declare only EN (e.g., Mawareeth), and some apps that declare FR/DE are machine translated.
- The Search API ranking is not identical to on-device App Store search ranking, and the API gives no download or revenue data.
- appgoblin.info, bag.admin.ch and apple.com could not be fetched in this session (network not allowed); revenue figures therefore come only from search-result snippets and are marked as third-party estimates.

## 1. Where does the systematic keyword × country scan show gaps?

### Takeaway
Generic "proven English" niches (habit, period, fasting, budget, journal, workout, grocery, meal plan, blood pressure, medication) are **already well localized** in French, German, Dutch, Nordic and Japanese by the global leaders, so pure "translate a US app" gaps are rare. The real gaps are **(1) country-specific systems** (childcare payroll in France, Swiss health deductibles, Japanese income walls, Nordic/German parental leave, Dutch freelancer hour rules) and **(2) Arabic-first family/lifestyle apps in the Gulf**, where almost every niche has only tiny or unlocalized apps.

### Cited Findings
- Log10 gap score by language (higher = US strong, local localized+fresh+≥4.3 apps weak; 0 = same relative strength; own calculation, 2026-12-14, from [iTunes Search API](https://itunes.apple.com/search?term=habit+tracker&country=us&entity=software&limit=25)):

| niche | US size (×median) | fr | de | nl | da | nb | sv | ja | ar |
|---|---|---|---|---|---|---|---|---|---|
| sleep sounds | 6.83 | 0.49 | 0.29 | 2.28 | 1.59 | 1.91 | 2.20 | 1.23 | 1.44 |
| period tracker | 6.82 | -0.35 | -0.37 | 0.07 | 0.01 | -0.08 | -0.01 | 0.74 | -0.63 |
| intermittent fasting | 3.07 | -0.13 | -0.69 | 0.35 | 1.70 | 1.24 | 1.76 | 0.96 | -1.10 |
| habit tracker | 2.30 | 0.25 | -0.02 | -0.32 | 3.37 | 0.93 | 0.70 | 0.51 | 1.29 |
| mood tracker | 2.15 | 0.77 | 0.60 | 2.93 | 0.99 | 0.70 | 0.88 | 0.83 | 2.15 |
| baby tracker | 2.53 | 0.23 | -0.07 | 0.01 | 0.38 | 0.20 | 0.78 | 0.18 | 1.04 |
| budget | 1.65 | 0.14 | 0.08 | 1.20 | -0.35 | 0.26 | -0.47 | -0.69 | 0.15 |
| family calendar | 1.59 | -0.49 | -0.61 | -0.22 | 2.98 | 2.54 | 3.00 | -0.80 | 2.55 |
| mileage log | 1.30 | 0.65 | 0.63 | 0.69 | 0.17 | 0.01 | 0.81 | 0.12 | -0.83 |
| gratitude journal | 1.20 | -0.07 | 1.53 | -0.03 | 0.99 | 3.22 | 2.62 | 0.06 | -0.06 |
| pocket money | 1.15 | -0.76 | 1.12 | -1.53 | -1.85 | 0.76 | 3.49 | -0.86 | 2.39 |
| wedding planner | 0.88 | 0.86 | 1.48 | 0.50 | 3.80 | 3.56 | 0.92 | 0.86 | 2.14 |
| blood sugar | 0.55 | 0.11 | 0.34 | 1.61 | 1.17 | 0.65 | 0.87 | 0.95 | 1.00 |
| kids chores | 0.36 | 1.49 | 1.48 | 1.88 | 1.92 | 0.87 | 1.38 | -0.67 | 1.95 |
| grocery list | 0.62 | -0.63 | -1.24 | -0.70 | -1.30 | -1.74 | -1.26 | 0.09 | 0.26 |
| study planner | 0.38 | -0.78 | -0.35 | -1.49 | -0.84 | -0.22 | -0.16 | -0.88 | -0.83 |

- Example of "already localized": French "suivi humeur" returns Daylio (5,593 FR ratings, 4.67★, upd 2026-12-10, FR-localized); German "Stimmungstagebuch" returns Daylio (8,101) and MindDoc (12,449); Japanese "気分 記録" returns DailyBean/毎日まめ (33,124) and muute (21,169) — [FR](https://itunes.apple.com/search?term=suivi+humeur&country=fr&entity=software&limit=25), [DE](https://itunes.apple.com/search?term=Stimmungstagebuch&country=de&entity=software&limit=25), [JP](https://itunes.apple.com/search?term=%E6%B0%97%E5%88%86+%E8%A8%98%E9%8C%B2&country=jp&entity=software&limit=25&lang=ja_jp)
- Same query in Dutch ("stemming bijhouden", NL) tops out at a 2018 app with 2 ratings; Arabic "تتبع المزاج" in Saudi Arabia returns 8 apps with 0 SA ratings each — [NL](https://itunes.apple.com/search?term=stemming+bijhouden&country=nl&entity=software&limit=25), [SA](https://itunes.apple.com/search?term=%D8%AA%D8%AA%D8%A8%D8%B9+%D8%A7%D9%84%D9%85%D8%B2%D8%A7%D8%AC&country=sa&entity=software&limit=25)
- Gulf stores: across all 42 Arabic queries, local rating counts are tiny (median top-10 sum: SA 4,630; AE 456; KW 345; QA 126), so ratings are a weak demand signal there — own calculation from the API.
- French Québec/Belgium/Switzerland/Luxembourg: the French queries return the same localized global apps as France (e.g., "budget" in CH-fr: Buddy 1,043 CH ratings, Fleur 347; BE-fr: Buddy 1,338; CA-fr: Buddy 8,518) — [CH](https://itunes.apple.com/search?term=budget&country=ch&entity=software&limit=25), [BE](https://itunes.apple.com/search?term=budget&country=be&entity=software&limit=25), [CA](https://itunes.apple.com/search?term=budget&country=ca&entity=software&limit=25)
- Many apparent gaps are already being entered: in most culture-specific queries 2–8 of the top 10 apps were first released after 2026-06-14 (e.g., "barème kilométrique" FR 8/10, "föräldraledighet" SE 6/10, "دفتر الديون" SA 6/10, "salaire nounou" FR 5/10, "Nebenkostenabrechnung" DE 5/10) — own count from `releaseDate` in the API results.

### Inferences
- A developer who can write native French and Arabic has an edge mainly where the value is in **local rules and culture**, not in translation. Translating a generic tracker into French or German competes with localized category leaders.
- The flood of brand-new (mostly 0–20 rating) apps in empty local niches suggests other indie/AI-assisted developers run the same scan. Being first is no longer possible in most of them; winning must come from correctness, polish and local trust.
- Nordic, Dutch and Gulf signals for "sleep sounds", "family calendar", "wedding planner" are partly keyword artifacts (users in those countries often search in English). They were not counted as openings without manual checks.

### Gaps
- No download or revenue data per country (Sensor Tower / Appfigures / AppGoblin not reachable); keyword search volume (Apple Search Ads popularity) was not available.
- The scan used one keyword per language; a different synonym could change individual cells.

## 2. Openings in French-speaking stores (served natively)

### Takeaway
Best French opening: a **parent-employer childcare payroll app for France (assistante maternelle / nounou)** — paying users exist (€4.99–€8.99/month subscriptions), the incumbents are tiny, stale or poorly rated, and the rules changed in September 2025. Second: a **Swiss LAMal/KVG health-cost and deductible (franchise) tracker** in French and German — a near-empty search space in a very rich country, but paying demand is unproven.

### Cited Findings
**Opening A1 — France: "nounou / assistante maternelle" salary, hours and Pajemploi helper for parents**
- "salaire nounou" (FR, 17 results): Payer sa Nounou 44 ratings, 4.39★, upd 2025-09-10; Nounou Time 5 ratings (new); NounouZen 0; GardeZen 3; HappySitting 0 — [API](https://itunes.apple.com/search?term=salaire+nounou&country=fr&entity=software&limit=25)
- "assistante maternelle" (FR): PAM – Parents & Ass'Mat 121 ratings, 4.39★, **last update 2022-03-24**; BoO Nounou 19 ratings; official "Mon Pajemploi au quotidien" (URSSAF) 1,201 ratings, **3.99★**, upd 2026-10-15 — [API](https://itunes.apple.com/search?term=assistante+maternelle&country=fr&entity=software&limit=25), [API pajemploi](https://itunes.apple.com/search?term=pajemploi&country=fr&entity=software&limit=25)
- Prices (App Store pages, 2026-12-14): PAM Pass 1 month €8.99, 6 months €39.99, 12 months €59.99 — [App Store](https://apps.apple.com/fr/app/id1543623702); Payer sa Nounou €6.99 and €49.99 — [App Store](https://apps.apple.com/fr/app/id1670557657); Nounou Time €4.99/month, €29.99/year — [App Store](https://apps.apple.com/fr/app/id6752036022)
- PAM reviews (FR): "On paie un abonnement … je peux même pas me connecter" (1★, 2025-12-19); "Très limité et cher payé" (1★, 2025-10-19); missing A/B week schedules (1★, 2023-09-24; 2024-02-27); wants cloud sync iPhone↔iPad (5★, 2025-02-05) — [RSS](https://itunes.apple.com/fr/rss/customerreviews/id=1543623702/sortBy=mostRecent/json)
- Payer sa Nounou reviews: absence with medical certificate handled wrongly (1★, 2024-02-13); waiting for paid-leave (congés) feature (5★, 2023-09-04) — [RSS](https://itunes.apple.com/fr/rss/customerreviews/id=1670557657/sortBy=mostRecent/json)
- Demand size: a parliamentary question cites **938,220 parents** using **247,010 assistantes maternelles** (FEPEM figure, date not given); FEPEM counted ~898,000 parent employers in 2014; declared hours kept falling in Q3 2025 (−1.3%) — summarized from [Assemblée nationale question](https://www.assemblee-nationale.fr/dyn/17/questions/QANR5L17QE1329.pdf) and [servicesalapersonne.gouv.fr Stat'Ur](https://www.servicesalapersonne.gouv.fr/files/sap/files/documents/2026/Stat_Ur_414.pdf) (search snippets; figures not opened in full)
- Rule change: since September 2025 the CMG (childcare benefit) calculation changed for direct parent employers, with the hourly rate counted capped at €8/hour for an assistante maternelle — [CAF FAQ on CMG reform](https://www.caf.fr/allocataires/actualites/actualites-nationales/reforme-du-cmg-la-foire-aux-questions) (search snippet)

**Opening A2 — Switzerland (FR + DE): health costs vs. franchise/quote-part tracker and November deductible advisor**
- "franchise assurance maladie" (CH): only **2 results**, both <2 ratings and released in the last 6 months; "Franchise Rechner" (CH-de): 2 results (customs calculators); "Krankenkasse Belege": 3 results, max 4 ratings; "LAMal": 17 results, none >3 ratings — [API](https://itunes.apple.com/search?term=franchise+assurance+maladie&country=ch&entity=software&limit=25), [API](https://itunes.apple.com/search?term=Krankenkasse+Belege&country=ch&entity=software&limit=25), [API](https://itunes.apple.com/search?term=LAMal&country=ch&entity=software&limit=25)
- Existing big apps are single-insurer portals: myCSS 26,156 CH ratings, myHelsana 20,658, Sanitas Portal 14,131; a generic "Krankenkassen Schweiz" app has 4 ratings, 2.0★, last update 2020-11-24 — [API](https://itunes.apple.com/search?term=Krankenkasse&country=ch&entity=software&limit=25)
- Rules: quote-part is 10% of costs above the deductible, max CHF 700/year adults (CHF 350 children); deductible reductions must reach the insurer by 30 November (some insurers: last working day of November), increases by 31 December — [Helsana](https://www.helsana.ch/fr/private/wissen/krankenversicherung/kostenbeteiligung.html), [CSS](https://www.css.ch/fr/clients-prives/vite-regle/modifier-assurance/modifier-franchise.html), [BAG/FOPH 2026 change sheet](https://www.bag.admin.ch/dam/fr/sd-web/92VbSMPCd--v/PG27-FB-Versichererwechsel_FR.pdf) (search snippets)
- A FOPH factsheet (year not visible in snippet) lists 6,700,873 insured adults: 44% on the CHF 300 deductible, 21% on CHF 2,500, 14% on 500, 12% on 1,500 — [FOPH factsheet](https://www.bag.admin.ch/dam/bag/fr/dokumente/kuv-aufsicht/krankenversicherung/faktenblatt-franchisen.pdf.download.pdf/faktenblatt-franchisen.pdf) (search snippet)

**Opening A3 (weaker) — France: tax-return "frais réels" / barème kilométrique log**
- "barème kilométrique" (FR): top apps have 0–14 ratings and **8 of the top 10 were released in the last 6 months**; "indemnités kilométriques" is led by Driversnote (1,145 FR ratings, 4.80★, localized), Jenji (19,293, expense tool) — [API](https://itunes.apple.com/search?term=bar%C3%A8me+kilom%C3%A9trique&country=fr&entity=software&limit=25), [API](https://itunes.apple.com/search?term=indemnit%C3%A9s+kilom%C3%A9triques&country=fr&entity=software&limit=25)

### Inferences
- A1 fits the developer very well: French-native wording of legal/payroll terms matters, everything can run on-device (calendar + calculations + monthly summary to copy into Pajemploi), and paying behavior is proven by €30–€60/year subscriptions with only ~44–121 ratings. Suggested build: contract setup (année complète / incomplète, mensualisation), A/B week schedules, absences (sick child, certificate), heures complémentaires/majorées, congés payés (10% vs maintien de salaire), indemnités d'entretien/repas, CMG estimate, monthly "à déclarer" sheet, PDF/CSV for the assmat, iCloud sync between the two parents. Peak: contract signings at the rentrée (August–September) and January. Main risk: legal errors (collective agreement for private employers, CMG rules) — needs careful sourcing and a disclaimer. Note the 5 new entrants in 6 months.
- A2: Switzerland is the richest French-speaking store, and nobody owns "my health costs this year vs my franchise". Build: scan/enter invoices (on-device OCR), track franchise + 10% quote-part up to CHF 700, reimbursement status per bill, and an October–November "which franchise next year?" calculator using one's own past costs and the legal premium-reduction limits. Paying demand is **not proven** (no paid incumbent found; few searches may mean low search volume). It could also be sold as a one-time purchase.
- Belgium, Luxembourg and Québec showed no system-specific gap found in this pass that is as clear as A1/A2; their stores are served by the same localized apps as France.

### Gaps
- No verified 2025/2026 count of parent employers of assistantes maternelles; FEPEM figure undated.
- No revenue estimate for PAM, Payer sa Nounou or any Swiss health tool (AppGoblin/Appfigures not reachable).
- Belgian (ONSS/titres-services), Luxembourg and Québec (RAMQ, REER/CELI, Revenu Québec) specific needs were only lightly checked ("CELI" and "impôts" in CA-fr were dominated by banks/TurboTax).

## 3. Openings in stores served by careful translation (DE, AT, CH-de, NL, DK, NO, SE, JP)

### Takeaway
The best openings in these stores are rule-heavy personal tools tied to a recent legal change: **Japan's "年収の壁" (income wall) part-time earnings tracker**, **parental-leave planners (Sweden/Norway, and Germany's Elterngeld where the incumbent planner has bad reviews)**, and the **Dutch ZZP 1,225-hour (urencriterium) tracker**. All are small, new and rule-dependent; translation-only work increases the risk of errors.

### Cited Findings
**Opening B1 — Japan: 年収の壁 / 扶養 part-time income tracker**
- "年収の壁" (JP, 25 results): top apps 0–93 ratings; e.g., 税金の壁ナビ 5 ratings; 壁までいくら 12; シフカベ 12; バイト給与 20 — 4 of top 10 released in last 6 months — [API](https://itunes.apple.com/search?term=%E5%B9%B4%E5%8F%8E%E3%81%AE%E5%A3%81&country=jp&entity=software&limit=25&lang=ja_jp)
- General shift-pay apps are huge and free: シフトボード (Recruit) 535,809 JP ratings; シフト手帳 32,127 — [API](https://itunes.apple.com/search?term=%E3%82%B7%E3%83%95%E3%83%88+%E7%B5%A6%E6%96%99&country=jp&entity=software&limit=25&lang=ja_jp)
- A new competitor's listing shows ¥300/month, ¥1,800/year, ¥3,500 lifetime — [App Store](https://apps.apple.com/jp/app/id6760222980)
- Rules: 2025 reform moved the income-tax wall from ¥1.03M to ¥1.6M and the dependent threshold to ¥1.23M; the 2026 tax reform is reported to lift ¥1.6M to ¥1.78M; social-insurance walls (¥1.06M/¥1.3M) change separately and timing is disputed between sources — [MoneyForward](https://media.moneyforward.com/articles/10508), [jitsumu-guide](https://jitsumu-guide.com/income-wall-reform-2026-guide/), [Kantei](https://www.kantei.go.jp/jp/headline/nennsyuunokabe/index.html) (search snippets)

**Opening B2 — Parental-leave day planners (SE, NO; DE Elterngeld)**
- "föräldradagar" (SE): **2 results, 0 ratings** (both new); "föräldraledighet": 11 results, max 11 ratings, 6 of top 10 new; "VAB": only a 1-rating app besides Försäkringskassan (44 ratings, 3.32★) — [API](https://itunes.apple.com/search?term=f%C3%B6r%C3%A4ldradagar&country=se&entity=software&limit=25), [API](https://itunes.apple.com/search?term=VAB&country=se&entity=software&limit=25)
- "foreldrepermisjon" (NO): 2 results; one paid 39 kr app with 1 rating — [API](https://itunes.apple.com/search?term=foreldrepermisjon&country=no&entity=software&limit=25)
- Germany "Elterngeld": Elterngeld Buddy 425 ratings 4.74★ (application service); Elterngeld Planer 74 ratings, 4.04★, Premium €2.99, listing language EN only — [API](https://itunes.apple.com/search?term=Elterngeld&country=de&entity=software&limit=25), [App Store](https://apps.apple.com/de/app/id1491928245)
- Elterngeld Planer reviews: wrong calculation led to a repayment demand from the Elterngeldstelle (1★, 2024-04-14); "Änderungen ab April 2024 noch nicht implementiert" (3★, 2024-01-14); paid Premium but asked to pay again (1★, 2024-02-02) — [RSS](https://itunes.apple.com/de/rss/customerreviews/id=1491928245/sortBy=mostRecent/json)

**Opening B3 — Netherlands: ZZP urencriterium (1,225 hours) tracker**
- "urencriterium" (NL): **2 results, 0 ratings** (one €0.99); "uren bijhouden zzp": Urenapp 1,732 ratings (subscriptions €0.99 and €9.49), ZZP Admin 206 ratings, several 0–18 rating apps — [API](https://itunes.apple.com/search?term=urencriterium&country=nl&entity=software&limit=25), [API](https://itunes.apple.com/search?term=uren+bijhouden+zzp&country=nl&entity=software&limit=25), [App Store](https://apps.apple.com/nl/app/id1521146460)
- Rule: still 1,225 hours/year; zelfstandigenaftrek €1,200 in 2026 (was €2,470 in 2025), falling to €900 in 2027 — [KVK](https://www.kvk.nl/starten/de-magische-1225-uur-alles-over-het-urencriterium/) (search snippet)
- Market: 1.2 million zzp'ers in 2025 (−62,000); 1.1 million as main job in Q3 2026 — [CBS](https://www.cbs.nl/nl-nl/nieuws/2026/07/aantal-zzp-ers-in-2025-gedaald-met-62-duizend), [CBS longread](https://www.cbs.nl/nl-nl/longread/statistische-trends/2026/zzp-ers-2013-2026/1-inleiding) (search snippets)

**Checked and not recommended (strong local incumbents)**
- Germany "Fahrtenbuch": Vimcar 27,524 DE ratings; Fahrtenbuch (paid €9.99 + IAPs €5.99–€6.99 for GoBD export, CarPlay, GPS) 7,999 ratings, upd 2026-10-30; Driversnote 2,733; Mercedes-Benz 7,446 — [API](https://itunes.apple.com/search?term=Fahrtenbuch&country=de&entity=software&limit=25), [App Store](https://apps.apple.com/de/app/id286070473)
- Germany "Zeiterfassung": Automatische StempelUhr 32,117; atWork 33,414; myTime 12,261 — [API](https://itunes.apple.com/search?term=Zeiterfassung&country=de&entity=software&limit=25)
- Germany "Nebenkostenabrechnung" (landlords): all top apps ≤33 ratings (one 3.61★), but 5 of top 10 new in 6 months and legally complex — [API](https://itunes.apple.com/search?term=Nebenkostenabrechnung&country=de&entity=software&limit=25)
- Germany "Kassenbuch": Das Kassenbuch €1.99, 932 ratings, upd 2023-01-29; reviews ask for monthly category sums and CSV export (2025–2026) — [API](https://itunes.apple.com/search?term=Kassenbuch&country=de&entity=software&limit=25), [RSS](https://itunes.apple.com/de/rss/customerreviews/id=1125952051/sortBy=mostRecent/json)
- Norway "hyttebok" (shared cabin guestbook): Hyttebok 41 ratings, 3.80★, upd 2025-10-30; reviews (2025-06) report login failures and slowness — [API](https://itunes.apple.com/search?term=hyttebok&country=no&entity=software&limit=25), [RSS](https://itunes.apple.com/no/rss/customerreviews/id=1597900136/sortBy=mostRecent/json)
- Japan Oshi-katsu, お薬手帳, 母子手帳, ふるさと納税: led by apps with 12,000–218,000 JP ratings (e.g., 推して何日？ 28,947; お薬手帳 217,739; 母子モ 14,884; さとふる 150,747) — [API 推し活](https://itunes.apple.com/search?term=%E6%8E%A8%E3%81%97%E6%B4%BB&country=jp&entity=software&limit=25&lang=ja_jp)

### Inferences
- B1 (Japan) has the largest paying market and a fresh, confusing rule change, but the developer has no Japanese; legal-financial wording in Japanese must be perfect and several local indies are already shipping. Fit: medium-low.
- B2: Germany's Elterngeld Planer shows users **do pay** (€2.99) and punish errors harshly; Sweden/Norway have almost no apps. Planners are used during a 1–2 year window (one-time purchase fits better than subscription). Risk: rule accuracy in languages the developer does not speak.
- B3: clear empty keyword, large freelancer base, but the tax benefit is shrinking (€900 in 2027), which weakens the motive to track hours. Could be a feature of a general hours app rather than a standalone app.
- Overall, (b)-group openings are smaller-fit than (a) and (c) for this developer because their value is in legal precision in a non-native language.

### Gaps
- Swedish/Norwegian parental-leave rules (day counts, reserved days) were not sourced in this pass.
- Japanese search volume for 年収の壁 and paying conversion are unknown.
- No revenue estimates for Elterngeld Planer, Urenapp or Japanese wall apps.

## 4. Openings in Gulf stores (Arabic)

### Takeaway
The Gulf is where an Arabic-native developer has the clearest edge: most family/lifestyle niches searched in Arabic return only unlocalized or brand-new apps with 0–50 ratings. Best openings: **an Arabic, Gulf-culture wedding planner sold as a one-time purchase**, and **an Arabic-first kids' chores/allowance app (possibly linked to Screen Time rewards)**. A third candidate, **Arabic personal debt ledger (دفتر الديون)**, would reuse Centjot code. An **inheritance (مواريث) + zakat calculator** is a good Ramadan add-on but paying demand is weak.

### Cited Findings
**Opening C1 — Arabic wedding planner (Saudi first, then UAE/Kuwait/Qatar)**
- "تخطيط الزفاف" (SA): فرحتي – تخطيط ليلة العمر 49 SA ratings, 4.71★, upd 2026-09-02; ZAFFA 0; MeMarry 1; Farah 17 (not Arabic-localized) — [API](https://itunes.apple.com/search?term=%D8%AA%D8%AE%D8%B7%D9%8A%D8%B7+%D8%A7%D9%84%D8%B2%D9%81%D8%A7%D9%81&country=sa&entity=software&limit=25); in AE all results have 0–1 ratings — [API](https://itunes.apple.com/search?term=%D8%AA%D8%AE%D8%B7%D9%8A%D8%B7+%D8%A7%D9%84%D8%B2%D9%81%D8%A7%D9%81&country=ae&entity=software&limit=25)
- فرحتي prices: SAR 14.99/month; full package SAR 149.99; two accounts SAR 24.99/month or SAR 99.99/6 months; guest packs SAR 49.99 (50 guests), 79.99 (100), 99.99 (150) — [App Store](https://apps.apple.com/sa/app/id6760613549)
- فرحتي reviews: cannot add guest list/counts though the subscription promises guest messages (1★, 2026-08-26); "تمنيت يكون مجاني او شراء مره واحدة … الاسعار مبالغ فيها" (5★, 2026-05-24); "سعر الاشتراك مرتفع" (4★, 2026-05-24) — [RSS](https://itunes.apple.com/sa/rss/customerreviews/id=6760613549/sortBy=mostRecent/json)
- US comparison: The Knot 225,377 US ratings; Zola 99,823; WeddingWire 45,974 (free marketplace apps) — [API](https://itunes.apple.com/search?term=wedding+planner&country=us&entity=software&limit=25)
- Spending: GASTAT (May 2022) average Saudi wedding cost about SR12,500 (up 32% y/y); AFP (2019) said a hall wedding with dowry and bridal items typically costs ~80,000 riyals; organizers estimated >2 billion riyals/year spent on marriages (2019) — [Saudi Gazette](https://www.saudigazette.com.sa/article/621963), [Gulf News](https://gulfnews.com/world/gulf/saudi/saudi-millenials-opt-for-smaller-weddings-1.61403714) (search snippets; older data)

**Opening C2 — Arabic kids' chores, rewards and allowance (Gulf; also French)**
- "مهام الأطفال" (SA): best kids apps have 0–2 ratings (Mobdeen 2 ratings, 3.0★; Kibu 2); "مصروف الأطفال": Masroof | مصروف 23 ratings, **2.39★** (fintech; reviews 2025–2026 report broken OTP, no WhatsApp support, FAQ only in English); "الأعمال المنزلية للأطفال": Points – Kids Behavior Tracker 166 ratings, 4.48★, listing language EN only — [API](https://itunes.apple.com/search?term=%D9%85%D9%87%D8%A7%D9%85+%D8%A7%D9%84%D8%A3%D8%B7%D9%81%D8%A7%D9%84&country=sa&entity=software&limit=25), [API](https://itunes.apple.com/search?term=%D9%85%D8%B5%D8%B1%D9%88%D9%81+%D8%A7%D9%84%D8%A3%D8%B7%D9%81%D8%A7%D9%84&country=sa&entity=software&limit=25), [RSS Masroof](https://itunes.apple.com/sa/rss/customerreviews/id=1639775764/sortBy=mostRecent/json)
- Points prices: SAR 9.99/month, SAR 59.99/year — [App Store](https://apps.apple.com/sa/app/id1440423671)
- French store: "tâches enfants" top is FamilyPoints 64 ratings; German "Kinder Aufgaben": Neat Kid 53, MokoDo 25 (German "Taschengeld" is owned by Bling, 41,337 ratings, a card/bank product) — [FR](https://itunes.apple.com/search?term=t%C3%A2ches+enfants&country=fr&entity=software&limit=25), [DE](https://itunes.apple.com/search?term=Taschengeld&country=de&entity=software&limit=25)
- US benchmark: Chorsee 12,171 US ratings, Yearly $39.99, Monthly $8.99, Lifetime $119.99 — [App Store](https://apps.apple.com/us/app/id1611068600); third-party estimate "<$10K monthly revenue", 541.5K installs (AppGoblin, **estimate**) — [AppGoblin](https://appgoblin.info/apps/1611068600) (via search snippet; page not reachable here)

**Opening C3 — Arabic personal debt / lending ledger (دفتر الديون)**
- "دفتر الديون" (SA): دفتر الحسابات 160 ratings, 3.66★, one-time "full version" SAR 39.99; others ≤90 ratings; 6 of top 10 new in last 6 months — [API](https://itunes.apple.com/search?term=%D8%AF%D9%81%D8%AA%D8%B1+%D8%A7%D9%84%D8%AF%D9%8A%D9%88%D9%86&country=sa&entity=software&limit=25), [App Store](https://apps.apple.com/sa/app/id1467412520)
- دفتر الحسابات reviews: hard to use, "Notes app is better" (1★, 2026-11-29); app locks until you pay and support does not answer (2026-11-09); support unresponsive (1★, 2026-08-02) — [RSS](https://itunes.apple.com/sa/rss/customerreviews/id=1467412520/sortBy=mostRecent/json)

**Opening C4 (weaker) — Islamic inheritance (مواريث) + personal zakat calculator**
- "الميراث" (SA): Mawareeth 431 ratings, 4.26★, **last update 2023-07-25**; all others 0–2 ratings — [API](https://itunes.apple.com/search?term=%D8%A7%D9%84%D9%85%D9%8A%D8%B1%D8%A7%D8%AB&country=sa&entity=software&limit=25)
- A Mawareeth review reports a wrong distribution (mother given ¼ instead of ⅙ in a wife+father+mother case) (3★, 2024-05-14); another reports the digit 4 missing in printouts (2024-10-16) — [RSS](https://itunes.apple.com/sa/rss/customerreviews/id=579958021/sortBy=mostRecent/json)
- "حاسبة الزكاة" (SA): official Zakaty (ZATCA) 401 ratings 4.07★; Zakah 30 ratings, upd 2018; others 0–1 ratings — [API](https://itunes.apple.com/search?term=%D8%AD%D8%A7%D8%B3%D8%A8%D8%A9+%D8%A7%D9%84%D8%B2%D9%83%D8%A7%D8%A9&country=sa&entity=software&limit=25)

**Checked, crowded or not a fit**
- "جمعية مالية" (rotating savings): Circlys 87,065 SA ratings, Hakbah 38,216 (fintechs holding money) — [API](https://itunes.apple.com/search?term=%D8%AC%D9%85%D8%B9%D9%8A%D8%A9+%D9%85%D8%A7%D9%84%D9%8A%D8%A9&country=sa&entity=software&limit=25)
- Baby feeding log in Arabic ("متابعة الرضاعة"): one localized app with 2,488 SA ratings (Baby Tracker, Aleksei Neiman), the rest 0–7 — [API](https://itunes.apple.com/search?term=%D9%85%D8%AA%D8%A7%D8%A8%D8%B9%D8%A9+%D8%A7%D9%84%D8%B1%D8%B6%D8%A7%D8%B9%D8%A9&country=sa&entity=software&limit=25)
- Habit tracker in Arabic: Watira 400 SA ratings (Saudi developer, new), others ≤40 — [API](https://itunes.apple.com/search?term=%D8%AA%D8%AA%D8%A8%D8%B9+%D8%A7%D9%84%D8%B9%D8%A7%D8%AF%D8%A7%D8%AA&country=sa&entity=software&limit=25)

### Inferences
- C1 is the strongest Gulf fit: real money is spent on weddings, the only Arabic-first app shows users will pay SAR 49.99–149.99 but complain about subscriptions and missing guest-list features. Build: one-time "wedding pass" (e.g., SAR 79.99–149.99), offline budget by category (mahr, شبكة/gold, hall, kosha, abaya/dresses, makeup), separate men's/women's guest lists and halls, vendor deposits and due dates, checklist from ملكة to wedding night, shared between bride and groom/family via iCloud sharing, Arabic + English. Weakness: each user needs it once; acquisition depends on search and social video.
- C2 can reuse the developer's Screen Time / Family Controls skills from Falah: "finish chores → unlock screen time". Arabic-first with optional Islamic habits (prayers, Quran pages) would separate it from Western chore apps. French version can share code. Evidence of paying: Points SAR 59.99/year, Chorsee US $39.99/year (estimated <$10K/month).
- C3 directly reuses Centjot's ledger code; the leading Arabic app is disliked for usability and paywall/support. Free-offline personal ledgers (e.g., Khatabook-style) may limit willingness to pay — unverified.
- C4 fits Falah's Ramadan audience better as a feature or companion than as a standalone paid app; accuracy of fiqh rules (madhhab differences) is a real liability.

### Gaps
- No Gulf download/revenue estimates; Gulf users rarely rate, so rating counts understate usage.
- Unclear how many Gulf users search in Arabic vs English for these needs (Apple Search Ads popularity data not available).
- Recent (2024–2026) Gulf wedding-spending survey not found; GASTAT 2022 is the latest official figure seen.

## 5. Ranked list of openings (for the report writer)

### Takeaway
Ranking for this developer (French/Arabic native, on-device, IAP only): 1) France nounou payroll; 2) Gulf Arabic wedding planner; 3) Arabic(+French) kids chores with Screen Time rewards; 4) Swiss health-cost/franchise tracker; 5) Arabic debt ledger (Centjot reuse); 6) Germany/Nordic parental-leave planner; 7) Japan income-wall tracker; 8) Dutch urencriterium tracker. Inheritance/zakat calculator best as a Falah add-on.

### Cited Findings
| # | Opening | Store(s) | Top local app (ratings, ★, last update) — 2026-12-14 | Paying evidence | Source |
|---|---|---|---|---|---|
| 1 | Nounou / assmat payroll for parents | FR | PAM 121, 4.39★, 2022-03-24; Payer sa Nounou 44, 4.39★, 2025-09-10; Mon Pajemploi 1,201, 3.99★ | €8.99/mo, €59.99/yr (PAM); €29.99/yr (Nounou Time) | [PAM](https://apps.apple.com/fr/app/id1543623702) |
| 2 | Arabic wedding planner | SA, AE, KW, QA | فرحتي 49, 4.71★, 2026-09-02 | SAR 14.99/mo, SAR 149.99 full | [فرحتي](https://apps.apple.com/sa/app/id6760613549) |
| 3 | Kids chores/allowance (Arabic + French) | SA…, FR | Points 166, 4.48★ (EN-only); FamilyPoints FR 64 | SAR 59.99/yr; US Chorsee $39.99/yr, est. <$10K/mo | [Points](https://apps.apple.com/sa/app/id1440423671), [Chorsee](https://apps.apple.com/us/app/id1611068600) |
| 4 | Health costs vs franchise | CH (fr, de) | 2–3 apps, ≤4 ratings, all new | none found (unproven) | [API](https://itunes.apple.com/search?term=franchise+assurance+maladie&country=ch&entity=software&limit=25) |
| 5 | Personal debt ledger | SA… | دفتر الحسابات 160, 3.66★ | SAR 39.99 one-time | [App Store](https://apps.apple.com/sa/app/id1467412520) |
| 6 | Parental-leave planner | SE, NO, DE | SE 0 ratings; Elterngeld Planer 74, 4.04★ | €2.99 (DE); 39 kr (NO) | [App Store](https://apps.apple.com/de/app/id1491928245) |
| 7 | 年収の壁 income tracker | JP | all ≤93 ratings; 4/10 new | ¥300/mo, ¥1,800/yr, ¥3,500 lifetime | [App Store](https://apps.apple.com/jp/app/id6760222980) |
| 8 | Urencriterium tracker | NL | 0 ratings (2 results) | Urenapp €0.99/€9.49 subs | [App Store](https://apps.apple.com/nl/app/id1521146460) |

### Inferences
- Revenue potential for each is small to moderate (none of the local incumbents shows more than a few hundred local ratings); these are "own a small local niche" plays, consistent with the earlier finding that the median app earns ≈$72/month after one year (developer-context file).
- Openings 1, 2, 3 and 5 match the developer's languages and code base best; 4 needs only German translation in addition to native French.

### Gaps
- No revenue numbers (estimate or self-reported) found for any local incumbent except the third-party Chorsee band; all revenue potential above is unquantified.
- Legal/rules sources for France (convention collective, CMG 2025), Sweden/Norway parental leave and Islamic inheritance were not read in full and must be checked before building.
