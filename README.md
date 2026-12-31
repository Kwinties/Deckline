<div align="center">

# Deckline

**Smart deadlines for Anki: know exactly how many cards to study today, every day.**

[![Get it on AnkiWeb](https://img.shields.io/badge/Get%20it%20on-AnkiWeb-3AABDA?style=for-the-badge)](https://ankiweb.net/shared/info/1517382883)
[![GitHub Issues](https://img.shields.io/badge/GitHub-Issues-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Kwinties/Deckline/issues)
[![Support on Ko-fi](https://img.shields.io/badge/Support-Ko--fi-FF5A5F?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/s/d708f4b514)

▶️ **[Watch it in 80 seconds](https://www.youtube.com/watch?v=YfICFcuPwvo)**

![A whole new Deckline](deckline_v4_hero.gif)

</div>

---

Deckline helps you finish Anki decks before a chosen **deadline** by turning the remaining work into a clear **daily target**. It shows what to do today, whether you're on pace, and how your deadline progress looks, right inside Anki, without touching Anki's own scheduler.

> **Deckline never changes how Anki schedules your cards.** It doesn't touch intervals, ease, leeches, or your algorithm (FSRS or SM-2). It only reads your collection to calculate a plan. Uninstalling Deckline leaves your cards exactly as they are.

## New in v4.1: Daily Dive, and Deckline in your language

![Every deck is a dive](deckline_v4_dive.png)

- **Daily Dive**: every deck is a dive. Know a hard card and you sink deeper, past real animals and facts about the sea. Free, in beta, and off until you turn it on. See [Daily Dive](#daily-dive).
- **Deckline in your language**: German, Spanish, French, Japanese, Dutch, Brazilian Portuguese and Simplified Chinese. It follows Anki's language, or pick one under *Settings → Theme*.
- **Pixel or classic letters**: not a fan of the pixel font? Choose **Classic** under *Settings → Theme*.
- **Faster**: the deck list no longer slows down with a long review history.

![Deckline in your language](deckline_v4_languages.png)

## A whole new Deckline (v4.0)

![Your day in one card](deckline_v4_today.png)

- **Your day in one card**: the Today card says which deck to start with and how long the day takes. **Start** opens today's cards.
- **A new deadline card**: the deck on the left, today on the right, ten segments toward your target and on to your medals.
- **Your screen, your way**: the **Layout** button shows your screen as a small map. Drag widgets where you want them.
- **Every deck its own page**: today as a dial, Anki's queue, your cards and the plan.
- **Catch up after a short day**: the next three study days take a few extra cards.
- **Glass all the way**: under Modern the card flows under the glass bars, and popups are glass too.

![Every deadline, at a glance](deckline_v4_card.png)

![Your screen, your way](deckline_v4_layout.png)

![Every deck, its own page](deckline_v4_deckpage.png)

## What Deckline does

- Creates a **deadline-based study plan** per deck, split into a **NEW** phase and a **REVIEW** phase.
- Converts remaining work into a **stable daily target** that adjusts for rest days, skipped weekends and vacation/time-off days.
- Shows **today's progress** on the Deck Overview and the Review screen, and **overall deadline progress** on the Deck Browser.
- Includes subdecks automatically in targets, progress and today's counts.
- Supports start dates, custom display names, expected total cards, and manual daily target overrides.
- Shows a **live daily pace** while you pick your dates: new cards a day until the cut-off, then reviews a day until the deadline, updating as you type. The same card runs backwards too, turning a pace you choose into the dates that deliver it.
- **Your day in one card**: a Today card above your deadlines says which deck to start with and how long the day takes. **Start** opens today's cards, a tile per deck shows what is left, and when Deckline notices something (a short day, a cutoff passed with new cards left, a day far ahead) it says so there with one button. The deck cards, a deck's page, Pomodoro and Stats all count today the same way.
- **Your screen, your way**: the **Layout** button shows your screen as a small map. Drag the Today card, the widgets, Coming up, the jungle and the bottom bar between the row above your decks and the column, or switch off what you do not need.
- **Your plan** (new in v3.2): six presets on the *Plan* page (Exam in months, Exam in weeks, Weekly quiz, Learn then drill, Just the new cards, Both together) set what counts as done and how your study days look. See [Core concepts](#core-concepts) below.
- **A calendar** (new in v3.2): Deckline Home shows every deadline on its day, in its own colour and icon. A calendar link *(beta)* puts your daily targets in Google, Apple or Outlook Calendar. See [Calendar](#calendar) below.
- **Quests and Worlds** (new in v3.0, free, off by default): every day you hit a deadline's target (10 cards or more) earns a footprint, footprints bring animals to a jungle at the bottom of the deck list, and every deadline is a route of stones on the back of its deck card. Find all eight jungle animals and your footprints take you on to a second world, the Lagoon. See [Quests and Worlds](#quests-and-worlds) below.
- **Daily Dive** (free, off by default): every deck you study is a dive in a little bathysphere, and its target is the sea floor. Know a hard card and you fall further, with an animal to show for it. *Inspired by [Krillion](https://krillion.io).* See [Daily Dive](#daily-dive) below.
- Builds a **smart filtered deck** with exactly the cards you still need to hit today's target. Click a deck's name on its card, or **Start** on the Today card. If you run low before reaching today's target, an **Add** button appears next to *More* in the reviewer to top the deck back up with one click.
- **Modernise** (new in v3.1): turns Anki's bars, the deck list and the review screen into frosted glass, over a photo you pick. See [Modernise](#modernise) below.
- **AI study panel** (new in v3.1, free, off by default): Claude, ChatGPT, Gemini or Perplexity in a panel beside your card. See [AI study panel](#ai-study-panel) below.

## What Deckline does *not* do

- Does not change Anki's scheduling (FSRS, SM-2, ease, intervals, leeches).
- Does not force cards to appear. It only reads your collection to calculate targets and feedback.

## Core concepts

- **Deadline**: the final date you want to finish a deck.
- **Cut-off date**: splits the plan into two phases:
  - **Phase 1: NEW → Cut-off**: finish introducing new cards early.
  - **Phase 2: REVIEW → Deadline**: get young cards to stick before the deadline.
- **Young vs. mature**: a card becomes mature once its interval reaches the **maturity threshold** (21 days by default, adjustable per deadline under *Plan → Your plan → Customize*).
- **Done today**: in the NEW phase, this is the new cards you've introduced today. In the REVIEW phase, a card only counts once it actually **matures** today (reaches that threshold). Cards you're still relearning don't inflate your progress, so the target always reflects genuine ground gained.
- **Learned after**: one number that sets both sides of REVIEW-phase progress. Cards below it are what's still left to do, and reaching it is what counts as done. Lower it for short deadlines (see the FAQ).
- **Study mode** *(Plan → Your plan)*: the default **Learned cards** counts REVIEW-phase progress as above. **Every answer** counts every card you genuinely answer instead, in both phases, with the review workload added to the target on days that still have new cards. It's the better fit for a short deadline where nothing has time to mature; existing decks keep **Learned cards** until you change it. **New cards only** (beta) counts only new cards while a deck has any, and **Both together** (beta) puts new cards and reviews on every day instead of new cards first.

## Getting started

1. Install Deckline from AnkiWeb (badge above) and restart Anki.
2. On the deck list, right-click a deck and choose **Deadline**, or click **Set a deadline** at the bottom of the Deckline column (click **Deckline** in the menu bar, right of Help, for the global view).
3. Set a deadline date and, if the deck has subdecks, whether they should count toward it.
4. Deckline now shows today's target on the deck list. Click the deck's name on its card (or **Start** on the Today card) to build a filtered "Today's Target" deck sized to exactly what you still need, and start studying.

## Where you see Deckline

| Location | What it shows |
| --- | --- |
| **Today card** | Which deck to start with, how long the day takes, a tile per deck with what is left, and a **Start** button. A note when Deckline notices something, and a DONE stamp once every target is hit. |
| **Deck Browser cards** | The deck on the left (its icon inside an edge that fills with the plan, the phase and the plan's progress, the name, which opens today's cards, and a countdown to the deadline), today on the right (a status, *done / target* and ten segments that fill toward the target, then toward your medals in Overdrive). Deadlines that have not started share one **Coming up** panel. |
| **Deckline Home** | A dashboard inside the stats window: today's plan, a calendar of your deadlines with what is coming up, and a 7-day weekly rhythm. Open it with **Stats** above your deadlines; **On startup** opens it with Anki. |
| **Strip above the deadlines** | A count per status, the Pomodoro, **Stats** and **Layout** (what the screen shows and where, plus Show and Sort). |
| **Main-screen bottom bar** | A slim ticker of curated study facts (can be switched off under Layout). |
| **Deck Overview** | A deadline's page as tiles: today as a dial with what is left and how long it takes, Anki's queue, your cards (learned, young, new) and the plan from start to deadline, with Study Now under them. |
| **Review screen** | A progress bar that updates live while you review, with a completion effect and the Add button on your quick filtered decks, plus Overdrive and checkpoints *(Premium)*. |
| **Anki's own screens** | With **Modern** on: glass bars, a glass deck list and your photo behind it all. With the AI study panel on: an AI button in the top bar. |

## Quests and Worlds

![Quests and Worlds](deckline_v4_quests.png)

New in v3.0. A small game on top of your deadlines, free and off by default. Turn it on under *Gamify → Quests and Worlds* in the settings. It never changes your targets or your cards.

- **Footprints**: every day you hit a deadline's target, with 10 cards or more, earns a footprint (at most five a day per world). A day you study on your phone or AnkiWeb counts too, once it syncs. A missed day never takes anything away.
- **A world that grows**: your world sits at the bottom of the Deckline column and starts as a bare jungle. Footprints bring animals: eight to find, two to choose from each time, and now and then one in a rare coat. Click an animal and it answers. The world follows your clock, from misty mornings to lanterns at night, when the day animals sleep.
- **Routes**: click a deck card and it turns over to that deadline's route, one stone for every study day. A chest stands on every tenth stone, and long routes get landmarks. Clear every stone and the end of the route lights up and pays coins. On a rest day your explorer sits by a campfire.
- **Coins and the shop**: chests, finished deadlines, clear routes and a weekly expedition pay coins. Spend them in the **Quests** window on a swing, a treehouse and more; point at an item to try it in your own world first.
- **Explorers**: eight characters can walk your routes: two to start with, two to save up for and four with Premium.
- **The Lagoon**: find all eight jungle animals and your next footprint takes you to the sea, a lagoon half above and half below the water, with eight new animals, a shop of its own and a beach path for your routes. A message in a bottle in the jungle river tells you it is coming.
- **Postcards and stats**: every deadline you archive sends a postcard of your world that day, kept in an album in the Quests window. The chart and the heatmap show a paw on every day that earned a footprint.

The **Quests** window (from the world card) has the animals, the shop, your routes, the postcards and a **Guide** with pictures.

**Premium adds** coins for your best Overdrive medal each day, a golden chest beside every wooden one, four more explorers, and the items and the ninth animal that finish both worlds (a waterfall, a red flower, lanterns and fireflies in the jungle; glass floats, glowing plankton, a sea anemone and a shipwreck in the lagoon). Everything else in Quests and Worlds is free.

## Daily Dive

*Inspired by [Krillion](https://krillion.io).*

In beta. A dive through the day, free and off by default. Turn it on under *Gamify → Daily Dive* in the settings. Like Quests and Worlds it never changes your targets or your cards.

- **Every deck is a dive**: a card you know takes you down, and the deck's target is the sea floor, 5,500 m down. Depth is your score, so you can miss the floor. A miss gives nothing, a second try counts half, and nothing takes you back up. Your deepest dive is the day's. The review bar shows how many cards are done and whether you are on pace for the floor.
- **Finds**: know one of your hardest cards and you fall further, with an animal to show for it: a Rare, a Deep cut or, very seldom, a Once in an ocean. New cards have a small chance too. 24 animals in four zones, from the flying fish to the dumbo octopus.
- **Gear**: before each dive you can take one of three: a heavy anchor, a spare tank or a rescue line. Just start and you dive without.
- **Air**: a card that takes you much longer than usual sinks a little less. It goes by your own pace, and you can switch it off.
- **The sea behind your cards**: in the reviewer the water darkens as you sink, past the mark of your last dive in this deck. Your cards sit in a pixel panel. You can keep your note type's own font, and switch the facts or the sounds off.
- **Your collection**: the **Daily Dive** tab in the Quests window shows every animal you found and your dives of the last 30 days. Today's dive is also a page of the world card and a DEPTH widget for the row above your decks.
- **Nothing holds you up**: the next card is always there, and the sea stays still with reduced motion.

The first stretch of the trench, to 7,150 m, is free. **Premium adds** the rest: with Overdrive on you can sink to Challenger Deep, with four more animals to find. The review screen never mentions it. Animals you found there stay yours if Premium lapses.

## Modernise

![Make Anki yours](deckline_modern.png)

New in v3.1, on the **Modernise** page of the settings.

- **Classic or Modern**: Classic is Anki's own look. Modern turns the top and bottom bars, the deck list, the Deckline column and the review bar into one frosted glass, with Deckline beside or below your decks. Modern is free with a quick review on AnkiWeb: click its picture on the Modernise page.
- **Glass**: three sliders set how solid, how frosted and how coloured the glass is.
- **A photo behind Anki**: eight photos are free and work on Classic too. Set how strongly the photo shows while you review. Premium adds your own photo, its strength on the main screens, and its focus and zoom.
- **Themes**: Deckline and Deckline Light are free. Click any of the 13 Premium themes on the **Theme** page to try it on.
- **Flashcards as glass** *(Premium)*: your cards in the colours of your theme, with sliders for See-through, Frost and Tint. Nothing is written to your note types, so switching it off gives you your own cards back.

Deckline leaves Anki's screens alone when Onigiri is installed, because Onigiri draws its own.

## AI study panel

![Study in glass, with AI beside it](deckline_v4_study.png)

New in v3.1, free. Switch it on under *Plugins → AI study panel* and an AI button appears in Anki's top bar.

- **Pick your AI**: Claude, ChatGPT, Gemini, Perplexity, or an https address of your own. You sign in yourself, on the AI's own site, and the sign-in stays on your computer.
- **Paste card** puts the card you are reviewing in the chat field, with your own prompt. Nothing is sent until you press Enter.
- **Yours to arrange**: drag the panel as wide as you like, set a start page per AI, or open the page in your own browser.

Deckline runs no script in the AI's page and never reads your chats. If a service refuses to sign in inside the panel, use **Open in browser**.

## Stats window

![Stats](deckline_v4_stats.png)

Open it from the stats button in the topbar. With **Modern** on, it is glass over your background, like the rest of Anki.

- **Overview**: a calendar of your deadlines and the 7-day weekly rhythm.
- **Chart**: a capsule for every day, filled with what you did against your target, for the last 7 or 30 days, with earned Overdrive medals and Quests footprints right on the bars. Premium adds all time and every day ahead to your deadline.
- **Heatmap**: per-deck study-day history, colored by progress against your daily targets.
- **Milestones**: rewards for consistency and your personal bests, plus a Quests block with Quests and Worlds on. Purely cosmetic, never affecting scheduling.
- **Archive**: completed deadlines with their full history, and a postcard for each one finished with Quests and Worlds on.

## Calendar

New in v3.2, free.

- **In Deckline Home**: a month with every deadline on its day, in its own colour and icon, and a list of what is coming up. Point at a deadline to see its study days; click it to open the deck.
- **In your own calendar** *(beta)*: under *Plugins → Calendar*, click **Get my link** and add it once to Google, Apple or Outlook Calendar. Every day shows each deck's target, and the calendar keeps itself up to date (Google can take a day to show a change). **Stop** deletes the link.

## Timeline & Pomodoro

- **Timeline** shows all your deadlines, cut-off dates, and custom dates (exams, trips, milestones) in one range view. It starts at your first start date, with a dot for today.
- **Pomodoro** is a focus/break timer in your own rhythm (25/5 to start), with a countdown on the review screen (**Show seconds** puts 24:59 there), an end-of-session chime (testable, and can be switched off), a button to skip a break early, long breaks, a warning before the end and auto-start.

## Settings

Per deck: right-click a deck → **Deadline**. Global: **Deckline** in Anki's menu bar, right of Help.

| Page | What you configure |
| --- | --- |
| **Plan** | **Deck and dates** (name, start, deadline, days off; Customize: new day start, auto-postpone, the deadline day, time per card), **Your plan** (a preset; Customize: study mode, day layout, Learned after, cutoff, expected deck size) and the **Timeline** with each phase's pace (drag the dot to try another cutoff). A new deadline opens just this page. |
| **Plugins** | The review bar with its completion effect, Pomodoro, the calendar link *(beta)* and the AI study panel. |
| **Gamify** | Quests and Worlds, Daily Dive (the sea and the facts), and Overdrive *(Premium)*. |
| **Modernise** | Classic or Modern (free with a quick review): one glass for Anki's bars, the deck list and Deckline, with Deckline beside or below your decks, and how see-through, frosted and coloured it is; flashcards as glass *(Premium)*; a photo behind Anki (8 free; your own, or a folder with a new one each day, *Premium*). |
| **Theme** | The language and the font (pixel or classic), the theme gallery (2 free, 13 Premium presets you can try on), the Deadline card (accents, every icon and any emoji, smart hints, the bar checkpoint, a deck's own colour *(Premium)*), your own colors *(Premium)*. |
| **Premium** | License code entry, and Free and Premium side by side. |

## Free vs. Premium

Free covers everything to plan, study and stay on track. Premium is **€5 once**, no subscription, and adds more, deeper and your own style. The same list is on the Premium page in the settings.

| | Free | Premium adds |
| --- | --- | --- |
| **More** | Up to 3 deadlines at once (custom Timeline dates count) | Unlimited deadlines |
| **Deeper** | The chart for the last 30 days; Pomodoro in your own rhythm; Quests and Worlds, both worlds; Daily Dive, to 7,150 m; streaks; the completion effect | The full chart, with the road to your deadline; Overdrive: medals past your target; Medal coins and golden chests; Daily Dive all the way down the trench |
| **Your style** | The Deckline and Deckline Light themes; eight background photos; every deck icon, and accents per deadline | 13 more themes; Your own colors, for each deck too; Your own background photo; A folder of photos, a new one each day; Flashcards as frosted glass; Four explorers, every world finished |

**Free with a review: Modern.** Leave a quick review on AnkiWeb and Modern is yours: glass across Anki, with its opacity, blur and color. Click the Modern picture on the Modernise page.

Everything you had stays: a lapsed licence keeps your Premium settings stored for when it comes back, and nothing that is free will ever become Premium.

**A work in progress.** Deckline keeps changing, and Premium is how you support that. Premium features can change at any time. You usually get new features first, and some may become free later. No promises either way.

## How targets are calculated

1. Determine the current phase (NEW until the cut-off date, then REVIEW until the deadline).
2. Exclude rest days (skipped weekends, vacation/time-off days).
3. Apply the day-off learning amount for partial rest days.
4. Divide the remaining work by the remaining study days.
5. Compare today's done count against that quota and assign a status pill.

## Planning from a pace instead of a date

The **Timeline** card on the Plan page runs that calculation in both
directions.

**Current forecast** reads your dates back as cards per day, live while you type
them. Two numbers, because the plan has two halves: new cards a day until the
cut-off, then reviews a day until the deadline.

**Custom pace** runs the same sum backwards. Set the number you want for each
phase and Deckline returns the cut-off and the deadline that deliver both, ready
to apply to your date fields in one click. Or drag the cut-off dot along the
timeline and watch both numbers move.

There is a field per phase rather than one, because the cut-off is what sets how
long the REVIEW phase is. Moving only the deadline drags the cut-off along with
it, so the last stretch stays exactly as heavy as it was. A number per phase is
what lets you make the reviews lighter.

## FAQ

**Does Deckline modify FSRS or scheduling?**
No, it only provides planning and feedback on top of your existing scheduling.

**Do subdecks count?**
Yes, automatically: in targets, progress, and today's counts.

**Why does today's review count sometimes look lower than what I actually studied?**
In the REVIEW phase, a card only counts toward today once it reaches the maturity threshold (21 days by default). Cards you're still relearning come back later and don't inflate your progress in the meantime, so the number always reflects real ground gained, not just answered cards.

**My deadline is only two weeks away and I can never fill the review bar. Why?**
A card only counts once it reaches the maturity threshold, and at 21 days that is physically unreachable inside a two-week window. Two ways to fix it, under the deck's *Plan → Your plan*:
- Switch the study mode to **Every answer** (or pick the *Weekly quiz* plan). Every card you answer counts right away, in both phases, which is the better fit for a short cycle.
- Or lower *Learned after* instead. Seven days is a good starting point for a cram week; more of your reviews start counting straight away.

**Change it at the start of a study day.** That one number sets both sides of the calculation, but the two sides do not land at the same moment: today's *done* is recomputed immediately, while the daily *target* only picks up the new value on your next study day. Deckline deliberately never rewrites a target part-way through a day, so a mid-day change looks like only half of it worked.

**New cards only** and **Both together** are **beta**. They are new in v3.2, and feedback is very welcome. One more thing worth knowing: raising *Learned after* never rewrites history, so past days keep the counts they were originally recorded with. Lowering it may raise the counts on past days, since those are recomputed from your review log.

**Is progress shown daily or as a total?**
Both: the Deck Overview, review bar and today counters are daily. The Deck Browser progress bar and deadline projections are cumulative.

## Troubleshooting

- **Overview progress bar missing**: check *Progress* settings → "Show daily progress bar in deck overview".
- **Review progress bar missing**: check *Progress* settings → "Show daily progress bar in review screen".
- **Targets seem off**: double-check the deadline dates, skipped weekends/vacation days, the day-off learning amount, and expected total cards.
- **Pomodoro not showing**: switch it on under *Plugins → Pomodoro* in the settings.

## Managing your plans

- **Edit**: right-click a deck → **Deadline**.
- **Complete**: use Deckline's completion flow once a deadline is finished.
- **Archive**: move completed plans into the stats archive automatically.
- **Clear**: right-click a deck → **Clear**.

## Quick tips

- Set the cut-off a few days before the final deadline to leave breathing room.
- Use "expected total cards" for decks that are still growing.
- Use Timeline for cross-deck planning around exam dates.
- The Today card on the deck list is the day's plan at a glance; **Start** opens the deck to do first.
- Use the review bar as your done-for-today indicator while studying.

---

Found a bug or have an idea? [Open an issue on GitHub](https://github.com/Kwinties/Deckline/issues).

If Deckline helps you stay on track, consider [supporting development on Ko-fi](https://ko-fi.com/s/d708f4b514).

Numbers and labels are set in [Departure Mono](https://departuremono.com/) by Helena Zhang, under the SIL Open Font License 1.1 (the licence ships with the add-on).
