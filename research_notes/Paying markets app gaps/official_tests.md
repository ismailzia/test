# iOS exam-prep apps for legally required official tests in rich countries: demand vs. app supply (December 2026)

Query date for all App Store data: **2026-12-14**. Source: iTunes Search API (`itunes.apple.com/search?...&entity=software&limit=25`, per country storefront), iTunes Lookup API, and the customer-review RSS feed (`itunes.apple.com/{cc}/rss/customerreviews/id=ID/sortBy=mostRecent/json`). About 90 keyword × storefront queries were run. Raw JSON and scripts are in `/tmp/claude-0/s/975566203775/scratchpad/q/` (r1.json, r2.json, r3.json; q.py, s.py, lk.py). This is a temporary folder.

Method caveats:
- `userRatingCount` is the **lifetime count for that storefront only** (for example the GB count for Life in the UK). It indicates installs only roughly. A common rule of thumb is 1 rating per 50–200 downloads, which is my assumption and not a cited figure.
- `languageCodesISO2A` lists the languages the **app interface** is localized into. An app can still offer question translations inside an English interface. So the "Arabic support" notes below are a lower bound.
- **In-app purchase price lists could not be read.** apps.apple.com pages download through curl, but the IAP section is not in the server-rendered HTML. WebFetch cannot reach apps.apple.com from this session (DNS blocked). Prices below are the upfront price, or a price quoted in the app description.
- Every app ID cited can be checked at `https://apps.apple.com/{cc}/app/id{ID}`.
- **No revenue figure (estimate or self-reported) was found for any citizenship or licence test-prep app.** All revenue statements below are labelled as my inference.

---

## Q1. Citizenship / residency civics tests: volume, official material, current iOS apps

### Takeaway
The big English-language tests (USCIS, Life in the UK, Canada, Australia) and Germany's "Leben in Deutschland" have **very high demand but saturated supply**: leaders have 12K–104K ratings and are updated every year. The **new 2026 tests** (France examen civique, Sweden medborgarskapsprov, Danish/Norwegian tests, Austria, Dutch KNM) have weak supply, but in 2026 they were already flooded by "template farm" publishers releasing the same quiz app in 5–10 countries. In December 2026 the supply gap is real only where volume is small (Nordics, Austria). Among large tests, the clearest weakness is in **quality and language** (ad-heavy leaders, almost no Arabic in Germany), not in the number of apps.

### Cited Findings

**Store data overview (query 2026-12-14; top 25 search results per storefront)**

| Test (storefront, query) | Apps ≥100 ratings | Released in 2026 | Leader (ratings, stars, last update) | Paid upfront apps |
|---|---|---|---|---|
| US citizenship (us) | 15/24 | 8 | US Citizenship Test 2026 Plus, Creator Factory — 104,281, 4.8, 2026-02-09 (id1103037173); Citizen Now (Liontude) 66,102, 4.9, 2026-08-09 (id1492938869) | none |
| Life in the UK (gb) | 12/24 | 8 | Life in the UK - 2026, Wei Zhang — 20,858, 4.8, 2026-07-28 (id1556292798) | Official Life in the UK Test (TSO) £5.99, 1,599 ratings, **3.5★** (id632064672); Spurry £4.99 |
| Canada (ca) | 12/24 | 5 | Canadian Citizenship 2026, Reev Tech — 43,129, 4.9, 2026-11-25 (id1530490881) | none |
| Australia (au) | 12/25 | 11 | Australian Citizenship Test(s), Wei Zhang — 12,122, 4.8, 2026-07-29 (id1370980287) | none |
| Germany LiD/Einbürgerungstest (de) | 17/24 | 2 | Leben in DE, Meri Dovlatyan — 45,844, 4.8, 2026-03-10 (id1192572714); Leben in Deutschland 300Fragen 22,292, 4.8, 2025-12-17 (id1398488292) | none |
| France examen civique (fr) | 7/24 | 19 | Examen Civique avec Alice, Maison Logiciels — 1,837, 4.6, released 2026-01-07, updated 2026-12-02 (id6756502409) | none |
| Switzerland (ch, "einbürgerungstest schweiz") | 6/25 | 15 | Einbürgerungstest Schweiz, Vexo AG — 1,976, 4.7, **CHF 12.95 paid**, 2026-12-05 (id1125130127) | Vexo CHF 12.95; dataWorks "Einbürgerung Schweiz – Pro" CHF 9.00 |
| Austria (at) | 1/22 | 14 | Staatsbürgerschaft Österreich, Ammar Khatib — 513, 4.6, 2026-07-28 (id1614045620) | €4.99, €8.99 (new apps, ≤1 rating) |
| Netherlands KNM/inburgering (nl) | 1/25 | 22 | StroopTaal (a Dutch learning app) 135; best dedicated exam app "Inburgering Examen: A2 B1 KNM" 37 ratings (id6759116918) | none |
| Denmark (dk) | 0/19 | 17 | Nyborger: Danish Citizenship — 52 ratings (id6503631890) | none |
| Norway (no) | 0/17 | 16 | Bli Statsborger – Apogee AS — 89 ratings, last update 2026-05-03 (id6461213174) | none |
| Sweden (se) | 0/23 | 21 | Bli Svensk: Medborgarskapsprov — 58 ratings (id6772689553) | none |
| New Zealand (nz) | — | — | Only one dedicated app, "NZ Citizenship Test" (10 ratings, id6767777131). Results are dominated by road-code apps | — |
| Ireland (ie) | 0 results for "irish citizenship test" | — | (Ireland has no citizenship knowledge test; background knowledge, not verified this session) | — |
| Belgium (be, "test civique belgique") | 0 results | — | — | — |

Source for all rows: iTunes Search API, queried 2026-12-14 (for example `https://itunes.apple.com/search?term=life+in+the+uk+test&country=gb&entity=software&limit=25`).

**Template-farm publishers (2026).** The same sellers appear across many countries' new test categories, each with 0–50 ratings: "Azaza Farid" (Austria ÖIF, Swiss fide, TCF/TEF, DELE/CCSE, CILS, examen civique), "RIVERMAP AI SOLUTIONS LTD" (DTZ, NT2 A2, fide FR/DE, DELE, PA notary), "FLY SKY PTY LTD" (Austria, Denmark, Norway ×2, Luxembourg), "Alaeddine Messaoudi" (Germany, Switzerland, Denmark, Sweden, Netherlands, France), "Christian Deckert" (Austria, Norway, Switzerland), "Kelly Zwart" (Austria, Spain), "Belong Europe ApS" (Austria, Nordic). — iTunes Search API, 2026-12-14 (IDs in raw data; for example Azaza Farid id6805473699, id6820048362, id6791114915; FLY SKY id6774832570, id6772636664).

**Review velocity and quality signals.** Written reviews in the most recent 50 of the RSS feed, counting those dated after 2026-09-14 (≈ last 3 months):
- Life in the UK – Wei Zhang: 16 recent. Low-star titles: "Ads ads ads", "Cannot close the ads", "Inaccurate Historical Facts". — [RSS gb 1556292798](https://itunes.apple.com/gb/rss/customerreviews/id=1556292798/sortBy=mostRecent/json)
- **Official Life in the UK Test (TSO, £5.99): 32 recent reviews, average 2.94★ on the page.** Titles: "Question don't match the test", "Not accurate at all", "Unable to use the app". — [RSS gb 632064672](https://itunes.apple.com/gb/rss/customerreviews/id=632064672/sortBy=mostRecent/json)
- Spurry Life in the UK Prep: subscription "from £1.29 GBP/week" (app description). Reviews include "Do not pay, use official app" and "Paid but didn't get access". — [Lookup gb 1113930352](https://itunes.apple.com/lookup?id=1113930352&country=gb)
- Leben in DE: 30 recent reviews, 4.56 average. Low-star titles: "Adware", "Nags for feedback then adds an unskippable…". UI languages EN, DE, RU, TR (**no Arabic**). — [RSS de 1192572714](https://itunes.apple.com/de/rss/customerreviews/id=1192572714/sortBy=mostRecent/json)
- US Citizenship Test 2026 Plus: last updated 2026-02-09, before most of the 2025-test rollout. Low reviews: "Unable to restore purchase", "App will not open shortly after I paid", "ADS". Citizen Now: "Pagué para quitar anuncios y siguen apareciendo" (paid to remove ads and they still appear). — RSS feeds [us 1103037173](https://itunes.apple.com/us/rss/customerreviews/id=1103037173/sortBy=mostRecent/json), [us 1492938869](https://itunes.apple.com/us/rss/customerreviews/id=1492938869/sortBy=mostRecent/json)
- Canada – Reev Tech: 24 recent reviews; complaints are "PAID APP" and Family Sharing not working. UI EN, FR. — [RSS ca 1530490881](https://itunes.apple.com/ca/rss/customerreviews/id=1530490881/sortBy=mostRecent/json)
- Swiss Vexo (CHF 12.95): reviews "Falsche Kantonsfragen" (wrong cantonal questions), "Gute App, aber nicht für Thurgau geeignet", "Achtung, nicht aktualisiert!". The free Vexo "Code" app averages 3.65 on its last 20 reviews. — [RSS ch 1125130127](https://itunes.apple.com/ch/rss/customerreviews/id=1125130127/sortBy=mostRecent/json); [ch 1565353502](https://itunes.apple.com/ch/rss/customerreviews/id=1565353502/sortBy=mostRecent/json)
- Austria – Staatsbürgerschaft Österreich: no review since 2025-12-21; last 5 reviews average 2.0 ("Does not work on iPhone 7", "So ein Blödsinn"). — [RSS at 1614045620](https://itunes.apple.com/at/rss/customerreviews/id=1614045620/sortBy=mostRecent/json)
- Nordic leaders: Nyborger, Bli Statsborger and Bli Svensk each had **0 written reviews** in the last 3 months. — RSS feeds for [dk 6503631890](https://itunes.apple.com/dk/rss/customerreviews/id=6503631890/sortBy=mostRecent/json), [no 6461213174](https://itunes.apple.com/no/rss/customerreviews/id=6461213174/sortBy=mostRecent/json), [se 6772689553](https://itunes.apple.com/se/rss/customerreviews/id=6772689553/sortBy=mostRecent/json)

**Volumes and rules per test**
- **UK Life in the UK:** 347,203 tests in 2025, the most since 2010. In Apr–Jun 2026, 97,841 tests were taken and 75.4% passed (81.1% for settlement, 66.8% for citizenship). This is a third-party site that does not name its source; the gov.uk transparency page is withdrawn. — [Hunt UK Visa Sponsors](https://huntukvisasponsors.com/life-in-the-uk-test/pass-rate); [gov.uk (withdrawn data page)](https://www.gov.uk/government/publications/life-in-the-uk-test-data)
- UK policy: the 2 Nov 2026 earned-settlement response keeps the Life in the UK test and plans a review of its content "to better reflect life in modern Britain". No new handbook has been published yet. — [gov.uk consultation response](https://www.gov.uk/government/consultations/earned-settlement/outcome/a-fairer-pathway-to-settlement-government-response-to-the-consultation); [Lewis Silkin, 3 Nov 2026](https://www.lewissilkin.com/insights/2026/11/03/home-office-sets-out-revised-earned-settlement-framework-102o7co)
- UK material: the handbook "Life in the United Kingdom: A Guide for New Residents" (3rd ed.) is Crown copyright, published by TSO under a concession contract. TSO sells the "Official" app. One third-party app says it reproduces chapters 2–6 "with the permission of The National Archives under the Open Government Licence". — [TSO case study](https://www.tso.co.uk/case-studies/home-office-supporting-life-uk-test-through-digital-learning-and-multi-format); [officiallifeintheuk.co.uk](https://www.officiallifeintheuk.co.uk/official-practice-questions-answers-app); [gocitizen copyright notice](https://app.gocitizen.co.uk/logout)
- **USCIS:** the 2025 civics test applies to N-400s filed on or after 20 Oct 2025. The question bank grew from 100 to 128 questions; officers ask up to 20 and the applicant must answer 12 correctly. — [Federal Register, 18 Sep 2025](https://www.federalregister.gov/documents/2025/09/18/2025-18050/notice-of-implementation-of-2025-naturalization-civics-test). About 818,500 people naturalized in FY2024. No official FY2025 total was found. Monthly approvals fell from >70,000 to 58,692 in October 2025, and completions fell from 78,379 (Sep 2025) to 37,832 (Jan 2026). — [CRS IF12322](https://www.congress.gov/crs_external_products/IF/PDF/IF12322/IF12322.2.pdf); [NPR, 13 Apr 2026](https://www.npr.org/2026/04/13/g-s1-117050/us-trump-immigration-2025-naturalizations-citizenship-drop)
- **Canada:** an average of over 356,000 new citizens per year in 2022–2025 (IRCC). A secondary source puts 2025 at 293,920, a decline (not confirmed against IRCC). — [IRCC, Apr 2026](https://www.canada.ca/en/immigration-refugees-citizenship/news/2026/04/minister-diab-concludes-citizenship-week-2026-by-welcoming-new-canadians.html); [immigration.ca](https://immigration.ca/citizenship-uptake-falls-in-2025-as-fewer-immigrants-become-canadian/)
- **Germany:** 332,500 naturalisations in 2025 (provisional, +14%, a record). Top origins: Syria 65,600, Turkey 34,100, Russia 19,700. 467,400 naturalisation applications were recorded in 2025. — [Destatis PD26_186_125, June 2026](https://www.destatis.de/DE/Presse/Pressemitteilungen/2026/06/PD26_186_125.html). The question catalogue is Annex 1 ("Gesamtkatalog der … zugelassenen Prüfungsfragen") of the Einbürgerungstestverordnung. — [gesetze-im-internet.de/einbtestv](https://www.gesetze-im-internet.de/einbtestv/). German copyright law makes official works (laws, regulations) public domain under § 5 UrhG — [Wikibooks summary](https://de.wikibooks.org/wiki/Staatsb%C3%BCrgerkunde_Deutschland/_Anhang/_Copyright). No BAMF statement on app reuse was found. Existing apps cite "BAMF Gesamtfragenkatalog, Stand 07.05.2025". — [migrando.de](https://migrando.de/einbuergerungstest-app/)
- **France examen civique:** 71,125 people had taken it by 26 May 2026 at 444 centres, with an 81% average pass rate (parliamentary answer). Commercial sites give a conflicting 72% Q1 rate on 23,400 candidates, labelled "operator data". — [Assemblée nationale QE 11488](https://www.assemblee-nationale.fr/dyn/17/questions/QANR5L17QE11488); [testciviquefrance.fr](https://www.testciviquefrance.fr/articles/statistiques-test-civique-2026-taux-reussite-72-pourcent). Official knowledge-question lists are published on formation-civique.interieur.gouv.fr and as data.gouv.fr datasets: carte de résident 209 questions; carte de séjour pluriannuelle 191; naturalisation 259 lines (258 distinct). **No official answer key is published**, and the 12 situation questions ("mises en situation") are not published. — [data.gouv.fr CR dataset](https://www.data.gouv.fr/datasets/69b829417a44a07a367ef799); [data.gouv.fr CSP dataset](https://www.data.gouv.fr/datasets/69c3fd69c5cca0b6a4bc8725); [franceaccueil.com](https://franceaccueil.com/examen-civique-qcm-guide-complet-pour-reussir/)
- **Switzerland:** 41,269 naturalisations in 2025 (SEM Migration Report via iamexpat). Knowledge tests are set by cantons and communes. — [iamexpat.ch](https://www.iamexpat.ch/expat-info/swiss-news/which-internationals-got-swiss-passport-2025); [SEM ordinary naturalisation](https://www.sem.admin.ch/de/ordentliche-einbuergerung)
- **Austria:** about 25,000 naturalisations in 2025 (ORF headline, from search snippet only). — [orf.at](https://orf.at/stories/3420558/)
- **Denmark:** citizenship test on 27 May 2025: 5,959 participants, 3,470 passed (58.2%). Sittings are twice a year (May and November). — [lex.dk](https://lex.dk/indf%C3%B8dsretspr%C3%B8ve); [Visaverge](https://www.visaverge.com/news/denmarks-citizenship-test-2025-new-format-stricter-passing-criteria/)
- **Norway:** over 92% passed the statsborgerprøve in 2024. About 10,400 samfunnskunnskap (civics) tests were taken in 2025. A Storting annex gives 32,270 passes of the statsborgerprøve, with no year stated. — [regjeringen.no](https://www.regjeringen.no/no/aktuelt/over-92-prosent-bestod-statsborgerproven-i-2024/id3092065/); [Stortinget dok15 vedlegg](https://www.stortinget.no/globalassets/pdf/dokumentserien/2025-2026/dok15-202526-2033-vedlegg.pdf)
- **Sweden:** new citizenship rules from 6 June 2026. The civics (samhällskunskap) test is available from August 2026, by invitation letter only and held in Stockholm. The language test comes no earlier than autumn 2027 (the law in force by 1 Oct 2027 at the latest). — [Migrationsverket](https://www.migrationsverket.se/en/news/2026-05-06-new-rules-for-swedish-citizenship-from-6-june-2026.html)
- **Netherlands:** under Wet inburgering 2021 the target level is B1. The exam is Writing, Speaking, Listening and Reading at B1 or B2, plus KNM (knowledge of Dutch society) and MAP. New KNM learning objectives apply from 1 July 2025 (adding self-determination of women and Holocaust knowledge). — [DUO](https://duo.nl/zakelijk/inburgering-ketenpartners/examens/inburgeringsexamen/); [Rijksoverheid, 30 Jun 2025](https://www.rijksoverheid.nl/actueel/nieuws/2025/06/30/inburgeringsexamen-vernieuwd-extra-aandacht-voor-zelfbeschikking-vrouwen-en-kennis-holocaust)

**France examen civique: change since the earlier note (2026-12-09 summary said "~8 weak new apps")**
- On 2026-12-14 the FR storefront returns 24 apps for "examen civique 2026". 19 were released in 2026 and 7 have ≥100 ratings. The leader, **Examen Civique avec Alice**, reached **1,837 ratings in about 11 months** (released 2026-01-07). Next: Francopass 889 (UI in AR, EN, FR, ES), Citoyen: Examen Civique 2027 248 (AR, EN, FR), Examen Civique QCM 2027 184, Académie Civique 184. — iTunes Search API, fr, 2026-12-14 (ids 6756502409, 6747516765, 6771026611, 6759209637, 6760564690)
- Alice low-star review titles: "Payante", "Tout est payant – l'application est gratuite…", "Truffé d'erreurs". Feed RSS volume is low: 17 reviews in total and 3 in the last 3 months. — [RSS fr 6756502409](https://itunes.apple.com/fr/rss/customerreviews/id=6756502409/sortBy=mostRecent/json)
- Three competitors already have an Arabic UI: Francopass, Citoyen and Azaza Farid's "Examen Civique 2027" (92 ratings). — same API data

### Inferences
- **Ratings as a demand proxy.** Life in the UK (≈347K tests/yr) supports about 45K cumulative GB ratings across its top 10 apps. Germany (≈330K naturalisations/yr plus LiD tests from integration courses) supports about 90K. France examen civique (≈71K tests in the first 5 months, so a pace of ≈150–170K/yr) produced about 4K ratings across all apps in its first year. Nordic tests (≈10–15K takers/yr per country) produced fewer than 100 ratings per app. Rating counts scale with test volume, so small tests cannot carry a business on their own.
- **Revenue (inference, no source).** At about 330K takers per year and a 10–20% paying conversion, a top-3 app for a large test could plausibly earn mid-four to low-five figures USD per month. The Wei Zhang and Spurry catalogues (one app per country, about 10 countries each) suggest a portfolio model pays. A newcomer for one large test would more likely make low hundreds to low thousands per month. No source confirms any of these numbers.
- The 2026 template farms mean "new test = empty store" lasts only about 3–6 months. Entering a new test now means competing on quality and language, not on being early.
- Germany is the weakest point among large markets for an Arabic-speaking developer. Syrians were the largest group naturalised in 2025 (65,600 of 332,500, ≈20%), the two leading apps have no Arabic UI and show ad complaints, and the catalogue is part of a federal regulation (likely § 5 UrhG public domain; legal confirmation needed). The app would have German questions (the test is in German) with Arabic, English, French and AI-translated Turkish, Ukrainian, Russian, Persian and Dari explanations. Main risk: 17 apps with ≥100 ratings, and a free, well-rated leader.
- The UK has a quality gap: the official TSO app (£5.99) is rated 2.9★ recently, and the free leaders are ad-heavy. Still, the market is saturated, and the developer has no language edge for UK applicants. The planned content review would require a rewrite (a risk, and also an opening for apps updated quickly). Medium priority.
- USCIS: the market is saturated and the leader's last update was 2026-02-09. An app built only for the 2025 128-question test could rank on "2025 civics test", but leaders have 66K–104K ratings. Low priority.

### Gaps
- Official 2025 Life in the UK test volume (the gov.uk dataset is withdrawn; the 347,203 figure comes from an unsourced third-party site).
- USCIS FY2025 naturalisation total; Australia 2024-25 conferrals and citizenship-test numbers; Netherlands KNM exam volume; Austria test volume; Swiss cantonal test volumes; Sweden test volume after the pilot.
- Licence terms: BAMF catalogue (§ 5 UrhG applicability not confirmed); France data.gouv.fr licence (data.gouv.fr API blocked in this session, so the dataset licence, likely Licence Ouverte, is unverified); Canada's "Discover Canada" and Australia's "Our Common Bond" reuse terms (not checked); USCIS material is a US government work (background knowledge: 17 U.S.C. § 105, not verified this session).
- IAP and subscription prices of the leaders (IAP section not readable; see the method caveat).

---

## Q2. Language tests required for residence/citizenship (TCF/TEF, CELPIP, IELTS Life Skills, DTZ/telc/Goethe, NT2, DELE A2/CCSE, CILS, fide, ÖIF, YKI)

### Takeaway
Supply is **weak almost everywhere** (dedicated apps have under 100 ratings, except CELPIP at about 1.7K). These tests also need audio, speaking and writing practice, and their official materials are proprietary. The content cost is much higher than for a civics quiz, and template farms have already arrived. The best fit is in the developer's own languages: **TCF/TEF (French)** and, as an adjacent idea, **Spain's CCSE civics test plus DELE A2** (civics-style, Arabic-speaking applicants).

### Cited Findings (iTunes Search API, 2026-12-14)
- TCF Canada (ca): the only app with ≥100 ratings is TV5MONDE EDU (1,989, a general French learning app). Dedicated apps: "TCF DELF TEF – Tests 2026" 90 ratings (id6790412304), "TCF Canada Practice & Tests" 82 (4.1★), TCFgo 44. 19 of 25 were released in 2026.
- TEF Canada (ca): the largest dedicated app, "TEF Canada 2026 Exam Prep" (Azaza Farid), has 32 ratings (id6770692267).
- FR storefront "TCF préparation": largest dedicated app 34 ratings (TEF IRN · Naturalisation B2, Azaza Farid, id6789576013). 22 of 25 released in 2026.
- CELPIP (ca): CELPIP TIP 1,663 ratings, 4.8, updated 2026-12 (id1214575044); Celpip12 1,280 ratings, **stale since 2022-02** (id1587841737); ExamHero 498.
- IELTS Life Skills (gb): no dedicated app; results are general IELTS apps.
- DTZ (de): best app 52 ratings (Viobean); 19 of 20 released in 2026. Goethe/telc B1 dedicated apps: ≤74 ratings. The leaders under "telc B1" are general grammar apps (Deutsch Übungen 7,919; Grammatisch 7,155).
- NT2/inburgering A2-B1 (nl): best 135 ratings (StroopTaal, a learning app).
- **Spain DELE A2 + CCSE (es):** best 108 ratings (a DELE general prep app). CCSE-specific: "CCSE Fácil: Nacionalidad 2027" 9 ratings (id6818912623); "Nacionaliza" 5; Francopass CCSE 4. 15 of 16 released in 2026. The query "CCSE nacionalidad" alone returned 0 results (possibly an API search quirk).
- Italy CILS B1 cittadinanza (it): best 29 ratings (Azaza Farid). Portugal CIPLE: nothing above 4 ratings. Luxembourg "Vivre ensemble": 2 apps, ≤4 ratings. Finland YKI: dedicated apps ≤10 ratings. Swiss fide: ≤5 ratings; one listed at CHF 50.00 ("FIDE Test Prep 2027"). Austria ÖIF Integrationsprüfung: 2 apps, top 37 ratings.

### Inferences
- **TCF Canada/TEF Canada** are needed for Express Entry French-language points. TCF IRN/TEF IRN are needed for French naturalisation and residence: B2 for naturalisation per the earlier notes; B1 for a carte de résident is background knowledge, not verified. The French audience overlaps fully with examen civique users. A bundle "Examen civique + TCF/TEF IRN" app would let one product serve both legal requirements. The developer is a native French speaker who can write and record content. Content risk: no official question bank, so all items must be original, and listening and speaking tasks need audio.
- **Spain CCSE + DELE A2:** from background knowledge (not verified this session), the Instituto Cervantes publishes the CCSE question manual (about 300 questions) every year, and Moroccans are among the largest groups acquiring Spanish nationality. Arabic and French support would be a real edge. Volume and licence must be verified before building.
- Dutch, Italian, Portuguese, Finnish and Nordic language tests need a language the developer does not speak natively. With AI translation the content quality risk is high. Low priority.

### Gaps
- Yearly taker numbers for TCF, TEF, CELPIP, DTZ, NT2, DELE A2 and CCSE were not researched (no searches spent).
- Instituto Cervantes CCSE manual licence and Spanish nationality numbers by origin were not verified.

---

## Q3. Licence/permit exams (driving theory, CDL, real estate, Part 107, ham radio, boating, hunter ed, food handler, SIA, CSCS, NCLEX, EMT, CNA, PMP, ASVAB, GED, EPA 608, notary, electrician, etc.)

### Takeaway
Licence-exam prep is **saturated by large or funded players and multi-app studios** ("EASY PASS COMPANY", "Prepia", "Pocket Prep", "Higher Learning Technologies", "Elegant eLearning", "Spurry", "Best Fun Games"). They cover nearly every US exam with 1K–185K-rating apps updated in Nov–Dec 2026. The developer has no language edge here. The only weak spots are small (state notary, electrician/NEC, ham General/Extra, Quebec SAAQ), and template farms already sit in some of them.

### Cited Findings (iTunes Search API, 2026-12-14; leader ratings)
- UK driving theory (gb): Driving Theory Test 4 in 1 Kit 404,678 (£5.99, id829581836); RAC 101,983; official DVSA kit £5.49, 16,016. 14 apps ≥1K ratings.
- US DMV/CDL (us): DMV Genie 184,859; CDL Prep 49,396; CDL Exam Prep 27,625. 15 apps ≥1K.
- Real estate (us): Aceable 15,053; Dearborn 13,196; Real Estate Exam For Dummies 8,354; PSI Test Prep 4,419.
- NCLEX (us): 12 apps ≥1K; NCLEX RN Mastery 31,529; Archer 22,922.
- EMT 15,995 (Pocket Prep); CNA 9,038; PMP 7,048; ASVAB 29,089; GED (official GED & Me 12,788); EPA 608 (SkillCat 10,853).
- FAA Part 107 (us): FAA PART 107 Practice Test 2,008 (EASY PASS); Part 107 Exam Center 637, **stale since 2020-12**; FAA B4UFLY 3.6★. 12 of 24 released in 2026.
- Ham radio (us): HamStudy.org $3.99, 2,784 ratings; Ham Radio Prep 2,206; HAM Test Prep: Technician $1.99, 810. "Ham Radio Exam – General" is stale (2023-07).
- Food handler/ServSafe (us): ServSafe Practice Test 2,083 (EZ Test Prep, 2025).
- **CSCS (gb):** the official CITB Op/Spec HS&E test app is paid (£7.29) and has 5,951 ratings with 4.86★. It had **40 written reviews in the last 3 months** (strong steady demand). Next: Op/Spec Test Prep 1,091; CITB MAP V11 £7.29, 984. — [RSS gb 1456274821](https://itunes.apple.com/gb/rss/customerreviews/id=1456274821/sortBy=mostRecent/json)
- **SIA (gb):** GuardPass by Get Licensed 12,447 ratings (id1562863073). Recent reviews complain "Can't submit any mock tests" and "Extremely Disappointing, Unprofessional".
- UK Driver CPC: Driver CPC Case Studies £14.99, 567. HGV & LGV Theory 3,160.
- Notary (us): state-specific paid apps NY $9.99 (75 ratings), CA $4.99 (22), PA $9.99. 19 of 25 released in 2026, and 8 are from template-farm or multi-app sellers.
- Electrician/NEC (us): best 700 (Pocket Prep Skilled Trades); NEC Electrical Exam 540; 14 of 25 released in 2026.
- Quebec SAAQ (ca): Test SAAQ 666; Quebec Driving Test C5 Ace 317; a paid "Examen SAAQ – Pratique" at $3.99. Ontario G1, by contrast, has 42,362 / 35,239-rating leaders.
- Belgium theory (be): iThéorie 7,769; Feu Vert 3,366; Code de la route 2026 3,302. France code de la route: 5 apps above 39K ratings (Appagon 109,921; Stych 95,391).
- UAE RTA (ae): RTA Smart Drive 15,418; Dubai Driving Theory Test 11,048.
- Japan driving licence (jp): leader 74,944 ratings. JLPT: Migii 5,275.
- Ireland DTT (ie): the official Prometric app costs €16.99 (2,599 ratings). The free Iteration Mobile app (11,168) has been stale since 2025-05.
- NZ road code: two paid $6.99 apps (2,402 and 2,264 ratings); one stale since 2023-02.
- US hunter education and boating license: searches returned games, marketplaces and navigation apps. **No dedicated hunter-ed or boater-exam prep app appeared in the top 25** for "hunter education", "hunter safety course", "boater exam", "boating license" or "boating safety course". (In the US these courses are run online by state-approved providers; background knowledge, not verified.)
- Australia RSA/White Card: no prep apps in the top 25 (results were liquor retailers and greeting cards).

### Inferences
- Avoid DMV/CDL, UK theory, NCLEX, real estate, EMT, PMP and ASVAB. Funded leaders and multi-app studios hold them, and the developer has no language advantage.
- Small, weak spots: state-specific notary exams (paid $4.99–$9.99 apps with tiny volumes), Quebec SAAQ (French, about 300–700-rating leaders, a fit for a French speaker), and ham General/Extra. Each is likely worth under a few hundred USD per month (inference).
- The US hunter-ed and boater gap is probably structural, not an opening: the course itself must be taken through state-approved online providers, so a standalone app is not what people search for (inference; not verified).
- The CITB example shows that an official paid app with steady reviews leaves little room in a regulated test whose official question bank is licensed.

### Gaps
- Yearly exam volumes for licence exams were not researched (focus was put on citizenship tests).
- Quebec SAAQ question-bank licence and volume were not checked.

---

## Q4. Ranking of openings for this solo developer (native SwiftUI, IAP only, no ads, on-device, EN/FR/AR + AI translation)

### Takeaway
No large official test has an empty App Store anymore. The best remaining openings use the developer's real edge, **Arabic and French with a no-ads, offline, accurate app**, in high-volume tests whose question banks are public. Ranked: (1) Germany Leben in Deutschland/Einbürgerungstest with Arabic-first explanations; (2) France examen civique (a fast follower to the leader), ideally combined with TCF/TEF IRN; (3) Spain CCSE + DELE A2 (verify first); (4) Switzerland French-speaking cantons (paid niche); (5) a multi-country "civics engine" for small Nordic, Austrian and Dutch tests. Skip all US/UK licence exams and the large English citizenship tests.

### Cited Findings
- Germany: 332,500 naturalisations in 2025, of which 65,600 were Syrians — [Destatis](https://www.destatis.de/DE/Presse/Pressemitteilungen/2026/06/PD26_186_125.html). The leaders have no Arabic UI and show "Adware" complaints — [iTunes Lookup/RSS de 1192572714](https://itunes.apple.com/de/rss/customerreviews/id=1192572714/sortBy=mostRecent/json). Three smaller apps already offer an Arabic UI: LiD: Einbürgerungstest 2026 (603 ratings, id6445825989), "Leben in Deutschland 2026" (109) and "Leben: Einbürgerungstest 202…" (46) (iTunes Search API, de, 2026-12-14).
- France: about 71K takers by 26 May 2026 — [AN QE 11488](https://www.assemblee-nationale.fr/dyn/17/questions/QANR5L17QE11488). The leader has 1,837 ratings with "everything is paid" and "full of errors" complaints — [RSS fr 6756502409](https://itunes.apple.com/fr/rss/customerreviews/id=6756502409/sortBy=mostRecent/json).
- Switzerland: paid apps at CHF 9–12.95 exist, and reviews complain about wrong or outdated cantonal questions — [RSS ch 1125130127](https://itunes.apple.com/ch/rss/customerreviews/id=1125130127/sortBy=mostRecent/json); 41,269 naturalisations in 2025 — [iamexpat](https://www.iamexpat.ch/expat-info/swiss-news/which-internationals-got-swiss-passport-2025).

### Inferences (ranked openings; all revenue figures are my estimates, not sourced)

| Rank | Opening | Demand (takers/yr) | Supply (2026-12-14) | Official material / reuse | Edge for this developer | Risk | Rough first-year revenue (inference) |
|---|---|---|---|---|---|---|---|
| 1 | **Germany "Leben in Deutschland"/Einbürgerungstest, Arabic-first** (+ AI-translated TR, UK, RU, FA, EN, FR), no ads, offline, state-specific questions (each state has 10 questions in the bank) | ≈330K naturalisations + LiD tests at the end of integration courses (not quantified) | Crowded (17 apps ≥100 ratings), but the leaders are ad-supported with no Arabic UI; leader updated 2026-03 | Catalogue is Annex 1 of the EinbTestV regulation; likely public domain under § 5 UrhG (needs confirmation) | Native Arabic for ≈20% of applicants (Syrians), plus Darija/French for Maghrebi applicants | Hard ASO against 45K-rating free leaders; German store listing needed | $100–$1.5K/month |
| 2 | **France examen civique (+ TCF/TEF IRN module)** | ≈150–170K/yr pace (71K in the first 5 months of 2026) | 24 apps, a leader at 1.8K ratings, 3 with Arabic UI; quality complaints | Official question lists are public (data.gouv/formation-civique); no answer key; situation questions not published | Native FR + AR + Darija; home market | No longer empty; template farms present; low ASO differentiation | $100–$1K/month |
| 3 | **Spain CCSE + DELE A2 (nationality)** | Not verified (background: large; Moroccans are a top origin group) | Very weak: best CCSE app 9 ratings; best DELE app 108 | CCSE manual published by Instituto Cervantes (background; licence not verified) | Arabic + French audience; Spanish via AI translation, Spanish questions are official | Spanish language quality; volume unverified | Unknown; verify first |
| 4 | **Switzerland, French-speaking cantons (Vaud, Geneva, Neuchâtel, Fribourg, Valais)**, paid upfront or lifetime CHF 9–15 | 41K naturalisations/yr across all cantons; FR-speaking share not quantified | Vexo (FR/DE) paid CHF 12.95, reviews cite wrong cantonal questions; dedicated FR apps weak | Cantonal brochures and question lists vary (licences not checked) | Native French | Per-canton content upkeep; small volume | $50–$500/month |
| 5 | **Multi-country civics engine** (Denmark, Norway, Sweden, Austria, Netherlands KNM, Luxembourg) as separate small apps from one codebase | 5–15K/yr each | Empty of quality (no app ≥100 ratings) but flooded with 0–50-rating template apps | Denmark publishes past tests; others not checked | None linguistic; native quality and no ads | Low volume; the developer would itself look like a template farm (Guideline 4.3 spam risk) | $0–$200/month each |
| Skip | USCIS, Life in the UK, Canada, Australia | 300K–800K/yr | Saturated (12K–104K-rating leaders) | Public or Crown | None | Very high competition | — |
| Skip | US/UK licence exams (DMV, CDL, UK theory, CSCS, SIA, NCLEX, real estate, Part 107, ham, notary) | Large | Funded or multi-app studios, official paid apps | Often licensed banks | None | — | — |

- Build order (inference): ship the **German Arabic-first LiD app** or the **French examen civique app** first. Both reuse the same quiz engine (SwiftData question bank, spaced repetition, timed mock exam with the real format, offline, explanations in several languages). Then clone the engine for Spain CCSE and the Swiss French cantons. This copies the Wei Zhang and Spurry portfolio model (one app per country), which those publishers have run for 5–10 years (Wei Zhang: UK 20,858, Australia 12,122, Canada 10,720, US 17,892, Germany 2,206 ratings).
- Monetisation (inference): competitors are almost all free with IAP, and users complain about "everything paid" and about ads. A short free tier, then a one-time "until you pass" unlock (€9.99–€14.99) or a 1–3 month pass, fits a one-time exam better than a yearly subscription. That differs from the developer's default yearly pricing rule.
- Seasonality: demand follows legal deadlines. The UK earned-settlement changes and the planned UK test review, the US test change and Sweden's 2026–2027 rollout each create a spike of new searches. Fast content updates after a rule change are a repeatable edge for an on-device app with a bundled question bank.

### Gaps
- No revenue data (estimate or self-reported) for any citizenship test app; the ranking relies on rating counts and test volumes.
- Legal reuse status of the German catalogue, the French lists (data.gouv licence), the Spanish CCSE manual and Swiss cantonal material must be confirmed before building.
- IAP prices of the leaders were not captured.
- Belgium (Dutch-language integration exams, French-speaking "parcours d'intégration"), Japan, UAE and Saudi citizenship-type tests: no relevant App Store results and no official test identified in this session. UAE and Saudi do not run comparable mass naturalisation tests (background knowledge, not verified).
