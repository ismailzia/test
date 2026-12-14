# Indie Feasibility: Building and Shipping Casual Game Types on iOS (2025-2026)

Research scope note: this pass used 15 tool calls. liftoff.ai could not be fetched because the host is blocked in this session's network settings, so Liftoff figures come from search snippets and secondary write-ups. Sensor Tower's own 2025 report was not accessible; its figures come from secondary summaries (Naavik, gamedevreports). Many per-genre build-effort estimates below have no published source and are marked as **inferences** (the researcher's engineering judgment), not cited facts.

## Q1. Recommended tech stack for a solo dev targeting iOS (SwiftUI + SpriteKit vs Unity vs Godot vs Flutter/RN; Apple-specific features)

### Takeaway
For an iOS-first 2D casual puzzle, SwiftUI + SpriteKit is the lowest-friction choice and gives easy access to Apple features (Game Center, widgets, Watch). Godot is the usual pick for free cross-platform output with no licensing risk. Unity has the biggest ecosystem but carries licensing distrust left over from the 2023 runtime-fee episode. The sources searched say almost nothing about Flutter or React Native for games.

### Cited Findings
- SpriteKit remains fully supported for iOS-only 2D games and is recommended for casual 2D iOS projects. Its main limitation is that it runs only on Apple platforms. — [AppRadar: mobile game engines (updated Apr 2026)](https://appradar.com/blog/mobile-game-engines-development-platforms); [C# Corner: SpriteKit vs SceneKit vs Metal vs Unity](https://c-sharpcorner.com/article/spritekit-vs-scenekit-vs-metal-vs-unity-which-one-should-you-use-for-your-swif)
- Unity and Godot projects export to iOS, Android, desktop, HTML5 and consoles from a single codebase. — [DEV Community: Unity vs Godot vs Unreal for indie developers 2026](https://dev.to/oceanviewgames/unity-vs-godot-vs-unreal-for-indie-developers-2026-which-engine-wins-lal)
- Unity is free under about $200K revenue, per one vendor-run guide. The 2023 runtime-fee controversy "damaged trust significantly." — [itch.io: Game engine showdown 2025](https://itch.io/blog/1067028/game-engine-showdown-2025-unity-vs-godot-vs-unreal-which-should-you-choose); [tech-insider: Godot vs Unity 2026](https://tech-insider.org/godot-vs-unity-2026/)
- Godot is MIT-licensed with no revenue cap. One guide calls it "a completely rational first choice for a solo developer building a 2D mobile game." Its 3D performance trails Unity and Unreal at the top end. — [DEV Community 2026](https://dev.to/oceanviewgames/unity-vs-godot-vs-unreal-for-indie-developers-2026-which-engine-wins-lal); [tech-insider](https://tech-insider.org/godot-vs-unity-2026/)
- A recent postmortem of GravityShot, a physics puzzle by a part-time developer, documents shipping a mobile game to iOS with Godot. — [GravityShot postmortem](https://gamedo-live.pages.dev/news/gravityshot-postmortem-shipping-mobile-game-godot)
- A Swift Forums thread shows a SpriteKit developer trying Unity for prototypes, which suggests some friction or limits with SpriteKit for larger projects. — [Swift Forums](https://forums.swift.org/t/anyone-here-transitioned-from-swift-native-ios-game-development-to-unity/80716)
- A solo developer on DEV Community describes building two iOS games in three months. — [DEV Community: How I built two iOS games in 3 months](https://dev.to/risola_me_a79eac9d2622b19/how-i-built-two-ios-games-in-3-months-as-a-solo-developer-574f)
- In LocalThunk's 2024 Balatro port to mobile, the solo developer built the mobile versions in-house. Balatro is made in LÖVE/Lua, a lightweight framework, which shows that non-mainstream stacks can ship hit iOS ports. — [Balatro mobile coverage (PocketGamer.biz tag)](https://www.pocketgamer.biz/tags/balatro/)

### Inferences
- Many casual puzzle types (Sudoku, nonogram, word, solitaire, daily puzzles, block puzzles) are mostly grid and UI logic. SwiftUI alone, with Canvas or animations, is likely enough, and SpriteKit is needed only for particle effects or physics (screw-sort physics, merge). This keeps the whole app in one language and gives native access to WidgetKit, Game Center (GameKit leaderboards and achievements), App Intents, watchOS and Live Activities. Cross-platform engines need plugins or native bridges for these.
- Apple-specific features as differentiators: a WidgetKit "daily puzzle" widget, an Apple Watch companion for quick Sudoku or word play, Game Center leaderboards and friend challenges, iCloud sync, and App Clips for instant trial from a shared link (useful for Wordle-style sharing). The App Clip 15 MB size limit makes them practical mainly for native Swift builds. These points come from general platform knowledge and were not verified against 2025-2026 sources in this pass.
- If Android reach matters (many casual installs come from Android, and CPI there is much lower; see Q3), Godot is the best free cross-platform option. Unity is the best choice if you rely on asset-store kits and ad-mediation SDKs, which is relevant for ad-monetized hyper-casual or hybrid-casual games.
- Flutter or React Native (for example with the Flame engine) is viable for simple grid or word games, but this pass found no evidence that it is a common path for game hits.

### Gaps
- No 2025-2026 source quantifying solo-dev time savings by engine.
- No sources on Flutter/Flame or React Native game success on iOS.
- No sources verifying Apple Arcade acceptance criteria or pitch process for small indies.
- No data on how often App Clips or widgets drive installs for games.

## Q2. Per game type: mechanics complexity, procedural generation, art needs, time to MVP

### Takeaway
No published source rates these genres on solo build effort, so this section is mostly informed inference. Logic and daily puzzles (Sudoku, nonogram, word, Wordle-style) and block puzzles are the cheapest to build and can be generated algorithmically. Sort puzzles are simple to code but need hundreds of tuned levels and "juice" (feel and polish) to compete. Merge, idle and hybrid-casual games carry heavy economy and LiveOps burdens.

### Cited Findings
- 2025 puzzle subgenre economics (Naavik, from Sensor Tower data): sort games had about 1B downloads in 2025, second only to Match Pair at about 1.1B. Sort was the fifth-largest puzzle subgenre by revenue (about $280M) and grew about 176% year over year. The top title, Magic Sort (Grand Games), earned about $50M, roughly 18% of the subgenre. — [Naavik: How niche subgenres are reshaping the mobile puzzle market](https://naavik.co/digest/how-niche-subgenres-are-reshaping-the-mobile-puzzle-market/)
- Merge-2 titles drove about 60% of puzzle's year-over-year revenue increase in 2025. The other 40% came from niche subgenres such as Sort, Screw and Block. — [Naavik](https://naavik.co/digest/how-niche-subgenres-are-reshaping-the-mobile-puzzle-market/)
- AppMagic data reports the Sort Puzzle genre grew 116%. This differs from Naavik's 176%, likely because of methodology. — [gamedevreports: AppMagic Mobile Market Landscape 2026](https://gamedevreports.substack.com/p/appmagic-mobile-market-landscape)
- Mobile puzzle overall in 2025: over 9.7B downloads and about $10B in IAP revenue (+14% YoY) in one analysis. Another roundup puts puzzle at about $14.4B in revenue, a scope difference. Sensor Tower-based reporting says puzzle downloads have been declining since 2023 while revenue grows. — [gamedevreports: Sensor Tower State of Gaming 2026](https://gamedevreports.substack.com/p/sensor-tower-state-of-gaming-2026?open=false); [gamedevreports: AppMagic](https://gamedevreports.substack.com/p/appmagic-mobile-market-landscape)
- Screw-sort listings on the App Store are a crowd of near-identical free-with-IAP 2025 titles. They market ASMR sounds, offline play, and increasingly 3D models (for example "Screwdoku 3D," "3D Screw Out: Bolt Sort Master"). — [Screw Out: Nuts and Bolts Sort](https://apps.apple.com/us/app/id6739415389); [Screwdoku 3D](https://apps.apple.com/us/app/screwdoku-3d-screw-sort/id6747906436?uo=4); [3D Screw Out](https://apps.apple.com/app/id6759823464)
- Frantic Architect, an indie puzzle game on iOS, got 350K+ downloads in two weeks but earned only about $5.5K from IAP and about $24K gross in total. The developer concluded that simple puzzle mechanics limit IAP income and quit indie development. — [TheLinuxCode repost: 365K downloads in 2 weeks](https://thelinuxcode.com/how-my-mobile-game-got-365k-app-store-downloads-in-2-weeks-and-why-i-quit-indie-game-dev/) (date unclear, likely an older story)

### Inferences (researcher estimates, not sourced)
| Game type | Core mechanics complexity | Procedural levels? | Art needs | Est. solo MVP |
|---|---|---|---|---|
| Sudoku / nonogram / logic (KenKen, Star Battle, etc.) | Low. Grid UI, input, notes, undo, validation | Yes. Well-known generators and solvers; uniqueness checks needed for nonograms | Minimal: typography and a theme | 2-6 weeks |
| Daily puzzle (Wordle/Connections-style) | Low. The hard part is the original puzzle *design* | Partly. Word or logic dailies can be generated; Connections-style needs human curation | Minimal | 2-6 weeks, plus ongoing curation |
| Word games (Wordscapes/crossword/anagram) | Low-medium. Dictionary, crossword layout generator | Yes, from word lists; quality filtering needed | Low-medium (backgrounds) | 4-8 weeks |
| Block puzzle (Block Blast/1010-like) | Low. Grid placement, line clears, piece RNG | Endless mode needs no levels; a "fair" piece generator matters | Low, but polish and juice are crucial | 2-6 weeks |
| Solitaire (Klondike, FreeCell, Spider) | Medium. Drag-drop, rules, animation, solvable-deal generation | Yes (solver to guarantee winnable deals) | Card art (assets are common) | 4-8 weeks |
| Sort (water/ball/nuts & bolts/screw) | Low to code. Screw/3D variants need physics or 3D | Yes, but difficulty tuning and hundreds of handcrafted-feel levels matter | Medium (3D or ASMR expected in 2025) | 3-8 weeks; 2D water/ball is easier |
| Tile match / mahjong / triple-match | Medium. Layered tile stacking and solvability | Layouts semi-procedural; difficulty curves need tuning | Medium-high (many tile icons, themes) | 6-10 weeks |
| Merge (Merge-2 with meta) | High. Item chains, energy economy, orders, meta (decorate/story) | No. Content-heavy (hundreds of items) | High | 4-9+ months |
| Idle / incremental | Medium. Number scaling, offline progress, balance spreadsheets | Not level-based; balancing is the work | Low-medium | 6-12 weeks |
| Hyper-casual arcade | Low per prototype | N/A | Low | 1-3 weeks per prototype, but needs paid UA testing to succeed |
| Roguelite/deckbuilder (Balatro/Vampire Survivors-like) | Medium-high (synergies, balance) | Run-based | Medium | 6-18 months; out of "easy" scope |

- The pattern: the easiest builds are logic grids, block puzzles, 2D sort and Wordle-likes, all algorithmically generatable with minimal art. Merge has the strongest revenue growth but is the least solo-friendly.

### Gaps
- No published solo-dev MVP timelines per genre (2025-2026) were found; the table above is estimation only.
- No source quantified how many levels a sort or tile game needs at launch to retain players.

## Q3. Competition and user acquisition: CPI, saturation, ASO, TikTok

### Takeaway
iOS casual and puzzle CPI is meaningfully higher than Android: about $1.41 average for casual on iOS globally (Feb 2024-Feb 2025), and much higher in the US (puzzle iOS US figures of several dollars, up to about $9 in one dataset). Ad-monetized puzzle rarely recoups paid UA for a solo developer. The top of the market is dominated by giants: Block Blast alone had about 356-368M downloads in 2025. Organic and viral channels (sharing, TikTok, press, featuring) are the realistic solo path.

### Cited Findings
- Liftoff/Singular 2025 Casual Gaming Apps Report (Feb 2024-Feb 2025): average casual-game CPI was $1.41 on iOS versus $0.14 on Android. — [Liftoff 2025 Casual Gaming Apps Report highlights](https://liftoff.ai/?p=35032) (via search snippet; page not fetchable); [European Gaming coverage](https://europeangaming.eu/portal/latest-news/2025/04/29/181499/28-of-casual-game-installs-from-non-gaming-publishers-come-from-utility-apps-liftoffs-casual-gaming-apps-report-reveals/)
- Liftoff's 2025 casual report also says that 28% of casual game installs from non-gaming publishers come from utility apps. — [European Gaming](https://europeangaming.eu/portal/latest-news/2025/04/29/181499/28-of-casual-game-installs-from-non-gaming-publishers-come-from-utility-apps-liftoffs-casual-gaming-apps-report-reveals/)
- Singular Q4 2025: puzzle, hyper-casual and casual are low-engagement, ad-monetized genres that are cheaper to acquire. Android CPIs run roughly 3-4x below iOS. — [Singular Quarterly Report Q4 2025](https://www.singular.net/quarterly-report-2025-q4/)
- AppsFlyer gaming benchmarks list iOS puzzle CPI at about $9.48 in the US and $4.23 in Germany. The page is labeled Q3 2026, but its date labeling looks inconsistent; treat with caution. — [AppsFlyer gaming benchmarks](https://www.appsflyer.com/?p=549948)
- Other figures in circulation are older or of uncertain date: puzzle iOS average about $3.00 and iOS $3 vs Android $2 (2024). — [Mapendo: Mobile Games CPI 2025](https://mapendo.co/blog/mobile-games-cpi-2025)
- Block Blast (Hungry Studio) was the #1 mobile game by downloads in 2025: 356.2M installs per PocketGamer.biz, or about 368M per MobileGamer.biz using AppMagic, up from 222M in 2024. Most downloads came from Indonesia, then the US, Vietnam, Brazil and India. — [PocketGamer.biz: most downloaded mobile games of 2025](https://www.pocketgamer.biz/the-most-downloaded-mobile-games-of-2025); [MobileGamer.biz: 2025 top downloads](https://mobilegamer.biz/the-top-mobile-game-downloads-of-2025/)
- Hungry Studio claims 70M DAU and 300M MAU, and #1 worldwide downloads in January-March 2026 per Sensor Tower. This is company press material. — [BusinessWire press release, Mar 2026](https://secure.businesswire.com/news/home/20260312302688/en/Hungry-Studios-Block-Blast-Reinforces-Its-Position-Among-the-Free-Mobile-Games-Players-Turn-to-Most)
- Puzzle games dominated downloads in every country in Sensor Tower's State of Mobile Gaming 2025. — [gamedevreports summary](https://gamedevreports.substack.com/p/sensor-tower-the-state-of-the-mobile)
- TikTok as an indie channel: Storyteller's solo developer said "TikTok, spontaneously" drove a late sales surge a year after launch (2024; Steam/Switch, not iOS-specific). — [GamesRadar](https://www.gamesradar.com/games/puzzle/indie-dev-thought-their-puzzle-game-would-just-die-out-but-a-weird-sales-curve-and-tiktok-virality-led-to-great-success-a-year-after-launch/)
- A solo creator scaled a daily riddle game (The Sphinx Riddle) to 1,000 users with zero ad spend using TikTok carousel posts (Aug 2025). This is modest scale. — [PocketGamer.biz](https://www.pocketgamer.biz/how-a-solo-creator-scaled-a-daily-game-to-1000-users-without-writing-a-single-line-of-code/)
- Saturation in sort: dozens of near-identical "Screw Sort / Screw Out / Nuts & Bolts" titles launched on iOS in 2025. — [Screw Sort: Nuts Bolts Puzzle](https://apps.apple.com/app/id6670535436); [Screw Sort 3D](https://apps.apple.com/us/app/-/id6751273310); [Unscrew Frenzy 3D](https://apps.apple.com/us/app/-/id6749300334)
- Sudoku.com shows the scale of incumbents: 4.8 stars from 1.8M ratings on the App Store. — [Sudoku.com App Store listing](https://apps.apple.com/app/1193508329)

### Inferences
- With US iOS puzzle CPI of several dollars and ad-based ARPU in casual puzzle typically well under that, paid UA is not a viable launch strategy for a solo developer. Organic channels are: ASO long-tail keywords, Apple editorial featuring (more likely for polished, native, ad-light, accessible apps), share mechanics (Wordle grid), and short-video content.
- Saturation by niche, from high to low: block puzzle, sort/screw, solitaire, Sudoku and generic word games are all extremely saturated with ad-heavy incumbents. Daily-puzzle / NYT-style formats and niche logic puzzles (nonogram variants, newer logic types) are less saturated in app form, but NYT Games and Puzzmo are strong anchors.
- ASO note: generic head terms ("sudoku," "solitaire," "block puzzle") are owned by incumbents with millions of ratings. Solo developers should target long-tail modifiers ("ad-free sudoku," "large print," "daily logic puzzle," "Apple Watch sudoku").

### Gaps
- No 2025-2026 source on ad ARPDAU or LTV for solo puzzle apps to compare against CPI.
- No ASO keyword-difficulty data per genre was found.
- No genre-specific iOS CPI (sort vs word vs solitaire) for 2025 from a reliable primary source; Liftoff and Statista genre breakdowns were inaccessible.

## Q4. Underserved niches and differentiation angles with large audiences

### Takeaway
The clearest large, habit-forming audience is the daily-puzzle ritual: NYT Games logged about 11.2B puzzle solves in 2025, 4.2B of them Wordle. Proven indie angles are "reimagined classic" (Good Sudoku), a premium or ad-free one-time unlock, and daily or limited play. Demographic data suggests puzzle audiences skew adult and slightly female (US sudoku interest: about 54% female, average age about 35). Evidence for Watch, widget and offline angles is anecdotal (store listings).

### Cited Findings
- NYT Games: over 11.2B puzzles solved in 2025, including 4.2B Wordle and 1.6B Connections. The Mini, Connections and Strands each passed 1B. — [Creative Review: How NYT Games mastered thoughtful play](https://www.creativereview.co.uk/new-york-times-games-wordle-crossplay-design-jonathan-knight/); [Engadget: NYT Games year-in-review](https://www.engadget.com/gaming/nyt-games-has-a-year-in-review-thing-now-too-203000878.html)
- NYT treats Games as a core subscription pillar. Its design favors short sessions that bring players back the next day. NYT launched its first two-player game (Crossplay) in January 2026. — [Ivey HBA: The daily puzzle phenomenon](https://www.ivey.uwo.ca/hba/blog/2025/03/the-daily-puzzle-phenomenon-how-nyt-turned-games-into-a-subscription-goldmine/); [WTOP/AP Jan 2026](https://wtop.com/consumer-news/2026/01/this-just-in-from-the-new-york-times-its-first-2-player-game-and-an-evolving-business-model/)
- NYT launched Pips in 2025, a domino-based logic game, which Fast Company framed as "the next Wordle." This shows ongoing appetite for new daily logic formats. — [Fast Company](https://www.fastcompany.com/91386818/pips-new-game-nyt-the-next-wordle)
- Good Sudoku (Zach Gage and Jack Schlesinger, 2020) reimagined Sudoku with a free Daily Puzzle and a one-time $3.99 unlock. An Apple Arcade "+" version also exists. — [iMore](https://www.imore.com/zach-gage-releases-good-sudoku-reimagined-and-fun-take-classic); [9to5Mac](https://9to5mac.com/2020/07/23/good-sudoku-ios-app-launches-to-save-sudoku/) (older, 2020)
- Zach Gage's Puzzmo model: free daily puzzles, with extra puzzles, leaderboards, groups and archives behind a subscription. Gage's stated goal is a puzzle site run as "a very successful and very profitable business forever." — [Game Developer: Puzzmo co-creator Zach Gage](https://www.gamedeveloper.com/design/puzzmo-co-creator-zach-gage-on-building-newspaper-games-that-can-last-forever); [hey.gg interview](https://hey.gg/blog/zachgage)
- Demographics proxy: the US "sudoku" audience is about 53.6% female with an average age of 35.5 (third-party estimate from search behavior, not app data). — [Rascasse](https://rascasse.com/explore/us/sudoku-15582)
- Sort and screw listings market "relaxing," "ASMR" and "offline play" as features, which suggests cozy and offline are table stakes rather than differentiators in sort. — [Screw Out: Nuts and Bolts Sort](https://apps.apple.com/us/app/id6739415389)

### Inferences
- The best "easy to build, big audience" angle in the evidence is a **daily-ritual logic or word puzzle with a shareable result**, delivered as a native iOS app with a home-screen widget, Watch play, and Game Center or friend leaderboards. The build is cheap (grid logic plus generator), the audience habit is proven at NYT scale, and native widget or Watch integration helps differentiate against 4.3 and attract Apple editorial attention.
- A second strong angle is **ad-free premium versions of saturated classics** (Sudoku, solitaire, nonogram, block puzzle) aimed at adults and older players. Incumbents are ad-heavy, and one-time-unlock or subscription positioning ("no ads, large text, accessibility, offline") can rank on long-tail ASO. The risk is that 4.3(b) reviewers may still flag "yet another Sudoku" without a visible twist (see Q6).
- Brain-training for older adults: likely large (puzzle audiences skew 35+), but this pass found no 2025-2026 data source quantifying it.

### Gaps
- No hard data on Apple Watch or widget game usage or revenue.
- No 2025-2026 data on older-adult (55+) mobile puzzle market size.
- No data on ad-free premium puzzle app revenue for small developers (Good Sudoku revenue undisclosed).

## Q5. Solo-dev and indie hits on iOS and what made them succeed

### Takeaway
The recent solo "hits" relevant to iOS are mostly *not* clones of chart-toppers. They fall into three patterns: a novel daily web game with built-in social sharing (Wordle), a deep, original design ported to mobile at a premium price (Balatro), or a thoughtful reimagining of a classic (Good Sudoku). Block Blast-style mega-hits come from funded studios with massive UA, not solo developers.

### Cited Findings
- Wordle: built by Josh Wardle (solo software engineer) for his partner during lockdown, inspired by NYT Spelling Bee and the crossword. Released free on the web in October 2021, it was bought by The New York Times on 31 Jan 2022 for "low seven figures." Wardle said the clones on app stores were part of why he sold. — [TIME interview](https://time.com/6143715/wordle-sale-josh-wardle-interview); [PC Gamer: GDC 2022 talk](https://www.pcgamer.com/wordle-creator-says-selling-to-the-new-york-times-was-a-way-to-walk-away); [Wikipedia: Wordle](https://en.wikipedia.org/wiki/Wordle) (2021-22, older but foundational)
- Wordle's key growth mechanic was its shareable emoji results grid. This is widely documented but was not confirmed by a source fetched in this pass. — [Wikipedia: Wordle](https://en.wikipedia.org/wiki/Wordle)
- Balatro (solo developer LocalThunk, published by Playstack) launched on iOS and Android on 26 Sep 2024 at $9.99, and also on Apple Arcade (a "+" version). It took #1 on the paid charts, displacing Minecraft, and earned about $500K-550K in its first 5 days and nearly $4.4M on mobile in about 2 months. — [MobileGamer.biz](https://mobilegamer.biz/balatro-mobile-hits-500k-in-five-days-tops-paid-game-charts/); [PC Gamer](https://www.pcgamer.com/games/card-games/balatros-mobile-release-has-managed-the-almost-impossible-task-of-knocking-minecraft-from-its-long-maintained-top-spot-on-the-charts); [GamingBolt / PocketGamer.biz $4.4M](https://gamingbolt.com/balatro-has-reportedly-earned-4-4-million-on-mobile-devices/amp)
- Balatro had sold more than 5M copies across all platforms by 2025; PocketGamer.biz could not break out mobile. A later PocketGamer.biz headline references over 3.5M on its tag page. Figures differ by date. — [Pocket Gamer: five million sales](https://www.pocketgamer.com/balatro/five-million-sales); [PocketGamer.biz tag](https://www.pocketgamer.biz/tags/balatro/)
- Redwood, a solo-dev iOS game (genre not confirmed in this pass), sold over 50,000 copies on the App Store in its first month and reportedly earned about $500K within two years of release (Aug 2025 report). — [UNILAD Tech](https://www.uniladtech.com/gaming/money-earned-developer-game-50000-copies-app-store-874513-20250805)
- Counter-example, Frantic Architect: 350K+ iOS downloads in two weeks (likely from featuring or virality) still yielded only about $24K gross. Simple mechanics plus F2P IAP equals low monetization. — [TheLinuxCode](https://thelinuxcode.com/how-my-mobile-game-got-365k-app-store-downloads-in-2-weeks-and-why-i-quit-indie-game-dev/)
- Block Blast is a studio product (Hungry Studio) with heavy reach, including 73M+ downloads from Indonesia in 2025. It is not a solo story. — [MobileGamer.biz](https://mobilegamer.biz/the-top-mobile-game-downloads-of-2025/)
- Ball x Pit (Devolver, 2025) passed $9.8M on Steam. It shows the "Vampire Survivors-like/arcade roguelite" genre still produces hits, but on Steam first, not iOS. — [AppMagic blog](https://appmagic.rocks/blog/BallxPit-10M-Steam)

### Inferences
- Success drivers: (1) a novel twist or "reimagining" rather than a straight clone; (2) built-in virality (share cards, daily sync so everyone plays the same puzzle); (3) premium or no-ads positioning, which Apple editorial and Arcade favor; (4) PC-first proof of a deep game before a mobile port (Balatro, Vampire Survivors).
- Download volume without a monetization plan (Frantic Architect) is a trap. Design the monetization (one-time unlock, subscription for archives or extra modes, or rewarded ads) up front.

### Gaps
- Vampire Survivors mobile figures (the 2022 free mobile launch) were not retrieved in this pass.
- No verified 2025-2026 example of a solo-built Block Blast-like or sort game reaching top charts on iOS.

## Q6. Apple App Review pitfalls for clone-like games (4.1 Copycats, 4.3 Spam) and how to differentiate

### Takeaway
Guideline 4.3(b) explicitly targets apps "indistinguishable from what's already widely available," and many solo developers in 2025-2026 report repeated 4.3(a)/(b) "Spam" rejections for original-code games in saturated categories. Apple forum replies specifically say a plain solitaire game will likely be flagged. Saturated genres (solitaire, Sudoku, block, sort, screw) carry real rejection risk unless the twist is visible in the first screens and in the metadata.

### Cited Findings
- Guideline 4.1(a) (Copycats), verbatim: "Don't simply copy the latest popular app on the App Store, or make some minor changes to another app's name or UI and pass it off as your own." 4.1(c) bars using another developer's icon, brand or product name. — [Apple App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- Guideline 4.3(a): "Don't create multiple Bundle IDs of the same app." 4.3(b): "Don't submit apps that are indistinguishable from what's already widely available. Opportunistically creating variants of existing app categories or popular apps degrades App Store discovery..." Saturated categories named include dating, flashlight, sound effects, wallpaper, simple timers and fortune telling, which require "a meaningfully different or improved experience." Games are not named explicitly. — [Apple App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- Developers report rejection messages saying an app "shares a similar binary, metadata, and/or concept" with other apps, even with fully original code and assets. A forum reply notes that a solitaire-style game is likely to be marked as spam "unless it has something new and innovative about it." — [Apple Developer Forums thread 774870](https://developer.apple.com/forums/thread/774870); [thread 773504](https://developer.apple.com/forums/thread/773504)
- Repeated rejections: one developer got five 4.3(a) rejections despite refactoring, changing dependencies and obfuscation. Another said the rejection reason shifted to concept and visual similarity "in a saturated category." — [thread 843096](https://developer.apple.com/forums/thread/843096?answerId=902721022); [thread 842971](https://developer.apple.com/forums/thread/842971)
- Word strategy game and indie puzzle app cases: repeated 4.3(a) rejections for a word game, and an indie puzzle app treated as a "repackaged app from a banned account." — [thread 850422](https://developer.apple.com/forums/thread/850422); [thread 805678](https://developer.apple.com/forums/thread/805678); [thread 851960 (several original games)](https://developer.apple.com/forums/thread/851960)
- Remedies developers report: requesting an App Review phone call, or filing an App Review Board appeal. Some were eventually approved; others got no response. — [thread 842971](https://developer.apple.com/forums/thread/842971?answerId=902713022)
- A 4.3(a) rejection can be triggered by using common templates or engine kits (binary similarity). This is the developer-reported "similar binary" wording. — [thread 773355](https://developer.apple.com/forums/thread/773355)

### Inferences
- Avoid reskinned templates or source-code kits from marketplaces. Binary similarity to other submissions is a common 4.3(a) trigger, so writing your own code (native Swift is fine) lowers this risk.
- Make the differentiation obvious to a reviewer within 30 seconds and in the screenshots and description: a new rule twist (as Good Sudoku did with reimagined techniques), a distinctive art style, a daily-puzzle structure with a shared seed, and native features (widget, Watch, Game Center challenges). Avoid naming or iconography that echoes Block Blast, Wordle, Magic Sort and similar.
- Use the App Review notes field to explain the unique mechanics proactively. If rejected, request a call or appeal, citing specific novel features.
- Risk ranking (inference): highest for solitaire, Sudoku, block puzzle, screw/sort and 2048 clones; moderate for word games; lowest for original logic puzzle types or daily formats with a new mechanic.

### Gaps
- Apple publishes no statistics on 4.3 rejection rates by genre. Evidence is anecdotal forum threads, which are self-selected toward failures.
- The guidelines page's last approximately 14K characters were not read (truncated). No game-specific saturation list was found in the portion read.
