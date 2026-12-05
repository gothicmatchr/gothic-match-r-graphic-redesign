# Very-low-budget paid UA and unit economics for a free-to-try premium mobile game (Gothic Match R)

Research note (5 Dec 2026). Method caveat: support.google.com, appsflyer.com, gamedevreports.substack.com and famousaspect.com could not be fetched from this session's network (DNS blocked), so their figures below come from search-result extracts of those pages, not full-page reads. Treat exact numbers as "as reported in the extract" and re-check the primary page before quoting publicly.

## Q1. Google App Campaigns: minimum budgets, learning phase, CPI, tROAS vs installs, do tiny budgets work?

### Takeaway
Google's own rules (daily budget >= 50x target CPI for install campaigns, ~100 conversions before judging) mean a $500-2,000 total budget buys only days of a properly-funded US campaign, and never enough purchase events for a tROAS/in-app-action campaign. A tiny budget can only buy a small, noisy install test, best aimed at cheap regions.

### Cited Findings
- Install-volume App campaigns: Google recommends a daily budget of at least 50x target CPI (e.g. £100/day for a £2 target). — [Google Ads Help, Best practices for App campaigns](https://support.google.com/google-ads/answer/14104492?hl=en); [Google Ads Help, bidding in App campaigns](https://support.google.com/google-ads/answer/7100895)
- In-app-action (tCPA) campaigns: budget at least 10x target CPA; App campaigns for engagement: at least 15x target CPA. — [Google Ads Help, Best practices](https://support.google.com/google-ads/answer/14104492?hl=en); [Google Ads Help, bidding for engagement](https://support.google.com/google-ads/answer/9234105)
- Google advises waiting for at least 100 conversions before evaluating cost per conversion, and not changing budget or target by more than 20% at a time. — [Google Ads Help, Evaluate performance](https://support.google.com/google-ads/answer/7130502?hl=en)
- Google's install checklist suggests giving a campaign ~10 days to settle. — [Google App campaign for installs checklist (PDF)](https://services.google.com/fh/files/misc/app_campaign_for_installs_checklist.pdf)
- A Google-referencing guide puts it bluntly: at a $10 CPI target, set budget to at least $500 (per day, under the 50x rule). — [playio blog, Google App campaigns for mobile games](https://blog.playio.co/google-app-campaigns-mobile-games)
- CPI, Android, US (2025-2026 data, figures as extracted from search): AppsFlyer benchmark table (labelled Q3 2026) gives Android US puzzle CPI $4.81, Android US RPG $8.95; Android puzzle Germany $3.10, India $0.10. — [AppsFlyer gaming benchmarks Q3 2026](https://www.appsflyer.com/?p=549948)
- Adjust (2025 data, via GameDevReports summary): US game installs most expensive at $5.09 Android / $8.06 iOS; highest Android genre CPIs Casino $13.62, RPG $6.09, Party $5.27; overall global games average $0.56 (+30% YoY). — [GameDevReports: Adjust Gaming App Insights Report 2026](https://gamedevreports.substack.com/p/adjust-gaming-app-insights-report); [Adjust report PDF](https://a.storyblok.com/f/47007/x/20551740ee/gaming-app-insights-report-2026.pdf)
- Liftoff/Singular 2025 Casual Gaming Apps Report (Feb 2024-Feb 2025): casual games averaged $1.41 CPI on iOS and $0.14 on Android (global blend, heavy Tier 3 weighting); iOS mobile game CPIs ~907% higher than Android; RPGs had the highest Android CPI at $4.29. — [Liftoff 2025 Casual Gaming Apps Report highlights](https://liftoff.ai/?p=35032); [European Gaming summary](https://europeangaming.eu/portal/latest-news/2025/04/29/181499/28-of-casual-game-installs-from-non-gaming-publishers-come-from-utility-apps-liftoffs-casual-gaming-apps-report-reveals/); [Statista chart](https://www.statista.com/statistics/1241651/global-cpi-casual-gaming-apps-genre-platform)
- Singular Q2 2025 (all genres): highest Android CPIs US $3.25, China $2.30, Japan $2.05. — [GameDevReports: Singular Q2'25](https://gamedevreports.substack.com/p/singular-trends-in-mobile-game-marketing)
- Business of Apps (undated, via Click Vision, global not US): Puzzle $0.69 Android / $2.32 iOS; RPG $3.04 Android / $7.70 iOS. — [Click Vision mobile game marketing statistics](https://click-vision.com/mobile-game-marketing-statistics)

### Inferences
- Sources disagree by methodology, but a defensible range for US Android installs of a puzzle/RPG hybrid is roughly $3-9; Tier 1 Europe ~$2-4; Tier 3 (India etc.) cents. Global "averages" like $0.14 are dominated by cheap Tier 3 hypercasual traffic and are not what a US/UK campaign will pay.
- Under the 50x rule a $3 US CPI target implies ~$150/day; a $1,000 budget lasts ~7 days and yields ~300 installs, below the volume where Google's optimiser stabilises (100 conversions is fine for installs, but nowhere near enough unlock purchases for tCPA/tROAS).
- tROAS / purchase-optimised campaigns are out of reach: at 2-5% unlock conversion, 100 purchase conversions needs 2,000-5,000 installs, i.e. $6k-25k in the US.
- If Google App Campaigns are used at all, an install-optimised campaign in one or two cheap English-friendly or Tier 2 regions (to learn store-listing conversion and D1 retention) is the only shape a $500-2,000 budget can fund.

### Gaps
- No first-hand indie postmortem with Google App Campaign spend/CPI numbers from 2024-2026 was found (Reddit threads did not surface).
- Google's current stated minimum daily budget (in absolute currency) for App campaigns was not confirmed.
- No puzzle-specific CPI from the Liftoff 2025 report (genre table is gated).

## Q2. Meta, TikTok, Reddit, Apple Search Ads small-budget tests

### Takeaway
Every platform's optimiser wants ~50 conversions per ad set per week; minimum daily spends are low (Reddit $5, TikTok ad group >$20/campaign >$50), but a $500-2,000 budget can only fund short creative or listing tests, not optimised purchase campaigns.

### Cited Findings
- TikTok: daily budget must exceed $50 at campaign level and $20 at ad-group level. — [TikTok Ads Help, About budgets](https://ads.tiktok.com/help/article/budget?lang=en)
- TikTok recommends ~$30/day minimum per ad group for North America/EMEA (web conversion campaigns), a budget of ~10x target CPA for learning, and budget increases of no more than 20% at a time. — [TikTok Ads Help, Best practices for budget](https://ads.tiktok.com/help/article/budget-best-practices)
- Meta: each ad set needs approximately 50 optimisation events per week to exit the learning phase; raise budgets by no more than 20% per day (Meta's games developer docs). — [Meta for Developers, Instant Games ads budget](https://developers.facebook.com/documentation/games/acquire/click-to-play-ads/budget)
- Meta practical app-install budgets of ~$40+/day are third-party estimates, not Meta's own figure (unverified). — [Stackmatix, minimum daily budget by platform 2026](https://www.stackmatix.com/blog/minimum-daily-budget-by-platform-2026)
- Reddit Ads: $5/day minimum; CPM bidding; reported CPMs vary widely (~$0.20-2 to $5-8 by source); Reddit's app-event optimisation guidance suggests a daily budget of 5x average CPA; Max Campaigns (launched Jan 2026) have a $20/day floor. — [Stackmatix, Reddit Ads minimum spend 2026](https://www.stackmatix.com/blog/reddit-ads-minimum-spend); [WordStream, Reddit advertising cost](https://www.wordstream.com/blog/reddit-advertising-cost); [Single Grain, Reddit ads cost](https://www.singlegrain.com/blog-posts/reddit-ads-cost-budget/)
- A common indie pairing is Meta for iOS and Google App campaigns for Android. — [RocketShip HQ, indie UA on a limited budget](https://rocketshiphq.com/blog/what-is-an-effective-mobile-user-acquisition-strategy-for-an-indie-developer-with-a-limited-budget/)
- Older small-budget case studies exist but predate ATT and current auctions: a 2017 Facebook campaign claimed 30k users for under €500; a TouchArcade "$1,000 marketing budget case study" (Facebook/Twitter/YouTube). Flag as old. — [Medium, Belka: 30k users with less than €500](https://medium.com/life-in-belka/30k-users-in-one-month-with-less-then-500-a922990b3bdc); [TouchArcade forum case study](https://toucharcade.com/community/threads/1-000-marketing-budget-case-study-for-facebook-ads-twitter-install-ads-youtube-ads.259101/); [Game Developer, ultra-low-budget marketing (Trivium)](https://www.gamedeveloper.com/business/ultra-low-budget-mobile-game-marketing-based-on-trivium-the-quiz-challenge)

### Inferences
- Reddit's $5/day floor and community targeting (r/AndroidGaming, pixel-art and roguelike/RPG subreddits) make it the cheapest place to buy a few hundred targeted clicks to test hooks and a store page; it is not an efficient install channel at scale.
- TikTok/Meta minimums are affordable for a 7-14 day creative test ($20-40/day), which is the only sensible use: learn which 15-second clip gets the best click-through / install rate, then use that clip organically and on the store page.
- Apple Search Ads is irrelevant until an iOS port.

### Gaps
- No verified 2024-2026 Meta or TikTok CPI for puzzle/RPG on Android found.
- Apple Search Ads (now "Apple Ads") Basic budgets and game CPIs not found.
- No small-dev Reddit-ads postmortem with install numbers found.

## Q3. Unit economics: conversion, retention, price, fees, refunds

### Takeaway
At $4.99 the net per sale is roughly $3.70-4.25 (before VAT); with a realistic 1-5% free-to-paid conversion each install is worth only ~$0.04-0.21, far below any Tier 1 CPI ($3-9). Paid installs cannot pay back; only Tier 3 traffic is near break-even, and those users convert and pay less.

### Cited Findings
- Free-to-try / one-unlock conversion: a case study of a single $2.99 full-game unlock reported 0.67% conversion; the same author treats 1% as "a hit" and 2% as reached mainly by the biggest hits (source not fully readable; extract only). — [FamousAspect, The math of money in freemium](https://famousaspect.com/the-math-of-money-in-freemium/)
- F2P payer conversion benchmarks commonly cited at 2.2-3.8% (AppsFlyer, as quoted) or 1.5-5% (Business of Apps, as quoted). — [The Play Journal](https://theplayjournal.com/how-much-do-people-spend-on-free-to-play-games/); [ShaneTheGamer research](https://www.shanethegamer.com/research/free-to-play-revenue/)
- Indie F2P example: Ionage reported 2.3% lifetime payer conversion worldwide on Android (older). — [Game Developer, Improving freemium design: Ionage](https://www.gamedeveloper.com/design/improving-freemium-design---ionage)
- Subscription-app data (not games, flagged): freemium median 2.18% vs hard-paywall 12.11%; "unlock premium content" is the largest single conversion driver (26%). — [Adapty, freemium to premium conversion](https://adapty.io/blog/freemium-to-premium-conversion-techniques)
- Retention 2025 (GameAnalytics, ~11,600 games): median D1 ~22%, D7 ~3.4-3.9%, D30 ~0.7%; Board, Card and Puzzle show the highest short- and long-term retention; D1 declined vs 2024. — [GameAnalytics 2025 Mobile Gaming Benchmarks (PDF)](https://investgame.net/wp-content/uploads/2025/02/2025-GameAnalytics-Mobile-Gaming-Benchmarks.pdf); [Gamigion summary](https://www.gamigion.com/mobile-gaming-benchmarks-2025/); [GameAnalytics 2026 benchmarks (PDF)](https://investgame.net/wp-content/uploads/2026/01/2026-01-27-2026-mobile-pc-benchmarks_compressed.pdf); [AppAgent retention benchmarks](https://appagent.com/?p=61637)
- Price elasticity (iOS, old, before/after not A/B): Tiger Style's Waking Mars cut from $4.99 to $2.99 roughly doubled 15-day revenue ($12,946 to $25,733) with a press spike as confounder; Spider at $2.99 out-earned Waking Mars at $4.99 ($244k vs $151k in two months); dev quote: impulse buyers of an unknown indie at $2.99 are "less willing at $4.99"; a $0.99 week for Spider was "not amazing". — [Game Developer, Tiger Style price drops](https://www.gamedeveloper.com/business/tiger-style-outlines-how-ios-price-drops-affect-overall-sales-data); [PocketGamer.biz, unwilling to risk $4.99](https://www.pocketgamer.biz/news/40663/consumers-unwilling-to-risk-499-on-games-from-unknown-developers-claims-tiger-style/)
- Qualcomm Brew study (old): lower prices raised revenue in only 3 of 7 premium games. — [Qualcomm, How can I price my games (PDF)](https://www.qualcomm.com/media/documents/files/how-can-i-price-my-games-to-get-more-revenue.pdf)
- Google Play fees, legacy: 15% on the first $1M of annual earnings (since July 2021, enrolment required). — [Play Console Help, service fees](https://support.google.com/googleplay/android-developer/answer/112622)
- Google Play fees, new (March 2026, after the Epic settlement): IAP service fee 20% for new installs; developers in the new programs pay 15% on new installs / 20% on existing installs for non-recurring SKUs, plus a separate billing fee (5% in EEA, UK, US) when using Google Play Billing; subscriptions 10%. Rollout: EEA/UK/US by 30 June 2026, Australia by 30 Sept 2026, Korea/Japan by 31 Dec 2026, rest of world by 30 Sept 2027. "New install" = first install/update on or after 30 June 2026. — [Android Developers Blog, A new era for choice and openness (Mar 2026)](https://android-developers.googleblog.com/2026/03/a-new-era-for-choice-and-openness.html); [TechCrunch, 4 Mar 2026](https://techcrunch.com/2026/03/04/google-settles-with-epic-games-drops-its-play-store-commissions-to-20); [Play Console Help 16954621](https://support.google.com/googleplay/android-developer/answer/16954621?hl=en-en)
- Refunds: users can request a refund from Google within 48 hours of an app/game/IAP purchase (eligibility varies); after that, refunds are up to the developer; EEA/UK have their own page. Refunds are deducted from developer payouts (2017 report). — [Google Play Help, refund policies](https://support.google.com/googleplay/answer/15574908?hl=en); [Android Authority, refunds subtracted from payouts](https://www.androidauthority.com/google-subtract-refunds-developer-payouts-751784)

### Inferences (worked numbers, author's arithmetic from the cited figures)
- Net per $4.99 unlock (US, launch 2027, all installs "new"): legacy 15% -> ~$4.24; new program 15% + 5% billing -> ~$3.99; standard 20% + 5% -> ~$3.74. EU/UK store prices include VAT (~20%), so net there is ~$0.65-0.85 lower. Which tier applies needs checking in Play Console at launch.
- Value per install = net x conversion: at 1% ~$0.04; 2% ~$0.08; 5% ~$0.20; 10% (exceptional demo) ~$0.40.
- Break-even CPI therefore sits at ~$0.04-0.40, versus US Android puzzle/RPG CPI of ~$3-9 (Q1): paid US installs lose ~90-99% of spend. Example: $1,000 at $4 CPI = 250 installs; at 2-5% conversion = 5-12 sales = ~$20-50 back.
- Only Tier 3 (e.g. India ~$0.10 puzzle CPI) approaches break-even on paper, but regional pricing there is much lower than $4.99 and conversion is typically lower, so it still does not pay back.
- Retention gates conversion: with median D7 ~4%, most installs never reach fight 5. The unlock prompt should land early enough (first ~5 fights within a sitting or two) that D1 players see it.
- Price: the old iOS evidence leans to $2.99-3.99 for an unknown indie impulse buy; it is before/after evidence, not an A/B test. A $4.99 list price with launch/sale discounts to $2.99 keeps both options open.
- Organic installs are the only ones that can make the model profitable; any paid spend should be judged as research (creative, listing, retention data), not as acquisition.

### Gaps
- No published dataset of conversion rates for "free opening + one unlock" mobile games in 2024-2026; the 0.67% figure is a single case from an unread page.
- No RPG or match-3 specific retention median (genre tables gated).
- No Google Play refund-rate benchmark for premium unlocks found.
- No Android A/B data on $2.99 vs $4.99 vs $6.99.

## Q4. Cheaper alternatives to ads

### Takeaway
Play Console gives free tools (500 promo codes a quarter, sale prices, store listing experiments) that do more for a premium indie than a few hundred paid installs; ads are best used only to test creatives and listings.

### Cited Findings
- Up to 500 promo codes per quarter across all non-subscription promotions per app (unused codes do not roll over); older pages showed a 250+250 split. — [Play Console Help, Create promotions](https://support.google.com/googleplay/android-developer/answer/6321495?hl=en); [Android Developers, Promo codes](https://developer.android.com/google/play/billing/promo); [Android Developers Blog 2016](https://android-developers.googleblog.com/2016/01/create-promo-codes-for-your-apps-and-in.html?hl=en)
- Beholder (Creative Mobile, premium on Android): a promotion did not reduce payer conversion and slightly raised it. — [PocketGamer.biz, Beholder premium success on Android](https://www.pocketgamer.biz/creative-mobile-premium-success-beholder-android)
- Memrise (Google case study, not a game): showing free trials more often raised conversion 50%. — [Android Developers Blog, Memrise pricing experiments (2016)](https://android-developers.googleblog.com/2016/11/learn-tips-from-memrise-to-increase-in-app-conversions-with-pricing-experiments.html)

### Inferences
- Promo codes: give them to reviewers, YouTubers, Discord/Reddit community giveaways; 500 a quarter covers all of launch press.
- A one-time unlock IAP can be put on sale periodically; sale weeks plus a Reddit post or newsletter mention are free spikes.
- A small ad test ($100-300 on Reddit or TikTok) to pick the best trailer hook/icon, then running Play's Store Listing Experiments organically, is a better use of money than buying installs.

### Gaps
- Current Play rules for featuring, sale-price scheduling for IAP and "app of the day" sites were not researched (search budget); no data on bundles on Play.

## Q5. What experts say about paid UA for premium/indie games

### Takeaway
Industry guidance is unanimous that paid UA only works when LTV > CPI, and that it amplifies a game that already retains and monetises; premium models have no recurring revenue to recover CPI, so the case is weaker still.

### Cited Findings
- UA only works if players' lifetime value exceeds acquisition cost (Unity's UA guide, framed for F2P). — [Unity, Mobile game UA guide](https://unity.com/resources/mobile-game-user-acquisition-guide)
- AppAgent: paid UA must be self-sustaining (LTV > CPI); organic uplift from paid spend is diminishing. — [AppAgent, LTV > CPI guide](https://appagent.com/blog/ltv-cpi/)
- PocketGamer.biz: paid acquisition can help a strong game grow faster but cannot make up indefinitely for weak onboarding, retention or monetisation; revenue-based LTV can make unprofitable campaigns look profitable, use gross-profit LTV. — [PocketGamer.biz, why most mobile games get LTV wrong](https://pocketgamer.biz/why-most-mobile-games-get-ltv-wrong-at-ua-scale); [PocketGamer.biz, stop optimising UA and monetisation in isolation](https://www.pocketgamer.biz/stop-optimising-user-acquisition-and-monetisation-in-isolation/)
- PocketGamer.biz "Indie Mavens: are paid apps dead?" discusses the premium model's difficulty on mobile (older). — [PocketGamer.biz](https://www.pocketgamer.biz/indie-mavens-are-paid-apps-dead/)

### Inferences
- Given Q3's arithmetic, expert LTV>CPI logic rules out paid UA as acquisition for this game.

### Gaps
- No Mobile Dev Memo (Eric Seufert), Deconstructor of Fun or GameDiscoverCo piece specifically on premium mobile paid UA surfaced in searches.

## Q6. Better uses of a $500-2,000 budget than ads

### Takeaway
No source gave direct ROI data, but the economics above imply that one-off assets (trailer, localisation, press kit, store visuals, showcase entries) and small creative tests beat paid installs.

### Cited Findings
- No sourced data found comparing trailer/translation/press-kit/showcase spend with ad spend. Only the general point that paid UA cannot fix weak conversion inputs applies. — [PocketGamer.biz](https://pocketgamer.biz/why-most-mobile-games-get-ltv-wrong-at-ua-scale)

### Inferences
- Suggested split (author's judgment, not sourced): trailer editing/capture plus store screenshots; localisation of store listing (and possibly game text) into 2-4 big Play markets; a $100-300 creative/hook test on Reddit or TikTok; a showcase or festival entry fee; leave the rest as a reserve for a launch-week sale push.
- Localising only the store listing is cheap and widens organic reach; full text localisation of a story game costs more and should follow evidence of demand.

### Gaps
- No 2024-2026 data on localisation uplift for Play games, showcase entry costs (e.g. Google Play Indie Games Festival eligibility/fees), or press-kit/trailer ROI was gathered.
