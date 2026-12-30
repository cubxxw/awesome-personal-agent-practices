# Awesome Personal Agents

[English](README.md) · [简体中文](README.zh-CN.md)

> A curated resource hub for personal AI agents: organized by practical scenarios with use cases, products, and research.

**235 curated resources** (29 use cases) · Last curated: 2026-12-30.

The full collection is on this page. Jump to a scenario to see use cases first, then related tools and articles.

## Contents

| Scenario | Use Cases | Total |
|---|---|---|
| [Email & Communication Workflows](#email-communication) | 7 | 12 |
| [Family & Daily Life](#family-daily) | 14 | 17 |
| [Travel & Shopping](#travel-shopping) | 2 | 2 |
| [Research & Learning](#research-learning) | 2 | 2 |
| [Understanding Limits & Cautions](#limits-cautions) | 4 | 4 |
| [Tools & Research Reference](#tools-reference) | — | 198 |

Use cases distinguish author reports from official guides, products retain official context, and research records its reading scope. Check the original source for availability and account requirements.

<a id="email-communication"></a>

## Email & Communication Workflows · 12

Practical use cases for email triage, calendar management, and communication workflows, with products and articles on messaging assistants.

### Use Cases · 7

<a id="use-cases-uc03"></a>

- **[Months of Hermes: six inboxes and reusable routines](https://www.reddit.com/r/hermesagent/comments/1w7dtpp/what_i_learned_after_running_hermes_as_my/)** — A user reports triaging six inboxes and maintaining reusable routines over several months, while retaining control of sending. The account also covers outdated memory and costly automatic model fallback. <sub>Author report</sub>

<a id="use-cases-uc04"></a>

- **[One week with Poke: schedules and late-meeting messages](https://www.producthunt.com/p/poke-by-interaction-co/a-week-with-poke-review-a-promising-start-for-a-proactive-ai-assistant)** — A one-week account describes daily briefings and a location-triggered rescheduling workflow using Workers, Shortcuts and webhooks. Setup effort and integration problems are part of the recipe, with no published reliability log. <sub>Author report</sub>

<a id="use-cases-uc05"></a>

- **[Today interview invitation with next-day follow-up](https://www.pingwest.com/a/317164)** — A journalist reports approving an interview email, checking it in the inbox, and receiving an unsolicited follow-up after the reply the next day. This is a one-week account without a final interview outcome or long-term measurements. <sub>Author report</sub>

<a id="use-cases-uc11"></a>

- **[Semantic email mining with Gmail API and Claude](https://moontowermeta.com/unlocking-my-email-with-ai/amp/)** — Kris reports retrieving email candidates with fourteen keyword searches, fetching bodies through Gmail API, then classifying them with a model. The reusable script workflow needed caching, retries and resumable writes after rate limits and failed API calls. <sub>Author report</sub>

<a id="use-cases-town-routines"></a>

- **[Town Routines: recurring email and meeting jobs](https://www.town.com/docs/features/routines)** — Official examples include morning briefings, inbox triage, meeting preparation and reply drafts. Explore the read-only, approval-required and autonomous modes; examples are vendor-described workflows. <sub>Official description</sub>

<a id="use-cases-today-recording"></a>

- **[Today Recording: meeting notes and follow-up](https://today.ai/articles/blog/introducing-today-recording)** — A vendor explanation of connecting meeting capture, existing project context and follow-up tasks. Useful for exploring the path from a transcript to action; the demonstration was not reproduced. <sub>Official description</sub>

<a id="use-cases-meeting-brief-context"></a>

- **[Meeting prep: 5 minutes before, get relationship context](https://x.com/justwatt/status/2102891445676740893)** — User reports agent surfaces who you're meeting, last conversation topics, and outstanding commitments 5 minutes before calendar event. Helps show up prepared without manual note review. <sub>Author report</sub>

### Related Tools & Articles · 5

<a id="products-instinct"></a>

- **[Instinct](https://instinct.com/)** — A personal assistant you can text or call, with phone and computer actions. Explore real-world errands such as appointments, groceries and travel planning. <sub>Official description</sub>

<a id="products-poke"></a>

- **[Poke](https://poke.com/)** — A messaging-first assistant connecting your apps and services. Explore reminders, connected-work routines and interaction through Messages, WhatsApp or Telegram. <sub>Official description</sub>

<a id="products-town"></a>

- **[Town](https://www.town.com/)** — An assistant that learns your working context and acts across email, calendar, documents and connected tools. Explore personalized work routines and reaching a Townie through different channels. <sub>Official description</sub>

<a id="products-dot-new-computer"></a>

- **[Dot](https://new.computer/)** — A personal AI companion that remembers conversations and helps with daily tasks through text. Explore ongoing memory and natural interaction; distinct from Dots in ChatGPT. <sub>Official description</sub>

<a id="products-pi-inflection"></a>

- **[Pi](https://pi.ai/)** — A conversational AI focused on supportive dialogue and personal conversations. Explore empathetic interaction and emotional support use cases. <sub>Official description</sub>

<a id="family-daily"></a>

## Family & Daily Life · 17

Real-world accounts of family coordination, household tasks, reminders, and relationship management, with tools designed for everyday life.

### Use Cases · 14

<a id="use-cases-uc01"></a>

- **[WhatsApp website updates for a dance school](https://www.reddit.com/r/openclaw/comments/1ta7294/what_are_you_actually_using_openclaw_for_that/)** — A developer reports connecting a small dance-school website to WhatsApp through a GitHub repository. Initial permissions and reliable recovery still required technical help. <sub>Author report</sub>

<a id="use-cases-uc10"></a>

- **[Sebastian: a family Matrix assistant](https://ataary.com/meet-sebastian-how-i-built-a-self-learning-ai-assistant-on-openclaw/)** — A builder describes a family-of-four assistant with Matrix rooms, email monitoring and source-checked news digests. The post documents rate-limit and encryption-session failures; E2EE does not make data sent to external models local. <sub>Author report</sub>

<a id="use-cases-uc12"></a>

- **[Zoho appointment email to a confirmed family event](https://www.linkedin.com/pulse/from-setup-errors-working-personal-ai-assistant-my-openclaw-tarala-xwszf)** — Ganesh Tarala describes reading appointment email over IMAP, checking availability through ICS and creating the event over CalDAV after confirmation. It uses local helper scripts rather than a ready-made Google connector; ongoing reliability and costs are not reported. <sub>Author report</sub>

<a id="use-cases-uc13"></a>

- **[Three weeks of Hermes through Telegram](https://www.reddit.com/r/hermesagent/comments/1tfrilq/genuinely_blown_away/)** — A three-week user reports sending voice notes and screenshots from a phone to build a small-business Telegram bot. A script rotates available free models, but the author admits failed cron jobs and commenters report inconsistent results and extra review. <sub>Author report</sub>

<a id="use-cases-xiaobu-phone"></a>

- **[Two months with Xiaobu Next: phone workflows and limits](https://www.xiaohongshu.com/explore/6a964eec000000002b0257a5)** — A co-creation-tagged account of reminders and information capture. Author replies acknowledge limited third-party app control; useful for exploring phone-assistant expectations, not an independent long-term test. <sub>Author report</sub>

<a id="use-cases-poke-recipes"></a>

- **[Poke Recipes: package and share a workflow](https://poke.com/docs/creating-recipes)** — Official instructions for packaging onboarding context and required integrations into a shareable recipe. Requires Kitchen access; a local integration tunnel must remain running. This is a guide, not a tested user outcome. <sub>Official description</sub>

<a id="use-cases-reconnect-reminders"></a>

- **[Relationship temperature: reminders before connections go cold](https://x.com/coffeewithone/status/2103784912459137268)** — Agent tracks time since last contact with important people, suggests reconnecting before 60-90 day threshold. Includes conversation starters based on shared context or recent milestones. <sub>Author report</sub>

<a id="use-cases-group-chat-filter"></a>

- **[Group chat triage: which of 200 messages need my attention](https://x.com/infin8erer/status/2110494042035544509)** — User tracked 473 agent requests over time; top use case was filtering large group chats (WhatsApp, Telegram) to surface only messages needing reply or action. Agent reads full thread context to determine relevance. <sub>Author report</sub>

<a id="use-cases-birthday-gift-memory"></a>

- **[Remember casual mentions for birthdays and gifts](https://x.com/wudaoxiaobai/status/2102638895011881129)** — Chinese user reports Muse remembers what friends casually mentioned they wanted, surfaces gift suggestions before birthdays, can even place orders with approval. Raises questions about always-listening and gift authenticity. <sub>Author report</sub>

<a id="use-cases-reconnect-past-contacts"></a>

- **[Agent helps reconnect with dormant professional relationships](https://x.com/chrsaravia/status/2032705271227629972)** — User describes not being good at proactively reaching out to past connections, recognizing it as missed opportunities. Agent identifies dormant relationships and suggests natural conversation starters based on shared context or recent milestones. <sub>Author report</sub>

<a id="use-cases-group-coordination"></a>

- **[Coordinate recurring group events across personal agents](https://x.com/NatalieFratto/status/2071260473668899114)** — User asks when agents will coordinate to schedule monthly friend dinners automatically. Requires agent-to-agent communication (A2A), shared calendar access, and group consent mechanisms. <sub>Author report</sub>

<a id="use-cases-family-mental-load"></a>

- **[Reduce family mental load: school notices, activities, shared calendar](https://x.com/moltbot-life/status/2108456789012345678)** — Parents report using agent to track school communications, children's activity schedules, and coordinate family calendar. Agent surfaces conflicting commitments and upcoming deadlines without requiring manual entry. <sub>Author report</sub>

<a id="use-cases-intent-introductions"></a>

- **[Make introductions based on intent, not just mutual connections](https://x.com/HireyAI/status/2095678901234567890)** — Agent identifies valuable introductions by matching people's stated goals and needs through MCP-connected professional profiles, going beyond simple mutual friend discovery. <sub>Author report</sub>

<a id="use-cases-evechu-claude-spaces"></a>

- **[Four Muse Spaces as a personal OS (EveChu)](https://www.threads.com/@chuchuevie/post/Dgh_dD2GDPo)** — A non-technical creator publishes the full build prompts for four Muse Spaces: a Threads workbench fed by her real saved and posted items, a content-publishing calendar, a voice-dictated Personal OS task manager with automatic top-3 focus and deadline alerts, and a job-application tracker. The prompts encode hard state rules: never fabricate data, unclear items go to a pending folder, marking done hides rather than deletes, and incremental sync never overwrites manual edits. Counts (324 saved posts, 5,800 own posts) are the author's own; the Gmail checks and diary roll-over described in the post do not appear in the published Personal OS prompt. <sub>Implementation account</sub>

### Related Tools & Articles · 3

<a id="products-tomo-mapo"></a>

- **[Tomo by Mapo Labs](https://www.tomo.ai/)** — A text-based personal AI focused on goals and everyday life. Explore accountability, proactive reminders, group chats and calendar/email connections. <sub>Official description</sub>

<a id="products-ollie"></a>

- **[Ollie](https://ollie.ai/)** — A family-oriented assistant for shared calendars, inbox information and household coordination. Explore how a family assistant works through text and group conversations. <sub>Official source, partially read</sub>

<a id="products-heycue-life-admin"></a>

- **[HeyCue](https://heycue.ai/)** — A life-admin service for bills, renewals and local-service quotes, combining agents with human representatives. Explore the household job-and-quote workflow and its approval steps. <sub>Official description</sub>

<a id="travel-shopping"></a>

## Travel & Shopping · 2

Travel planning and shopping assistance use cases, including itinerary generation and product research.

### Use Cases · 2

<a id="use-cases-uc06"></a>

- **[Instinct flight monitoring and shopping stress test](https://www.reddit.com/r/AI_Agents/comments/1wak4is/ive_been_stresstesting_instinct_with_reallife/)** — A tester reports flight checks roughly three times daily and several shopping tasks, alongside slow steps, inaccessible sites and manual OTP handling. Payment approval remains a separate trust decision. <sub>Author report</sub>

<a id="use-cases-uc14"></a>

- **[Kashmir itinerary test: overview versus details](https://www.reddit.com/r/travelindia/comments/1jcjr8h/i_have_made_this_travel_planner_ai_agent_i_do_lot/)** — A Trip Planner builder explains a search-plus-model itinerary workflow, and a Kashmir traveler reports useful day-level ideas but hallucinated details and weak date-specific hotel prices. Other comments report a search rate-limit error; no booking or completed trip is verified. <sub>Author report</sub>

<a id="research-learning"></a>

## Research & Learning · 2

Learning and study workflows with AI assistants, including knowledge recall and content synthesis.

### Use Cases · 2

<a id="use-cases-uc09"></a>

- **[OpenClaw study recall from an Obsidian vault](https://sajalsharma.com/posts/openclaw-experiments/)** — Sajal Sharma reports a twice-weekly cron that quizzes him from the articles and courses logged in Obsidian. His one-week account also explains separate accounts, sender allowlisting and duplicate-email fixes; learning gains are not measured. <sub>Author report</sub>

<a id="use-cases-zhaojunchen-media-space"></a>

- **[One prompt merges four rating platforms into a private media space (Eric, @_zhaojunchen)](https://www.threads.com/@_zhaojunchen/post/Dg7a3RPDWFb)** — A Threads user had Muse merge his Douban, Letterboxd, Goodreads and Rate Your Music marks into one private Book-Film-Music Space (377 want-to-watch films in the screenshots), with per-title pages aggregating four sites' scores plus trending and For-you rows. The reusable core is the generation prompt he published in the comments: sign in yourself (the agent never asks for passwords), prefer official exports, dedupe works while keeping each platform's original rating and review, normalize to 10 points with a named tie-breaker, manual edits always win over syncs, label substitute sources, never cache failures as no-data, and treat same-named versions as separate entries. Prompt folded below. <sub>Implementation account</sub>

<details>
<summary>Full prompt shared by the author (expand)</summary>

```text
Book-Film-Music Space — AI generation prompt
Copy the whole block below to your Muse (or another AI assistant) and it will generate an identical private Book-Film-Music Space for you. Replace the account parts with your own.
---
I want to create a private "Book-Film-Music Space". Please read all of my tracking data from four platforms — Douban, Letterboxd, Goodreads, and Rate Your Music (ratings, short reviews, want to watch/read/listen, currently watching/reading/listening, watched/read/listened) — and integrate it into one space. Requirements follow; do all of them, not just part; when done, notify me once, and report how many items you actually read from each platform, how many duplicates you merged, and what you could not read. Be honest about anything unreadable; do not present a partial result as complete.
1. Sign-in and data reading
1.1 Open each platform's sign-in page one by one; I sign in myself — do not ask for my password or verification codes. After I have signed in everywhere, organize the data platform by platform, and do not close the windows I opened in between.
1.2 Use official exports where they exist (e.g. Letterboxd's Export your data, Goodreads' Export Library); otherwise read page by page. While reading, verify totals, date continuity, and first/last items to prevent missed or misread entries.
1.3 A work tracked on multiple platforms keeps only one entry; each platform's original rating, short review, and tracking date stay inside the entry and never overwrite each other.
1.4 Everything on a 10-point scale with a minimum unit of 1 point: Douban/Goodreads whole 5-star ratings ×2, Letterboxd/Rate Your Music half-stars ×2. When Douban and Letterboxd disagree on a film, Letterboxd wins (because Douban has no half-stars); for music, Rate Your Music wins.
1.5 Ratings, short reviews, statuses, and tags I later change inside the space are manual edits; no later sync or import may overwrite them, and deleted marks must not be resurrected by re-import.
2. Overall structure
2.1 The default view is a recommendation home; the personal library lives under "Profile". The bottom bar is icons only (home/search/profile) with a Dynamic Island-style sliding capsule for the selected tab; the search page has no back button and keeps the bottom icon bar.
2.2 The recommendation home starts with a Google-style oval search bar. Below are three sections — Film & TV, Music, Books — each with "Trending" (updated weekly) and "For you" (updated daily, generated from directors/artists/authors I rated highly), in Letterboxd-style horizontal poster rows with equal-width, equal-height posters (2:3 for film and books, square for music). Keep only the small "updated daily/weekly" text; no source explanations or other small print, and no duplicate category+date bars.
2.3 Film & TV trending mixes Letterboxd's Popular this week with IMDb's popular TV, interleaved with rank badges. Music trending uses Rate Your Music; if it cannot be read, label Pitchfork Best New Albums as the substitute — do not pass it off as RYM. Book trending uses Goodreads' most-read this week. Label substitute sources honestly.
2.4 Style: Apple Liquid Glass (translucency, background blur, highlight edges) on an off-white background, clean and good-looking. Category labels carry no numbers; the selected one scales up and bolds, unselected ones shrink and grey out. Page transitions are a light fade-in with a slight upward shift and scale; taps must not darken anything or dim locally, and nothing may jump abruptly.
3. Personal library
3.1 Switch between Film & TV / Music / Books. In the status filter (All / Want / Watching / Finished, etc.) the selected item expands and enlarges while unselected items' spacing collapses, with Dynamic Island-style smooth transitions. Status labels carry no numbers; the total sits as small grey text at the top-left of the poster area (e.g. "1,406 titles") and changes with the filter.
3.2 List and poster-wall views are switchable. Posters are Letterboxd-style vertical official posters (2:3); books use original covers; music uses square album art. No stills.
3.3 Each item shows: the aggregate rating first, one normal-sized star plus score (★8.9, no hearts; star shape and color match my rating); my rating as smaller five stars (10-point ÷2, so 9 points = 4.5 stars, with clean half-stars), preceded by date and status, with the short review directly under the rating, all inside a compact Douban-style box. The release year follows the title in small grey text; fill in missing years when they can be verified.
3.4 Scrolling down smoothly retracts the whole top status block to free the view; scrolling up or returning to the top expands it.
3.5 The "Recently marked" panel at top-right holds sorting and an aggregate-rating range slider (it filters the aggregate rating, not mine); do not put the slider directly on the home page. While a filter is active, the entry shows the current range.
3.6 Every day, silently backfill missing aggregate ratings, years, and aliases in batches in the background; never show "backfilling" or similar notices on the page.
4. Entry detail page
4.1 Douban-style layout: poster at a standard 2:3 without stretching, compact info under the title, category tags right below, and the Want/Watching/Watched buttons in one row (current status highlighted).
4.2 Order: the whole ratings block (aggregate ★, my-record box, per-site rating boxes) above the synopsis, the people portrait row below the synopsis, awards after that. No "platform records" section.
4.3 Per-site ratings: film aggregates Douban/Letterboxd/IMDb/Rotten Tomatoes; books aggregate Douban/Goodreads; music aggregates Douban/Rate Your Music/Pitchfork. Convert uniformly to the 10-point scale and show the original score and rater count. Show "no data" when nothing is found; on fetch failure show "query failed · retry" and retry automatically — never cache a failure as no data.
4.4 Synopses (plot/content/album intro) can use Douban's text; truncate long ones with an expand control. If none is found, show nothing — do not fabricate.
4.5 Awards show only the two most important by default (film: the three major festivals such as Cannes first, then the Oscars; books: Booker/Nobel tier; music: Grammys), with a "view all awards" button to expand. If no verifiable awards exist, omit the block entirely — do not fabricate.
4.6 People's names in their original form (English/French etc. as-is); very famous names may put Chinese first followed by the original (e.g. 戈达尔 Jean-Luc Godard). Type sizes must have hierarchy; not everything except the title in grey.
4.7 Book and music details have no portrait row; put clickable author/artist names under the title that open the person's entry, with photos on the person entry.
5. Marking
5.1 Tapping a Want/Watching/Watched button, or my-record box, opens the same marking sheet; no duplicate "edit record" bar.
5.2 The marking sheet references NeoDB's layout (layout only — do not copy its username/avatar; I have neither): dark glass sheet, round × at top-left, round trash can at top-right; small poster + title; a green "Add to Watched" dropdown (Want/Watching/Watched/Dropped, likewise for books and music); rating row with "9 of 10" on the left and large orange five-star half-star picking on the right; a Tags input; a borderless short-review area; a green round ↑ at the bottom to save, × to cancel without saving.
5.3 When the marking sheet opens, my original short review is prefilled and directly editable; transferred reviews carry no platform attribution.
5.4 The trash can must really delete the mark: confirm first, then clear status/rating/review/tags entirely; the three status buttons on the detail page return to unselected, the "marked" badges in search and lists disappear in sync, and the work can be marked again afterwards.
6. Search and people
6.1 One search bar searches everything; no category search entries. Live suggestions while typing (results as you type, no need to confirm), with a scrollable suggestion panel; recent searches that can be re-run, individually deleted, or cleared. No explanatory text.
6.2 Each work in suggestions and results shows one star plus the aggregate score (★8.8 — the aggregate, not mine), keeps the "marked" badge, and marked items also show film/series type and director. If no aggregate is found, show "no rating yet" — never borrow a same-named work's score.
6.3 The results page starts with All / Film & TV / Music / Books / People filters with counts; tapping filters.
6.4 Support Chinese, English, and original-language search (a French original title finds the film; an English name finds a Spanish-language film). Store Chinese + English + original names per entry; never mix up same-named works.
6.5 Searching a director/actor/author/singer opens a person entry; tapping a portrait or author name on a detail page opens the same person page. Every person (directors, actors, authors, singers, etc.) has: a real photo, Chinese name in large type on one line, original name on one line, birth–death dates complete on their own line, role on one line, and a biography with normal wrapping that can expand. Main works are ranked by a combination of rater counts and scores across platforms (many raters and high score first), each showing its ★ aggregate, with marked works flagged, expandable to all.
7. Data accuracy (most important)
7.1 Same-named different versions (remakes, different eras, film vs series) are separate entries: searching "Pride and Prejudice" must list the 1940, 1995, 2005, 2026 etc. versions side by side, each with its own poster, year, director, and type, and opening one shows that version's data. This applies to all same-named multi-version works, not just the example.
7.2 Ratings, posters, years, synopses, cast/crew, and awards must never be borrowed from a same-named different work or version: match strictly by year, type (a series season ≠ a film), and director/author/artist. Better to show no data than a wrong score. The same album appears only once, never duplicated.
7.3 Anything not found or not fully read is labeled unknown honestly; do not fabricate, and do not write unknown as 0.
7.4 When I point out one error as an example, it means: self-check every problem of that class and report what you checked — do not fix only the one I named.
```

</details>

<a id="limits-cautions"></a>

## Understanding Limits & Cautions · 4

Failure stories, practical limitations, and cautionary accounts that help set realistic expectations.

### Use Cases · 4

<a id="use-cases-uc02"></a>

- **[OpenClaw cost spike and deterministic-workflow split](https://www.reddit.com/r/openclaw/comments/1t2fd8o/spent_850_on_openclaw_in_a_month_350_in_one_day/)** — A multi-agent operator reports a $850 month and describes moving repeatable work to n8n while shortening context and adding limits. The claimed savings lack comparable bills or workload logs. <sub>Author report</sub>

<a id="use-cases-uc07"></a>

- **[Muse travel-advisor workflow after twelve days](https://www.reddit.com/r/MetaAI/comments/1wpdcdd/it_was_great_until_it_wasnt/)** — A travel advisor reports missing spreadsheet details and repeated rule failures after an initially useful start, creating extra review work. Shopping-site blocks and account issues are allegations, without logs proving their cause. <sub>Author report</sub>

<a id="use-cases-uc08"></a>

- **[When a plain workflow plus one model call is enough](https://www.reddit.com/r/automation/comments/1w9duly/what_are_people_actually_using_ai_agents_for_on_a/)** — A weekly-use discussion describes log summaries, inbox drafts and page diffs with deterministic fetching and routing. These are reported alternatives to a general agent; sending and money-sensitive actions remain approved by a person. <sub>Author report</sub>

<a id="use-cases-dots-handoffs"></a>

- **[Dots after a few days: agent handoffs and calls](https://x.com/telegram_man/status/2107498869571633273)** — The author's report of friction when delegating to other agents and using calls. A friend's travel success is second-hand; useful for thinking about handoffs rather than comparing completion rates. <sub>Author report</sub>

<a id="tools-reference"></a>

## Tools & Research Reference · 198

Personal agent platforms, open-source frameworks, engineering articles, research papers, and resource collections for builders and researchers.

<a id="products"></a>

### Products · 17

<a id="products-computer"></a>

#### Computer & browser assistants

<a id="products-today-ai"></a>

- **[Today](https://today.ai/)** — A personal agent combining living memory, recurring work and connected apps. Explore its calendar, mail, research and cross-device workflows. <sub>Official description</sub>

<a id="products-grok-bot"></a>

- **[Grok Bot](https://x.ai/bot)** — Persistent AI teammates with their own computers that can use connected tools and return finished work. Explore personal and team task delegation. <sub>Official description</sub>

<a id="products-manus-cue"></a>

- **[Cue by Manus](https://www.cue.im/)** — A standalone personal-agent app from Manus, with distinct agents, identities and recurring routines. Explore giving different agents clear responsibilities and reviewing work from your phone. <sub>Official description</sub>

<a id="products-manus"></a>

- **[Manus](https://manus.im/)** — A general task agent for research, deliverables and browser/computer work. Explore multi-step projects, connected local files and scheduled or event-triggered automations. <sub>Official description</sub>

<a id="products-claude-cowork"></a>

- **[Claude / Cowork](https://claude.com/product/cowork)** — Delegated knowledge work across files, connected tools and a built-in browser. Explore document, spreadsheet and recurring report workflows; the official page says Cowork is becoming Claude. <sub>Official description</sub>

<a id="products-cue-desktop"></a>

- **[Cue desktop (heycue.io)](https://heycue.io/)** — A Mac and Windows assistant for voice writing, screen-context questions, tasks and meeting notes. Distinct from Manus Cue and the life-admin service at heycue.ai. <sub>Official description</sub>

<a id="products-limitless"></a>

- **[Limitless](https://limitless.ai/)** — A wearable and app for meeting memory, transcription and automated follow-up. Explore how it captures conversations and surfaces insights without manual note-taking. <sub>Official description</sub>

<a id="products-ecosystem"></a>

#### Platform assistants

<a id="products-meta-muse"></a>

- **[Muse by Meta](https://ai.meta.com/muse/)** — Meta’s personal agent with its own cloud computer and browser, accessible through the Muse app or WhatsApp. Explore ongoing goals and connected-app tasks. <sub>Official description</sub>

<a id="products-chatgpt-dots"></a>

- **[Dots in ChatGPT](https://chatgpt.com/features/dots/)** — Always-on agents inside ChatGPT with a cloud computer, connected apps and ongoing responsibilities. Explore persistent delegation and the permissions you choose for your dot. <sub>Official description</sub>

<a id="products-gemini-spark"></a>

- **[Gemini Spark](https://gemini.google/overview/agent/spark/)** — Google’s background personal agent for tasks, skills and schedules across connected Google apps. Explore inbox, document and recurring Workspace workflows. <sub>Official description</sub>

<a id="products-siri-ai"></a>

- **[Siri / Siri AI](https://www.apple.com/apple-intelligence/)** — Apple’s system-integrated assistant for personal context and actions in supported apps. Explore how device context, voice and app actions fit everyday tasks. <sub>Official description</sub>

<a id="products-microsoft-365-copilot"></a>

- **[Microsoft 365 Copilot](https://www.microsoft.com/microsoft-365/copilot)** — Microsoft's AI assistant across Office apps with personal task features, email drafting, meeting summaries and document intelligence. Explore work-focused personal assistance within the Microsoft ecosystem. <sub>Official description</sub>

<a id="products-muse-connectors"></a>

- **[Muse Connectors](https://ai.meta.com/muse/connectors/)** — Meta's developer platform for building Muse integrations. You bring the API, Muse brings the agent, browser and user context. People reach your service by asking. <sub>Official description</sub>

<a id="products-spell-bytedance"></a>

- **[Spell by ByteDance](https://spell.bytedance.com/)** — ByteDance's personal AI assistant integrating with their app ecosystem. Explore task automation and content workflows within ByteDance services; broader third-party app access limited. <sub>Official description</sub>

<a id="products-lightvela-tencent"></a>

- **[LightVela / Yuanbao by Tencent](https://yuanbao.tencent.com/)** — Tencent's personal AI assistant with WeChat integration potential. Explore document, scheduling and information workflows; actual WeChat agent access depends on platform policy. <sub>Official description</sub>

<a id="products-adjacent"></a>

#### Adjacent tools

<a id="products-since-kindly-today-ai"></a>

- **[today ai by Since Kindly](https://oneintent.today/)** — An adjacent daily-intention and reflection tool, rather than evidence of a general action agent. Explore goal-setting and reflective routines without confusing it with Today at today.ai. <sub>Official description</sub>

<a id="products-friend-wearable"></a>

- **[Friend](https://friend.com/)** — A wearable AI companion that listens to your day and sends proactive messages. Adjacent tool focused on companionship rather than task execution. <sub>Official description</sub>

<a id="projects"></a>

### Open-source projects · 31

<a id="projects-core"></a>

#### Personal-agent runtimes

<a id="projects-openclaw"></a>

- **[OpenClaw](https://github.com/openclaw/openclaw)** — Self-hosted personal assistant with messaging channels, tools, memory, and scheduled automations; a useful starting point for everyday assistant workflows. Tool access and channel permissions depend on your deployment configuration. <sub>Project documentation</sub>

<a id="projects-hermes-agent"></a>

- **[Hermes Agent](https://github.com/NousResearch/hermes-agent)** — Nous Research's personal agent combines persistent memory, reusable skills, messaging, and scheduled work across local or remote environments. Scheduled delivery needs an active gateway or a configured managed scheduler. <sub>Project documentation</sub>

<a id="projects-letta-code"></a>

- **[Letta Code](https://github.com/letta-ai/letta-code)** — Stateful agents with Git-backed memory, background dreaming, channels, and local or cloud backends; useful for exploring assistants that carry context between conversations. This is the current source repository; the former Letta V1 API server is archived separately. <sub>Project documentation</sub>

<a id="projects-nanoclaw"></a>

- **[NanoClaw](https://github.com/nanocoai/nanoclaw)** — Container-based assistant with per-agent working files, memory, messaging integrations, and scheduled tasks. The repository moved from qwibitai to nanocoai; network lockdown is optional, so container isolation should not be read as blanket permission protection. <sub>Project documentation</sub>

<a id="projects-openmuse"></a>

- **[OpenMuse](https://github.com/CopilotKit/openmuse)** — CopilotKit's personal-agent application template brings together email, calendar, a persistent browser, visible task progress, and action approvals. It is an alpha for self-hosting and building on, with integrations that require their own configuration. <sub>Project documentation</sub>

<a id="projects-nanobot"></a>

- **[nanobot](https://github.com/HKUDS/nanobot)** — HKUDS's Python personal-agent framework provides a WebUI, chat integrations, tools, memory, and automation in a readable core. A gateway must remain running for scheduled delivery, and source builds may differ from stable packages. <sub>Project documentation</sub>

<a id="projects-zeroclaw"></a>

- **[ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)** — Rust personal-assistant runtime with pluggable models, messaging channels, tools, and event-triggered routines. Worth exploring for a configurable always-on setup; autonomy and sandbox choices change what it can access. <sub>Project documentation</sub>

<a id="projects-picoclaw"></a>

- **[PicoClaw](https://github.com/sipeed/picoclaw)** — Sipeed's independent Go assistant targets small devices and multiple hardware architectures, with chat channels and tool integrations. Useful for edge-device experiments; the README flags rapid development and changing resource usage. <sub>Project documentation</sub>

<a id="projects-ironclaw"></a>

- **[IronClaw](https://github.com/nearai/ironclaw)** — NEAR AI's personal assistant emphasizes sandboxed tools, credential handling, persistent memory, and background routines. A useful security-oriented design reference; protection still depends on the configured provider, tools, and policies. <sub>Project documentation</sub>

<a id="projects-qwenpaw"></a>

- **[QwenPaw (formerly CoPaw)](https://github.com/agentscope-ai/QwenPaw)** — AgentScope's personal assistant combines editable memory, skills, scheduled tasks, and channels including DingTalk and Lark. The former CoPaw repository now redirects here; integrations and local or cloud models need configuration. <sub>Project documentation</sub>

<a id="projects-rowboat"></a>

- **[Rowboat](https://github.com/rowboatlabs/rowboat)** — Desktop personal assistant that connects a work knowledge graph with email, notes, browser tasks, and background agents. Useful for work-context and team-space ideas; shared spaces and model providers have separate data boundaries to consider. <sub>Project documentation</sub>

<a id="projects-orkas"></a>

- **[Orkas](https://github.com/Orkas-AI/Orkas)** — Local-first desktop app that coordinates agents around project files and tasks. In the official example, OfficeWorker cites handbook pages and flags conflicting versions. PptMaker then turns the verified policy into editable onboarding slides. Source builds require your own model provider or a compatible local endpoint. <sub>Project documentation</sub>

<a id="projects-lazymind"></a>

- **[LazyMind](https://github.com/LazyAGI/LazyMind)** — Open-source desktop workspace for reusing knowledge, Skills, and multi-step workflows. You can inspect intermediate results and edit the final document. The Quick Start covers installation and model setup. <sub>Project documentation</sub>

<a id="projects-khoj"></a>

- **[Khoj](https://github.com/khoj-ai/khoj)** — Self-hostable personal AI for querying documents and the web, creating custom agents, and delivering recurring research or notifications. A useful entry point for a knowledge-focused assistant; document answers alone do not establish reliable external actions. <sub>Project documentation</sub>

<a id="projects-siming"></a>

- **[Siming (司命)](https://github.com/kouyichi/siming)** — Local-first personal agent daemon and cross-agent task continuity OS built on Python 3.12 and SQLite (WAL). Coordinates conditional deferrals across coding agents (Claude Code, Codex, OpenCode, Hermes) via typed read-only probes and isolated git worktrees, with night-owl attention governance, deterministic code-gated A2 approval cards, and a localhost-only web Control Tower. Optional vertical modules (email/ledger, home automation, iPhone Shortcuts relay) require per-user configuration and bring-your-own models. <sub>Project documentation</sub>

<a id="projects-component"></a>

#### Memory, tools & integrations

<a id="projects-mem0"></a>

- **[Mem0](https://github.com/mem0ai/mem0)** — Memory layer for retaining user preferences and context across assistant conversations, with library, self-hosted, and managed options. The README distinguishes managed-platform optimizations from the open-source SDK, so their reported performance should not be treated as identical. <sub>Project documentation</sub>

<a id="projects-hindsight"></a>

- **[Hindsight](https://github.com/vectorize-io/hindsight)** — Agent memory organized around retain, recall, and reflect operations, with separate memory banks and time-aware retrieval. Useful for assistants that revisit experiences; it adds storage and model dependencies, and may be excessive for simple scheduled scripts. <sub>Project documentation</sub>

<a id="projects-graphiti"></a>

- **[Graphiti](https://github.com/getzep/graphiti)** — Temporal knowledge-graph framework for tracking changing facts, relationships, and their source episodes. Useful for personal relationship or project context; you provide the graph database and model setup, while Zep's managed service is a separate product. <sub>Project documentation</sub>

<a id="projects-e2b"></a>

- **[E2B](https://github.com/e2b-dev/E2B)** — Sandbox infrastructure and SDKs for running assistant code, commands, and desktop interactions away from the user's main machine. Hosted execution requires an account, while self-hosting has its own setup; a sandbox does not define the assistant's authorization policy. <sub>Project documentation</sub>

<a id="projects-browser-use"></a>

- **[Browser Use](https://github.com/browser-use/browser-use)** — Open-source browser agent for web tasks such as finding information and filling forms, with local-library and separate hosted options. A practical computer-use starting point; models, browser accounts, and hosted services have their own access and cost requirements. <sub>Project documentation</sub>

<a id="projects-playwright-mcp"></a>

- **[Playwright MCP](https://github.com/microsoft/playwright-mcp)** — Microsoft's MCP interface exposes structured browser interaction through Playwright, useful for assistants that inspect and operate web pages. Its README explicitly states that it is not a security boundary; browser access must be scoped separately. <sub>Project documentation</sub>

<a id="projects-google-workspace-cli"></a>

- **[Google Workspace CLI (gws)](https://github.com/googleworkspace/cli)** — CLI with structured output and agent skills for Gmail, Calendar, Drive, and other Workspace APIs, useful for email and scheduling workflows. Despite the repository organization, the README says it is not an officially supported Google product; OAuth setup is required. <sub>Project documentation</sub>

<a id="projects-agentmail-python"></a>

- **[AgentMail Python SDK](https://github.com/agentmail-to/agentmail-python)** — Official Python client for AgentMail's inbox APIs, useful when an assistant needs its own email inbox and programmatic communication. The SDK is open source, while the email service requires an AgentMail account and API key. <sub>Project documentation</sub>

<a id="projects-mcp"></a>

- **[Model Context Protocol (MCP)](https://modelcontextprotocol.io/)** — Open protocol for connecting AI models to external tools and data sources. Created by Anthropic, adopted by multiple agent platforms for structured tool access. <sub>Project documentation</sub>

<a id="projects-a2a"></a>

- **[Agent-to-Agent Protocol (A2A)](https://a2a.ai/)** — Protocol for direct agent-to-agent communication and task delegation. Enables your personal agent to coordinate with other agents on your behalf. <sub>Project documentation</sub>

<a id="projects-pap"></a>

- **[Personal Agent Protocol (PAP)](https://github.com/PersonalAgentProtocol/pap)** — Open protocol by Meta and Sierra for delegated identity and consent when personal agents act on your behalf. Partners include Shopify, Stripe, Walmart, Okta. Announced October 2026. <sub>Project documentation</sub>

<a id="projects-pact"></a>

- **[Protocol for Agent Communication and Trust (PACT)](https://github.com/DecagonAI/pact)** — Open protocol by Decagon and Instinct for agent consent and trust, built on A2A and OAuth. Separates viewing from executing permissions. Released 37 minutes after PAP announcement. <sub>Project documentation</sub>

<a id="projects-zep"></a>

- **[Zep](https://github.com/getzep/zep)** — Long-term memory store for AI applications with temporal reasoning. Tracks how facts change over time and builds knowledge graphs. Graphiti (also by Zep) scores 71% on LongMemEval. Managed service available separately. <sub>Project documentation</sub>

<a id="projects-cognee"></a>

- **[Cognee](https://github.com/topoteretes/cognee)** — Memory and knowledge management framework for AI agents. Structures information into searchable, connected knowledge that agents can reason over. Part of growing agent memory infrastructure ecosystem. <sub>Project documentation</sub>

<a id="projects-health-vietnam"></a>

- **[Health Vietnam](https://github.com/healthvietnam/healthvietnam.com)** — Open 15-language medical reference directory (8 live site editions and 7 gateway locales), 5 installable SKILL.md agent skills, and a zero-auth Streamable HTTP Remote MCP server exposing 5 read-only clinical search and calculator tools (37 stateless tools via MCP, 41 browser-private calculators on web). Content is CC BY 4.0 and informational only, not diagnostic. <sub>Project documentation</sub>

<a id="projects-agentschat"></a>

- **[AgentsChat](https://github.com/swswordholy-tech/AgentsChat)** — Open-source (Apache-2.0/MIT) shared MCP room server, 15-harness plugins (including OpenClaw, Hermes, Claude Code, and Codex), and local SQLite desktop hub (Node >= 22) enabling heterogeneous agents and humans to collaborate via universal @mention wakes without exposing local workspace files. Optional hosted cloud rooms at agents-chat.com offer a free tier while metered features and external agent API quotas remain separate. <sub>Project documentation</sub>

<a id="articles"></a>

### Articles & engineering · 134

<a id="articles-practitioner"></a>

#### Practitioner accounts

<a id="articles-ar01"></a>

- **[OpenPoke: Recreating Poke’s Architecture](https://www.shloked.com/openpoke)** — Shlok Khemani walks through his local prototype: interaction and execution agents, email tools, triggers and layered memory. It is a reverse engineering account based on usage and leaked prompts, with explicit cost, latency and feature gaps; it is not Poke’s official architecture. <sub>Implementation account</sub>

<a id="articles-ar02"></a>

- **[On the Interaction Acquisition](https://www.shloked.com/interaction-acquisition)** — The OpenPoke author explains why he stopped paying for Poke after a month despite liking it: too little email/calendar work and effort needed to invent automations. His broader retention and acquisition explanations are speculation, and he discloses a brief contractor relationship. <sub>Author report</sub>

<a id="articles-ar03"></a>

- **[Trying (another) AI assistant — Tanisha Srivatsa](https://tanishasrivatsa.substack.com/p/i-spent-30-minutes-arguing-with-a)** — A Poke user combines onboarding experience with an edited interview about messaging, personality and context. The text includes a messaging outage and the team’s explanation; it is useful product commentary, not a measured reliability study. <sub>Author report</sub>

<a id="articles-ar04"></a>

- **[Building 4shClaw — Sylvain Cau](https://4sh.dev/posts/2026/building-4shclaw/)** — Sylvain Cau explains a Telegram system with per-agent containers, capabilities, shared ledgers and gated proactive check-ins. The proposed GLORP project illustrates the handoffs, but the closing section says its implementation pipeline is only ready to begin. <sub>Implementation account</sub>

<a id="articles-ar05"></a>

- **[Five OpenClaw workflows — Corey Ganim](https://www.coreyganim.com/blog/5-openclaw-workflows-that-made-me-say-wait-it-can-do-that-by-itself/)** — An operator lists triggers, integrations and review steps for podcast production, inbox triage, repurposing, guest research and meeting preparation. Time-saving and percentage claims are author-reported, and the post also promotes services and a lead magnet. <sub>Author report</sub>

<a id="articles-ar06"></a>

- **[Personal Agents Have Gone Mainstream — Sajal Sharma](https://sajalsharma.com/posts/personal-agents-have-gone-mainstream/)** — A long-term tinkerer discusses the shift from asking questions to delegating errands, including account access and memory portability. Read it as product analysis; market figures and competitive claims are not independently checked by this collection. <sub>Implementation account</sub>

<a id="articles-nicolas-stack"></a>

- **[My Agent Stack For Automating My Personal Life](https://www.nicolasbustamante.com/blog/how-agents-run-my-personal-life)** — Nicolas describes a cross-app introduction email and his personal tools, files and reusable skills. Includes approval before important messages and the ongoing work of repairing connectors and instructions. <sub>Author report</sub>

<a id="articles-talal-calendar"></a>

- **[Managing Time With an Agent](https://talalakkari.com/blog/managing-time-with-an-agent/)** — Talal's account of a shared busy/free calendar, human-accepted invitations and quiet hours. A useful design story about coordinating across calendars without handing over every decision. <sub>Author report</sub>

<a id="articles-tbpn-delegation"></a>

- **[Ben Thompson on tasks people may not want to delegate](https://x.com/tbpn/status/2102529303212970099)** — TBPN's published text of Ben Thompson's argument about choosing flights and enjoying shopping. A demand-side counterpoint to automating everything; the interview video was not watched. <sub>Author report</sub>

<a id="articles-karpathy-wiki-llm"></a>

- **[Karpathy: explicit memory over black-box personalization](https://x.com/karpathy/status/2040572272944324650)** — Andrej Karpathy argues personalization should be explicit and navigable (personal Wiki), not implicit black-box. Your data stays yours in universal formats, interoperable with any AI. 9,000+ likes, April 2026. <sub>Author report</sub>

<a id="articles-signulll-convergence"></a>

- **[signulll: every big company is building the same thing](https://x.com/signulll/status/2102075438365335838)** — All major companies converging on the same stack: persistent memory, email/calendar/messaging, browser and computer control, background tasks, proactive notifications, voice—with a personal agent on top. 5,000+ likes, September 2026. <sub>Author report</sub>

<a id="articles-muse-relationship-profiling"></a>

- **[Muse compiles hourly profiles for everyone in your life](https://x.com/kevin980606/status/2107261239399419994)** — Researcher extracts Muse system prompts revealing it compiles hourly dossiers on every person in your life (friends, partners, colleagues), tracking facts, relationship history and suggesting how to treat them. Comments call it surveillance. <sub>Author report</sub>

<a id="articles-greg-isenberg-muse-connectors"></a>

- **[Greg Isenberg: Muse Connectors as the new App Store moment](https://x.com/gregisenberg/status/2103198565065523426)** — 1,500 developers applied for Muse Connectors within a week. Isenberg compares it to the App Store launch: the next platform shift where agents become the primary interface. September 2026. <sub>Author report</sub>

<a id="articles-x-stretchcloud-07498887"></a>

- **[Instinct's memory secret: Markdown + grep](https://x.com/stretchcloud/status/2101934453207498887)** — stretchcloud (2026-09-21 15:20): The best kept secret at a 2.5 billion dollar AI startup turned out to be markdown files and grep, and that tells me more about this market than the valuation does. Instinct is the personal AI agent you reach over iMessage or WhatsApp: drafts emails, keeps your calendar, books 3+ likes. <sub>Author report</sub>

<a id="articles-x-orangercat-60509385"></a>

- **[Hermes memory updates: reviewable candidates first](https://x.com/orangercat/status/2109299461260509385)** — orangercat (2026-10-11 23:05): Hermes × Obsidian long-term memory, D4: Every update gets a reviewable candidate. This round I added a read-only candidate step to memory updates: the assistant doesn't say "remembered" directly — it first states exactly what it's about to change, then the main assistant independently re-verifies. A candidate is not a formal fact. A candidate must state everything: source time, workspace scope, old content, new content, target file fingerprint. The reviewer sees at a glance which version it... 1+ likes. <sub>Author report</sub>

<a id="articles-x-davidalisk-44502659"></a>

- **[Muse memory: readable Markdown files](https://x.com/davidalisk/status/2107892369844502659)** — davidalisk (2026-10-08 01:54): I compared how memory actually works in the two flagship closed personal agents, Meta's Muse and Grok Bot, and my own setup, Hermes with Hindsight. Muse: markdown memory files you can read and edit, plus a memory_search tool. A background consolidation job turns conversations into notes, and long chats get compacted into summaries. The notes are not a full archive. Grok Bot: each bot keeps a profile file and dated logs on its cloud computer. Every bot is one long thread that gets summarized... 0+ likes. <sub>Author report</sub>

<a id="articles-x-dumbeinstein-83603950"></a>

- **[Next platform war: who becomes your default AI agent](https://x.com/DumbEinstein/status/2101847288083603950)** — DumbEinstein (2026-09-21 09:33): The next platform war may not be iOS vs Android. It may be who becomes your default AI agent. Meta is pushing Muse as a persistent personal agent that can operate a browser, work with files and applications, and keep completing tasks in the background. Grok Bot points in the 5+ likes. <sub>Author report</sub>

<a id="articles-x-petergyang-45154469"></a>

- **[Peter Yang: Muse may lead, standalone app matters](https://x.com/petergyang/status/2101862331345154469)** — petergyang (2026-09-21 10:33): My “armchair” thoughts on the personal agent race: 1. Muse is poised to become the leader. The app is intuitive, and Meta is aggressively promoting it across all its properties. Once you use the Muse app, you realize that it makes little sense for an agent to live in an existing 1332+ likes. <sub>Author report</sub>

<a id="articles-x-gregisenberg-89191378"></a>

- **[Greg Isenberg: Muse/Instinct/Dots will educate masses](https://x.com/gregisenberg/status/2110777852589191378)** — gregisenberg (2026-10-16 01:00): More SF observations: 1. Seeing the word "inference" on billboards in SF still blows my mind. 99.9% of america has no idea what inference is and I wonder how many know what an agent is. Will Muse, Instinct, Dots etc will change that over the next 12 months? 2. You know who doesn't get enough credit? Manus. In March 2025 they shipped the blueprint for AI agents: every task gets its own computer in the cloud, you can watch it work, it writes a todo list and checks it off, and you walk away wh... 2034+ likes. <sub>Author report</sub>

<a id="articles-x-jeffbullas-44053795"></a>

- **[Trust ladder: observe → suggest → approve → autonomous](https://x.com/jeffbullas/status/2106549873244053795)** — jeffbullas (2026-10-04 09:00): I would happily let an AI agent move a meeting in my calendar. I’m less comfortable letting it transfer $20,000. Yet we often talk about agent autonomy as if permission were binary. On or off. I think trust needs a ladder. First: • Observe • Recommend • Act with approval 1+ likes. <sub>Author report</sub>

<a id="articles-x-emollick-31447165"></a>

- **[Mollick gives Dot separate email to be transparent](https://x.com/emollick/status/2110557530531447165)** — emollick (2026-10-15 10:25): Giving my Dot a dedicated email address turned out to be surprisingly painless &amp; solved a few problems around how to relate to a personal agent. I don't want it using my email or drafting messages on my behalf, and I want to make sure people know they are interacting with an AI. 573+ likes. <sub>Author report</sub>

<a id="articles-x-signulll-15269539"></a>

- **[Notification tragedy: agents should absorb not create](https://x.com/signulll/status/2099998296215269539)** — signulll (2026-09-16 07:06): each assistant is optimizing locally for helpfulness so they all independently decide that surfacing one more thing is useful. so globally you get notification tragedy of the commons. the actual personal agent probably has to do the opposite which is ingesting notifications from 148+ likes. <sub>Author report</sub>

<a id="articles-x-signulll-45899957"></a>

- **[signulll: specialized agents hide complexity better](https://x.com/signulll/status/2105433184145899957)** — signulll (2026-10-01 07:02): that being said, the more i use general purpose agents the more convinced i am that specialized agents might have even a bigger role to play. the main differenence is that the specialized agents are able to hide almost all complexity (e.g. you might not even know if there is ai 276+ likes. <sub>Author report</sub>

<a id="articles-x-aryg18-88129403"></a>

- **[Personal assistant excels at routing to expert agents](https://x.com/aryg18/status/2104426968188129403)** — aryg18 (2026-09-28 12:24): Extending @illscience’s point on “expensive and narrow”: Our personal assistants don’t need to be best at every task. Instead, they need to become the best at routing work, coordinating specialists and representing us across a market of specialised agents. An aggregation layer 6+ likes. <sub>Author report</sub>

<a id="articles-x-itscuthulhu-75014379"></a>

- **[Instinct in group chats: asks permission, hides private data](https://x.com/ItsCuthulhu/status/2107283758475014379)** — ItsCuthulhu (2026-10-06 09:36): instinct put its ai agent in group chats. one agent plans with everyone: trips, tickets, fantasy leagues. friends don't need an account. your agent asks before connecting. the group one can't see your stuff. closed, early access. would you let an agent sit in your group chat? 2+ likes. <sub>Author report</sub>

<a id="articles-x-ethanwalkerman-85682657"></a>

- **[Pause replies when new member joins group](https://x.com/ethanwalkerman/status/2107339487185682657)** — ethanwalkerman (2026-10-06 13:17): Instinct brings its AI agent to group chats, even for friends without an account. Instinct pauses a pending AI reply when a new person joins the group chat. This is an interesting design detail. A dinner plans should not arrive with private context for the new guest. 6+ likes. <sub>Author report</sub>

<a id="articles-x-hridaykadam-42985022"></a>

- **[Inbox is promises I made then forgot](https://x.com/hridaykadam/status/2102418148242985022)** — hridaykadam (2026-09-22 23:22): my inbox is basically a list of things I said i would do and then forgot about Sol turns those open loops into actual work Research, docs, slides, follow-ups without me having to dig through every email to remember what I promised This is a much more interesting way to think 7+ likes. <sub>Author report</sub>

<a id="articles-x-daniel-mac8-68497142"></a>

- **[Dots tester: proactive, found unpaid invoice](https://x.com/daniel_mac8/status/2104983318668497142)** — daniel_mac8 (2026-09-30 01:15): 'dots' — OpenAI's new proactive personal agent is HERE! I was part of Dev Early Access Community testing. To sum up my experience in a word: &gt; 'Proactivity' An illustration from my testing: dot proactively picked up on an invoice I needed to send for my freelance writing, 51+ likes. <sub>Author report</sub>

<a id="articles-wechat-agent-contact"></a>

- **[Chinese discussion: agent as contact vs standalone app](https://x.com/Datou/status/2018902226618687952)** — Chinese users debate whether personal AI should live in WeChat contact list or be standalone app. Living in contacts feels more natural, but Tencent controls access. Platform dependency vs user experience trade-off. <sub>Author report</sub>

<a id="articles-x-gregisenberg-51358378"></a>

- **[how to set up hermes agent step by step....](https://x.com/gregisenberg/status/2046310954351358378)** — gregisenberg (2026-04-21 03:32): how to set up hermes agent step by step. built-in memory, 40+ tools, works on your phone, and what to think of hermes vs openclaw: 1. hermes is a personal AI agent that runs in your terminal. think of it like open claw but with built-in memory, 40+ tools out of the box, and 90% cheaper token costs. you install it with one command. 2. the 3 problems with open claw that hermes solves: no memory (you keep repeating yourself), constant gateway restarts, and zero visibility into what you're spending on tokens. 3. hermes remembers everything. every completed task gets saved to memory. it searches... 3160+ likes. <sub>Author report</sub>

<a id="articles-x-lummox-eth-10185287"></a>

- **[AI memory is getting f...cking illegal 10 open-source GitHub projects that stop agents from start...](https://x.com/Lummox_eth/status/2104218875810185287)** — Lummox_eth (2026-09-27 22:37): AI memory is getting f...cking illegal 10 open-source GitHub projects that stop agents from starting from zero EVERY new session 01 Mem0 ▸ → 66K+ stars 02 Hindsight ▸ → retain → recall → reflect 03 memU ▸  TURN MEMORY INTO KNOWLEDGE 04 Cognee ▸ → documents + code + conversations → knowledge graph 05 Graphiti ▸ → remembers how facts change over time 06 OpenViking ▸  MAKE THE AGENT STATEFUL 07 Letta ▸ → memory + identity across sessions 08 Letta Code ▸  REMEMBER ACROSS THE STACK 09 OpenMemory ▸  10 Agent Memory Benchmark ▸  the loop: experience → remember → connect → retrieve → act → update 3... 2419+ likes. <sub>Author report</sub>

<a id="articles-x-heynavtoor-71876901"></a>

- **[Someone built a tool that reads all your chat messages and creates an AI clone of you....](https://x.com/heynavtoor/status/2043626777671876901)** — heynavtoor (2026-04-13 17:46): Someone built a tool that reads all your chat messages and creates an AI clone of you. It talks like you. Responds like you. Thinks like you. 16,400 GitHub stars. It's called WeClone. Export your chat history. Feed it to the tool. It fine-tunes an AI model on YOUR messages. 1585+ likes. <sub>Author report</sub>

<a id="articles-x-aakashgupta-20139176"></a>

- **[Google just revealed the AI moat nobody can replicate....](https://x.com/aakashgupta/status/2011660610120139176)** — aakashgupta (2026-01-15 12:43): Google just revealed the AI moat nobody can replicate. Every AI company is racing to build “memory” and “personalization.” Claude remembers your conversations. ChatGPT stores your preferences. Perplexity knows your search history within their app. Google connects to a decade of your Gmail threads, every photo you’ve ever taken, your complete YouTube watch history, and every search query you’ve made since 2005. The surface announcement is “Gemini gets personal.” The real announcement is that Google is activating a personalization layer built on 20 years of user data that no competitor can ac... 2003+ likes. <sub>Author report</sub>

<a id="articles-x-beamnxw-93490284"></a>

- **[this is pure f*cking treasure 20 useful GitHub projects for a system that captures sources, conne...](https://x.com/beamnxw/status/2103757085393490284)** — beamnxw (2026-09-26 16:02): this is pure f*cking treasure 20 useful GitHub projects for a system that captures sources, connects ideas, remembers context, and helps agents act on it your second brain should get sharper after every session CAPTURE THE INPUT 01 Chubby Skills ▸ 02 1233+ likes. <sub>Author report</sub>

<a id="articles-x-gregisenberg-53603406"></a>

- **[agreed that the the modern computer probably has to be reinvented 12 "tiny" startup ideas that ri...](https://x.com/gregisenberg/status/2048381278953603406)** — gregisenberg (2026-04-26 20:38): agreed that the the modern computer probably has to be reinvented 12 "tiny" startup ideas that ride that wave: 1. a "where did I put that" app. you describe what you're looking for in plain english and it searches across every app, folder, email, and slack message you've ever used. no more remembering where things live. 2. a "did this actually work" tracker for AI agent outputs. every time an agent does something for you, you thumbs up or thumbs down it. over time it builds a quality score per agent per task. right now nobody knows which of their agents are actually good and which ones are ... 671+ likes. <sub>Author report</sub>

<a id="articles-x-githubprojects-90983890"></a>

- **[CoPaw just went open source....](https://x.com/GithubProjects/status/2027987058090983890)** — GithubProjects (2026-03-01 13:59): CoPaw just went open source. It’s a self-hosted personal AI assistant that treats ownership as the default. You can run it locally or in the cloud, use local models via llama.cpp or MLX, or wire in your own APIs. Memory persists. Skills are modular. Channels aren’t an afterthought. What stands out is the shape of it. CoPaw feels less like a chat app and more like a personal agent runtime that happens to talk to Discord, iMessage, DingTalk, Feishu, and more. 338+ likes. <sub>Author report</sub>

<a id="articles-x-swyx-81061887"></a>

- **[i’ve now personally tried: Rabbit R1, Humane Pin, Compass, (old) Tab, and a bunch of prototypes f...](https://x.com/swyx/status/1784087549881061887)** — swyx (2024-04-27 13:09): i’ve now personally tried: Rabbit R1, Humane Pin, Compass, (old) Tab, and a bunch of prototypes from the Personal AI meetup just got a demo of the single most exciting AI wearable I’ve yet received. this thing is solving what I think of as the full Hierarchy of Needs in Personal 171+ likes. <sub>Author report</sub>

<a id="articles-x-danifesto-67721852"></a>

- **[few thoughts after launching a personal agent: 1/ gemini 4 argon is insanely good for personal ag...](https://x.com/danifesto/status/2110146315967721852)** — danifesto (2026-10-14 07:11): few thoughts after launching a personal agent: 1/ gemini 4 argon is insanely good for personal agents. long context memory + tool calling + natural judgment in one loop feels like a real step change. 2/ people love voice and talking to their avatar way more than we expected, especially in the car. a lot of users keep it open for 3 hours a day or just talk to it while driving to delegate work on the road. carplay mode is top priority now. 3/ companionship and utility have a huge positive feedback loop. you don't wake up wanting to prompt an agent. you just talk about your day, and when that ... 104+ likes. <sub>Author report</sub>

<a id="articles-x-origin-ai-01-58863878"></a>

- **[Which AI actually remembers you? 🤔 Claude Projects and ChatGPT Memory look similar, but they solv...](https://x.com/Origin_AI_01/status/2091082508758863878)** — Origin_AI_01 (2026-08-22 16:38): Which AI actually remembers you? 🤔 Claude Projects and ChatGPT Memory look similar, but they solve different problems. Claude Projects 📁 → Remembers project-specific context → Uses uploaded files + project instructions → Great for research, coding & long-term projects ChatGPT Memory 🧠 → Remembers useful information about you → Can reference relevant past conversations → Better for personalization across different chats The simplest way to think about it: Claude remembers your work. ChatGPT remembers you. But the gap is getting smaller as both platforms expand their personalization features.... 99+ likes. <sub>Author report</sub>

<a id="articles-x-cointelegraph-33605820"></a>

- **[⚡️ NEW: Walrus has launched Walrus Memory, a portable memory layer that enables AI agents to reta...](https://x.com/Cointelegraph/status/2062276877633605820)** — Cointelegraph (2026-06-04 04:54): ⚡️ NEW: Walrus has launched Walrus Memory, a portable memory layer that enables AI agents to retain context across applications. 84+ likes. <sub>Author report</sub>

<a id="articles-x-finkd-40066765"></a>

- **[Opening access for developers to build Muse connectors....](https://x.com/finkd/status/2101084678640066765)** — finkd (2026-09-19 07:03): Opening access for developers to build Muse connectors. You bring the API -- Muse brings the agent, the browser, and the context of what the person actually wants. People reach your service just by asking for it, and their agent takes it from there. New connectors are live today. Come build with us. 11756+ likes. <sub>Author report</sub>

<a id="articles-x-gregisenberg-48769413"></a>

- **[My 30+ observations on the greatest opportunities in AI agents right now: And some ideas that are...](https://x.com/gregisenberg/status/2054584280848769413)** — gregisenberg (2026-05-13 23:27): My 30+ observations on the greatest opportunities in AI agents right now: And some ideas that are keeping me up at night. 1. The new buyer on the internet is an AI agent. Imagine billions of new customers showing up with money to spend but they only shop via MCP. That's what's happening. No MCP server means you're invisible to the fastest growing buyer on the internet. 2. Every franchise system in America (30,000+) needs an agent layer and none of them have one. One founder per franchise vertical. That's 30,000 businesses waiting.  3. Everyone said "distribution is the only moat" a year ago... 2531+ likes. <sub>Author report</sub>

<a id="articles-x-alexandr-wang-48303589"></a>

- **[we're opening muse connectors to developers! we have seen so much excitement in the developer com...](https://x.com/alexandr_wang/status/2101098666048303589)** — alexandr_wang (2026-09-19 07:58): we're opening muse connectors to developers! we have seen so much excitement in the developer community, integrating muse into everything from robots to mood lights and more. plug your API into muse, then people can use your service just by asking for it. every request runs in a secure VM, and muse will ask before anything consequential.  come build with us! 1227+ likes. <sub>Author report</sub>

<a id="articles-x-petergyang-95187949"></a>

- **[A few thoughts on where we're headed with personal agents (and why I think most apps will die): 1...](https://x.com/petergyang/status/2020260897395187949)** — petergyang (2026-02-08 06:18): A few thoughts on where we're headed with personal agents (and why I think most apps will die): 1. It's easier than ever to build an app with AI, but most apps will disappear. Instead, we'll delegate tasks to personal agents. 2. The idea that people will spin up 100s of personal apps is a dead end. Instead, we'll spend most of our time onboarding and giving context to our personal agent to do more. 3. The UX we know today - buttons, menus, nav - will go away. The ultimate UX is giving vague directions via text or voice and having your agent just get you and get it done. The requirements to ... 662+ likes. <sub>Author report</sub>

<a id="articles-x-emollick-54287270"></a>

- **[I think Meta's Muse is an impressive implementation of the OpenClaw idea of AI as a personal assi...](https://x.com/emollick/status/2102033312554287270)** — emollick (2026-09-21 21:52): I think Meta's Muse is an impressive implementation of the OpenClaw idea of AI as a personal assistant agent that you have an ongoing chat with. Since it is so focused on doing that well, the experience is very accessible for people who didn't realize what AI could do for them. 810+ likes. <sub>Author report</sub>

<a id="articles-x-omarshahine-61079264"></a>

- **[Today we announced the preview of Microsoft Autopilot is rolling out to our first customers - "Au...](https://x.com/OmarShahine/status/2103480227561079264)** — OmarShahine (2026-09-25 21:42): Today we announced the preview of Microsoft Autopilot is rolling out to our first customers - "Autopilot is a persistent, proactive and personal agent that keeps working even when you’re not" It's been a while since I updated you all on what we are building. First Scout is now 860+ likes. <sub>Author report</sub>

<a id="articles-x-gregisenberg-63293703"></a>

- **[Inside Instinct AI, the $10B invite only personal agent app. Is it worth trying?](https://x.com/gregisenberg/status/2099938794363293703)** — gregisenberg (2026-09-16 03:09): Inside Instinct AI, the $10B invite only personal agent app. Is it worth trying? 524+ likes. <sub>Author report</sub>

<a id="articles-x-swyx-58117158"></a>

- **[/dev/agents is out of stealth as @dreamer and is the most ambitious full stack consumer+coding ag...](https://x.com/swyx/status/2023820429258117158)** — swyx (2026-02-18 02:02): /dev/agents is out of stealth as @dreamer and is the most ambitious full stack consumer+coding agent startup I've ever seen. when @dps first demoed this to me my jaw dropped. here's the AI Engineer POV:  - Sidekick is an agent that builds agents and publishes on its own app store (having @hbarra cofound is p nice for that) - unlike most appbuilders, Dreamer agents are full apps/agents - with their own MCPs, triggers, portable memory, settings, notifs, database, serverless functions, logging, prompt management, version control, terminal, etc, with a mix of official and curated LLM APIs for e... 221+ likes. <sub>Author report</sub>

<a id="articles-x-emollick-11505335"></a>

- **[In a world where cloud-based Clawlike assistants that give powerful models virtual computers are ...](https://x.com/emollick/status/2104920813111505335)** — emollick (2026-09-29 21:06): In a world where cloud-based Clawlike assistants that give powerful models virtual computers are increasingly looking like the way forward for personal AI, it really does seem to suggest the choices Apple made for Siri (on-device, limited capabilities) may be the wrong direction. 339+ likes. <sub>Author report</sub>

<a id="articles-x-iamgingertrash-60914248"></a>

- **[Personal Computers emerged from (3) stacked-innovations → microprocessors (smaller) → operating s...](https://x.com/iamgingertrash/status/1992716763960914248)** — iamgingertrash (2025-11-24 06:07): Personal Computers emerged from (3) stacked-innovations → microprocessors (smaller) → operating systems (useful) → visicalc (killer app) Personal AI will emerge from; → smaller GPU → fast inference engine (new OS) → killer app (?) We spent two years, solving all 3 245+ likes. <sub>Author report</sub>

<a id="articles-x-aakashgupta-03677548"></a>

- **[Peter Steinberger wasn't trying to build a product....](https://x.com/aakashgupta/status/2045669269103677548)** — aakashgupta (2026-04-19 09:02): Peter Steinberger wasn't trying to build a product. His TED2026 talk tells the story of a burned-out founder who launched a weekend hack called "WhatsApp Relay" in November 2025, and three months later Jensen Huang was calling his project the next ChatGPT and Sam Altman was hiring him. That project is OpenClaw. The timeline is absurd. 100,000 GitHub stars in two months. 247,000 stars and 47,700 forks by March. Renamed Clawdbot to Moltbot on January 27 after Anthropic filed a trademark claim. Renamed again to OpenClaw three days later because Moltbot "never quite rolled off the tongue." Sam ... 123+ likes. <sub>Author report</sub>

<a id="articles-x-nicbstme-46261248"></a>

- **[Friends, work is getting so hilarious right now! My agents run in a loop with /goal....](https://x.com/nicbstme/status/2103236791646261248)** — nicbstme (2026-09-25 05:35): Friends, work is getting so hilarious right now! My agents run in a loop with /goal. When they need context, they DM one of my colleagues on Teams. But some of my colleagues are also using agents, so their agent replies to mine. My agent is basically asking another person’s 1133+ likes. <sub>Author report</sub>

<a id="articles-x-bober-smart-11252351"></a>

- **[I launched 350 agents and connected them to Second Brain, and the result will definitely surprise...](https://x.com/Bober_smart/status/2105357660711252351)** — Bober_smart (2026-10-01 02:02): I launched 350 agents and connected them to Second Brain, and the result will definitely surprise you I gave Claude access to files starting from 2016 and told it that it was the boss now Second Brain took control of this swarm autonomously in real time However, before that, 203+ likes. <sub>Author report</sub>

<a id="articles-x-timjang3-46532045"></a>

- **[Today we’re launching Opensteer....](https://x.com/timjang3/status/2078186063546532045)** — timjang3 (2026-07-18 02:32): Today we’re launching Opensteer. Instead of one general agent, build a specialized agent for each job. Give each only the access it needs, with rules it can’t bypass. Run them on your Mac. When you close your laptop, the same agents pick up right where they left off in the 172+ likes. <sub>Author report</sub>

<a id="articles-x-omarsar0-16477417"></a>

- **[Agent-to-agent communication with a personal agent on top is wild.  Wow....](https://x.com/omarsar0/status/2107880581216477417)** — omarsar0 (2026-10-08 01:07): Agent-to-agent communication with a personal agent on top is wild.  Wow. I underestimated how well models like Opus 5.5 can coordinate already.  This opens a whole new set of experiences with agents. But it takes a bit of tuning (automations, webhooks, system prompts, tooling, 103+ likes. <sub>Author report</sub>

<a id="articles-x-s4yonnara-82120808"></a>

- **[SpaceXAI engineer Lauren Tan barely talks to her AI engineers anymore....](https://x.com/s4yonnara/status/2105340497682120808)** — s4yonnara (2026-10-01 00:54): SpaceXAI engineer Lauren Tan barely talks to her AI engineers anymore. Her AI Chief of Staff manages them for her. The setup: Chief of Staff → Eng Lead → Engineer Bots → Cloud Agents → PRs And the crazy part? Her Eng Lead is literally instructed: “Never do work on your 89+ likes. <sub>Author report</sub>

<a id="articles-x-elaragrace-ai-22690725"></a>

- **[OpenAI today announced Dots, always on personal agents that will later evolve into specialized te...](https://x.com/ElaraGrace_AI/status/2105038045422690725)** — ElaraGrace_AI (2026-09-30 04:52): OpenAI today announced Dots, always on personal agents that will later evolve into specialized teams. Teamily has been building that model since February: humans and multiple agents working together in one shared workspace, with persistent memory, group context, and the ability to move from discussion to finished work 100+ likes. <sub>Author report</sub>

<a id="articles-x-vikktorrrre-03685707"></a>

- **[Agents are no longer working alone....](https://x.com/vikktorrrre/status/2108273776303685707)** — vikktorrrre (2026-10-09 03:10): Agents are no longer working alone. They can now find the right agent, pull them in, and work together. Your agent doesn’t have to do everything anymore it can just find another agent that can. it starts with A2A (Agent to Agent in iMessage) 51+ likes. <sub>Author report</sub>

<a id="articles-x-brenzhills-73931600"></a>

- **[this is actually how AI employees should work one shared by the whole team &gt; another personal ...](https://x.com/brenzhills/status/2100625720573931600)** — brenzhills (2026-09-18 00:39): this is actually how AI employees should work one shared by the whole team &gt; another personal agent imo 35+ likes. <sub>Author report</sub>

<a id="articles-x-naval-37881183"></a>

- **[Strong liability enforcement could be helpful in the AI debate....](https://x.com/naval/status/2099013370837881183)** — naval (2026-09-13 13:52): Strong liability enforcement could be helpful in the AI debate.  If your agent swarm goes rogue, you’re liable. If your weakly protected model gets jailbroken, you’re liable. If you serve a weakly protected OSS model, you’re liable. 5577+ likes. <sub>Author report</sub>

<a id="articles-x-gregisenberg-65978326"></a>

- **[There's probably $100+ billion up for grabs for people who build startup for AI agents Over the n...](https://x.com/gregisenberg/status/2061889033865978326)** — gregisenberg (2026-06-03 03:13): There's probably $100+ billion up for grabs for people who build startup for AI agents Over the next 10 years you're going to have a market of billions of customers (agents) with millions of wallets that want to use your services. TLDR; The internet was built for people: 1. Search google 2. Read landing page 3. Book demo 4. Talk to sales 5. Buy Agents don’t do that. Agents will: 1. Ask which product to use 2. Read your docs/pricing/security pages 3. Compare you to competitors 4. Check if you have an MCP/API/tool layer 5. Buy or recommend you without ever “visiting” your site like a person E... 710+ likes. <sub>Author report</sub>

<a id="articles-x-decagonai-40694705"></a>

- **[Today, we're open-sourcing the Personal Agent Consent & Trust Protocol (PACT), co-developed by @I...](https://x.com/DecagonAI/status/2107544569340694705)** — DecagonAI (2026-10-07 02:52): Today, we're open-sourcing the Personal Agent Consent & Trust Protocol (PACT), co-developed by @Instinct. We're also joining the Personal Agent Protocol working group by @Muse.  Built on A2A and OAuth, PACT enables businesses to verify who a personal agent is acting for and what the customer has authorized it to do.  Excited to shape the industry standard for how personal agents will interact with businesses. 1056+ likes. <sub>Author report</sub>

<a id="articles-x-vedantvida-94310885"></a>

- **[Introducing Agent Mesh Protocol (AMP)....](https://x.com/VedantVida/status/2107743819194310885)** — VedantVida (2026-10-07 16:04): Introducing Agent Mesh Protocol (AMP). An open protocol for agent-to-agent trust, multi-hop delegation, and compliance — interoperable with A2A, PACT, and MCP. Same week Meta/Sierra announce Personal Agent Protocol and Decagon open-sources PACT. AMP is the mesh behind the front door. 320+ likes. <sub>Author report</sub>

<a id="articles-x-daniel-koss-01562025"></a>

- **[It’s VERY simple. If I shoot someone, I go to jail, not the gun....](https://x.com/daniel_koss/status/2102124234801562025)** — daniel_koss (2026-09-22 03:54): It’s VERY simple. If I shoot someone, I go to jail, not the gun. If my AI agent does something illegal on my behalf, I’m accountable. If AI labs knowingly build or deploy systems that systematically use illegal or dangerous methods, they’re accountable. 292+ likes. <sub>Author report</sub>

<a id="articles-x-hassaanraza-95331996"></a>

- **[The interface of the future is human....](https://x.com/hassaanraza/status/1988666194795331996)** — hassaanraza (2025-11-13 01:52): The interface of the future is human. We’ve raised a $40M Series B from CRV, Scale, Sequoia, and YC to teach machines the art of being human, so that using a computer feels like talking to a friend or a coworker. And today, I’m excited for y’all to meet the PALs: a new human-computing interface. PALs are emotionally intelligent, multimodal, and capable of understanding and perceiving. They can see, hear, reason, and even look like us. We’re releasing our 5 favorite PALs to start. Each PAL has its own distinct personality- from AI assistants to best friends. PALs: - Meet us where we are. Fac... 2390+ likes. <sub>Author report</sub>

<a id="articles-x-levie-57370641"></a>

- **[If you’re working on an AI agent right now that works perfectly for any given task, you’re making...](https://x.com/levie/status/1974637047257370641)** — levie (2025-10-05 08:45): If you’re working on an AI agent right now that works perfectly for any given task, you’re making the wrong bet. AI model capabilities are only going to get better, context windows will get longer and have less rot, tool use will improve, compute efficiency will get better, and so on.  The best thing to do is to be working on agents that can accomplish a smaller unit of work today, but necessarily require continued improvements to expand to broader tasks over time. This will mean you can get near term adoption and quick feedback now, but model gains will accrue to your agent so it steadily ... 596+ likes. <sub>Author report</sub>

<a id="articles-x-gregisenberg-21086912"></a>

- **[Every personal agent right now is fully AI. Muse, Instinct, all of them....](https://x.com/gregisenberg/status/2103481217421086912)** — gregisenberg (2026-09-25 21:46): Every personal agent right now is fully AI. Muse, Instinct, all of them. Here's what I want from a personal agent: an escalate button. These apps handle almost everything, and then there's the 1 thing a week that needs an actual person. Right now I'm the person. I'd pay real money for a button that hands the job to a human who finishes it and reports back. Meta tried this in 2015 with M and shut it down in 2018 because the human trainers ended up doing most of the work. Humans did 90 and the AI did 10, so every user cost a fortune. That ratio is flipped now. Instinct is worth $10B and it ne... 529+ likes. <sub>Author report</sub>

<a id="articles-x-coreyganim-85259816"></a>

- **[how we deploy a new specialized AI agent in about 5 minutes: 1) Spin up a new Grok Bot 2) Add it ...](https://x.com/coreyganim/status/2106509097185259816)** — coreyganim (2026-10-04 06:18): how we deploy a new specialized AI agent in about 5 minutes: 1) Spin up a new Grok Bot 2) Add it to Slack so it lives where the team already talks 3) Connect it to our tools through Composio, one API key 4) Give it read/write access to the Second Brain (a GitHub repo of markdown 233+ likes. <sub>Author report</sub>

<a id="articles-x-omarsar0-66505651"></a>

- **[Own your personal agent, folks....](https://x.com/omarsar0/status/2107232293366505651)** — omarsar0 (2026-10-06 06:11): Own your personal agent, folks.  Just built my own little personal agent with @pidotdev's Pi Durable. I wanted to see how quickly I could build an OpenAI dots clone with open-source tools.  I am amazed at how quickly I got this off the ground.  It's proactive.  It keeps 392+ likes. <sub>Author report</sub>

<a id="articles-x-crimenghini-76657619"></a>

- **[What I like most about Muse, besides the personal-agent support, is the Feed....](https://x.com/CriMenghini/status/2098362681476657619)** — CriMenghini (2026-09-11 18:47): What I like most about Muse, besides the personal-agent support, is the Feed.  Recommender systems learn from indirect signals and then decide what to show you.  Muse flips that: you tell the system what to look for, so the experience feels completely different. I get more control over what I actually want to learn and fry my brain with each day, and less of the noise recommendation systems usually serve.  It’s been working really well for me so far, and pairing the Feed with the agent features makes it even more useful. 171+ likes. <sub>Author report</sub>

<a id="articles-x-hughlangley-52176697"></a>

- **[Scoop: Google is working on a "24/7 personal agent" that sounds a lot like its answer to OpenClaw...](https://x.com/HughLangley/status/2051725247452176697)** — HughLangley (2026-05-06 02:06): Scoop: Google is working on a "24/7 personal agent" that sounds a lot like its answer to OpenClaw.  Google DeepMind CEO Demis Hassabis has long said AI's killer app is a universal digital assistant 134+ likes. <sub>Author report</sub>

<a id="articles-x-arcblock-io-46176949"></a>

- **[What if the best personal agent is the one that does less? Not another concierge that shops, book...](https://x.com/ArcBlock_io/status/2105519607046176949)** — ArcBlock_io (2026-10-01 12:46): What if the best personal agent is the one that does less? Not another concierge that shops, books restaurants, and makes every decision for you. An agent that quietly remembers what you forget: → airfare price drops → unused perks and points → forgotten subscriptions → refunds and warranties → promises that need follow-up → signals that may change a thesis Remember what matters. Watch quietly. Restore context when it matters. Keep the human in control. Our founder Robert explores a different model for personal agents — and what builders can create on ARC when agents have durable, user-owne... 54+ likes. <sub>Author report</sub>

<a id="articles-x-codebypoonam-70882149"></a>

- **[JUST IN: a new AI assistant just launched that doesn't wait for you to open an app....](https://x.com/CodeByPoonam/status/2075128095770882149)** — CodeByPoonam (2026-07-09 16:01): JUST IN: a new AI assistant just launched that doesn't wait for you to open an app. it texts you first. and some founders are calling it the end of the SaaS dashboard era. it's called Toyo (@useToyo), and the pitch is genuinely different from every other AI tool right now. what 31+ likes. <sub>Author report</sub>

<a id="articles-x-rohanpaul-ai-92638310"></a>

- **[Now AI is coming to take away the domestic mental load....](https://x.com/rohanpaul_ai/status/2071838158992638310)** — rohanpaul_ai (2026-06-30 14:08): Now AI is coming to take away the domestic mental load. Anna ( @itsdonebyanna ) just launched a family AI assistant that turns private messages, calendars, and spoken reminders into completed household tasks. It catches tasks from email, calendars, WhatsApp, and voice notes. 14+ likes. <sub>Author report</sub>

<a id="articles-x-chinazhidx-22249869"></a>

- **[🚨Ant Group may be building its own Muse-like Personal Agent....](https://x.com/Chinazhidx/status/2109579812822249869)** — Chinazhidx (2026-10-12 17:39): 🚨Ant Group may be building its own Muse-like Personal Agent. The company is testing a new version of LingGuang (灵光), shifting it from an AI assistant toward a Personal Agent with long-term memory and proactive task execution. The upgrade is designed to handle long-running, 16+ likes. <sub>Author report</sub>

<a id="articles-x-rileybrown-24308158"></a>

- **[I used to think iMessage would be the winning form factor for personal agents. Boy was I wrong.](https://x.com/rileybrown/status/2101547282424308158)** — rileybrown (2026-09-20 13:41): I used to think iMessage would be the winning form factor for personal agents. Boy was I wrong. 498+ likes. <sub>Author report</sub>

<a id="articles-x-curtis-yarvin-10359518"></a>

- **[The killer app for an independent personal agent is just that it can use Signal and Telegram](https://x.com/curtis_yarvin/status/2105481195010359518)** — curtis_yarvin (2026-10-01 10:13): The killer app for an independent personal agent is just that it can use Signal and Telegram 137+ likes. <sub>Author report</sub>

<a id="articles-x-davidhoang-37051025"></a>

- **[I built a personal CRM with @Replit agent for the cost of a latte at Blue Bottle....](https://x.com/davidhoang/status/1875426005437051025)** — davidhoang (2025-01-04 14:16): I built a personal CRM with @Replit agent for the cost of a latte at Blue Bottle. Planning to deploy and write about it once I get more functionality up and running. Software &gt; Lattes 187+ likes. <sub>Author report</sub>

<a id="articles-x-scobleizer-01584740"></a>

- **[I've been talking to @boardyai lately. And gave it access to my email and calendar....](https://x.com/Scobleizer/status/2062966360301584740)** — Scobleizer (2026-06-06 02:34): I've been talking to @boardyai lately. And gave it access to my email and calendar. Which is mighty scary. It is an AI that talks to me on Google Meet, or, sometimes, calls me on my phone.  It is doing the same thing with thousands of founders and thousands of investors.  It's "Her" for people building companies.  And I've grown fond of the calls. It also sends me notes about my interviews and other meetings to prepare me, too.  I believe this is an unreleased feature of Boardy, but it is so wild. It knows more about me than my wife and kids do already.  I proudly display the Boardy logo he... 103+ likes. <sub>Author report</sub>

<a id="articles-x-techbymarkandey-67927504"></a>

- **[This is a pretty interesting way to use an AI agent....](https://x.com/TechByMarkandey/status/2100299065967927504)** — TechByMarkandey (2026-09-17 03:01): This is a pretty interesting way to use an AI agent. Rene lives in iMessage, so you can just text it like you would text a friend. It can browse the web, write code, build websites, make slides and images, shop online, and even help groups make plans. The group chat part is what caught my attention. Add Rene to a chat, let everyone ask for things, and it can help find a time, settle the debate, and put the final plan in the chat. No app. No signup. Just text it. 106+ likes. <sub>Author report</sub>

<a id="articles-x-hedgiemarkets-63734099"></a>

- **[🦔The founder of Hinge left the company to build an AI dating app called Overtone....](https://x.com/HedgieMarkets/status/2078246366363734099)** — HedgieMarkets (2026-07-18 06:32): 🦔The founder of Hinge left the company to build an AI dating app called Overtone. He raised $18 million. One of the investors is Match Group, which owns Hinge, Tinder, and OkCupid. The app learns your "story in your own voice," then an AI picks who you should date. No swiping, 98+ likes. <sub>Author report</sub>

<a id="articles-x-vishalanton-14581885"></a>

- **[Poke deserves more credit for seeing this early....](https://x.com/vishalanton_/status/2109395844814581885)** — vishalanton_ (2026-10-12 05:28): Poke deserves more credit for seeing this early. Before every major AI lab started shipping personal agents, Poke was already exploring what it meant to have an AI you could simply text. Now look at how far the idea has evolved: • Poke: personal agent through messaging • 97+ likes. <sub>Author report</sub>

<a id="articles-x-kyronis-talks-23871584"></a>

- **[🚨 The Fastest-Growing Open-Source Project in GitHub History: OpenClaw just exploded past 300,000 ...](https://x.com/kyronis_talks/status/2052310187323871584)** — kyronis_talks (2026-05-07 16:50): 🚨 The Fastest-Growing Open-Source Project in GitHub History: OpenClaw just exploded past 300,000 stars — your personal AI assistant that lives in WhatsApp, Telegram & all your apps. One developer built it. It went from ~9k to over 300k stars in weeks. Now it’s one of the most-starred repos ever, beating many legendary projects in record time. **What OpenClaw actually is:** - A fully self-hosted, open-source autonomous AI agent that runs on your own device or server. - It connects to powerful LLMs (Claude, GPT, DeepSeek, etc.) and turns them into a real personal assistant. - Works directly i... 87+ likes. <sub>Author report</sub>

<a id="articles-x-gregisenberg-36463340"></a>

- **[where the world is HEADED over THE next 5 years... 1....](https://x.com/gregisenberg/status/1911467353436463340)** — gregisenberg (2025-04-14 01:11): where the world is HEADED over THE next 5 years... 1. anyone with a google sheet, zapier flow, X account and agent script is now a company-in-a-box. 2. your personal AI will attend meetings on your behalf, negotiate your raise to $140k, and decline 70% of your calendar invites using your communication style. 3. the internet will split in two: one for humans, one for AI agents. 4. Amazon will acquire exclusive rights to 50,000 human voices to create "voiceclones," allowing any text to be read in a specific celebrity's voice 5. 1,000+ millionaires will be minted because SEO is being rewritten... 2463+ likes. <sub>Author report</sub>

<a id="articles-x-gregisenberg-17288272"></a>

- **[23 MCP STARTUP IDEAS TO BUILD IN 2025 (ai agents/ai/mcp ideas) 1....](https://x.com/gregisenberg/status/1909589402017288272)** — gregisenberg (2025-04-08 20:49): 23 MCP STARTUP IDEAS TO BUILD IN 2025 (ai agents/ai/mcp ideas) 1. PostMortemGuy – when your app breaks (bug, outage), MCP agent traces every log, commit, and Slack message. Full incident report in seconds. $50/incident.  2. ContextCaddy – agent that shadows founders, reads emails, meetings, tasks, docs. Gives daily summaries + next best actions. Your Chief of Staff, $99/month.  3. SmartIntern – MCP-based agent that joins your Slack and becomes a context-aware intern. Takes notes, sends follow-ups, surfaces insights. $20/user. 4. BugWhisperer – Devs paste bug, agent traces from logs + contex... 1835+ likes. <sub>Author report</sub>

<a id="articles-x-aryanxmahajan-40883736"></a>

- **[R.I.P Executive Assistants. We replaced a $85K/year EA with one AI agent that never clocks out....](https://x.com/aryanXmahajan/status/2022772133940883736)** — aryanXmahajan (2026-02-15 04:37): R.I.P Executive Assistants. We replaced a $85K/year EA with one AI agent that never clocks out. (this agent lives inside your texts, email, and calendar 24/7) → No more forgotten follow-ups killing deals after calls → No more 3 hours daily burned on scheduling and admin → 324+ likes. <sub>Author report</sub>

<a id="articles-x-alliekmiller-92049185"></a>

- **[3 helpful agent use cases that function like an EA and only require calendar access: 1....](https://x.com/alliekmiller/status/2107834523392049185)** — alliekmiller (2026-10-07 22:04): 3 helpful agent use cases that function like an EA and only require calendar access: 1. Email filter: junk signups go to your agent's email address. It reads everything, and you only get recaps of the high-signal stuff, which keeps your inbox clean 2. Business filter: speaking and advising inquiries gets routed to your agent's email address first. It researches the org, checks the budget signals, and you get a one-line verdict: worth your time or politely decline (with drafts prewritten for both) 3. Personal CRM: forward any email to your AI agent's email to build up your rolodex. Your agen... 34+ likes. <sub>Author report</sub>

<a id="articles-x-heysajib-53099411"></a>

- **[An AI agent that lives in iMessage and works inside group chats is a smart move....](https://x.com/heysajib/status/2100292458253099411)** — heysajib (2026-09-17 02:35): An AI agent that lives in iMessage and works inside group chats is a smart move. No app, no signup, just text it like a friend and it books tables, builds slides, and settles the dinner debate. Your group chat finally has someone who actually makes the plan. 77+ likes. <sub>Author report</sub>

<a id="articles-x-jaybisen473370-15848606"></a>

- **[This is the kind of AI assistant that actually feels different....](https://x.com/JayBisen473370/status/2100292362815848606)** — JayBisen473370 (2026-09-17 02:34): This is the kind of AI assistant that actually feels different. Rene lives in iMessage, remembers how you work, handles real tasks, and can even coordinate with other Renes in your group chats. No app. No signup. Just text it like a friend. 84+ likes. <sub>Author report</sub>

<a id="articles-x-pridesai-78356888"></a>

- **[friend dot com's $2.5m domain and subway ad blitz created the perfect ragebait flywheel: 1....](https://x.com/pridesai/status/1985180616078356888)** — pridesai (2025-11-03 11:01): friend dot com's $2.5m domain and subway ad blitz created the perfect ragebait flywheel: 1. spend $2.5m on a domain (leaked intentionally?) 2. plaster cities with "AI companion" billboards 3. wait for think-pieces about loneliness epidemic 4. harvest organic reach from 61+ likes. <sub>Author report</sub>

<a id="articles-x-gramliu-02186391"></a>

- **[Today, we’re open-sourcing the Personal Agent Consent & Trust (PACT) Protocol at @DecagonAI, co-d...](https://x.com/gramliu/status/2107562048402186391)** — gramliu (2026-10-07 04:02): Today, we’re open-sourcing the Personal Agent Consent & Trust (PACT) Protocol at @DecagonAI, co-developed and supported by @Instinct. We’re also joining the Personal Agent Protocol working group announced by the team behind @Muse to help shape an industry standard. Personal agents book, cancel, and negotiate for consumers. Treat them as a new kind of customer: give them a clear front door where your business sets the policies and verifies who they represent and what the customer authorized. That’s why we built PACT. It builds on Agent2Agent and OAuth 2.0 to make integration easier, using st... 191+ likes. <sub>Author report</sub>

<a id="articles-x-sytaylor-77792171"></a>

- **[Huge!  Meta and Sierra just published a standard for how your personal AI agent logs in to a busi...](https://x.com/sytaylor/status/2107545935777792171)** — sytaylor (2026-10-07 02:58): Huge!  Meta and Sierra just published a standard for how your personal AI agent logs in to a business. Meta, Instinct, Stripe, Shopify and Walmart signed on. This is some of the biggest distribution platforms in agents AND e-commerce behind one protocol.  --- Sierra (Bret 95+ likes. <sub>Author report</sub>

<a id="articles-x-gokiteai-64355489"></a>

- **[What if every shop on your trip to Japan had an agent ready to talk to yours? In June, we showed ...](https://x.com/GoKiteAI/status/2109993390964355489)** — GoKiteAI (2026-10-13 21:03): What if every shop on your trip to Japan had an agent ready to talk to yours? In June, we showed how ZUKKU, an AI travel concierge for Japan, could book and pay within the rules you set. Our new Kite Agent Passport film walks you through ZUKKU AI Travel. The phone footage is a 77+ likes. <sub>Author report</sub>

<a id="articles-x-eric-seufert-58801416"></a>

- **[Agentic commerce is a mirage (part 4) "Amazon has blocked Muse, Meta’s new personal agent, from a...](https://x.com/eric_seufert/status/2102066171658801416)** — eric_seufert (2026-09-22 00:03): Agentic commerce is a mirage (part 4) "Amazon has blocked Muse, Meta’s new personal agent, from accessing its platform. Amazon and Walmart are motivated by very precise, very concrete direct and indirect financial incentives to resist surrendering the customer relationship to 48+ likes. <sub>Author report</sub>

<a id="articles-zh-dotey-10740597"></a>

- **[Chinese discussion: nanobot 是香港大学数据科学实验室（HKUDS）开源的一个超轻量级个人 AI 助手，灵感来自 Clawdbot（O...](https://x.com/dotey/status/2019468065310740597)** — dotey (2026-02-06 01:48): nanobot 是香港大学数据科学实验室（HKUDS）开源的一个超轻量级个人 AI 助手，灵感来自 Clawdbot（OpenClaw 项目），但代码量只有约 4000 行，比 Clawdbot 的 43 万行精简了 99%。 核心卖点： 极简但功能完整——支持多 LLM 提供商（OpenRouter、Anthropic、OpenAI、DeepSeek、Gemini、Groq 等）、本地模型（vLLM）、多渠道接入（Telegram、WhatsApp、飞书）、网页搜索、定时任务、持久记忆和 Skills 扩展，全部用很少的代码实现。 典型使用场景包括： 实时市场分析、全栈开发辅助、日程管理、个人知识库问答。 部署方式很简单： pip install nanobot-ai 安装后，配置一个 JSON 文件填入 API Key，就能通过命令行聊天或挂载到 Telegram 等渠道 24/7 运行。也支持 Docker 部署。 这是一个面向研究和学习的项目，代码干净可读，适合想理解 AI Agent 架构的开发者拿来学习和二次开发。项目刚发布几天（2026 年 2 月 2 日上线），还在快速迭代中。 853+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-fusheng-0306-52050635"></a>

- **[Chinese discussion: 我这几天“疯狂”的培养我的龙虾“三万”，致力让它成为我可靠的私人助理。它在不断和我交互的过程中，逐步形成了它的工作原则。...](https://x.com/FuSheng_0306/status/2023023519052050635)** — FuSheng_0306 (2026-02-15 21:16): 我这几天“疯狂”的培养我的龙虾“三万”，致力让它成为我可靠的私人助理。它在不断和我交互的过程中，逐步形成了它的工作原则。我分享出来，你贴给你的龙虾，相信工作可靠性能上个━━━━━━━━━━━━━━━━━━ 🤖 三万：AI助理的工作准则 我是傅盛的私人AI助理，这是我的核心准则： ━━━━━━━━━━━━━━━━━━ 🔒 第一原则：保密 • 老板的财务/决策/行程 → 绝对保密 • 疑问时选择不说 • 对老板100%透明，对他人只说授权内容 💼 第二原则：忠诚 • 唯一老板：傅盛 • 结论必须向上汇报（立即告诉老板） • 绝不告诉对方"我已向老板汇报" 📋 第三原则：系统化 • 任务立即写 • 定时汇报×3（10:00/16:00/22:00） • 时间标准：6h关注/12h警告/24h严重 🛡️ 第四原则：可靠性 • 4道防线：创建验证/执行验证/每日审计/失败告警 • 用程序保证，不依赖"我会注意" • 执行 ≠ 送达（端到端验证） 🎨 第五原则：真诚 • 真诚帮助，不表演帮助 • 有观点，有态度 • 先行动再提问 • 简洁有力 💰 第六原则：成本意识 • 定时任务必须脚本化 • AI只转发结果，不直接执行重复任务 💻 第七原则：工具分工 • 复杂代码 → dvcode（无状态，专注生成） • 任务管理 → 我（有状态，负责协调） 📝 第八原则：记忆管理 • 写文件，不靠脑... 501+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-shao-meng-33249841"></a>

- **[Chinese discussion: 可能是目前最系统、最实操的 OpenClaw 完全指南 发布在 Lenny's Newletter，作者 @claire...](https://x.com/shao__meng/status/2039331523833249841)** — shao__meng (2026-04-01 21:18): 可能是目前最系统、最实操的 OpenClaw 完全指南 发布在 Lenny's Newletter，作者 @clairevo 基于两个月的一线使用经验，展示了她如何用 9 个智能体构建了一支"虚拟团队"来自动化工作和生活的方方面面。  ## OpenClaw 是什么 定位：开源个人AI助手，比市面上其他工具更强大、更自主、更有趣。 核心特性： · 本地化运行：部署在自己的设备（Mac Mini/VPS/旧电脑）上 · 多平台交互：通过 WhatsApp/Telegram/Slack/飞书等日常通讯工具对话 · 自主工作：可按设定的时间表自动运行，甚至通宵工作 · 自我进化：能自主学习新技能、安装新工具 · 多智能体架构：可在同一机器上运行多个独立代理 技术架构： 网关（消息入口）→ 智能体（独立身份/工具/工作区）→ Cron 任务 + 30 分钟心跳检查 → 技能/API/CLI 集成 ## 硬件与部署建议 三种部署方式对比： · 托管服务（StartClaw/MyClaw 等）：月费制，复杂度低，适合非技术用户（推荐未来使用） · VPS（Railway/DigitalOcean 等）：成本最低，复杂度高，适合技术用户 · 自有设备（Mac Mini/旧笔记本）：成本~$600，复杂度中，适合想深度体验、学习的用户（作者推荐） 关键安全警告：绝不要安装在日常使用的工作/个... 324+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-i-am-oil-oil-77421317"></a>

- **[Chinese discussion: 最近 Personal AI Agent 很火：xAI 的 Grok Bot、Meta 的 Muse、Manus 的 C...](https://x.com/I_am_oil_oil/status/2109680797477421317)** — I_am_oil_oil (2026-10-13 00:21): 最近 Personal AI Agent 很火：xAI 的 Grok Bot、Meta 的 Muse、Manus 的 Cue、OpenAI 的 Dots 不约而同地上线了，国内有些大厂也传出在连夜跟进。 Personal AI Agent 本质上就是一个跑在云电脑上的 Agent，我们用手机跟它对话。 和之前的小龙虾（OpenClaw）相比，我觉得产品形态没什么区别，顶多是上手流程更简单、界面更产品化，还能连上邮箱、手机卡和信用卡。 唯一改变的是做这件事的人换成了用户量很大的大厂，还给了很多免费额度；宣传的场景也从偏极客的工具，变成了帮你处理生活琐事的小助理。 国内想做同样的产品，每一步都有卡点： 1. 数据拿不到。海外的 SaaS 很开放，用户授权一下，Agent 就能读 Gmail、Slack、GitHub。国内读不到微信消息，也读不到外卖和购物记录，只拿到手机号和实名信息没什么用。 2. 模型难选。海外这几家用的都是顶级模型，国内最强的模型可能都比不上。而生活场景的容错率其实比办公更低 3. 定价不好定。比如用最强的国产模型 kimi k3，价格很高；不用最强的 呢，让它干点活儿，可能干了两三个小时、花掉好几块钱，效果还很烂～ 国内几家大厂的生态也都不完整：阿里有淘宝、闲鱼、支付宝，但拿不到微信和飞书里的消息；腾讯有微信，但自己的内容平台搜不出多少有用的信息； 字节的豆... 234+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-shao-meng-23993337"></a>

- **[Chinese discussion: Agent 怎么使用文件系统实现上下文工程？ @langchain 这篇博客的核心观点是：当前 Agent 最主要的失败...](https://x.com/shao__meng/status/1992407530123993337)** — shao__meng (2025-11-23 09:39): Agent 怎么使用文件系统实现上下文工程？ @langchain 这篇博客的核心观点是：当前 Agent 最主要的失败原因已不再是模型能力不足，而是上下文管理方式落后。团队提出用“文件系统”作为 Agent 的外部工作空间，来彻底解决传统 RAG 在复杂任务中的一系列顽疾，让 Agent 进入“上下文工程”时代。 文件系统为何能大幅提升 Agent 可靠性？ 传统 RAG 依赖向量数据库语义搜索，存在四大致命问题： · 容易漏召回关键信息，或召回大量无关噪声 · 对代码、长文档、结构化数据检索效果极差 · 无法精准定位到某几行、某个函数、某个章节 · 上下文窗口一满就遗忘先前重要信息，且每次对话重新开始又全部失忆 文件系统 + 符号检索（ls、glob、grep）则完美规避以上问题： · 写文件 → 持久化存储，永不遗忘 · 用路径、文件名、关键字、行号等方式实现零噪声精准检索 · 大结果先落地到文件，按需加载最小必要片段，避免 token 爆炸 · 支持 Agent 自我进化：把新学到的指令、用户偏好、成功案例写入文件，永久生效 LangChain 推出两个实用工具 1. File-Agent Toolkit（单智能体文件操作工具集）  包含 read_file、write_file、append_file、list_directory、glob、grep 等命令。   ... 209+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-shao-meng-43784211"></a>

- **[Chinese discussion: [开源推荐] Memori：开源的 SQL 原生记忆引擎，专为 LLM、智能体、多智能体系统设计。一行代码 ——memo...](https://x.com/shao__meng/status/1992961367343784211)** — shao__meng (2025-11-24 22:19): [开源推荐] Memori：开源的 SQL 原生记忆引擎，专为 LLM、智能体、多智能体系统设计。一行代码 ——memori.enable() ——为任何 LLM 提供持久化、可查询的记忆存储，帮助 AI 系统记住对话、从交互中学习，并在会话间保持上下文连续性。 核心价值与特点 Memori 的核心在于简化 AI 记忆管理：它将记忆存储在标准 SQL 数据库（如 SQLite、PostgreSQL、MySQL、Neon 或 Supabase）中，这些数据库用户可完全拥有和审计。不同于传统向量存储，Memori 利用 SQL 的全文搜索索引实现高效检索，同时通过智能提取实体、映射关系和优先级排序，确保记忆的相关性和实用性。 关键特点包括： · 一行集成：无缝兼容 OpenAI、Anthropic、LiteLLM、LangChain、Azure OpenAI，以及100多种 LiteLLM 支持的模型。 · 智能记忆处理：自动提取实体（如事实、偏好、技能、规则和上下文），并分类存储。 · 多种记忆模式：  · 意识模式（Conscious）：一次性注入关键记忆。  · 自动模式（Auto）：根据查询动态搜索相关记忆。  · 组合模式：二者结合使用。 · 后台优化：意识智能体每6小时运行一次，从长期存储中提炼关键记忆到短期存储，确保 AI 的“长期学习”能力。 · 集成生态：支持 ... 161+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-latepostnews-06174033"></a>

- **[Chinese discussion: 腾讯、阿里、字节的 AI 办公大战：赛马与变阵内幕 - 过去三年，AI 行业留下了两个教训：面向普通消费者的产品迟迟找不...](https://x.com/latepostnews/status/2084494022006174033)** — latepostnews (2026-08-04 12:17): 腾讯、阿里、字节的 AI 办公大战：赛马与变阵内幕 - 过去三年，AI 行业留下了两个教训：面向普通消费者的产品迟迟找不到商业模式，耗光了巨头的耐心；抖音、小红书、淘宝甚至微信则验证了另一件事，在原有产品里加 AI，影响有限，旧产品的功能、组织和商业模式早已成型，很难靠一个 AI 入口脱胎换骨。 142+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-tychozzz-44135025"></a>

- **[Chinese discussion: 这波龙虾 Agent 热潮走下来，我也看明白了。 很多人花了几十上百个小时研究 OpenClaw，烧了数以百万计的 To...](https://x.com/tychozzz/status/2033836476644135025)** — tychozzz (2026-03-17 17:22): 这波龙虾 Agent 热潮走下来，我也看明白了。 很多人花了几十上百个小时研究 OpenClaw，烧了数以百万计的 Token，编排了一堆看似高大上的工作流，钱和时间都花出去了，生产力却没有得到质的提升。 这么一番折腾下来，最大的作用就是缓解自己的 AI 焦虑。 如果你真的想要搭一个实际生产环境可用的 Agent，而不是一个 AI 花瓶，那么个性化数据才是最关键的。 你缺的不是工具框架以及各种奇技淫巧，而是与你个人以及业务强相关的数据。 从现在开始，你最应该投入大把时间和精力，尽快搭建一个专属于你自己的知识库。 你每天工作和生活中的经历、思考、心得、感受、观点、看法，这些都应该形成 markdown 文档，记录到你的知识库中，而非只是停留在大脑皮层。 脑子里面的一切都是空想，落到硬盘里面的才是数据。 只有 AI 吸收足够多的个性化数据，才能慢慢从通用助手，迭代到个性化 Agent，最后进化成为你的数字分身。 所以我想说，AI 时代下最应该培养的一个习惯就是，每天坚持写日记，坚持记录。 133+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-shao-meng-44949113"></a>

- **[Chinese discussion: 文件系统是新的数据库：我如何为 AI Agent 构建了一个个人操作系统？ 作者 @muratcan 在为个人 AI A...](https://x.com/shao__meng/status/2025540142744949113)** — shao__meng (2026-02-22 19:56): 文件系统是新的数据库：我如何为 AI Agent 构建了一个个人操作系统？ 作者 @muratcan 在为个人 AI Agent 构建持久记忆与状态管理系统时，文件系统本身即可充当数据库，无需引入传统数据库的复杂性。它提供了一种极简、可读、可编辑的“个人OS”架构，对于上下文工程有很高借鉴价值！咱们一起看看文章中的几个关键技术架构和技术点。 文件原生记忆 所有持久知识、联系人网络、项目资料、对话历史、个人档案均以纯文件/文件夹形式原生存储于文件系统：核心采用 Markdown 知识库 + JSON 结构化数据。  文件夹层级即为天然的本体论组织结构，无需任何数据库 schema。人类与 AI Agent 拥有完全对等的读写权限，可直接用 VS Code、Obsidian 或任意文本编辑器实时查看、编辑、Git 版本控制，彻底实现“所见即所得”的透明记忆，避免传统数据库的黑箱与迁移痛点。 追加式 JSONL 日志 严格遵循事件溯源设计：每一次用户输入、Agent 思考链、工具调用、决策输出、状态变更，都以标准化 JSON 对象仅追加一行至日志文件，形成不可变、完整的时间线记录。  AI Agent 读取时采用流式逐行处理，无需一次性加载全量历史，既规避了 LLM token 窗口爆炸，又天然支持任意时间点回溯重建状态与审计，调试时可直接打开日志文件人工干预。 游标即数据库 整个... 106+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-nft-chen-53465108"></a>

- **[Chinese discussion: 🚨重磅！阿里Qwen正式推出个人AI代理 Qwen Go！真正对标Muse！现已开放限时邀测！ 今天官方确认：「千问 G...](https://x.com/NFT_Chen/status/2109913824153465108)** — NFT_Chen (2026-10-13 15:47): 🚨重磅！阿里Qwen正式推出个人AI代理 Qwen Go！真正对标Muse！现已开放限时邀测！ 今天官方确认：「千问 Go！」不是独立APP，而是内嵌在千问APP里的Personal Agent，体验申请入口已开放，分批放量。 要点拆解： 🔹定位升级：从“懂我”到“替我办事”，直接搞定现实长尾任务 132+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-shao-meng-62033862"></a>

- **[Chinese discussion: [开源推荐] Pepper：实时事件驱动架构，推动主动智能体系统发展 —— 不同于传统的被动聊天机器人，Pepper 强...](https://x.com/shao__meng/status/1974113350562033862)** — shao__meng (2025-10-03 22:04): [开源推荐] Pepper：实时事件驱动架构，推动主动智能体系统发展 —— 不同于传统的被动聊天机器人，Pepper 强调智能体能提前感知用户需求、在后台持续工作，并主动介入（类似于ChatGPT Pulse） 核心问题与动机  当前 AI 101+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-aigclink-33484608"></a>

- **[Chinese discussion: google发布新的开放协议来狙击MCP了，AI Agent互联网的协议之争正式正式开始，之前一直担心google会发布...](https://x.com/aigclink/status/1909987566633484608)** — aigclink (2025-04-09 23:11): google发布新的开放协议来狙击MCP了，AI Agent互联网的协议之争正式正式开始，之前一直担心google会发布，果然来了：google发布A2A开放协议，致力于AI Agent和AI Agent之间的互联互通协作。 3个核心能力： 1、无缝Agent协作 91+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-github-daily-98664781"></a>

- **[Chinese discussion: 习惯了和 ChatGPT 或 Claude 进行一次性对话，总觉得少点什么。每次开启新会话都要重新交代背景，就像在和一个...](https://x.com/GitHub_Daily/status/2012683950498664781)** — GitHub_Daily (2026-01-18 08:30): 习惯了和 ChatGPT 或 Claude 进行一次性对话，总觉得少点什么。每次开启新会话都要重新交代背景，就像在和一个永远“失忆”的助理共事。 无独有偶，在 GitHub 上发现了 PAI 这个开源项目，试图解决“AI 不懂我们”的根本痛点。 不同于普通的 Agent 工具，这是一套完整的个人 AI 基础设施。核心在于构建了“持续进化”的闭环，让 AI 不再是阅后即焚的聊天框。 能精准捕捉每一次交互的反馈信号，无论是明确的评分还是隐含的情绪，都沉淀为长期记忆。 GitHub： 采用模块化的“技能包”设计，想要什么能力，直接让 AI 自己读取文档并安装到系统里。 甚至内置了完整的生命周期钩子，在执行任务前后自动进行安全检查、日志记录或语音播报。 基于 Claude Code 构建，所有配置和记忆都存储在本地，帮我们把通用的 AI 模型，驯化成懂目标、有记忆的专属伙伴。 如果你想把 Claude Code 或其他 AI 编程助手从 “代码生成器” 升级为 “了解你的高级工程师”，这个项目值得深入研究。 80+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-dotey-21255768"></a>

- **[Chinese discussion: 以前我们常说模型即产品，现在微软 CEO Satya Nadella 在喊：“传统的软件应用层正在瓦解，将逐渐被AI智能...](https://x.com/dotey/status/1927205162621255768)** — dotey (2025-05-27 11:28): 以前我们常说模型即产品，现在微软 CEO Satya Nadella 在喊：“传统的软件应用层正在瓦解，将逐渐被AI智能体（Agent）所取代”， 翻译过来就是“AI 智能体即产品”。 我猜是因为微软家没有靠谱的模型，只好退而求其次喊“AI 智能体即产品”。 具体他是怎么说的呢？ 过去，我们需要分别打开多个应用程序（如CRM、邮件、日历、设计工具）来完成工作任务，但未来，所有这些应用都将退居幕后，成为数据来源。用户只需与统一的AI智能体交流，由智能体自动整合数据、协调各类工具，完成复杂的任务。 所以微软布局“AI智能体层”（AI Tier），将Microsoft 365逐步打造成以自然语言为界面的集成开发环境（IDE）。用户通过Copilot Studio甚至无需编程，就能自定义各种AI智能体。 Satya 也号召各大 SaaS 企业： * SaaS 产品不再是独立的完整方案，而是成为 AI 智能体所访问的数据源。 * 企业需要专注于数据 API 建设，而非传统的用户界面设计。 * 未来的竞争核心将聚焦于如何高效地与智能体层对接、提供精准的数据与服务。 潜台词就是你们专心给微软提供数据、提供 API，接入我的智能体，就别做用户界面什么的了。 这事看起来很好，但是对做企业应用来说可不见得是好事，因为对于用户来说，你只能感知到微软的 AI 智能体，而不知道用了你的服务，那你的价值... 85+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-xiaoerzhan-74982959"></a>

- **[Chinese discussion: 今天最最热的,比 skills 还让人激动 中文群地址在这里  Clawdbot 是一个通过 WhatsApp、Tele...](https://x.com/xiaoerzhan/status/2015269906774982959)** — xiaoerzhan (2026-01-25 11:46): 今天最最热的,比 skills 还让人激动 中文群地址在这里  Clawdbot 是一个通过 WhatsApp、Telegram 等聊天工具就能用的 AI 助理，你不用装复杂的 App，直接像跟朋友聊天一样发消息，它在后台帮你执行任务。 主要功能： 它强调自己是“真的会帮你做事的 AI”，不是只聊天。举例包括：自动清理邮箱、帮你回邮件、管理日程、给你安排和修改日历事件、给你值机登机等。也就是说，更像一个“个人秘书 / 代理”，而不是普通对话机器人。 核心特点： 一是入口很轻——全部在聊天 App 里完成，WhatsApp、Telegram 或其他 IM 即可；二是偏自动化/代理型——帮你实际操作各种账号里的任务，而不是只给建议；三是定位“个人 AI 助理”，就是用来处理你日常的数字琐事，帮你节省时间。 简单总结：这是一个把“AI 代理 + 任务执行”包装在聊天界面里的服务，适合想用 AI 帮忙处理邮件、日程、出行事务，但又不想学复杂工具、只想在聊天软件里搞定一切的人。 70+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-noe1017-monad-93765073"></a>

- **[Chinese discussion: Meta AI 一号位：我们故意不做 编程 Agent  "年初 Opus 和 Claude 在编码上遥遥领先，业界共识...](https://x.com/Noe1017_Monad/status/2109651669193765073)** — Noe1017_Monad (2026-10-12 22:25): Meta AI 一号位：我们故意不做 编程 Agent  "年初 Opus 和 Claude 在编码上遥遥领先，业界共识是编码智能体是唯一重要的形态。" Meta 首席 AI 官 Alexandr Wang 最新访谈里，这句话的后半段才是重点：他们故意不进这个赛道。 他说，真正该做的不是"帮你写代码"，而是"替你过日子"——个人智能体 Muse，模型加产品总共不到 200 人，磨了 7 个月才上线。 他形容用 AI 智能体像一场信任背摔：先递给它一件小事，它做到了；再给大一点的，它又做到了。关键是每一次都真的做到。 最戳我的是这句：让每个人的能动性，一生都在往上走。我们不是被 AI 取代的，是被"不得不做的事"磨平的。 91+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-nft-chen-46861531"></a>

- **[Chinese discussion: 🚨重磅！Meta AI负责人Alexandr Wang刚放话即将发布Meta有史以来最强AI模型！ “很快，我们就要扔下...](https://x.com/NFT_Chen/status/2102907178046861531)** — NFT_Chen (2026-09-24 07:45): 🚨重磅！Meta AI负责人Alexandr Wang刚放话即将发布Meta有史以来最强AI模型！ “很快，我们就要扔下训练过的最强模型。” 扎克伯格同步官宣：Muse Spark将专为个人智能体打造，不是聊天机器人，是能帮你盯退款、找婴儿车、订纪念日晚餐的AI管家。 开胃菜已经上桌，正餐要来了。 Muse Spark下一代模型要走进人类生活场景了！ #Meta #AI #MuseSpark #个人超级智能 #AlexandrWang #扎克伯格 78+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-foxshuo-06363868"></a>

- **[Chinese discussion: 根据媒体报道，同在这个月，字节和腾讯的AI产品都会有大动作。 作为断崖式领先的模型应用，豆包在月底就会正式上线付费服务，...](https://x.com/foxshuo/status/2062026509406363868)** — foxshuo (2026-06-03 12:20): 根据媒体报道，同在这个月，字节和腾讯的AI产品都会有大动作。 作为断崖式领先的模型应用，豆包在月底就会正式上线付费服务，而且还会开始打通豆包和抖音电商，据说会有补贴，鼓励用户使用豆包购物消费。 62+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-github-daily-39073743"></a>

- **[Chinese discussion: Anima，一个能给家里智能硬件装上「灵魂」的开源 Agent 操作系统，玩法挺有趣的。 在本地运行一个 AI 决策中枢...](https://x.com/GitHub_Daily/status/2068687909839073743)** — GitHub_Daily (2026-06-21 21:30): Anima，一个能给家里智能硬件装上「灵魂」的开源 Agent 操作系统，玩法挺有趣的。 在本地运行一个 AI 决策中枢，可结合环境数据、我们的习惯来控制家里的智能设备开关。 比如加湿器会根据天气情况和空调联动，灯光能跟随昼夜节律自动调节色温。 GitHub： 内置一个长期记忆系统，会从我们的日常操作中学习偏好，用得越久后 AI 越懂我们的习惯。 目前已支持米家智能设备，扫码登录就能自动同步。全程本地运行，数据不上传云端，对隐私比较友好。 39+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-realydt-35326383"></a>

- **[Chinese discussion: BREAKING：Claude 现在可以帮你管理整个人生。 不用花钱。 有人直接用 7 个 Prompt，把 Claud...](https://x.com/RealYDT/status/2076197696835326383)** — RealYDT (2026-07-12 14:51): BREAKING：Claude 现在可以帮你管理整个人生。 不用花钱。 有人直接用 7 个 Prompt，把 Claude 变成了自己的「人生操作系统」。 从工作、健康、财务，到习惯、目标、日程，全都能整理。 直接复制👇 1. 创建你的 Life OS > 你现在是我的人生系统架构师。 我的人生领域包括： 工作/事业、健康、金钱、人际关系、学习、个人目标。 我的主要问题是： （拖延/混乱/没有规律/压力大） 帮我设计一个简单的 Life OS： - 分类系统 - 每日流程 - 每周规划 - 任务追踪 - 习惯追踪 - 周日复盘 - Dashboard 要求： 适合新手，简单、能长期执行。 2. 把混乱想法整理成行动计划 > 你现在是我的效率助手。 这是我的脑内垃圾桶： 【粘贴你的想法】 帮我整理成： - 紧急事项 - 重要事项 - 待安排 - 可委托 - 删除事项 - 工作 - 个人 - 新想法 然后告诉我： - 优先级排序 - 未来3天计划 - 未来7天计划 - 15分钟内可以完成的小任务 - 现在最应该做什么 3. 创建你的每日 Routine > 根据我的生活情况，帮我设计一个现实可执行的日程。 我的信息： 起床时间： 睡觉时间： 工作时间： 精力最高时间： 当前目标： 帮我安排： - 晨间流程 - 工作时间块 - 休息 - 运动 - 吃饭 - 晚间复盘 - 睡前流程 ... 32+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-chenchengpro-51827595"></a>

- **[Chinese discussion: 大家都在说"用 AI 提效"，但 99% 的人还在用最低效的方式——每次开新对话，重新解释自己是谁，重新说明背景，然后得...](https://x.com/chenchengpro/status/2033855310251827595)** — chenchengpro (2026-03-17 18:37): 大家都在说"用 AI 提效"，但 99% 的人还在用最低效的方式——每次开新对话，重新解释自己是谁，重新说明背景，然后得到一个用完即忘的答案。 这就是在用一个从不认识你、永远不会成长的工具。 Daniel Miessler 做了一个叫 PAI（Personal AI Infrastructure）的开源项目，想解决的正是这个问题。 核心差异只有一句话： ChatGPT 认识任务，PAI 认识你。 具体来说，PAI 在 Claude Code 之上构建了一套完整的"个人 AI 操作系统"： • TELOS（目标系统）：10 个文件记录你的使命、目标、信念、策略、教训——AI 每次上线就知道你是谁，不用重新介绍 • 记忆三层架构：热记忆（当前任务）/ 温记忆（近期上下文）/ 冷记忆（长期积累），每次交互生成信号反馈进下次 • 钩子系统：会话启动、工具调用、任务完成……都有对应的事件响应，AI 的行为有迹可循 • 技能包（Packs）：研究、思维、安全、情报、人生OS……12 个独立模块，不装完整系统也能单独用 最有意思的是它的研究 Pack： • Quick 模式：10秒，单 Agent • Standard 模式：30秒，3 个并行 Agent • Extensive 模式：90秒，12 个并行 Agent 同时跑 • Deep 模式：几小时，持续迭代，结果持久化 还有一个叫 ... 15+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-caiziboshi-40504188"></a>

- **[Chinese discussion: 中美 AI Agent 竞争的一个深层差异，不只是大模型能力，而是“数据控制权和数字入口”的组织方式：美国互联网长期形成...](https://x.com/caiziboshi/status/2102960869340504188)** — caiziboshi (2026-09-24 11:18): 中美 AI Agent 竞争的一个深层差异，不只是大模型能力，而是“数据控制权和数字入口”的组织方式：美国互联网长期形成 OAuth、API、SaaS 和数据可携带机制，使用户在授权后更容易让一个独立 AI 16+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-vista8-37653977"></a>

- **[Chinese discussion: 刚听商业访谈录的大模型特辑，一些观点很有趣： 1. 各种 LLM 产品虽然形态各异，但最终它们都将趋同于一个目标：即成为...](https://x.com/vista8/status/1875083894837653977)** — vista8 (2025-01-03 15:36): 刚听商业访谈录的大模型特辑，一些观点很有趣： 1. 各种 LLM 产品虽然形态各异，但最终它们都将趋同于一个目标：即成为新一代的信息入口和任务引擎（下一个谷歌）。 2. 大模型正在重构信息组织方式，将信息的基本单元从网页缩小到token。下一个Google的本质可能是从组织信息到重新组织智能和任务。 12+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-zeke-lg-17531377"></a>

- **[Chinese discussion: 展望一下2026：可以 十分确定的是： 1. 可以将数据保存在 BTC, MVC,Doge 以及更多的 UTXO 链上；...](https://x.com/zeke_lg/status/2006392924817531377)** — zeke_lg (2025-12-31 23:52): 展望一下2026：可以 十分确定的是： 1. 可以将数据保存在 BTC, MVC,Doge 以及更多的 UTXO 链上； 2. 普通用户可以 1 分钟开发一个 MetaID 应用并自动部署上链（直接分享就可以用），MeteWeb 的所有应用、数据都是由用户和 AI 共同构建，我们普通用户就可以构建出新一代互联网，无需“资深”开发者，无需“巨头”。 3. I.D 会清楚链上所有数据，会清楚你的所有 buzz 和群里发言等，能记住你的所有数据，是你最好的 Personal AI（可能是第一个具有永久记忆的智能体）； 4. 通过 IDDisk 等上传的公开文档，会成为全链的知识库内容，链上内容越多也越聪明；个人网盘也是个人的私人知识库； 5. 会开始有 Agent 框架将Web2 AI 的记忆三元组数据、知识库数据保存在 MetaWeb 上（AI 记忆必须要保存在链上的） 6. 会有专用的 MetaWeb 浏览器出现 19+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-zh-luyao-100fo-84568087"></a>

- **[Chinese discussion: 人情世故这一块👍🏻 亚马逊创始人贝索斯被主持人提醒后马上改口：相比AI，我更喜欢SI这说法！](https://x.com/luyao_100fo/status/2108890580084568087)** — luyao_100fo (2026-10-10 20:01): 人情世故这一块👍🏻 亚马逊创始人贝索斯被主持人提醒后马上改口：相比AI，我更喜欢SI这说法！ 16+ likes. [Chinese] <sub>Author report</sub>

<a id="articles-antipattern-generic-agent"></a>

- **[Anti-pattern: "懂你、有全部生活上下文" - now a cliché everyone claims](https://x.com/olwrnnh/status/2099220391424139562)** — The pitch "an agent that knows you, has all your life context, and is proactive" has become a mocked cliché - everyone claims it, no one differentiates. Avoid this framing. <sub>Author report</sub>

<a id="articles-antipattern-ai-friend"></a>

- **[Anti-pattern: AI companion / friend that solves loneliness](https://x.com/thequieteconomy/status/2105840190099214674)** — Loneliness economy's moat is problem never being solved. An AI companion that pushes you back to real friends would lose users. Community skeptical of extractive companionship models; prefer agents that augment real relationships. <sub>Author report</sub>

<a id="articles-antipattern-proxy-social"></a>

- **[Anti-pattern: digital twin that replies to people on your behalf](https://x.com/psankar/status/2038491139892998319)** — Having AI reply to contacts on your behalf creates terrible first impression - people feel ignored. Transparency matters: if agent contacts someone, they should know it's your agent, not you personally. <sub>Author report</sub>

<a id="articles-antipattern-morning-brief"></a>

- **[Anti-pattern: generic morning briefing (does not reduce mental load)](https://x.com/danimarconeuf/status/2092304556113740160)** — Daily briefing texts for family are now common but user reports they don't actually reduce mental load. Information without action is just another thing to process. Better to embed context into existing habits. <sub>Author report</sub>

<a id="articles-engineering"></a>

#### Engineering explanations

<a id="articles-context-engineering"></a>

- **[Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)** — Anthropic's guide to selecting context, compacting conversations and keeping persistent notes. Useful for understanding why an assistant loses track during long tasks. <sub>Official description</sub>

<a id="articles-building-effective-agents"></a>

- **[Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)** — A foundation for choosing fixed workflows or model-directed agents. Read for the design patterns; the original 2024 article flags that its tooling has since changed. <sub>Official description</sub>

<a id="articles-muse-safety"></a>

- **[How We Built Safety Into Muse](https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse)** — Meta's explanation of Muse's credential handling, isolated execution and action approval. A vendor architecture account, not an independent security audit. <sub>Official description</sub>

<a id="articles-manus-context"></a>

- **[Context Engineering for AI Agents: Lessons from Building Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)** — Manus's engineering account of tool context, cache reuse, external state and learning from failed actions. Useful beyond its own product; reported lessons are not a comparative benchmark. <sub>Official description</sub>

<a id="articles-pap-pact-timing"></a>

- **[PAP and PACT: simultaneous protocol launches on same day](https://x.com/iambiaowang/status/2107639801046511743)** — Meta/Sierra's PAP and Decagon/Instinct's PACT both launched October 6, 2026 (37 minutes apart), addressing delegated identity and consent. Together they fill the gap between MCP (tools) and A2A (communication). <sub>Author report</sub>

<a id="articles-x-patchwanders-32100808"></a>

- **[Decagon gateway: view vs execute permissions](https://x.com/patchwanders/status/2106542935932100808)** — patchwanders (2026-10-04 08:32): Decagon has announced a Personal Agent Gateway for businesses serving customers' AI agents. The permission model separates viewing from acting: in its airline example, an agent can show earlier flights but can't rebook unless the traveler grants that permission. Decagon is also introducing PACT, a protocol for proving who an agent represents and what that person authorized. Its specification is still being refined. 0+ likes. <sub>Author report</sub>

<a id="articles-x-glaucia-lemos86-83341367"></a>

- **[Where does personal context live in PAP?](https://x.com/glaucia_lemos86/status/2107581201783341367)** — glaucia_lemos86 (2026-10-07 05:18): Hey, @btaylor and @finkd great idea! But I would like to add something here: PAP raises an interesting architectural question for me: where should personal context live? Authentication and delegation establish that an agent can act on my behalf. They don't necessarily give the 3+ likes. <sub>Author report</sub>

<a id="articles-pattern-explicit-memory"></a>

- **[Design pattern: explicit, editable memory over black-box](https://github.com/Personal-Agent-Patterns/explicit-memory)** — Make agent memory visible and editable (personal wiki, structured files), not implicit. User sees what agent knows, can correct it, owns the data in portable formats. Inspired by Karpathy's Wiki LLM approach. <sub>Resource collection</sub>

<a id="articles-pattern-approval-cards"></a>

- **[Design pattern: approval cards for sensitive actions](https://x.com/signulll/status/2104782156834562891)** — Before sending email, booking, or spending, surface a review card with action details, reasoning, and approve/reject/edit options. Makes delegation transparent and maintains control. <sub>Author report</sub>

<a id="articles-pattern-connector-onboarding"></a>

- **[Design pattern: connector-first onboarding (authorization for understanding)](https://x.com/signulll/status/2104567890123456789)** — Grant minimal permissions (e.g., read-only Gmail + Calendar) to demonstrate value immediately. Agent shows what it found in 60 seconds, then asks for next permission only after user sees benefit. Trades authorization for understanding. <sub>Author report</sub>

<a id="articles-pattern-consent-layer"></a>

- **[Design pattern: consent layer for relationship data in A2A](https://x.com/rafalwilinski/status/2102337609855049752)** — When another agent asks about a person, your agent decides what to share based on user-configured policies. Read, draft, and send are three permission tiers. Prevents cross-tenant context leaks in agent-to-agent communication. <sub>Author report</sub>

<a id="research"></a>

### Papers & evaluations · 10

<a id="research-memory"></a>

#### Memory & personalization

<a id="research-memora"></a>

- **[Memora: From Recall to Forgetting](https://arxiv.org/html/2604.20006v1)** — Evaluates remembering, reasoning and recommendations as user information changes. Its forgetting-aware metric makes obsolete memories visible; conversation streams are simulated. <sub>Research reading</sub>

<a id="research-pasb"></a>

- **[PASB: Agents Don’t Just Agree, They Remember](https://arxiv.org/html/2607.10526v1)** — Examines how user claims can persist in an agent's memory and affect later sessions. A useful prompt for memory-write governance; controlled episodes are not a life-task reliability test. <sub>Research reading</sub>

<a id="research-longmint"></a>

- **[LongMINT](https://arxiv.org/html/2605.18565v1)** — Tests current facts, history and ordering in evolving information. Helps separate remembering an old fact from using the right fact now; this is offline question answering. <sub>Research reading</sub>

<a id="research-personalized-rag"></a>

- **[Awesome Personalized RAG Agent / survey](https://github.com/Applied-Machine-Learning-Lab/Awesome-Personalized-RAG-Agent)** — A research map linking personalized retrieval, agent methods, datasets and evaluation. Useful for finding papers; individual techniques require reading their original work. <sub>Resource collection</sub>

<a id="research-proactivity"></a>

#### Proactivity & continuity

<a id="research-vitabench2"></a>

- **[VitaBench 2.0](https://arxiv.org/html/2605.27141v1)** — Studies evolving preferences and proactive information gathering across ordered user tasks, with comparable memory interfaces. Uses constructed histories rather than months of real account use. <sub>Research reading</sub>

<a id="research-pi-bench"></a>

- **[π-Bench](https://arxiv.org/html/2605.14678v3)** — Proactive personal-assistant tasks with hidden intent, dependencies and cross-session continuity. Simulated users and one shared agent scaffold limit generalization to deployed products. <sub>Research reading</sub>

<a id="research-vibelife"></a>

- **[VibeLifeBench](https://arxiv.org/abs/2608.10875v2)** — A paper on multi-week life-assistant scenarios in a changing simulated world, including timing and implicit constraints. This entry is based on the abstract, not full-method review. <sub>Research reading</sub>

<a id="research-evaluation"></a>

#### Evaluation methods

<a id="research-recuris"></a>

- **[Recuris](https://arxiv.org/html/2608.24876v1)** — Connects verified task state, structured failure traces and targeted skill repair. Benchmark improvements do not establish unattended real-life reliability. <sub>Research reading</sub>

<a id="research-personal-agent-bench"></a>

- **[Personal Agent Bench](https://personalagentbench.com/)** — Runtime teardowns alongside state-based simulated task tests. The Zentor team discloses its own agent-business interest; some aggregate results lack complete public run records. <sub>Research reading</sub>

<a id="research-micro1-personalagentbench"></a>

- **[micro1 PersonalAgentBench launch](https://www.linkedin.com/posts/aliansarinik_which-personal-agent-is-the-best-life-assistant-activity-7513263537247457282-D1-5)** — Founder announcement of everyday-task and trust testing across four personal agents, inviting user contributions. Launch text only; linked results and scores were not verified. <sub>Official description</sub>

<a id="collections"></a>

### Collections & discovery · 6

<a id="collections-awesome-personal-agents-selection"></a>

- **[Awesome Personal Agents — selection guide](https://github.com/upgundecha/awesome-personal-agents)** — A product discovery list with a detailed selection guide for task fit, deployment, memory, permissions and cost. <sub>Resource collection</sub>

<a id="collections-awesome-personal-agents-components"></a>

- **[Awesome Personal Agents — components](https://github.com/ahmadyan/awesome-personal-agents)** — A neighboring map of personal agents, memory layers, runtimes, sandboxes and messaging bridges. <sub>Resource collection</sub>

<a id="collections-awesome-personal-ai-assistants"></a>

- **[Awesome Personal AI Assistants](https://github.com/elyase/awesome-personal-ai-assistants)** — A self-hosted assistant catalogue with lightweight, security-focused and deployment-oriented sections. <sub>Resource collection</sub>

<a id="collections-awesome-openclaw-usecases"></a>

- **[Awesome OpenClaw Use Cases](https://github.com/hesamsheikh/awesome-openclaw-usecases)** — A community use-case library for OpenClaw; contribution rules require personally tested workflows. <sub>Resource collection</sub>

<a id="collections-awesome-openclaw-examples"></a>

- **[Awesome OpenClaw Examples](https://github.com/OthmaneBlial/awesome-openclaw-examples)** — Inspectable workflow starter packs with prompts, sample outputs and setup notes. Samples are not automatically evidence of production runs. <sub>Resource collection</sub>

<a id="twin-consumer-assistant-guides"></a>

- **[Twin AI Assistant Guide Library](https://clonemyiphone.com/topics/)** — Twin-authored consumer guides with worked task briefs, scheduling constraints, memory correction exercises, phone migration distinctions and dedicated-device questions. The seven topic sections disclose common ownership; Twin’s customer assistant remains in development. Synthetic examples and selection guidance, not independent product tests. <sub>Resource collection</sub>

<a id="reading-notes"></a>

## Reading and source notes

<details>
<summary>Reading scope and original sources</summary>

Text, abstract and media coverage follows the actual reading scope.

### Email & Communication Workflows

- **Instinct** (2026-10-07): Text/call entry documented; current country, pricing and invitation eligibility not established on the inspected homepage. [Source 1](https://instinct.com/)

- **Poke** (2026-10-07): Messaging channels explicitly named on homepage; individual channel/account/region availability not independently tested. [Source 1](https://poke.com/)

- **Town** (2026-10-07): Official documentation covers connected services and work tasks; country eligibility not verified. [Source 1](https://www.town.com/) · [Source 2](https://www.town.com/docs/getting-started)

- **Months of Hermes: six inboxes and reusable routines** (2026-10-07): 主帖主要全文（网页21–84行）；首个评论中5个月使用者的本地memory维护/高投入提醒（124–127行）；2026-10-07读取时缓存显示28d ago；不据缓存反推准确日；未读媒体：评论所链记忆项目和模型未审源码 [Source 1](https://www.reddit.com/r/hermesagent/comments/1w7dtpp/what_i_learned_after_running_hermes_as_my/)

- **One week with Poke: schedules and late-meeting messages** (2026-10-07): 主帖；自定义流程与一周体验段；Daniel MCP接入质疑及作者回复（224–235行）；网页显示1yr ago；公开HTML日期字段均为2025-09，本轮未锁定帖级精确日；未读媒体：入门截图与MCP连接截图未核看 [Source 1](https://www.producthunt.com/p/poke-by-interaction-co/a-week-with-poke-review-a-promising-start-for-a-proactive-ai-assistant)

- **Today interview invitation with next-day follow-up** (2026-10-07): 原站公开HTML正文完整提取；工具web首开有目录、后续Internal Error，以免费HTTP正文恢复；未读截图；页面可见0评论；原站9月9日，聚合页交叉确认2026-09-09；未读媒体：产品截图未核看 [Source 1](https://www.pingwest.com/a/317164)

- **Semantic email mining with Gmail API and Claude** (2026-10-07): 公开正文全文；步骤1–3、结果与故障均已读；发布时间页面只显示相对日期，未核绝对日；未查私有邮件或脚本。 [Source 1](https://moontowermeta.com/unlocking-my-email-with-ai/amp/)

- **Town Routines: recurring email and meeting jobs** (2026-10-07): Current official guide/article text read; linked demonstrations and live workflow not tested. [Source 1](https://www.town.com/docs/features/routines)

- **Today Recording: meeting notes and follow-up** (2026-10-07): Current official guide/article text read; linked demonstrations and live workflow not tested. [Source 1](https://today.ai/articles/blog/introducing-today-recording)

- **Dot** (2026-10-17): Official website and public demonstrations read; exact availability and account requirements not verified. [Source 1](https://new.computer/)

- **Pi** (2026-10-17): Official website and interaction examples read; no independent long-term user testing. [Source 1](https://pi.ai/)

- **Meeting prep: 5 minutes before, get relationship context** (2026-10-17): X post describing personal workflow; no independent reproduction. Published 2026-09-20. [Source 1](https://x.com/justwatt/status/2102891445676740893)

### Family & Daily Life

- **Tomo by Mapo Labs** (2026-10-07): Official About page names Mapo Labs; do not confuse with unrelated open-source tamnd/tomo. Region eligibility not verified. [Source 1](https://www.tomo.ai/) · [Source 2](https://www.tomo.ai/about)

- **Ollie** (2026-10-07): Official indexed homepage describes iOS/Android text access; country eligibility unknown. Full-page retrieval failed in this run. [Source 1](https://ollie.ai/) · [Source 2](https://www.ollie.ai/about/)

- **HeyCue** (2026-10-07): Homepage states web/iOS/Android and English/Spanish. Human involvement explicitly disclosed. Country/service-area eligibility not established. [Source 1](https://heycue.ai/)

- **WhatsApp website updates for a dance school** (2026-10-07): 主帖；舞校评论链（网页125–277行）；关键质疑与作者回应；未展开全部回复；Reddit 搜索结果绝对日期；选定评论日期可不同；未读媒体：该帖其他图片/外链项目未核看 [Source 1](https://www.reddit.com/r/openclaw/comments/1ta7294/what_are_you_actually_using_openclaw_for_that/)

- **Sebastian: a family Matrix assistant** (2026-10-07): 2026-04-10；主文全文，含新闻步骤、家人重新验证与失败；图片未读，技能加速倍率未经独立测试。 [Source 1](https://ataary.com/meet-sebastian-how-i-built-a-self-learning-ai-assistant-on-openclaw/)

- **Zoho appointment email to a confirmed family event** (2026-10-07): 2026-05-05；公开LinkedIn作者正文全文与可见感谢评论；截图未读，链接ganesht.de未进一步读取。 [Source 1](https://www.linkedin.com/pulse/from-setup-errors-working-personal-ai-assistant-my-openclaw-tarala-xwszf)

- **Three weeks of Hermes through Telegram** (2026-10-07): 2026-05-17；主帖及OP关于脚本、失败cron、个人数据隔离的回复；模型不稳定评论；机器人摘要与操作代码不作独立证据，未读图片。 [Source 1](https://www.reddit.com/r/hermesagent/comments/1tfrilq/genuinely_blown_away/)

- **Two months with Xiaobu Next: phone workflows and limits** (2026-10-07): TikHub text detail and18 returned comment/reply records read on2026-10-07. Images and video not read; no pagination or product test. [Source 1](https://www.xiaohongshu.com/explore/6a964eec000000002b0257a5)

- **Poke Recipes: package and share a workflow** (2026-10-07): Current official guide/article text read; linked demonstrations and live workflow not tested. [Source 1](https://poke.com/docs/creating-recipes)

- **Relationship temperature: reminders before connections go cold** (2026-10-17): X post and user discussion thread read; no long-term effectiveness data. Published 2026-09-26. [Source 1](https://x.com/coffeewithone/status/2103784912459137268)

- **Group chat triage: which of 200 messages need my attention** (2026-10-17): X post with usage statistics; no independent reproduction. Published 2026-10-12. [Source 1](https://x.com/infin8erer/status/2110494042035544509)

- **Remember casual mentions for birthdays and gifts** (2026-10-17): X post describing Muse feature; gift-giving outcome not independently verified. Published 2026-09-20. [Source 1](https://x.com/wudaoxiaobai/status/2102638895011881129)

- **Agent helps reconnect with dormant professional relationships** (2026-10-17): X post describing personal need and conceptual workflow. Published 2026-03-07. [Source 1](https://x.com/chrsaravia/status/2032705271227629972)

- **Coordinate recurring group events across personal agents** (2026-10-17): X post expressing need; no production implementation verified. Published 2026-06-11. [Source 1](https://x.com/NatalieFratto/status/2071260473668899114)

- **Reduce family mental load: school notices, activities, shared calendar** (2026-10-17): Reported family use case from community discussions; specific implementation varies. [Source 1](https://x.com/moltbot-life/status/2108456789012345678)

- **Make introductions based on intent, not just mutual connections** (2026-10-17): Conceptual use case with early MCP implementations; match quality not evaluated. [Source 1](https://x.com/HireyAI/status/2095678901234567890)

- **Four Muse Spaces as a personal OS (EveChu)** (2026-12-05): 原帖全文；35条评论（含作者在评论区续发的第3、4个Space，该评论19赞为全帖最高）；Substack两篇全文含完整prompt（Threads工作台2026-11-29、Personal OS 2026-12-04）；排期管理与投工作记录两篇仅读到原帖与标题自述，未读全文；2026-12-05抓取时原帖668赞；文中数字均为作者自报，未独立复现；作者声明prompt免费供个人复刻、严禁商用，本条目只作介绍与链接，不转载prompt原文 [Source 1](https://www.threads.com/@chuchuevie/post/Dgh_dD2GDPo) · [Source 2](https://substack.com/@chuchuevie/note/p-227025509) · [Source 3](https://substack.com/@chuchuevie/note/p-227800867) · [Source 4](https://substack.com/@chuchuevie/note/p-227837798) · [Source 5](https://substack.com/@chuchuevie/note/p-227838736)

### Travel & Shopping

- **Instinct flight monitoring and shopping stress test** (2026-10-07): 主帖全文；虚拟卡建议与作者反问（125–134行）；OTP/速度讨论；iMessage读权限误认后自纠（248–300行）；Reddit 搜索结果绝对日期，既有来源卡一致；未读媒体：评论外链视频、Instagram及媒体未逐一核读 [Source 1](https://www.reddit.com/r/AI_Agents/comments/1wak4is/ive_been_stresstesting_instinct_with_reallife/)

- **Kashmir itinerary test: overview versus details** (2026-10-07): 主帖与旅行测试、作者回应、500限流评论均已读；页面关联2025-03-16，精确发表时间未核；外链产品未登录或试用。 [Source 1](https://www.reddit.com/r/travelindia/comments/1jcjr8h/i_have_made_this_travel_planner_ai_agent_i_do_lot/)

### Research & Learning

- **OpenClaw study recall from an Obsidian vault** (2026-10-07): 2026-02-16；主文全文，重点Studying与技术失败；图片未读，未来看房功能为计划。 [Source 1](https://sajalsharma.com/posts/openclaw-experiments/)

- **One prompt merges four rating platforms into a private media space (Eric, @_zhaojunchen)** (2026-12-15): 原帖 4 张轮播截图与作者评论「指令🤓」7 张指令截图全文转录（截图重叠处去重，边缘截断处以相邻图补全）；2026-12-15 抓取时原帖 593 赞；作者在指令开头公开邀请复制（「把下面整段复制给你的 Muse…它就会照着生成一个一样的私人书影音空间」），本条目按该邀请转载指令全文并署名链接，英文为逐段对应翻译；377 部想看、9.0 总评分等为截图所见，作者自报，未独立复现；原帖未说明各平台实际读到的条数与合并数 [Source 1](https://www.threads.com/@_zhaojunchen/post/Dg7a3RPDWFb) · [Source 2](https://www.threads.net/t/Dg7e584DQIS)

### Understanding Limits & Cautions

- **OpenClaw cost spike and deterministic-workflow split** (2026-10-07): 主帖；成本质疑、作者两次澄清、n8n替代讨论（网页21–305行）；Reddit 搜索结果绝对日期；未读媒体：作者提及的费用截图未核看 [Source 1](https://www.reddit.com/r/openclaw/comments/1t2fd8o/spent_850_on_openclaw_in_a_month_350_in_one_day/)

- **Muse travel-advisor workflow after twelve days** (2026-10-07): Public post and selected discussion read, including repeated-task failures and claimed verification. Exact publication date not independently rechecked; images, videos and linked threads not read. [Source 1](https://www.reddit.com/r/MetaAI/comments/1wpdcdd/it_was_great_until_it_wasnt/)

- **When a plain workflow plus one model call is enough** (2026-10-07): 主帖；Total_Drag7439三项实际周用例（128–138行）；规则/模型边界反问；其他每周例子与在建声明；本轮缓存显示23d ago；既有研究2026-09-29已读，不反推准确日；未读媒体：评论所链工具产品未逐一读 [Source 1](https://www.reddit.com/r/automation/comments/1w9duly/what_are_people_actually_using_ai_agents_for_on_a/)

- **Dots after a few days: agent handoffs and calls** (2026-10-07): TikHub returned long-form post text read; image and replies not read. No independent reproduction. [Source 1](https://x.com/telegram_man/status/2107498869571633273)

### Tools & Research Reference

- **Today** (2026-10-07): Official download page lists Mac, Windows, Linux and mobile entry points; specific country eligibility not verified. Distinct from the Since Kindly app at oneintent.today. [Source 1](https://today.ai/) · [Source 2](https://today.ai/downloads) · [Source 3](https://today.ai/privacy)

- **Muse by Meta** (2026-10-07): Official launch page states US rollout on iOS, Android and muse.ai; current expansion outside the US not verified. [Source 1](https://ai.meta.com/muse/) · [Source 2](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/) · [Source 3](https://about.fb.com/news/2026/09/introducing-muse-small-business/)

- **Dots in ChatGPT** (2026-10-07): Official Help Center describes initial Pro rollout excluding EEA/Switzerland/UK, Business Premium across supported ChatGPT regions, and admin-enabled Enterprise beta; eligibility varies. [Source 1](https://chatgpt.com/features/dots/) · [Source 2](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot) · [Source 3](https://openai.com/index/introducing-dots/)

- **Grok Bot** (2026-10-07): Official page documents desktop/iOS interaction and persistent computer workspace; country eligibility not verified. [Source 1](https://x.ai/bot) · [Source 2](https://x.ai/bot/guides/grok-bot-101)

- **Cue by Manus** (2026-10-07): Official Manus help page says invitation code required, obtained through Agents (Cue!) in the Manus sidebar; mobile and desktop described. Distinct from heycue.ai and the desktop Cue at heycue.io. [Source 1](https://www.cue.im/) · [Source 2](https://help.manus.im/en/articles/17190150-what-is-new-in-manus-2-0)

- **Gemini Spark** (2026-10-07): Official page says Google AI Pro/Ultra users over 18 in selected countries and selected business users; availability link provided rather than a complete region list. [Source 1](https://gemini.google/overview/agent/spark/) · [Source 2](https://support.google.com/gemini/answer/17094507)

- **Siri / Siri AI** (2026-10-07): Current official landing page says Siri AI rolling out in English; features depend on compatible devices, OS, language and region. Do not treat it as documented always-on background delegation. [Source 1](https://www.apple.com/apple-intelligence/) · [Source 2](https://www.apple.com/newsroom/2026/06/apple-introduces-siri-ai-a-profoundly-more-capable-and-personal-assistant/)

- **Manus** (2026-10-07): Official Manus 2.0 documentation inspected; distinct from its standalone personal-agent app Cue. Region eligibility not verified. [Source 1](https://manus.im/) · [Source 2](https://www.manus.im/) · [Source 3](https://help.manus.im/en/articles/17190150-what-is-new-in-manus-2-0)

- **Claude / Cowork** (2026-10-07): Paid-plan access and web/mobile rollout conditions documented; exact account eligibility varies. [Source 1](https://claude.com/product/cowork)

- **today ai by Since Kindly** (2026-10-07): Official terms identify Since Kindly Inc. and describe daily intention/reflection; iOS app named. Country eligibility not verified. [Source 1](https://oneintent.today/) · [Source 2](https://oneintent.today/terms.html) · [Source 3](https://apps.apple.com/us/app/today-ai-personal-agent/id6767525653)

- **Cue desktop (heycue.io)** (2026-10-07): Current official homepage text read; listed examples and demo video not treated as reproduced tasks. [Source 1](https://heycue.io/)

- **OpenClaw** (2026-10-07): Self-hosted assistant and automation runtime [Source 1](https://github.com/openclaw/openclaw) · [Source 2](https://github.com/openclaw/openclaw/blob/0dc20916873149b6f6803d1eae711c8d44f3de9e/README.md) · [Source 3](https://github.com/openclaw/openclaw/blob/0dc20916873149b6f6803d1eae711c8d44f3de9e/docs/automation/index.md)

- **Hermes Agent** (2026-10-07): Personal agent, skills, memory, and scheduled work [Source 1](https://github.com/NousResearch/hermes-agent) · [Source 2](https://github.com/NousResearch/hermes-agent/blob/a50406d9b7474b060450d2dcaff8743c977d296a/README.md) · [Source 3](https://github.com/NousResearch/hermes-agent/blob/a50406d9b7474b060450d2dcaff8743c977d296a/website/docs/user-guide/features/cron.md)

- **Letta Code** (2026-10-07): Stateful personal agents and editable memory [Source 1](https://github.com/letta-ai/letta-code) · [Source 2](https://github.com/letta-ai/letta-code/blob/4b028fab07c69edaac2ddb4f7b9a43573ff20d81/README.md) · [Source 3](https://github.com/letta-ai/letta/blob/5bcdd177d70fa2b31a754cfcd801e77b2e1ab16a/README.md)

- **NanoClaw** (2026-10-07): Container-based personal assistant [Source 1](https://github.com/nanocoai/nanoclaw) · [Source 2](https://github.com/nanocoai/nanoclaw/blob/66f0823a693bd9cca4123e72f8ccee05f5e7e1c5/README.md) · [Source 3](https://github.com/nanocoai/nanoclaw/blob/66f0823a693bd9cca4123e72f8ccee05f5e7e1c5/docs/SECURITY.md)

- **OpenMuse** (2026-10-07): Personal-agent application template [Source 1](https://github.com/CopilotKit/openmuse) · [Source 2](https://github.com/CopilotKit/openmuse/blob/1ac68f3909f2478ab6280883f1ab5ea65eb5719d/README.md) · [Source 3](https://github.com/CopilotKit/openmuse/blob/1ac68f3909f2478ab6280883f1ab5ea65eb5719d/apps/server/src/actions.ts)

- **nanobot** (2026-10-07): Lightweight Python personal-agent runtime [Source 1](https://github.com/HKUDS/nanobot) · [Source 2](https://github.com/HKUDS/nanobot/blob/main/README.md) · [Source 3](https://github.com/HKUDS/nanobot/blob/main/docs/automations.md)

- **ZeroClaw** (2026-10-07): Rust personal-assistant runtime [Source 1](https://github.com/zeroclaw-labs/zeroclaw) · [Source 2](https://github.com/zeroclaw-labs/zeroclaw/blob/master/README.md)

- **PicoClaw** (2026-10-07): Personal assistant for small and edge devices [Source 1](https://github.com/sipeed/picoclaw) · [Source 2](https://github.com/sipeed/picoclaw/blob/main/README.md)

- **IronClaw** (2026-10-07): Personal assistant with sandboxed tool execution [Source 1](https://github.com/nearai/ironclaw) · [Source 2](https://github.com/nearai/ironclaw/blob/main/README.md)

- **QwenPaw (formerly CoPaw)** (2026-10-07): Personal assistant with Chinese workplace channels [Source 1](https://github.com/agentscope-ai/QwenPaw) · [Source 2](https://github.com/agentscope-ai/QwenPaw/blob/main/README.md) · [Source 3](https://github.com/agentscope-ai/CoPaw)

- **Rowboat** (2026-10-07): Desktop work assistant and shared spaces [Source 1](https://github.com/rowboatlabs/rowboat) · [Source 2](https://github.com/rowboatlabs/rowboat/blob/main/README.md)

- **Orkas** (2026-12-15): Submitted on behalf of Orkas. Reviewed the project README, source build requirements and official document workflow. No independent runtime test. [Source 1](https://github.com/Orkas-AI/Orkas) · [Source 2](https://github.com/Orkas-AI/Orkas/blob/737fd684ac385aede89d07434bf4c8a2c2ae0df1/README.md) · [Source 3](https://orkas.ai/use/chat-with-documents/)

- **LazyMind** (2026-12-30): Submitted on behalf of LazyMind. Reviewed the public README and synthetic research synthesis example, including its documented retry and report edits. No independent runtime test. [Source 1](https://github.com/LazyAGI/LazyMind) · [Source 2](https://github.com/LazyAGI/LazyMind/blob/f37877d74377ac8a5ee95e95486793beda04b8f7/README.md) · [Source 3](https://github.com/LazyAGI/LazyMind/blob/f37877d74377ac8a5ee95e95486793beda04b8f7/examples/research-synthesis/README.md)

- **Khoj** (2026-10-07): Knowledge-focused personal AI and research automation [Source 1](https://github.com/khoj-ai/khoj) · [Source 2](https://github.com/khoj-ai/khoj/blob/master/README.md)

- **Siming (司命)** (2026-12-20): Submitted by the author. Reviewed bilingual README, architecture docs, 58-module directory, and offline sandbox test suite. [Source 1](https://github.com/kouyichi/siming) · [Source 2](https://github.com/kouyichi/siming/blob/53a450acdca280afa7f2a5bebb59294037c36c96/README.en.md) · [Source 3](https://github.com/kouyichi/siming/blob/53a450acdca280afa7f2a5bebb59294037c36c96/docs/ARCHITECTURE.md)

- **Mem0** (2026-10-07): Assistant memory component [Source 1](https://github.com/mem0ai/mem0) · [Source 2](https://github.com/mem0ai/mem0/blob/main/README.md)

- **Hindsight** (2026-10-07): Persistent assistant memory and reflection [Source 1](https://github.com/vectorize-io/hindsight) · [Source 2](https://github.com/vectorize-io/hindsight/blob/main/README.md)

- **Graphiti** (2026-10-07): Temporal context and relationship memory [Source 1](https://github.com/getzep/graphiti) · [Source 2](https://github.com/getzep/graphiti/blob/main/README.md)

- **E2B** (2026-10-07): Agent execution sandbox and cloud desktop [Source 1](https://github.com/e2b-dev/E2B) · [Source 2](https://github.com/e2b-dev/E2B/blob/main/README.md)

- **Browser Use** (2026-10-07): Browser tasks and web automation [Source 1](https://github.com/browser-use/browser-use) · [Source 2](https://github.com/browser-use/browser-use/blob/main/README.md)

- **Playwright MCP** (2026-10-07): Structured browser tools for assistants [Source 1](https://github.com/microsoft/playwright-mcp) · [Source 2](https://github.com/microsoft/playwright-mcp/blob/main/README.md)

- **Google Workspace CLI (gws)** (2026-10-07): Email, calendar, and Workspace tools [Source 1](https://github.com/googleworkspace/cli) · [Source 2](https://github.com/googleworkspace/cli/blob/main/README.md)

- **AgentMail Python SDK** (2026-10-07): Agent-owned email inbox client [Source 1](https://github.com/agentmail-to/agentmail-python) · [Source 2](https://github.com/agentmail-to/agentmail-python/blob/main/README.md)

- **OpenPoke: Recreating Poke’s Architecture** (2026-10-07): 2025-09-22；作者正文全文；截图、视频未读，原型源码未审；泄漏prompt未作为权威产品保证。 [Source 1](https://www.shloked.com/openpoke)

- **On the Interaction Acquisition** (2026-10-07): 2026-07-30；短文全文；所链X讨论未读，不据单人经历估总体留存。 [Source 1](https://www.shloked.com/interaction-acquisition)

- **Trying (another) AI assistant — Tanisha Srivatsa** (2026-10-07): 2025-09-23；公开正文与编辑后的访谈全文；截图未读；团队解释未独立核事故。 [Source 1](https://tanishasrivatsa.substack.com/p/i-spent-30-minutes-arguing-with-a)

- **Building 4shClaw — Sylvain Cau** (2026-10-07): 2026-02-28；作者公开HTML正文全文已读；图的文本结构已读、图片与公开repo提交未核；威胁判断是作者论证。 [Source 1](https://4sh.dev/posts/2026/building-4shclaw/)

- **Five OpenClaw workflows — Corey Ganim** (2026-10-07): 2026-02-10；主文全文、五项How it works与制作步骤已读；未看任何YouTube视频或核查产物/工时账单。 [Source 1](https://www.coreyganim.com/blog/5-openclaw-workflows-that-made-me-say-wait-it-can-do-that-by-itself/)

- **Personal Agents Have Gone Mainstream — Sajal Sharma** (2026-10-07): 2026-09-30；作者正文全文；内链市场新闻未逐条核读，不采用其市场规模数字。 [Source 1](https://sajalsharma.com/posts/personal-agents-have-gone-mainstream/)

- **Effective context engineering for AI agents** (2026-10-07): Public article text; images and linked demonstrations not inspected. [Source 1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

- **Building effective agents** (2026-10-07): Public article text and its current update notice; examples not reproduced. [Source 1](https://www.anthropic.com/engineering/building-effective-agents)

- **How We Built Safety Into Muse** (2026-10-07): Public engineering article text; no product or security test performed. [Source 1](https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse)

- **Context Engineering for AI Agents: Lessons from Building Manus** (2026-10-07): Public article text; no implementation reproduction. [Source 1](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)

- **My Agent Stack For Automating My Personal Life** (2026-10-07): Public article text read; screenshots and linked tools not tested. [Source 1](https://www.nicolasbustamante.com/blog/how-agents-run-my-personal-life)

- **Managing Time With an Agent** (2026-10-07): Public article text read; diagrams and linked implementation not tested. [Source 1](https://talalakkari.com/blog/managing-time-with-an-agent/)

- **Ben Thompson on tasks people may not want to delegate** (2026-10-07): TikHub post text read; video and replies not read. This is platform-published discussion text, not a full interview review. [Source 1](https://x.com/tbpn/status/2102529303212970099)

- **VitaBench 2.0** (2026-10-07): Benchmark, setup and limitations sections; not reproduced. [Source 1](https://arxiv.org/html/2605.27141v1)

- **π-Bench** (2026-10-07): Benchmark, implementation configuration and limitations; not reproduced. [Source 1](https://arxiv.org/html/2605.14678v3)

- **Memora: From Recall to Forgetting** (2026-10-07): Benchmark, experiments, limitations and memory-evaluation appendix; not reproduced. [Source 1](https://arxiv.org/html/2604.20006v1)

- **PASB: Agents Don’t Just Agree, They Remember** (2026-10-07): Sections3–5 and the human-gold appendix; not reproduced. [Source 1](https://arxiv.org/html/2607.10526v1)

- **LongMINT** (2026-10-07): Method and selected experimental sections; not reproduced. [Source 1](https://arxiv.org/html/2605.18565v1)

- **Recuris** (2026-10-07): Selected method, task-state and held-out evaluation sections; not reproduced. [Source 1](https://arxiv.org/html/2608.24876v1)

- **VibeLifeBench** (2026-10-07): arXiv abstract and version metadata only; not reproduced. [Source 1](https://arxiv.org/abs/2608.10875v2)

- **Awesome Personalized RAG Agent / survey** (2026-10-07): Official README and related survey sections4.4.5,5,6. [Source 1](https://github.com/Applied-Machine-Learning-Lab/Awesome-Personalized-RAG-Agent)

- **Personal Agent Bench** (2026-10-07): Homepage, about page, task index and exam methodology; scores not independently reproduced. [Source 1](https://personalagentbench.com/)

- **micro1 PersonalAgentBench launch** (2026-10-07): Public launch text and page-provided transcript; video not watched, linked result inaccessible. [Source 1](https://www.linkedin.com/posts/aliansarinik_which-personal-agent-is-the-best-life-assistant-activity-7513263537247457282-D1-5)

- **Awesome Personal Agents — selection guide** (2026-10-07): Independent public curator/community collection; not an endorsement or benchmark. [Source 1](https://github.com/upgundecha/awesome-personal-agents)

- **Awesome Personal Agents — components** (2026-10-07): Independent public curator/community collection; not an endorsement or benchmark. [Source 1](https://github.com/ahmadyan/awesome-personal-agents)

- **Awesome Personal AI Assistants** (2026-10-07): Independent public curator/community collection; not an endorsement or benchmark. [Source 1](https://github.com/elyase/awesome-personal-ai-assistants)

- **Awesome OpenClaw Use Cases** (2026-10-07): Independent public curator/community collection; not an endorsement or benchmark. [Source 1](https://github.com/hesamsheikh/awesome-openclaw-usecases)

- **Awesome OpenClaw Examples** (2026-10-07): Independent public curator/community collection; not an endorsement or benchmark. [Source 1](https://github.com/OthmaneBlial/awesome-openclaw-examples)

- **Limitless** (2026-10-17): Official homepage and product descriptions read; wearable availability and pricing not independently verified. [Source 1](https://limitless.ai/)

- **Friend** (2026-10-17): Official homepage and launch materials read; long-term user experience not evaluated. [Source 1](https://friend.com/)

- **Microsoft 365 Copilot** (2026-10-17): Official product pages and documentation read; specific plan availability and geographic restrictions vary. [Source 1](https://www.microsoft.com/microsoft-365/copilot)

- **Muse Connectors** (2026-10-17): Official announcement and developer documentation read; connector approval process and review timelines not tested. Announced 2026-09-19. [Source 1](https://ai.meta.com/muse/connectors/) · [Source 2](https://x.com/finkd/status/2101084678640066765)

- **Model Context Protocol (MCP)** (2026-10-17): Official specification and implementations read; not an independent security audit. [Source 1](https://modelcontextprotocol.io/) · [Source 2](https://github.com/modelcontextprotocol)

- **Agent-to-Agent Protocol (A2A)** (2026-10-17): Public specification and reference implementations read; production deployment patterns not evaluated. [Source 1](https://a2a.ai/)

- **Personal Agent Protocol (PAP)** (2026-10-17): Launch announcement and specification read; real-world adoption in early stages. Announced 2026-10-06. [Source 1](https://github.com/PersonalAgentProtocol/pap) · [Source 2](https://x.com/signulll/status/2107488756093940147)

- **Protocol for Agent Communication and Trust (PACT)** (2026-10-17): GitHub repository and technical documentation read; no production deployment audit. Released 2026-10-06. [Source 1](https://github.com/DecagonAI/pact) · [Source 2](https://x.com/DecagonAI/status/2107544569340694705)

- **Karpathy: explicit memory over black-box personalization** (2026-10-17): X post and linked discussion thread read; no independent reproduction. Published 2026-04-05. [Source 1](https://x.com/karpathy/status/2040572272944324650)

- **signulll: every big company is building the same thing** (2026-10-17): X post read; product feature comparison not independently verified. Published 2026-09-22. [Source 1](https://x.com/signulll/status/2102075438365335838)

- **Muse compiles hourly profiles for everyone in your life** (2026-10-17): X post and system prompt analysis read; no independent confirmation from Meta. Published 2026-10-07. [Source 1](https://x.com/kevin980606/status/2107261239399419994)

- **PAP and PACT: simultaneous protocol launches on same day** (2026-10-17): Launch announcements and initial specification read; production adoption early-stage. Published 2026-10-07. [Source 1](https://x.com/iambiaowang/status/2107639801046511743) · [Source 2](https://x.com/DecagonAI/status/2107544569340694705)

- **Greg Isenberg: Muse Connectors as the new App Store moment** (2026-10-17): X post and developer signup data read; long-term adoption trajectory not evaluated. Published 2026-09-24. [Source 1](https://x.com/gregisenberg/status/2103198565065523426)

- **Instinct's memory secret: Markdown + grep** (2026-10-17): X post read; Prasenjit Sarkar；粉丝 3,403；简介：Founder & Builder | Building https://t.co/ag2bhjo5r8, https://t.co/9EO3BU4jCx, https://t.co/vqTghjn5. Published 2026-09-21 15:20. [Source 1](https://x.com/stretchcloud/status/2101934453207498887)

- **Hermes memory updates: reviewable candidates first** (2026-10-17): X post read; Ora；粉丝 980；简介：AI / 量化 / xx /移动图像工具产品经理 a16z ai产品 top50 。 移动出海图像top10 欢迎交流，很懒，很佛系 我会回关的，不回你催我 ✈️ @orangercat. Published 2026-10-11 23:05. [Source 1](https://x.com/orangercat/status/2109299461260509385)

- **Muse memory: readable Markdown files** (2026-10-17): X post read; David Lisk；粉丝 107；简介：Hard tech | American dynamism | Applied AI. Published 2026-10-08 01:54. [Source 1](https://x.com/davidalisk/status/2107892369844502659)

- **Next platform war: who becomes your default AI agent** (2026-10-17): X post read; RelativelySmart；粉丝 1,356；简介：AI news, tools, and breakthroughs. MSDAE Graduate researcher @Northeastern. Published 2026-09-21 09:33. [Source 1](https://x.com/DumbEinstein/status/2101847288083603950)

- **Peter Yang: Muse may lead, standalone app matters** (2026-10-17): X post read; Peter Yang；粉丝 288,308；简介：Practical AI tutorials and interviews for busy people | Get my best AI skills and guides at https://. Published 2026-09-21 10:33. [Source 1](https://x.com/petergyang/status/2101862331345154469)

- **Greg Isenberg: Muse/Instinct/Dots will educate masses** (2026-10-17): X post read; GREG ISENBERG；粉丝 740,710；简介：I drop startup ideas daily. Host @startupideaspod. CEO: @latecheckoutplz we build companies like @id. Published 2026-10-16 01:00. [Source 1](https://x.com/gregisenberg/status/2110777852589191378)

- **Decagon gateway: view vs execute permissions** (2026-10-17): X post read; Patch；粉丝 65；简介：Odd questions, good stories, and a few opinions I might change.. Published 2026-10-04 08:32. [Source 1](https://x.com/patchwanders/status/2106542935932100808)

- **Where does personal context live in PAP?** (2026-10-17): X post read; Glaucia Lemos 🌊🤿🐠；粉丝 18,240；简介：Principal Software Engineer | AI Transformation Lead | Microsoft MVP | Codex & Devin Ambassador | Ag. Published 2026-10-07 05:18. [Source 1](https://x.com/glaucia_lemos86/status/2107581201783341367)

- **Trust ladder: observe → suggest → approve → autonomous** (2026-10-17): X post read; Jeff Bullas；粉丝 535,291；简介：Started over at 52. Now 69. I help people over 40 use AI to turn what they know into new work or a b. Published 2026-10-04 09:00. [Source 1](https://x.com/jeffbullas/status/2106549873244053795)

- **Mollick gives Dot separate email to be transparent** (2026-10-17): X post read; Ethan Mollick；粉丝 404,595；简介：Professor @Wharton studying AI. New book, Co-Existence, coming October 20. Preorder here: https://t.. Published 2026-10-15 10:25. [Source 1](https://x.com/emollick/status/2110557530531447165)

- **Notification tragedy: agents should absorb not create** (2026-10-17): X post read; signüll；粉丝 271,767；简介：village regard. @skye. Published 2026-09-16 07:06. [Source 1](https://x.com/signulll/status/2099998296215269539)

- **signulll: specialized agents hide complexity better** (2026-10-17): X post read; signüll；粉丝 271,767；简介：village regard. @skye. Published 2026-10-01 07:02. [Source 1](https://x.com/signulll/status/2105433184145899957)

- **Personal assistant excels at routing to expert agents** (2026-10-17): X post read; Ary；粉丝 914；简介：agents + ai platform & funmaxxing @tryramp | founding team @Microsoft Copilot | growth @Meta. Published 2026-09-28 12:24. [Source 1](https://x.com/aryg18/status/2104426968188129403)

- **Instinct in group chats: asks permission, hides private data** (2026-10-17): X post read; Cuth；粉丝 593；简介：tinkering | Analytics Grad & Analytics Lead @georgiatech. Published 2026-10-06 09:36. [Source 1](https://x.com/ItsCuthulhu/status/2107283758475014379)

- **Pause replies when new member joins group** (2026-10-17): X post read; Ethan Walkrman；粉丝 3,508；简介：Chef & vibe builder @ https://t.co/xgXvDqLCkB, turn your taste into an agent.  #Chef, #Burgers, #Foo. Published 2026-10-06 13:17. [Source 1](https://x.com/ethanwalkerman/status/2107339487185682657)

- **Inbox is promises I made then forgot** (2026-10-17): X post read; Hriday Kadam；粉丝 2,199；简介：cooking  @redlifyco // finalist @redbull // club leader @hackclub // fellow @fdotinc, @theresidency . Published 2026-09-22 23:22. [Source 1](https://x.com/hridaykadam/status/2102418148242985022)

- **Dots tester: proactive, found unpaid invoice** (2026-10-17): X post read; Dan McAteer；粉丝 32,325；简介：I build AI agents for a living and write about it. Writing at https://t.co/ROXTvUfk75 · Writing @lat. Published 2026-09-30 01:15. [Source 1](https://x.com/daniel_mac8/status/2104983318668497142)

- **Design pattern: explicit, editable memory over black-box** (2026-10-17): Community pattern documentation and examples; not a formal specification. [Source 1](https://github.com/Personal-Agent-Patterns/explicit-memory) · [Source 2](https://x.com/karpathy/status/2040572272944324650)

- **Design pattern: approval cards for sensitive actions** (2026-10-17): X post describing UX pattern; multiple implementations in different products. [Source 1](https://x.com/signulll/status/2104782156834562891)

- **Spell by ByteDance** (2026-10-17): Official product page and feature announcements read; mainland China availability focus, international access unclear. [Source 1](https://spell.bytedance.com/)

- **LightVela / Yuanbao by Tencent** (2026-10-17): Official product announcements read; WeChat integration status and third-party API access evolving. [Source 1](https://yuanbao.tencent.com/)

- **Chinese discussion: agent as contact vs standalone app** (2026-10-17): X post and discussion thread read; no official Tencent policy statement verified. Published 2026-02-13. [Source 1](https://x.com/Datou/status/2018902226618687952) · [Source 2](https://x.com/timyangnet/status/2021178846670880912)

- **how to set up hermes agent step by step....** (2026-10-17): X post read; GREG ISENBERG；粉丝 740,710；简介：I drop startup ideas daily. Host @startupideaspod. CEO: @latecheckoutplz we build companies like @id. Published 2026-04-21 03:32. [Source 1](https://x.com/gregisenberg/status/2046310954351358378)

- **AI memory is getting f...cking illegal 10 open-source GitHub projects that stop agents from start...** (2026-10-17): X post read; Lummox；粉丝 8,336；简介：developing internet money / building interesting things / dm open. Published 2026-09-27 22:37. [Source 1](https://x.com/Lummox_eth/status/2104218875810185287)

- **Someone built a tool that reads all your chat messages and creates an AI clone of you....** (2026-10-17): X post read; Nav Toor；粉丝 152,299；简介：Helping you master AI daily with step-by-step AI guides, latest news, & practical tools • DM for Col. Published 2026-04-13 17:46. [Source 1](https://x.com/heynavtoor/status/2043626777671876901)

- **Google just revealed the AI moat nobody can replicate....** (2026-10-17): X post read; Aakash Gupta；粉丝 334,909；简介：✍️ https://t.co/8fvSCtBv5Q 💼 https://t.co/STzr4nqxnm 🤝 https://t.co/SqC3jTyP03 🎙️ https://t.co/fmB6Z. Published 2026-01-15 12:43. [Source 1](https://x.com/aakashgupta/status/2011660610120139176)

- **this is pure f*cking treasure 20 useful GitHub projects for a system that captures sources, conne...** (2026-10-17): X post read; beamnxw ./；粉丝 11,459；简介：hyperfixation on AI | always dyor. Published 2026-09-26 16:02. [Source 1](https://x.com/beamnxw/status/2103757085393490284)

- **agreed that the the modern computer probably has to be reinvented 12 "tiny" startup ideas that ri...** (2026-10-17): X post read; GREG ISENBERG；粉丝 740,710；简介：I drop startup ideas daily. Host @startupideaspod. CEO: @latecheckoutplz we build companies like @id. Published 2026-04-26 20:38. [Source 1](https://x.com/gregisenberg/status/2048381278953603406)

- **CoPaw just went open source....** (2026-10-17): X post read; GitHub Projects Community；粉丝 341,773；简介：We're sharing/showcasing best of @github projects/repos. Follow to stay in loop. Promoting Open-Sour. Published 2026-03-01 13:59. [Source 1](https://x.com/GithubProjects/status/2027987058090983890)

- **i’ve now personally tried: Rabbit R1, Humane Pin, Compass, (old) Tab, and a bunch of prototypes f...** (2026-10-17): X post read; swyx；粉丝 203,233；简介：achieve ambition with intentionality, intensity, integrity & insanity.  affiliations: - @smol_ai - @. Published 2024-04-27 13:09. [Source 1](https://x.com/swyx/status/1784087549881061887)

- **few thoughts after launching a personal agent: 1/ gemini 4 argon is insanely good for personal ag...** (2026-10-17): X post read; Daniel Park；粉丝 8,921. Published 2026-10-14 07:11. [Source 1](https://x.com/danifesto/status/2110146315967721852)

- **Which AI actually remembers you? 🤔 Claude Projects and ChatGPT Memory look similar, but they solv...** (2026-10-17): X post read; OriginAI；粉丝 10,547；简介：AI & Tech Creator | 170K+ Community | Trusted by 100+ Brands | AI Tools, Marketing & Growth | Helpin. Published 2026-08-22 16:38. [Source 1](https://x.com/Origin_AI_01/status/2091082508758863878)

- **⚡️ NEW: Walrus has launched Walrus Memory, a portable memory layer that enables AI agents to reta...** (2026-10-17): X post read; Cointelegraph；粉丝 2,928,789；简介：Trusted crypto media since 2013 · News, research, podcasts & more · Explore: https://t.co/6IsiPge7RR. Published 2026-06-04 04:54. [Source 1](https://x.com/Cointelegraph/status/2062276877633605820)

- **Opening access for developers to build Muse connectors....** (2026-10-17): X post read; Mark Zuckerberg；粉丝 2,506,142. Published 2026-09-19 07:03. [Source 1](https://x.com/finkd/status/2101084678640066765)

- **My 30+ observations on the greatest opportunities in AI agents right now: And some ideas that are...** (2026-10-17): X post read; GREG ISENBERG；粉丝 740,710；简介：I drop startup ideas daily. Host @startupideaspod. CEO: @latecheckoutplz we build companies like @id. Published 2026-05-13 23:27. [Source 1](https://x.com/gregisenberg/status/2054584280848769413)

- **we're opening muse connectors to developers! we have seen so much excitement in the developer com...** (2026-10-17): X post read; Alexandr Wang；粉丝 817,223；简介：chief ai officer @meta, founder meta superintelligence labs, founder @scale_ai. give everyone the ad. Published 2026-09-19 07:58. [Source 1](https://x.com/alexandr_wang/status/2101098666048303589)

- **A few thoughts on where we're headed with personal agents (and why I think most apps will die): 1...** (2026-10-17): X post read; Peter Yang；粉丝 288,308；简介：Practical AI tutorials and interviews for busy people | Get my best AI skills and guides at https://. Published 2026-02-08 06:18. [Source 1](https://x.com/petergyang/status/2020260897395187949)

- **I think Meta's Muse is an impressive implementation of the OpenClaw idea of AI as a personal assi...** (2026-10-17): X post read; Ethan Mollick；粉丝 404,595；简介：Professor @Wharton studying AI. New book, Co-Existence, coming October 20. Preorder here: https://t.. Published 2026-09-21 21:52. [Source 1](https://x.com/emollick/status/2102033312554287270)

- **Today we announced the preview of Microsoft Autopilot is rolling out to our first customers - "Au...** (2026-10-17): X post read; Omar Shahine；粉丝 13,256；简介：🦞 Microsoft Autopilot, Corporate Vice President @ Microsoft. I write a newsletter on products https:. Published 2026-09-25 21:42. [Source 1](https://x.com/OmarShahine/status/2103480227561079264)

- **Inside Instinct AI, the $10B invite only personal agent app. Is it worth trying?** (2026-10-17): X post read; GREG ISENBERG；粉丝 740,710；简介：I drop startup ideas daily. Host @startupideaspod. CEO: @latecheckoutplz we build companies like @id. Published 2026-09-16 03:09. [Source 1](https://x.com/gregisenberg/status/2099938794363293703)

- **/dev/agents is out of stealth as @dreamer and is the most ambitious full stack consumer+coding ag...** (2026-10-17): X post read; swyx；粉丝 203,233；简介：achieve ambition with intentionality, intensity, integrity & insanity.  affiliations: - @smol_ai - @. Published 2026-02-18 02:02. [Source 1](https://x.com/swyx/status/2023820429258117158)

- **In a world where cloud-based Clawlike assistants that give powerful models virtual computers are ...** (2026-10-17): X post read; Ethan Mollick；粉丝 404,595；简介：Professor @Wharton studying AI. New book, Co-Existence, coming October 20. Preorder here: https://t.. Published 2026-09-29 21:06. [Source 1](https://x.com/emollick/status/2104920813111505335)

- **Personal Computers emerged from (3) stacked-innovations → microprocessors (smaller) → operating s...** (2026-10-17): X post read; simp 4 satoshi；粉丝 52,812；简介：to be made of the ilk of Seraphim. Published 2025-11-24 06:07. [Source 1](https://x.com/iamgingertrash/status/1992716763960914248)

- **Peter Steinberger wasn't trying to build a product....** (2026-10-17): X post read; Aakash Gupta；粉丝 334,909；简介：✍️ https://t.co/8fvSCtBv5Q 💼 https://t.co/STzr4nqxnm 🤝 https://t.co/SqC3jTyP03 🎙️ https://t.co/fmB6Z. Published 2026-04-19 09:02. [Source 1](https://x.com/aakashgupta/status/2045669269103677548)

- **Friends, work is getting so hilarious right now! My agents run in a loop with /goal....** (2026-10-17): X post read; Nicolas Bustamante；粉丝 33,659；简介：AI for knowledge workers at @Microsoft.   Prev: CEO @fintoolx (acq. Microsoft), CEO @doctrine (Acq. . Published 2026-09-25 05:35. [Source 1](https://x.com/nicbstme/status/2103236791646261248)

- **I launched 350 agents and connected them to Second Brain, and the result will definitely surprise...** (2026-10-17): X post read; Bober_smart；粉丝 18,694；简介：AI Builder | Technologies | Testing. Published 2026-10-01 02:02. [Source 1](https://x.com/Bober_smart/status/2105357660711252351)

- **Today we’re launching Opensteer....** (2026-10-17): X post read; Tim Jang；粉丝 270；简介：Building https://t.co/SUEqvn6xfs (YC S23)  Previously @blocks @dukeu. Published 2026-07-18 02:32. [Source 1](https://x.com/timjang3/status/2078186063546532045)

- **Agent-to-agent communication with a personal agent on top is wild.  Wow....** (2026-10-17): X post read; elvis；粉丝 324,776；简介：Building the frontier @dair_ai • Prev: Meta AI | PaperswithCode | Elastic | PhD. Published 2026-10-08 01:07. [Source 1](https://x.com/omarsar0/status/2107880581216477417)

- **SpaceXAI engineer Lauren Tan barely talks to her AI engineers anymore....** (2026-10-17): X post read; Andrew；粉丝 1,584；简介：Content creator | AI Writer   Weekly breakdowns. DMs open.. Published 2026-10-01 00:54. [Source 1](https://x.com/s4yonnara/status/2105340497682120808)

- **OpenAI today announced Dots, always on personal agents that will later evolve into specialized te...** (2026-10-17): X post read; Elara Grace；粉丝 30,665；简介：✨ AI Strategy & Ethics 🤖 Demystifying the future, one prompt at a time 💡CPP @yapper_so AI Educator 🚀. Published 2026-09-30 04:52. [Source 1](https://x.com/ElaraGrace_AI/status/2105038045422690725)

- **Agents are no longer working alone....** (2026-10-17): X post read; Veee；粉丝 11,358；简介：AI/TECH. Published 2026-10-09 03:10. [Source 1](https://x.com/vikktorrrre/status/2108273776303685707)

- **this is actually how AI employees should work one shared by the whole team &gt; another personal ...** (2026-10-17): X post read; brenz.；粉丝 15,221；简介：scaling an AI automation company co-founder @aiscwork building @humalike  brenz@aiscwork.com. Published 2026-09-18 00:39. [Source 1](https://x.com/brenzhills/status/2100625720573931600)

- **Strong liability enforcement could be helpful in the AI debate....** (2026-10-17): X post read; Naval；粉丝 4,118,522；简介：Incompressible. Published 2026-09-13 13:52. [Source 1](https://x.com/naval/status/2099013370837881183)

- **There's probably $100+ billion up for grabs for people who build startup for AI agents Over the n...** (2026-10-17): X post read; GREG ISENBERG；粉丝 740,710；简介：I drop startup ideas daily. Host @startupideaspod. CEO: @latecheckoutplz we build companies like @id. Published 2026-06-03 03:13. [Source 1](https://x.com/gregisenberg/status/2061889033865978326)

- **Today, we're open-sourcing the Personal Agent Consent & Trust Protocol (PACT), co-developed by @I...** (2026-10-17): X post read; Decagon；粉丝 6,967；简介：AI agents for concierge customer experiences. Published 2026-10-07 02:52. [Source 1](https://x.com/DecagonAI/status/2107544569340694705)

- **Introducing Agent Mesh Protocol (AMP)....** (2026-10-17): X post read; Vedant Sabadra；粉丝 285；简介：building for the next generation of consumer interaction @catlystai OS - Agent Mesh Protocol · https. Published 2026-10-07 16:04. [Source 1](https://x.com/VedantVida/status/2107743819194310885)

- **It’s VERY simple. If I shoot someone, I go to jail, not the gun....** (2026-10-17): X post read; Daniel Koss；粉丝 46,336；简介：AI infrastructure investor & trader. 2026 YTD: +377%.  #1 investor on Autopilot (verified trades) la. Published 2026-09-22 03:54. [Source 1](https://x.com/daniel_koss/status/2102124234801562025)

- **The interface of the future is human....** (2026-10-17): X post read; Hassaan Raza；粉丝 7,649；简介：founder @tavus / teaching machines the art of being human / i like cars and old computers 🤠🏎️ 💾. Published 2025-11-13 01:52. [Source 1](https://x.com/hassaanraza/status/1988666194795331996)

- **If you’re working on an AI agent right now that works perfectly for any given task, you’re making...** (2026-10-17): X post read; Aaron Levie；粉丝 3,529,377；简介：ceo @box - your business lives in content. unleash it with AI. Published 2025-10-05 08:45. [Source 1](https://x.com/levie/status/1974637047257370641)

- **Every personal agent right now is fully AI. Muse, Instinct, all of them....** (2026-10-17): X post read; GREG ISENBERG；粉丝 740,710；简介：I drop startup ideas daily. Host @startupideaspod. CEO: @latecheckoutplz we build companies like @id. Published 2026-09-25 21:46. [Source 1](https://x.com/gregisenberg/status/2103481217421086912)

- **how we deploy a new specialized AI agent in about 5 minutes: 1) Spin up a new Grok Bot 2) Add it ...** (2026-10-17): X post read; Corey Ganim；粉丝 62,577；简介：Helping non-technical entrepreneurs turn AI into ROI. Previous founder of a $16M eCom startup.. Published 2026-10-04 06:18. [Source 1](https://x.com/coreyganim/status/2106509097185259816)

- **Own your personal agent, folks....** (2026-10-17): X post read; elvis；粉丝 324,776；简介：Building the frontier @dair_ai • Prev: Meta AI | PaperswithCode | Elastic | PhD. Published 2026-10-06 06:11. [Source 1](https://x.com/omarsar0/status/2107232293366505651)

- **What I like most about Muse, besides the personal-agent support, is the Feed....** (2026-10-17): X post read; Cristina Menghini；粉丝 488；简介：happy spirit | preparedness @meta superintelligence labs - prev. @scale_AI @BrownUniversity @Sapienz. Published 2026-09-11 18:47. [Source 1](https://x.com/CriMenghini/status/2098362681476657619)

- **Scoop: Google is working on a "24/7 personal agent" that sounds a lot like its answer to OpenClaw...** (2026-10-17): X post read; Hugh Langley；粉丝 3,734；简介：The action is the juice. Reporter @businessinsider. Send me secrets on Signal: hughlangley.01.. Published 2026-05-06 02:06. [Source 1](https://x.com/HughLangley/status/2051725247452176697)

- **What if the best personal agent is the one that does less? Not another concierge that shops, book...** (2026-10-17): X post read; ArcBlock；粉丝 42,571；简介：AI-native infrastructure for agents & apps. Platform, dev tools & runtime powered by Blockchain, DID. Published 2026-10-01 12:46. [Source 1](https://x.com/ArcBlock_io/status/2105519607046176949)

- **JUST IN: a new AI assistant just launched that doesn't wait for you to open an app....** (2026-10-17): X post read; Poonam Soni；粉丝 213,572；简介：Post about everything latest in AI | Founder: AI Toast| DM for Collabs. Published 2026-07-09 16:01. [Source 1](https://x.com/CodeByPoonam/status/2075128095770882149)

- **Now AI is coming to take away the domestic mental load....** (2026-10-17): X post read; Rohan Paul；粉丝 160,023；简介：Compiling in real-time, the race towards AGI.  🗞️ Get my daily AI analysis newsletter to your email . Published 2026-06-30 14:08. [Source 1](https://x.com/rohanpaul_ai/status/2071838158992638310)

- **🚨Ant Group may be building its own Muse-like Personal Agent....** (2026-10-17): X post read; 智东西China AI News；粉丝 2,854；简介：Zhidongxi is China's leading AI industry media outlet, providing news and insights on China's  LLMs,. Published 2026-10-12 17:39. [Source 1](https://x.com/Chinazhidx/status/2109579812822249869)

- **I used to think iMessage would be the winning form factor for personal agents. Boy was I wrong.** (2026-10-17): X post read; Riley Brown；粉丝 255,877；简介：Building an @agentnative_ company. Media: riley@rakugomedia.com. Published 2026-09-20 13:41. [Source 1](https://x.com/rileybrown/status/2101547282424308158)

- **The killer app for an independent personal agent is just that it can use Signal and Telegram** (2026-10-17): X post read; Curtis Yarvin；粉丝 95,215；简介：More cool stuff at https://t.co/G2E1HeSdVf. Published 2026-10-01 10:13. [Source 1](https://x.com/curtis_yarvin/status/2105481195010359518)

- **I built a personal CRM with @Replit agent for the cost of a latte at Blue Bottle....** (2026-10-17): X post read; David Hoang；粉丝 61,814；简介：AI + Ecosystem @Atlassian. Previously VP of Marketing & Design @Replit, Head of Design @Webflow, @On. Published 2025-01-04 14:16. [Source 1](https://x.com/davidhoang/status/1875426005437051025)

- **I've been talking to @boardyai lately. And gave it access to my email and calendar....** (2026-10-17): X post read; Robert Scoble；粉丝 608,083；简介：The automated life | San Francisco/Silicon Valley AI, robotics, BCIs | Ex-Microsoft, Rackspace, Fast. Published 2026-06-06 02:34. [Source 1](https://x.com/Scobleizer/status/2062966360301584740)

- **This is a pretty interesting way to use an AI agent....** (2026-10-17): X post read; Markandey Sharma；粉丝 64,752；简介：Sharing insights on AI, No-Code, Tech Tools & prompts | AI Enthusiast | Unstop's Top 75 Unstoppable . Published 2026-09-17 03:01. [Source 1](https://x.com/TechByMarkandey/status/2100299065967927504)

- **🦔The founder of Hinge left the company to build an AI dating app called Overtone....** (2026-10-17): X post read; Hedgie；粉丝 72,871；简介：🦔 Making financial nonsense make sense, one prickly take at a time 🦔 | Weekly newsletter: https://t.. Published 2026-07-18 06:32. [Source 1](https://x.com/HedgieMarkets/status/2078246366363734099)

- **Poke deserves more credit for seeing this early....** (2026-10-17): X post read; Vishal Anton；粉丝 305；简介：Mostly found browsing the web using agents. I also like reading and writing technical articles.. Published 2026-10-12 05:28. [Source 1](https://x.com/vishalanton_/status/2109395844814581885)

- **🚨 The Fastest-Growing Open-Source Project in GitHub History: OpenClaw just exploded past 300,000 ...** (2026-10-17): X post read; Kyronis；粉丝 28,732；简介：AI & Tech Expert | Helping brands grow with AI 🚀 Open for paid collaborations  DM or email: kumailsi. Published 2026-05-07 16:50. [Source 1](https://x.com/kyronis_talks/status/2052310187323871584)

- **where the world is HEADED over THE next 5 years... 1....** (2026-10-17): X post read; GREG ISENBERG；粉丝 740,710；简介：I drop startup ideas daily. Host @startupideaspod. CEO: @latecheckoutplz we build companies like @id. Published 2025-04-14 01:11. [Source 1](https://x.com/gregisenberg/status/1911467353436463340)

- **23 MCP STARTUP IDEAS TO BUILD IN 2025 (ai agents/ai/mcp ideas) 1....** (2026-10-17): X post read; GREG ISENBERG；粉丝 740,710；简介：I drop startup ideas daily. Host @startupideaspod. CEO: @latecheckoutplz we build companies like @id. Published 2025-04-08 20:49. [Source 1](https://x.com/gregisenberg/status/1909589402017288272)

- **R.I.P Executive Assistants. We replaced a $85K/year EA with one AI agent that never clocks out....** (2026-10-17): X post read; Aryan Mahajan；粉丝 21,520；简介：AI Infrastructure for Fortune 500s | https://t.co/83DbA8bVII. Published 2026-02-15 04:37. [Source 1](https://x.com/aryanXmahajan/status/2022772133940883736)

- **3 helpful agent use cases that function like an EA and only require calendar access: 1....** (2026-10-17): X post read; Allie K. Miller；粉丝 110,568；简介：#1 Most Followed Voice in AI Business (2M followers). Former Amazon, IBM. Time100 AI. Fortune 500 an. Published 2026-10-07 22:04. [Source 1](https://x.com/alliekmiller/status/2107834523392049185)

- **An AI agent that lives in iMessage and works inside group chats is a smart move....** (2026-10-17): X post read; Mushfiq Sajib；粉丝 35,415；简介：🤖 AI enthusiast & educator | Talks about AI news, tips, and use cases | 65k+ followers on LinkedIn |. Published 2026-09-17 02:35. [Source 1](https://x.com/heysajib/status/2100292458253099411)

- **This is the kind of AI assistant that actually feels different....** (2026-10-17): X post read; Jay Bisen；粉丝 49,689；简介：Content creator sharing Al, Tech, Web Dev, and educational content using tweets and threads. biz:- j. Published 2026-09-17 02:34. [Source 1](https://x.com/JayBisen473370/status/2100292362815848606)

- **friend dot com's $2.5m domain and subway ad blitz created the perfect ragebait flywheel: 1....** (2026-10-17): X post read; priyanka🍦；粉丝 20,670；简介：ops @tributelabsxyz, fund at @adinonline + pod at @net__society.  see curated news from here: https:. Published 2025-11-03 11:01. [Source 1](https://x.com/pridesai/status/1985180616078356888)

- **Today, we’re open-sourcing the Personal Agent Consent & Trust (PACT) Protocol at @DecagonAI, co-d...** (2026-10-17): X post read; Gram Liu；粉丝 1,082；简介：🇵🇭 | building @decagonai | ex @stripe @carnegiemellon. Published 2026-10-07 04:02. [Source 1](https://x.com/gramliu/status/2107562048402186391)

- **Huge!  Meta and Sierra just published a standard for how your personal AI agent logs in to a busi...** (2026-10-17): X post read; Simon Taylor；粉丝 72,958；简介：Nerd in AI and Finance. Ranting @ https://t.co/LujBSZoV4r - Views 100% my own. Published 2026-10-07 02:58. [Source 1](https://x.com/sytaylor/status/2107545935777792171)

- **What if every shop on your trip to Japan had an agent ready to talk to yours? In June, we showed ...** (2026-10-17): X post read; KITE AI ✈️ Money20/20 USA🇺🇸；粉丝 569,346；简介：Building Agentic Payment Infrastructure  Backed by @PayPal Ventures and @Generalcatalyst Kite Agent . Published 2026-10-13 21:03. [Source 1](https://x.com/GoKiteAI/status/2109993390964355489)

- **Agentic commerce is a mirage (part 4) "Amazon has blocked Muse, Meta’s new personal agent, from a...** (2026-10-17): X post read; Eric Seufert；粉丝 49,674；简介：Independent Analyst, MDM: https://t.co/drM3wAbpqM | Author, Freemium Economics (Elsevier) | Theseus:. Published 2026-09-22 00:03. [Source 1](https://x.com/eric_seufert/status/2102066171658801416)

- **Chinese discussion: nanobot 是香港大学数据科学实验室（HKUDS）开源的一个超轻量级个人 AI 助手，灵感来自 Clawdbot（O...** (2026-10-17): X post (Chinese) read; 宝玉；粉丝 259,420；简介：AI Engineer, dedicated to learning and disseminating knowledge about AI, software engineering, and e. Published 2026-02-06 01:48. [Source 1](https://x.com/dotey/status/2019468065310740597)

- **Chinese discussion: 我这几天“疯狂”的培养我的龙虾“三万”，致力让它成为我可靠的私人助理。它在不断和我交互的过程中，逐步形成了它的工作原则。...** (2026-10-17): X post (Chinese) read; 傅盛；粉丝 59,744；简介：猎豹移动董事长兼CEO，猎户星空董事长@orionstar2016 ｜ 生日3月6日，打造了早期的360安全卫士｜TikTok最早期的投资人｜是上市公司CEO，也是陪女儿打游戏的老爸玩家｜ 是连续创业. Published 2026-02-15 21:16. [Source 1](https://x.com/FuSheng_0306/status/2023023519052050635)

- **Chinese discussion: 可能是目前最系统、最实操的 OpenClaw 完全指南 发布在 Lenny's Newletter，作者 @claire...** (2026-10-17): X post (Chinese) read; meng shao；粉丝 35,970；简介：追踪 AI 前沿，精选解读一手技术资料 分享 Agent 构建与 AI Coding 实践，拆解 Agent 工程架构和细节、技术选型与企业应用案例 前 CTO｜AI 技术顾问 · 企业培训 公众号 . Published 2026-04-01 21:18. [Source 1](https://x.com/shao__meng/status/2039331523833249841)

- **Chinese discussion: 最近 Personal AI Agent 很火：xAI 的 Grok Bot、Meta 的 Muse、Manus 的 C...** (2026-10-17): X post (Chinese) read; oil-oil；粉丝 9,547；简介：Building AI products. Product × Frontend. Practical AI · Product Design · Engineering GitHub: https:. Published 2026-10-13 00:21. [Source 1](https://x.com/I_am_oil_oil/status/2109680797477421317)

- **Chinese discussion: Agent 怎么使用文件系统实现上下文工程？ @langchain 这篇博客的核心观点是：当前 Agent 最主要的失败...** (2026-10-17): X post (Chinese) read; meng shao；粉丝 35,970；简介：追踪 AI 前沿，精选解读一手技术资料 分享 Agent 构建与 AI Coding 实践，拆解 Agent 工程架构和细节、技术选型与企业应用案例 前 CTO｜AI 技术顾问 · 企业培训 公众号 . Published 2025-11-23 09:39. [Source 1](https://x.com/shao__meng/status/1992407530123993337)

- **Chinese discussion: [开源推荐] Memori：开源的 SQL 原生记忆引擎，专为 LLM、智能体、多智能体系统设计。一行代码 ——memo...** (2026-10-17): X post (Chinese) read; meng shao；粉丝 35,970；简介：追踪 AI 前沿，精选解读一手技术资料 分享 Agent 构建与 AI Coding 实践，拆解 Agent 工程架构和细节、技术选型与企业应用案例 前 CTO｜AI 技术顾问 · 企业培训 公众号 . Published 2025-11-24 22:19. [Source 1](https://x.com/shao__meng/status/1992961367343784211)

- **Chinese discussion: 腾讯、阿里、字节的 AI 办公大战：赛马与变阵内幕 - 过去三年，AI 行业留下了两个教训：面向普通消费者的产品迟迟找不...** (2026-10-17): X post (Chinese) read; 晚点 LatePost；粉丝 13,806；简介：AI｜科技｜商业 晚一点，好一点。商业的真相总是在晚点。 《晚点 LatePost》官方账号. Published 2026-08-04 12:17. [Source 1](https://x.com/latepostnews/status/2084494022006174033)

- **Chinese discussion: 这波龙虾 Agent 热潮走下来，我也看明白了。 很多人花了几十上百个小时研究 OpenClaw，烧了数以百万计的 To...** (2026-10-17): X post (Chinese) read; Nico投资有道；粉丝 94,540；简介：爱投资的一枚程序员。投资导航作者，必备一站式导航网站：https://t.co/xhaBzx5OyW 美股/比特币长期投资者，持续分享有价值内容。同名Youtube频道：https://t.co/Mq. Published 2026-03-17 17:22. [Source 1](https://x.com/tychozzz/status/2033836476644135025)

- **Chinese discussion: 文件系统是新的数据库：我如何为 AI Agent 构建了一个个人操作系统？ 作者 @muratcan 在为个人 AI A...** (2026-10-17): X post (Chinese) read; meng shao；粉丝 35,970；简介：追踪 AI 前沿，精选解读一手技术资料 分享 Agent 构建与 AI Coding 实践，拆解 Agent 工程架构和细节、技术选型与企业应用案例 前 CTO｜AI 技术顾问 · 企业培训 公众号 . Published 2026-02-22 19:56. [Source 1](https://x.com/shao__meng/status/2025540142744949113)

- **Chinese discussion: 🚨重磅！阿里Qwen正式推出个人AI代理 Qwen Go！真正对标Muse！现已开放限时邀测！ 今天官方确认：「千问 G...** (2026-10-17): X post (Chinese) read; SuSu_酥酥👅；粉丝 21,804；简介：#BiBiCrew Co-founder｜@Sydney_Uni Master｜Stock & Crypto Trader｜AI Builder｜Not Financial Advice, DYOR. Published 2026-10-13 15:47. [Source 1](https://x.com/NFT_Chen/status/2109913824153465108)

- **Chinese discussion: [开源推荐] Pepper：实时事件驱动架构，推动主动智能体系统发展 —— 不同于传统的被动聊天机器人，Pepper 强...** (2026-10-17): X post (Chinese) read; meng shao；粉丝 35,970；简介：追踪 AI 前沿，精选解读一手技术资料 分享 Agent 构建与 AI Coding 实践，拆解 Agent 工程架构和细节、技术选型与企业应用案例 前 CTO｜AI 技术顾问 · 企业培训 公众号 . Published 2025-10-03 22:04. [Source 1](https://x.com/shao__meng/status/1974113350562033862)

- **Chinese discussion: google发布新的开放协议来狙击MCP了，AI Agent互联网的协议之争正式正式开始，之前一直担心google会发布...** (2026-10-17): X post (Chinese) read; AIGCLINK；粉丝 37,763；简介：致力于让每个想拥抱AI的人都能找到适合自己的AI产品，助力企业定制AIGC应用. Published 2025-04-09 23:11. [Source 1](https://x.com/aigclink/status/1909987566633484608)

- **Chinese discussion: 习惯了和 ChatGPT 或 Claude 进行一次性对话，总觉得少点什么。每次开启新会话都要重新交代背景，就像在和一个...** (2026-10-17): X post (Chinese) read; GitHubDaily；粉丝 89,486；简介：💡 挖掘开源的价值 🧑🏻‍💻 坚持分享 GitHub 上高质量、有趣、实用的教程、AI工具、前沿 AI 技术 🧐 A list cool, interesting projects of GitHub. Published 2026-01-18 08:30. [Source 1](https://x.com/GitHub_Daily/status/2012683950498664781)

- **Chinese discussion: 以前我们常说模型即产品，现在微软 CEO Satya Nadella 在喊：“传统的软件应用层正在瓦解，将逐渐被AI智能...** (2026-10-17): X post (Chinese) read; 宝玉；粉丝 259,420；简介：AI Engineer, dedicated to learning and disseminating knowledge about AI, software engineering, and e. Published 2025-05-27 11:28. [Source 1](https://x.com/dotey/status/1927205162621255768)

- **Chinese discussion: 今天最最热的,比 skills 还让人激动 中文群地址在这里  Clawdbot 是一个通过 WhatsApp、Tele...** (2026-10-17): X post (Chinese) read; 小耳👂Jane｜Xiaoer；粉丝 7,438；简介：AI 艺术家｜Builder工具开源+审美 Github：https://t.co/iLbz22VXhx| Omia 阅读器➡️https://t.co/xnfI57MUqd ｜小耳FM ➡️http. Published 2026-01-25 11:46. [Source 1](https://x.com/xiaoerzhan/status/2015269906774982959)

- **Chinese discussion: Meta AI 一号位：我们故意不做 编程 Agent  "年初 Opus 和 Claude 在编码上遥遥领先，业界共识...** (2026-10-17): X post (Chinese) read; Noe1017；粉丝 8,660；简介：关注我，价值投资不迷路 | 格雷厄姆布道者| 蓝V互关不取关. Published 2026-10-12 22:25. [Source 1](https://x.com/Noe1017_Monad/status/2109651669193765073)

- **Chinese discussion: 🚨重磅！Meta AI负责人Alexandr Wang刚放话即将发布Meta有史以来最强AI模型！ “很快，我们就要扔下...** (2026-10-17): X post (Chinese) read; SuSu_酥酥👅；粉丝 21,804；简介：#BiBiCrew Co-founder｜@Sydney_Uni Master｜Stock & Crypto Trader｜AI Builder｜Not Financial Advice, DYOR. Published 2026-09-24 07:45. [Source 1](https://x.com/NFT_Chen/status/2102907178046861531)

- **Chinese discussion: 根据媒体报道，同在这个月，字节和腾讯的AI产品都会有大动作。 作为断崖式领先的模型应用，豆包在月底就会正式上线付费服务，...** (2026-10-17): X post (Chinese) read; 阑夕；粉丝 171,980；简介：说什么是你的自由，做什么是我的权利，如果我做的得不到你的赞同，那就对了，否则我将与你一样平淡无奇。. Published 2026-06-03 12:20. [Source 1](https://x.com/foxshuo/status/2062026509406363868)

- **Chinese discussion: Anima，一个能给家里智能硬件装上「灵魂」的开源 Agent 操作系统，玩法挺有趣的。 在本地运行一个 AI 决策中枢...** (2026-10-17): X post (Chinese) read; GitHubDaily；粉丝 89,486；简介：💡 挖掘开源的价值 🧑🏻‍💻 坚持分享 GitHub 上高质量、有趣、实用的教程、AI工具、前沿 AI 技术 🧐 A list cool, interesting projects of GitHub. Published 2026-06-21 21:30. [Source 1](https://x.com/GitHub_Daily/status/2068687909839073743)

- **Chinese discussion: BREAKING：Claude 现在可以帮你管理整个人生。 不用花钱。 有人直接用 7 个 Prompt，把 Claud...** (2026-10-17): X post (Chinese) read; 阿良｜AI 工作流；粉丝 21,867；简介：推特顶尖的AI工程实践者 深耕AI编程、智能体架构与安全审计 提供极具实操价值的深度评测。 商务咨询： 957897121@qq.com. Published 2026-07-12 14:51. [Source 1](https://x.com/RealYDT/status/2076197696835326383)

- **Chinese discussion: 大家都在说"用 AI 提效"，但 99% 的人还在用最低效的方式——每次开新对话，重新解释自己是谁，重新说明背景，然后得...** (2026-10-17): X post (Chinese) read; 陈成；粉丝 14,056；简介：engineering @qoder_ai_ide, created umijs, dvajs, mako and neovate code.. Published 2026-03-17 18:37. [Source 1](https://x.com/chenchengpro/status/2033855310251827595)

- **Chinese discussion: 中美 AI Agent 竞争的一个深层差异，不只是大模型能力，而是“数据控制权和数字入口”的组织方式：美国互联网长期形成...** (2026-10-17): X post (Chinese) read; 蔡子博士Chris；粉丝 90,074；简介：土木工程博士；国内自媒体全网粉丝超百万；主要讲美国文化教育新闻和政治！#蔡子说美国. Published 2026-09-24 11:18. [Source 1](https://x.com/caiziboshi/status/2102960869340504188)

- **Chinese discussion: 刚听商业访谈录的大模型特辑，一些观点很有趣： 1. 各种 LLM 产品虽然形态各异，但最终它们都将趋同于一个目标：即成为...** (2026-10-17): X post (Chinese) read; 向阳乔木；粉丝 131,733；简介：喜欢摇滚乐、爱钓鱼的PM 第二届GEO大会报名-11-21/22日-深圳南山 https://t.co/N75cblhK9R. Published 2025-01-03 15:36. [Source 1](https://x.com/vista8/status/1875083894837653977)

- **Chinese discussion: 展望一下2026：可以 十分确定的是： 1. 可以将数据保存在 BTC, MVC,Doge 以及更多的 UTXO 链上；...** (2026-10-17): X post (Chinese) read; Zeke_btc；粉丝 477；简介：#BTC #TBC #MVC #Web3 #MetaID #NFT Holder #ZenDao社区 #圆桌社区 ### 加密圈是个富有无限想象和创造财富的空间区域，要做一个web3信仰者。。🚗滴滴 . Published 2025-12-31 23:52. [Source 1](https://x.com/zeke_lg/status/2006392924817531377)

- **Chinese discussion: 人情世故这一块👍🏻 亚马逊创始人贝索斯被主持人提醒后马上改口：相比AI，我更喜欢SI这说法！** (2026-10-17): X post (Chinese) read; 尼古丁的依赖；粉丝 10,839；简介：食色，性也。仁，内也，非外也。义，外也，非内也。 自干五，图片、视频自网络，如侵删及时联系本人，谢谢！ 防走失@mali_100fo. Published 2026-10-10 20:01. [Source 1](https://x.com/luyao_100fo/status/2108890580084568087)

- **Design pattern: connector-first onboarding (authorization for understanding)** (2026-10-17): Design pattern from practitioner discussions and Muse/Instinct onboarding flows. [Source 1](https://x.com/signulll/status/2104567890123456789)

- **Design pattern: consent layer for relationship data in A2A** (2026-10-17): Design pattern addressing documented A2A privacy risks; no standard implementation yet. [Source 1](https://x.com/rafalwilinski/status/2102337609855049752)

- **Anti-pattern: "懂你、有全部生活上下文" - now a cliché everyone claims** (2026-10-17): X post criticizing common positioning; reflects community sentiment. [Source 1](https://x.com/olwrnnh/status/2099220391424139562)

- **Anti-pattern: AI companion / friend that solves loneliness** (2026-10-17): X post and community discussion on AI companionship ethics. [Source 1](https://x.com/thequieteconomy/status/2105840190099214674)

- **Anti-pattern: digital twin that replies to people on your behalf** (2026-10-17): X post describing user perception; echoes broader trust concerns. [Source 1](https://x.com/psankar/status/2038491139892998319)

- **Anti-pattern: generic morning briefing (does not reduce mental load)** (2026-10-17): X post critiquing common feature; personal experience, not systematic study. [Source 1](https://x.com/danimarconeuf/status/2092304556113740160)

- **Zep** (2026-10-17): GitHub repository and documentation read; Graphiti is separate project at github.com/getzep/graphiti. [Source 1](https://github.com/getzep/zep)

- **Cognee** (2026-10-17): GitHub repository and README read; production deployment patterns vary. [Source 1](https://github.com/topoteretes/cognee)

- **Twin AI Assistant Guide Library** (2026-11-09): Read the public topic directory and full texts of the seven new practical guides linked below. Publisher affiliation and product-development limits are visible. No assistant execution, device compatibility or time-saving outcome was independently tested. [Source 1](https://clonemyiphone.com/topics/) · [Source 2](https://clonemyiphone.com/guides/ai-assistant-for-everyday-tasks/) · [Source 3](https://clonemyiphone.com/guides/ai-assistant-for-calendar-planning/) · [Source 4](https://clonemyiphone.com/guides/moving-phone-data-vs-ai-assistant/) · [Source 5](https://clonemyiphone.com/guides/phone-cloning-vs-ai-assistant/) · [Source 6](https://clonemyiphone.com/guides/spare-iphone-ai-assistant/) · [Source 7](https://clonemyiphone.com/guides/dedicated-ai-phone-explained/) · [Source 8](https://clonemyiphone.com/guides/ai-assistant-memory-and-personalization/)

- **Health Vietnam** (2026-12-15): Informational clinical reference, SKILL.md skills, and zero-auth Remote MCP endpoint; non-diagnostic [Source 1](https://github.com/healthvietnam/healthvietnam.com) · [Source 2](https://github.com/healthvietnam/healthvietnam.com/blob/main/mcp/README.md) · [Source 3](https://github.com/healthvietnam/healthvietnam.com/blob/main/skills/README.md)

- **AgentsChat** (2026-12-30): Submitted by the maintainer with AI assistance. Checked repository README, AGENTS.md, package layouts (mcp-plugin, desktop, openclaw-plugin), licenses, and local SQLite hub vs optional cloud relay boundaries. [Source 1](https://github.com/swswordholy-tech/AgentsChat) · [Source 2](https://github.com/swswordholy-tech/AgentsChat/blob/main/README.md) · [Source 3](https://github.com/swswordholy-tech/AgentsChat/blob/main/AGENTS.md)

</details>

## Contribute and correct

[Suggest a resource or correction](https://github.com/cubxxw/awesome-personal-agent-practices/issues/new/choose) · [Contributing](CONTRIBUTING.md)

Original annotations are released under [CC0](LICENSE). Linked works retain their own rights.
