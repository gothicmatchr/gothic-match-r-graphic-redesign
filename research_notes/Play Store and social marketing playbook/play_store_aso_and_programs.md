# Google Play ASO and Google Play's own programs for a small indie premium game (Gothic Match R)

Research date: 5 Dec 2026. Network note: android-developers.googleblog.com, blog.google, play.google.com and apptweak.com could not be fetched from this session (blocked hosts), so some findings rest on search-result summaries of those pages rather than full reads; flagged where it matters. developer.android.com pages were read in full.

## 1. Keywords on Google Play: indexing, niche keyword research, realistic search volume

### Takeaway
Google Play has no keyword field: it indexes the title (30 chars, heaviest weight), short description (80) and long description (4,000), plus semantic/NLP understanding; repetition of ~2-3% for core terms in the long description is a vendor rule of thumb, not a Google threshold. In 2026 search is shifting to AI surfaces (Ask Play, Game finder, Play in Gemini) that read the whole listing and reviews, so plain, descriptive copy ("gothic pixel-art match-3 RPG with boss fights, no ads") matters more than stuffing.

### Cited Findings
- Title up to 30 characters and carries the most weight; short description up to 80; long description up to 4,000; Play has no hidden 100-char keyword field (unlike iOS) — [AppTweak Google Play ASO guide](https://www.apptweak.com/en/aso-blog/aso-for-google-play-app-store-optimization-guide-for-android); [AppTweak: how to add keywords on Google Play](https://apptweak.com/aso-blog/how-to-add-keywords-to-apps-on-google-play)
- Short description is indexed but its main job is conversion, so keep keyword use light — [AppTweak guide](https://www.apptweak.com/en/aso-blog/aso-for-google-play-app-store-optimization-guide-for-android)
- Long description: "few visitors read it" but it is the main keyword-targeting field; AppTweak pages give density targets of ~2-3% / 2.5-3% / "about 3%" (inconsistent, vendor rules of thumb); Google uses semantic indexing/NLP — [AppTweak guide](https://www.apptweak.com/en/aso-blog/aso-for-google-play-app-store-optimization-guide-for-android); [AppTweak Play Store keyword research 2026](https://www.apptweak.com/en/aso-blog/play-store-keyword-research); [AppTweak ranking factors](https://www.apptweak.com/en/aso-blog/google-play-ranking-factors)
- I/O 2026 (19 May 2026): clicking a keyword recommendation on Play Console's Grow overview page makes Gemini build a custom store listing tailored to that keyword, one click to deploy — i.e. Play Console itself now surfaces keyword opportunities for free — [Android Developers: I/O 2026 What's new in Google Play](https://developer.android.com/blog/posts/i-o-2026-what-s-new-in-google-play)
- Ask Play (AI overlay in search): AI Q&A "already answers 95% of user queries"; Ask Play highlights summarise searches on the results page — [I/O 2026 post](https://developer.android.com/blog/posts/i-o-2026-what-s-new-in-google-play)
- Oct 2026: Ask Play generates side-by-side app comparisons that "summarize your store listing and user reviews" (e.g. subscription model, offline capability); Game finder explains why a game is recommended from play habits, favourite mechanics and community reviews (rolling out to US English users from 13 Oct 2026); Play in Gemini drove 6M+ installs in two months and "matches their request to your store listing and key features" — [Android Developers, 13 Oct 2026](https://developer.android.com/blog/posts/google-play-discovery-engagement-growth)
- Google's own checklist for these AI surfaces: keep descriptions, tags and events fresh; upload high-res media; validate deep links; integrate Engage SDK — [Android Developers, 13 Oct 2026](https://developer.android.com/blog/posts/google-play-discovery-engagement-growth)
- Store search is a large share of installs, making the listing a 24/7 marketing asset (generic guide, no number given) — [The Game Marketer 2026](https://www.thegamemarketer.com/insight-posts/effective-ways-to-promote-your-mobile-game)

### Inferences
- For Gothic Match R: title like "Gothic Match R: Match-3 RPG" (fits 30) puts the genre term in the strongest field; short description should sell ("Break armour, gem by gem. Gothic pixel match-3 boss fights. No ads.") and carry 1-2 terms; long description repeats "match 3", "RPG", "puzzle battle", "pixel art", "gothic", "boss fights", "story", "offline", "no ads" naturally.
- Because Ask Play/Gemini summarise reviews and listings for attributes like "offline" and "pay once", stating "no ads, offline, one-time unlock, no energy timers" explicitly in the listing is likely to help the game get matched to such queries (inference from Google's description, untested).
- Generic "match 3" is dominated by King/Playrix etc.; a solo dev realistically ranks only on long-tail combos ("gothic match 3", "match 3 rpg offline", "pixel match 3 battle", "puzzle rpg no ads").

### Gaps
- No published search-volume numbers for niche terms such as "gothic match 3" or "match 3 rpg"; Google does not expose volumes, and tool estimates (AppTweak/Sensor Tower) are paywalled. Realistic organic search installs for a niche premium game: no reliable source found.
- Exact Google keyword-stuffing policy text not fetched (play.google.com blocked); Google's metadata policy is known to forbid repetitive/irrelevant keywords and terms like "#1"/"free" in title/icon, but I could not verify the current wording this session.

## 2. Store listing assets: icon, screenshots, feature graphic, video; A/B uplift data; 2025-2027 requirements

### Takeaway
Icon and first two screenshots carry most of the conversion; published uplifts from Play experiments range 5-50% (Tapps), up to +92% from an icon (Kongregate, 2015, old). The big new hard requirement: from April 2027 every new game or listing update must include at least 3 foldable screenshots plus 1 phone screenshot; from August 2027 games must meet Tier 3 large-screen quality to publish. Both fall in Gothic Match R's 2027 launch window.

### Cited Findings
- Tapps Games (Brazil) tested icon colour, character placement and graphic detail, plus copy: shorter description with clear CTAs won; variants averaged 5-50% performance increases; install rates rose "beyond 20-30%" after acting on results — [Google Play Tapps case study](https://play.google.com/console/about/tapps-casestudy/); [developer.android.com Tapps story](https://developer.android.com/stories/games/tapps?hl=zh-tw)
- Kongregate (Oct 2015, OLD): new icon +92% installs in test; screenshots +14%; combined page +45%; test one variable at a time — [Android Developers Blog 2015](https://android-developers.googleblog.com/2015/10/learn-top-tips-from-kongregate-to.html)
- Google: test one asset at a time, run at least a week to cover weekday/weekend — [Store Listing Experiments page](https://play.google.com/intl/en-GB/console/about/store-listing-experiments)
- Screenshot scrolling: AppsFlyer says only 9% of users scroll screenshots, 17% for games; a Storemaven-attributed figure is 15% scroll on Google Play (33% on iOS); Storemaven deck: 60% won't swipe past the first two images, better first two screenshots ≈ +25% conversion; video watchers 3x more likely to install; video view rate ~10% (Storemaven) vs 5-8% (TestNest); asset lift benchmarks screenshots 20-30%, video 20-35% (vendor marketing, undated/older) — [AppsFlyer screenshots guide](https://www.appsflyer.com/blog/tips-strategy/app-store-screenshots/); [Storemaven slides](https://de.slideshare.net/maorgad/app-store-optimization-case-study-by-storemaven-lift-conversions-by-66); [Storemaven 10 tips](https://fr2.slideshare.net/maorgad/10-killer-app-store-marketing-tips)
- Game screenshot design advice (2025-26) — [PocketGamer.biz: designing mobile game screenshots that convert](https://www.pocketgamer.biz/comment-and-opinion/72937/designing-mobile-game-screenshots-that-actually-convert-players/)
- Foldable/large screen requirements (announced 18 Nov 2026): foldable screenshots uploadable now; **April 2027**: new games and listing updates must provide at least 3 foldable screenshots plus 1 standard phone screenshot in the primary orientation; phone shots 9:16 portrait; 1:1 inner display shot for Fold-class 1:1 devices; for 4:3 devices one 3:4 (portrait) inner + one 10:16 outer; emulator screenshots (1:1 and 4:3 foldable emulators) are compliant. **August 2027**: games must meet Tier 3 "Ready" (full screen in supported orientation, unobstructed HUD safe areas, clean in-engine letterbox/pillarbox when rotated to an unsupported orientation, state and touch alignment preserved across fold/unfold/rotation/multi-window) to publish new games or updates. Tier 1/2 unlock "foldable Play Store badging and enhanced merchandising" — [Android Developers: Elevating games, 18 Nov 2026](https://developer.android.com/blog/posts/elevating-game-quality-foldables-large-screens-google-play)
- Play Shorts (full-screen portrait short-video feed of apps) rolling out to US users and select developers from May 2026 — [I/O 2026 post](https://developer.android.com/blog/posts/i-o-2026-what-s-new-in-google-play)
- Google's Oct 2026 checklist: "Use clean images and video previews that look great across different screen sizes" — [Android Developers, 13 Oct 2026](https://developer.android.com/blog/posts/google-play-discovery-engagement-growth)

### Inferences
- Gothic Match R is portrait-locked; it can stay portrait but must letterbox/pillarbox cleanly on unfolded Fold screens and survive fold/unfold without losing the fight (it already has fightSave, which helps). A 2027 launch after April must ship foldable screenshots; plan to capture them from the Android Emulator foldable profiles.
- Pixel art reads small on a store page: the icon should be one bold readable shape (a gem or a helmeted foe face), not a scene; test 2-3 icon variants first, since icon tests showed the largest single uplifts.
- First two screenshots should show the core hook (match → armour cracking on a boss) with short captions; most visitors never swipe further.
- A short gameplay video (portrait) is worth making mainly because Play Shorts and video previews are where Google is pushing discovery, even though few people watch listing videos.

### Gaps
- No 2024-2026 published Play experiment result specific to a premium/pixel-art game found.
- Current exact icon/feature graphic specs (512x512 icon, 1024x500 feature graphic) not re-verified this session (help page blocked); they have been stable for years.

## 3. Store listing experiments, custom store listings, localisation, ratings/reviews, Android vitals

### Takeaway
Store listing experiments and custom store listings are free in Play Console and now partly automated by Gemini (keyword-tailored custom listings, AI translation of listings from a CSV). Localisation evidence is only developer self-reports (+5% to +25% conversion per market). Ratings: the In-App Review API raised rating volume 64% for Babbel; Android vitals above the bad-behaviour thresholds can reduce visibility and show a warning on the store page.

### Cited Findings
- Splendid Apps (not a game) after winning experiments: +20% listing visitors, +10% users, +9% revenue — [Google Play Splendid case study](https://play.google.com/console/about/splendid-casestudy/)
- Gemini in Play Console pre-populates translated listings from a CSV/Google Sheet; keyword recommendation → auto-built custom store listing (I/O 2026) — [I/O 2026 post](https://developer.android.com/blog/posts/i-o-2026-what-s-new-in-google-play)
- Play Console offers machine translation of listings into 29 languages and localized-text experiments — [Play Console translation services](https://play.google.com/console/about/translationservices/)
- Localisation results (developer self-reports): Blocky Cars saw Turkey conversion +18% in 2-3 weeks, Germany +25% after German text and keywords, India/Vietnam/Malaysia ~+5%; results take 2-3 months of keyword/screenshot work; ROI of 12 languages left open — [Habr post](https://habr.com/ru/post/485378). Zombie Ragdoll (2013, OLD): 20 languages, 80% of installs non-English — [mirrored Google developer story](https://spot.pcc.edu/~mgoodman/developer.android.com/distribute/stories/localization.html). Games4All: French and German users doubled — same source.
- In-App Review API: time-bound quota (calling more than once in under ~a month may show nothing), quota may change, fails silently; don't put it behind a button — [Android Developers: In-App Reviews API](https://developer.android.com/guide/playcore/in-app-review); silent failure noted in [play-unity-plugins issue #42](https://github.com/google/play-unity-plugins/issues/42)
- Babbel: rating volume +64%, daily average rating +0.11 stars after adopting the API — [Babbel case study](https://play.google.com/console/about/babbel-casestudy/)
- Google blocked 160M spam ratings/reviews last year — [I/O 2026 post](https://developer.android.com/blog/posts/i-o-2026-what-s-new-in-google-play)
- Android vitals: overall bad-behaviour thresholds 1.09% user-perceived crash rate and 0.47% user-perceived ANR rate; per phone model 8% for both; above the per-model threshold users on that model may see a store listing warning (from 30 Nov 2022); exceeding thresholds "may reduce the visibility of your title"; assessed on the last 28 days — [Play Console Help: Android vitals](https://support.google.com/googleplay/android-developer/answer/9844486); [Android Developers: vitals](https://developer.android.com/games/optimize/vitals); [Android Developers Blog, Oct 2022](https://android-developers.googleblog.com/2022/10/raising-bar-on-technical-quality-on-google-play.html)

### Inferences
- For a WebView/Capacitor game on Mali-class phones, ANR rate is the vitals risk most worth watching (heavy canvas work on the main thread); a closed test on weak devices before launch protects visibility.
- Trigger the in-app review only after a clear high (e.g. after a boss win, not after a loss), once, and never from a button.
- Reply to every early review: Ask Play now summarises reviews for searchers, so review content (not just star average) shapes discovery.
- Languages: listing-only localisation via Gemini/machine translation is nearly free; priority by inference for a premium pixel RPG: German, French, Spanish (ES/LatAm), Portuguese (BR), Japanese, Korean, Russian, Turkish; translate the full game only where the listing tests show traction.

### Gaps
- Whether Play ratings are still country- and form-factor-specific and recency-weighted (Google said so in 2021) could not be re-verified this session.
- No published threshold where star rating changes ranking (e.g. "4.0+"); vendor folklore only.
- No 2024-2026 game-specific localisation study from Google.

## 4. Play features and programs: pre-registration, testing, Play Pass, Indie Games Festival/Accelerator/Fund, featuring, Promotional content, Play Points, Play Games Services, Game Trials, Level Up and fees

### Takeaway
The highest-value Google programs for this game are: (1) pre-registration (≈50-60% of pre-registrants install in published cases), (2) Promotional content cards (median +106% explore acquisitions when significant, but only for titles meeting "premium growth tools" eligibility), (3) Game Trials (new in 2026, 60-minute free trial, for PAID titles only, application form), (4) Play Pass (now opt-in nomination via Play Console), and (5) the new 2026 fee structure: 10% service fee on the first $1M plus 5% billing fee in US/UK/EEA from 30 June 2026. The Indie Games Festival appears to have lapsed for Europe (no editions found after ~2021-2023); the current indie program found is a Sub-Saharan Africa fund.

### Cited Findings
**Pre-registration**
- Nexon: historically ~50% of Play pre-registrations converted to installs; a pre-registration reward raised that conversion rate by 20% (relative) — [Nexon case study](https://play.google.com/console/about/nexon-casestudy/); [Android Developers Blog 2019](https://android-developers.googleblog.com/2019/08/nexon-increases-day-60-retention-and.html) (2019, older)
- Panzerdog (Tacticool): nearly 60% of pre-registrants installed on day one; instant-play users converted 3x better than listing-only visitors — [Panzerdog story](https://developer.android.com/stories/games/panzerdog)
- Rules: 90-day window per country from when pre-reg first opens there; up to 2 apps in pre-reg at once; personal accounts created after 13 Nov 2023 must pass the testing requirement (closed test) before they can publish or use pre-reg; one reward per campaign, must be a dedicated one-time product, can't be edited/deleted, set up before the campaign starts; failing to deliver can get the app suspended — [Play Console Help: pre-registration](https://support.google.com/googleplay/android-developer/answer/9859047); [Google Ads: pre-registration campaigns](https://support.google.com/google-ads/answer/9441344)
- Store metric note: Play Console's "Conversion rate" has been replaced by click-through rate (Install/Open/Pre-register clicks ÷ visitors) — [Play Console Help 9859173](https://support.google.com/googleplay/android-developer/answer/9859173)

**Promotional content (formerly LiveOps)**
- Only for apps meeting eligibility for "premium growth tools" (criteria not listed in results); uplift measured with a holdback over 7-14 days; Google: titles that submit and request featuring "can see over twice as many explore acquisitions"; in a Google analysis of ~6k events just over half had significant uplift, median uplift 106% among those — [Play Console Help 11271869](https://support.google.com/googleplay/android-developer/answer/11271869); [Promotional content page](https://play.google.com/console/about/programs/promotionalcontent/); [guidelines PDF](https://services.google.com/fh/files/helpcenter/google_play_promotional_content_guidelines.pdf); [AppTweak LiveOps best practices](https://www.apptweak.com/en/aso-blog/what-are-google-play-liveops-best-practices-examples)

**Game Trials (paid games, 2026)**
- Announced at GDC, 11 Mar 2026: players install and play a paid game free for up to 60 minutes; timer starts on first launch; system warns before expiry; then a purchase paywall; progress should carry over; once per user — [Android Developers: Game Trials](https://developer.android.com/games/distribute/game-trials); [Play Console Help 16923846](https://support.google.com/googleplay/android-developer/answer/16923846)
- "Designed for premium, paid titles"; store page and wishlist show a "Try" button next to the price; requires Play App Signing, AAB, automatic protection (installer checks), minSdk 24 (help centre says 21; inconsistent); phones, tablets, ChromeOS, XR; apply via a form; on by default for new paid games per help centre; Google plans custom time limits or an in-game event to end the trial; gameplay is blocked immediately at expiry without a save callback, so autosave often — [Android Developers: Game Trials](https://developer.android.com/games/distribute/game-trials); search summary of [Play Console Help](https://support.google.com/googleplay/android-developer/answer/16923846)

**Play Pass**
- March 2026: Play Pass pitched as reaching players "seeking a more curated gaming experience, free of ads and in-app purchases"; developers can nominate their game "later this year" via an opt-in in Play Console; paid Play Pass titles can opt in to Google Play Games on PC; new additions named (9 Kings, Potion Craft, Moonlight Peaks, etc.) — search summary of [Android Developers Blog, Mar 2026 "Building a bigger stage"](https://android-developers.googleblog.com/2026/03/building-a-bigger-stage.html) (page not fetched; blocked)

**Fees and Level Up (2026)**
- From 30 June 2026 (US, EEA, UK first): service fee split from billing fee; service fee 10% on the first $1M annual earnings (also 10% on all auto-renewing subscriptions); +5% billing fee if using Play Billing in US/UK/EEA; no billing fee on alternative billing/external web links (billing-choice program open to developers serving UK/EEA/US users); other markets on a staggered schedule. Games Level Up and Apps Experience programs give a further reduced "program rate card" from 30 Sep 2026 — [Android Developers, 24 Jun 2026](https://developer.android.com/blog/posts/expanded-billing-choice-and-lower-fees-on-google-play)
- Level Up/Apps Experience now in Australia, Japan, EEA, UK, US (Korea by end 2026); enrollment in Play Console; Level Up guidelines include graphics performance, Game Stats, Leagues and Quests; PUBG MOBILE: +22% new installs from high-value players — [Android Developers, 13 Oct 2026](https://developer.android.com/blog/posts/google-play-discovery-engagement-growth)

**Play Games Services / Sidekick / Play Points**
- Play Games Sidekick overlay reached 285M+ users; Playbacks (30-second clips), Leagues (month-long), Sprints (48-hour, 2-5 players), Quests now with in-game rewards; enabled by Game Stats and Play Games Rewards (GA, syncs with Play Points); enabling Sidekick is a core Level Up guideline — [Android Developers, 13 Oct 2026](https://developer.android.com/blog/posts/google-play-discovery-engagement-growth); [I/O 2026 post](https://developer.android.com/blog/posts/i-o-2026-what-s-new-in-google-play)
- Engage SDK content now shows on store listings for existing users, 80+ markets — [I/O 2026 post](https://developer.android.com/blog/posts/i-o-2026-what-s-new-in-google-play)

**Indie programs**
- Indie Games Festival: past editions in Europe, Japan, South Korea; 20 finalists per region, top 3 winners + top 10; prizes = Google hardware, promotion campaigns, consultations with the Play team (2020 edition; Europe winners Cookies Must Die, inbento, The White Door) — [Android Developers Blog, Jul 2020](https://android-developers.googleblog.com/2020/07/the-winners-of-google-play-indie-games.html); [Game Developer](https://www.gamedeveloper.com/business/the-google-play-indie-games-festival-winners-have-been-announced); [Google Developers Blog finalists](https://developers.googleblog.com/google-play-indie-games-festival-finalists-revealed/). 2021 had an EMEA region (finalists incl. Dali Games, Infinity Games, Platonic Games) — [Google blog highlights](https://blog.google/products/google-play/check-out-highlights-indie-games-festival/)
- No 2024-2026 Europe/UK Indie Games Festival edition found in searches.
- Indie Games Fund Africa (Jul 2026): $1M across 10 studios, $50k-200k each, Sub-Saharan Africa only, must have a launched game, closed 31 Jul 2026 — [Android Developers: Indie Games Fund Africa](https://developer.android.com/blog/posts/google-play-launches-the-first-indie-games-fund-in-africa)
- Indie Games Accelerator: described as online education and mentorship for high-potential indie studios; 2026 eligibility not found — [Google Play indie games programs](https://play.google.com/console/about/programs/indiegames/)

### Inferences
- Pre-registration is the cheapest lever: run it ~60-80 days before launch (inside the 90-day limit), with a cosmetic reward only if the game has an IAP product to grant (a dedicated one-time product is required; a free cosmetic keepsake could work). Note: a personal developer account must clear the closed-test requirement before pre-reg is possible, so the closed test must start months earlier.
- Promotional content cards suit a story game poorly unless there are real events (launch, new chapter, sale); worth trying at launch and at any content update if the title is eligible.
- Level Up's lower fee needs Sidekick/Game Stats/Leagues: likely too much integration work for a solo HTML5/Capacitor game; the base 10% + 5% (US/UK/EEA) already applies under $1M.
- Play Pass favours "no ads, no IAP" games; a single-unlock premium game is a natural fit, so nominate once the opt-in is live (the payout model was not found).

### Gaps
- Play Pass payout terms and current acceptance rate: no source found.
- Indie Games Festival/Accelerator 2025-2027 status, regions and deadlines: not found (possibly discontinued for Europe; check play.google.com/console/about/programs/indiegames).
- Editorial featuring pitch process: no current nomination form found this session; Google's historical route is the "Featuring nomination"/"Play Console > Grow" forms and Play partner managers — unverified.
- Exact "premium growth tools" eligibility criteria (Promotional content) not found.

## 5. Discoverability of paid vs free-with-unlock games on Google Play

### Takeaway
Free-with-unlock gets far more installs and exposure to search/charts, but 2026 introduced a strong premium-side tool: Game Trials (free 60-minute trial with a "Try" button) plus Play Pass opt-in, both aimed at paid titles. A game offered free can never be switched to paid later, so the model choice is a one-way door.

### Cited Findings
- Once a Google Play app has been free it can never be changed to paid; free-opening + one purchase unlock is called a "friendly middle path" — [mutop100 guide 2026](https://www.mutop100.com/guides/how-to-make-money-from-a-mobile-game) (secondary; this matches Google's long-standing policy but the help page was not fetched)
- Game Trials are only for premium, paid titles; store page shows "Try" next to the purchase price; also shown on wishlists — [Android Developers: Game Trials](https://developer.android.com/games/distribute/game-trials)
- Games overall: Adjust data puts paid:organic installs at ~3.33:1 in 2025 (up from 2.07) — cited in [The Game Marketer 2026](https://www.thegamemarketer.com/insight-posts/effective-ways-to-promote-your-mobile-game) (secondary)
- 2018 precedent: AppOnboard + Google "Try Now" demos on Play (OLD, discontinued) — [BusinessWire 2018](https://www.businesswire.com/news/home/20180830005461/en/)

### Inferences
- Trade-off for Gothic Match R: free + $4.99 unlock (current plan) maximises installs and lets reviews accumulate, and works with any Play feature; paid + Game Trials gives a "Try" button, Play Pass fit and PC opt-in but far fewer installs and a 60-minute trial cut (the game's free first ~5 fights may be longer or shorter than 60 minutes; Google plans an "in-game event" end condition). Keep the free+unlock plan unless Game Trials' event-based ending ships and its conversion data looks good; decide before launch because free → paid is impossible.
- Free+unlock listings should say "Free to start, one-time unlock, no ads" plainly to avoid 1-star "it's not free" reviews.

### Gaps
- No published install or conversion numbers comparing paid vs free-with-unlock for an indie premium game on Play, and no Game Trials conversion data yet (feature is new, testing with select titles).
- Whether Play still runs a "Premium games" / "Pay once" editorial collection in 2026: not verified.
