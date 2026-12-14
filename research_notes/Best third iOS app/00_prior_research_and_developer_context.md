# Background: earlier research and the developer (recovered 2026-12-14)

Source: the owner's earlier Claude session "App niche research for iOS side hustle" (2026-12-09). The full earlier report and its notes are on the owner's Windows PC and could not be read; this is the chat summary of it, quoted from the transcript.

## The first two apps (done)
1. **Centjot** (repo `ducat-ios`): offline personal finance / expense tracker, native SwiftUI, StoreKit 2. Version 1.0.4 in Apple review mid-December 2026. Earlier research said its prices ($1.99 / $9.99 / $24.99 lifetime) were about a quarter of the market median.
2. **Falah: Peace in Every Prayer** (formerly "Takbira: Prayer Lock"): Muslim prayer-time app blocker using Screen Time / Family Controls, plus Quran and dhikr sessions, Fajr alarm (AlarmKit), mascot "Nour". Arabic, French, English. Paid only (monthly, yearly, lifetime), no free trial. Submitted to Apple 2026-12-14. Ramadan 2027 starts about 8 February 2027.
- NEXUS (a gamified "dopamine OS" blocker) was abandoned. The owner also works on Stampylo (loyalty cards, App Clip / Wallet) and Coifflo (barber/salon booking) — business tools, possibly for clients.

## Earlier ranked niches (2026-12-09)
| Rank | Niche | Evidence of money (monthly) | How users arrive | First-year estimate |
|---|---|---|---|---|
| 1 | Faith-routine app blocker (built → Falah) | Prayer Lock self-reported $10K–$21K late 2025 (later found to be a Christian app; ~65 Muslim prayer-lock apps exist, FivePrayer leads) | short videos, Ramadan | $0–$2K |
| 2 | Tip, shift and mileage income tracker (could reuse Centjot code) | tip tracker ~ $10K on <5K downloads; mileage apps $30K–$90K | US search, tax season Jan–Apr | $100–$1.5K |
| 3 | Invoice and estimate maker | $30K–$100K mid-size apps | search "no subscription" | $100–$2K |
| 4 | Debt payoff planner | leader ~ $30K on 8K downloads | search, January | $50–$1K |
| 5 | Baby feeding and sleep log | $20K–$60K under a $400K+ leader | search, word of mouth | $50–$1K |
| 6 | Receipt and warranty keeper | $9K–$40K (2024 data) | search, tax season | $50–$1K |

Market facts cited then: median app ≈ $72/month one year after launch (RevenueCat 2026, 115K apps); 17% of new subscription apps reach $1K/month in 2 years, <5% reach $10K; ~560K new apps in H1 2026 while downloads grew 2%; US install cost median $4.06 vs $0.34 revenue/install (paid ads do not pay back).

Avoid list then: Apple-named saturated categories (June 2026: simple timers, wallpapers, flashlights, sound effects, dating, fortune telling); categories absorbed by iOS 27 (AI chat/writing, photo calorie counting, bill splitting, AI photo erasers, pass wallets); giant/free-owned (bank-linked budgeting, plant care, fasting, sobriety, general prayer-times and Quran apps, shared expenses); too small (subscription tracker, bill reminder, home inventory, car log, countdown widgets); look-alike apps with weekly plans (guideline 4.3(b)).

Pricing rules then: yearly $29.99–$39.99 with 7-day trial as lead, monthly $4.99–$9.99, lifetime 2–3× yearly, no weekly plans.

## The developer
- Solo developer in Morocco; native Arabic, Darija and French, good English. US LLC Mediaverolabs, but Apple account is individual (unconfirmed risk: foreign-owned LLC offered only W-9 in App Store Connect).
- Windows PC, no own Mac; builds on brother's Mac (self-hosted GitHub runner). Native Swift/SwiftUI, iOS 27 era.
- Money: Apple in-app purchase only, no ads. Promise style: no account, no server, nothing leaves the phone, no analytics SDK.
- Distribution: organic — App Store search (ASO), localized listings (Arabic, French, English), possibly short videos. No paid ads budget.
- Workflow: design first (Mobbin), Claude Code does most coding; can ship an app in a few weeks.
- Markets: France, Belgium, Morocco, Gulf, Europe, USA.
