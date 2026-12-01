# Solo mode

A one-player way to play: a single party of heroes built from real, current-season NFL players, against a campaign
of monsters. It takes Crossover's players and Quest board and Co-op's campaign, with no other parties.

## Goals

1. **Play alone, any time in the NFL season.** No friends to gather, no draft to schedule.
2. **Real players, D&D results.** Heroes are visible NFL players, as in Crossover; only the Quest half is played.
3. **Reuse what's built.** Crossover's pool, heroes, kickoff locks, game-day scores and Quest damage, and Co-op's
   campaign rules, chapters, lives and quest board.
4. **Choices that matter.** A budget makes building the party a trade-off, and limited swaps keep each week's
   plan from being bought.

Decided with the user on 2026-11-09: based on Crossover; the goal is Co-op's campaign for one party; heroes are bought
under a budget, with no draft or bots; a roster of 8, 5 of whom fight; up to 2 swaps a week; the campaign scales to
the weeks left; private for now; one run at a time per account; cost equals Level, with the cap balanced by
simulation so a sensible build wins about 2 in 3 campaigns.

After the balancing simulation (2026-11-10) the user chose: costs of Level squared with a cap of 116, since linear
costs made one answer always right; runs need at least 8 weeks; the real season's luck is accepted; the monsters'
×1.25 / ×0.75 stay as in the other modes.

After Solo went live (2026-11-11) the user raised the cap to **350**: at 116 a Level 10 left 16 gold for the other
seven and mid-level players were out of reach, while Levels 1–4 are mostly backups who barely play. The cap should
fit a Quest party of Level 6+ fighters averaging 7–8 and a playable bench around Level 5. Prices stay Level squared,
and the pool is unchanged.

## How it differs from Crossover

| | Crossover | Solo |
|---|---|---|
| Opponents | Other parties, head-to-head | None: a campaign of monsters |
| Getting heroes | Ranked snake draft | Buy heroes under a budget |
| Roster | 14, an 8-player football lineup and a Quest party of 5 | 8: a Quest party of 5 and a bench of 3 |
| Boards | Gridiron and Quest | Quest only |
| Moves | Free agency, first come first served | Up to 2 swaps a week, from the whole pool |
| Result | Standings, optional playoffs | The campaign is won or lost |
| Social | League, PIN, chat | Private: no PIN, chat or public listing |

Unchanged from Crossover: visible players and generated heroes, classes by position, Levels and traits, kickoff
locks, byes shown as Resting with no auto-swap, game-day provisional scores, weeks going final on Tuesday,
natural 20s and 1s, the Champion leading the Quest party, synergies, and attribution to nflverse.

## Starting a run

- **One run at a time per account.** Starting needs no other run in progress. Once a run is won or lost, a new one can
  start if enough of the season is left. Abandoning a run counts as a loss *(default)*.
- **When:** from NFL week 2 to NFL week 10. The pool only holds players who have played this season, so a run's
  first week is NFL week 2 at the earliest; its week 1 is the first NFL week whose first kickoff is after the party
  is confirmed. Runs play through **NFL week 17**, as in Crossover, and need at least **8 weeks** (decided
  2026-11-10: with fewer, most monsters get a single week and one bad Sunday costs a life; such runs won about half
  the time). Later in the season, or off-season, starting is refused clearly, saying when Solo opens again.
- **Building the party:** the player picks 8 heroes from the pool under the budget, names a Champion, and confirms.
  Until confirmed nothing is played; the run starts with the next eligible NFL week.

## The budget

- **Cost = the hero's Level squared**, shown as gold: Level 1 costs 1, then 4, 9, 16, 25, 36, 49, 64, 81, and a
  Level 10 costs **100**.
- **Cap: 350 gold** for the 8 (decided 2026-11-11; it was 116). A Quest party of 8, 8, 7, 7, 7 with three Level 5s
  on the bench costs exactly 350; a Level 10 leaves 250 for the other seven, and two leave 150.
- **Runs keep their budget.** A run confirmed at 116 plays out at 116. A run still being built when the budget
  changed moves to the new one the next time it's opened or confirmed, since nothing has been paid yet.
- **Why squared** (balancing, 2026-11-10): with cost equal to Level, the best build was always the best Level 10s and
  a Level 1 bench, at every cap from 28 to 48, and even parties won 12–19% of runs against 65%. Only five heroes fight
  and the Champion's ×1.25 lands on one of them, so a star was worth more than its price. Squared costs make both
  approaches work: stars win 69%, even fighters 64%. At 350 squared prices still give stars a price (two Level 10s
  are 200), where Level^1.5 prices made a Level 10 only three times a Level 5.
- **The price is locked at signing.** Levels follow the season (Crossover's ranking blends this season's points with
  last season's), so a hero's Level can change after you sign them. The cap counts what you paid, so a breakout you
  signed early stays cheap, and a slump never puts you over the cap.
- **Class limits:** at most 2 team defenses (Paladins), as in Crossover *(default)*.
- **Pool:** every current-season QB, RB, WR, TE and team defense who has played this season. Levels are deciles of
  each class by Crossover's ranking, recomputed as each week goes final. At NFL week 2 that's about 35-40
  quarterbacks, 90 running backs, 140 receivers, 70 tight ends and 32 defenses, so every Level has a few of each
  class. A six-party league-sized pool instead put only 1-6 of a class at each Level and left even parties further
  behind (46% against 65%).

## Lineup, swaps and locks

- **Quest party of 5**, any class, from the 8, plus a **bench of 3**. The Champion must be in the party, as in
  Crossover.
- **Swaps: up to 2 per NFL week.** A swap releases one hero and signs any other hero from the pool, as long as the
  party stays under the cap at signing prices. Unused swaps don't carry over *(default)*. A week's swaps reset when it
  goes final.
- **Swaps made together** (decided 2026-11-17): both of a week's swaps can be made at once, and the gold from both
  releases counts toward both signings. With every gold piece spent, one-for-one swaps could only trade down, so an
  upgrade took a downgrade the week before; now a cheaper replacement elsewhere pays for it in the same move.
- **Locks:** each hero locks at their game's kickoff, as in Crossover. A locked hero can't join or leave the Quest
  party, be released, or be signed, and the Champion can't change to or from a locked hero.
- **Byes:** a hero on bye shows Resting and deals nothing; there's no auto-swap, so the bench and swaps are how a
  player covers byes and injuries.

## The campaign

Co-op's campaign (docs/COOP_SPEC.md), for one party:

- **Five monsters:** four chapters drawn from Crossover's ten encounters in an order shuffled from the run's seed,
  then the boss raid against **The Dragon Tyrant**. A short run plays fewer (below). Each is weak to two classes ×1.25 and resists one ×0.75, and is
  shown ahead of time.
- **Deadlines scale to the weeks left.** With *W* weeks from the run's week 1 to NFL week 17, the boss raid gets
  `round(W / 7)` weeks (at least 1) and the other weeks are shared among the four chapters, any spare weeks going to
  the later ones. A run with 14 weeks
  left gets Co-op's 3, 3, 3, 3 and 2; a run starting in NFL week 2 (16 weeks) gets 3, 3, 4, 4 and 2.
- **Every monster gets at least 2 weeks** (ruleset 7, decided 2026-11-28). Before, the shortest run, 8 weeks, got 1, 2,
  2, 2 and 1: its first monster and the boss each had one Sunday's scores, with no swaps between, which the user found
  unrealistic after starting a run late. Now the boss gets at least 2 weeks, and a run too short to give five monsters
  2 weeks each drops chapters before the boss instead: 8 weeks play 2, 2, 2 and 2 (three chapters and the boss), 9
  weeks 2, 2, 3 and 2, and 10 weeks or more all five (10 weeks: 2 each; 11: 2, 2, 2, 3 and 2). The chapters kept are
  the first ones the seed drew, and lives stay at 3. Runs confirmed earlier keep their monsters; runs still being
  built move to the new rules when opened or confirmed.
  Simulated on 2012-2025 with the typical party, runs starting in NFL week 10 (8 weeks) won 74% instead of 66%; week 8
  83% (86%) and week 9 54% (55%) are within the noise of about 110 runs per start week, and all runs still win 71%.
  HP still follows the weeks in each window, so a 2-week monster has twice a week's HP: the change is fairness (two
  Sundays and a round of swaps to land it), not easier monsters.
- **Unchanged from Co-op:** one monster at a time, falling early banks time, overkill carries over, a missed deadline
  costs one of **3 lives** and the story moves on, the run is won when the boss falls and lost when the last life
  goes or the boss outlasts its deadline.

### HP

> HP = the typical party's projected damage at the start × 1.02 × weeks in the chapter's window × difficulty factor ×
> a seeded variation of up to ±15% (ruleset 6, decided 2026-11-17)

- **The typical party's projected damage:** when the run is confirmed, the server finds the party a player would
  plausibly build from that week's pool: the highest Levels the cap buys (as the market sorts by Level), the best
  projected among heroes of the same Level and price, five fighters and a bench of three, at most 2 defenses. It adds
  up the five projected highest fighters' class damage per game. It uses only what's known at the start, and every
  run that starts in the same week faces the same strength. **×1.02** turns that projection into what such a party
  actually deals, with the Champion, synergies and crits (measured on 2012-2025).
- **Why the typical party** (balancing, 2026-11-17): rulesets 4 and 5 set HP against the exact best party, which
  exploits what Levels miss (a cheap hero projected well, the classes' damage multipliers). The balancing target, a
  sensible build winning about 2 in 3, had been measured on that same best party, so a party bought by hand faced
  monsters it couldn't keep up with: the first real run, bought by Level, projected 69 a week against monsters needing
  about 120. Simulated on 2012-2025 at 350 gold, HP from the typical party:

  | Party | Damage a week | Win |
  |---|---|---|
  | Bought by Level alone: an average hero at each Level | 77 | 25% |
  | **Typical:** the highest Levels, best projected within a Level (the target) | **95** | **71%** |
  | The exact best party | 120 | 97% |
  | The best party, never naming a Champion | 106 | 88% |

  Reading projections pays off, so the market sorts by value and shows each party's projection (2026-11-17). Runs
  confirmed before ruleset 6 keep the HP they were given.
- **Why from the projection** (balancing, 2026-11-10): parties bought early in the season deal more than those bought
  mid-season (1.13 against 0.90 of average), partly because more of the pool is projected well. With one fixed weekly
  value, runs starting in NFL week 2 won 94% and those in week 7 44%; from the projection, 85% and 46%, the rest being
  how the real season goes. HP following the NFL week (bye weeks, late season) changed nothing, so there's no bye
  allowance.
- **Difficulty factors:** chapters ×1.0 and the boss ×1.0. Shorter boss windows (1-2 weeks) already make it the
  hardest fight.
- Shown HP is rounded up, as in Co-op.

## Balancing (decided 2026-11-10)

Simulated with `npm run simulate:solo` (api/src/scripts/simulate-solo.ts) on the real 2012–2025 seasons, as if each
were the current one: the pool, Levels and traits rebuilt week by week with Crossover's ranking; parties bought with
an exact search under the cap; Crossover's Quest damage (class damage, natural 20s and 1s, the monster's weaknesses,
Champion, synergies); and the engine's own campaign code. 756 parties (every season, start week and plan), each played
against 8 seeded campaigns. A player with no stat line is taken to be known as resting before kickoff, and kickoff
order isn't simulated.

| Plan (Level² costs, cap 116, boss ×1.0) | Win | Lives lost 0 / 1 / 2 / 3 |
|---|---|---|
| **Sensible**: the best party by projection, the top five fight, swaps cover byes (the target) | **68%** | 34% / 21% / 15% / 29% |
| Planner: party and Champion set against each monster | 69% | 36% / 21% / 15% / 28% |
| Stars: the two best Level 10s, then the best value | 69% | 40% / 20% / 12% / 28% |
| Even: fighters within a Level of their average | 64% | 26% / 22% / 20% / 32% |
| Churn: both swaps every week chase the best value | 68% | 35% / 21% / 15% / 30% |
| Sensible, never a Champion | 43% | 14% / 17% / 19% / 51% |

- **Stars and even parties** land within 5 points, so building is a real choice.
- **Swaps can't buy a run:** chasing value every week wins no more than covering byes (sensible parties use about
  half a swap a week, churn almost one).
- **The Champion matters:** never naming one loses most runs.
- **Planning for the monster** adds about a point. Eight heroes with a cheap bench leave few choices, so the
  weaknesses are a nudge, as the user accepted, keeping ×1.25 / ×0.75 for every mode.
- **The real season decides a lot:** sensible parties won 15% of runs in 2020 and 86-88% in 2013, 2018 and 2022.
  Scaling HP to how the season was scoring so far didn't help (the misses are projections, not scoring levels), so
  this is accepted as part of playing the real NFL, and How it works says so.
- **Start weeks:** 85% from NFL week 2, 46-81% from weeks 3-10. Early runs have longer windows, which smooth out a bad
  week.
- **Rejected:** linear costs (one build always right), Level^1.5 costs (stars ahead by about 19 points), a
  league-sized pool, HP by NFL week, and HP scaled to the season so far.

### The 350 budget (decided 2026-11-11)

Monster HP follows the best party the cap can buy, so a bigger budget makes the monsters stronger too; what changes is
which parties can keep up. Simulated the same way (boss ×1.0, then ×1.1):

| Prices, cap | Gold left after a Level 10 | Sensible | Stars | Even | No Champion |
|---|---|---|---|---|---|
| Level², 116 (the first budget) | 16 | 68% | 69% | 64% | 43% |
| Level², 150 | 50 | 66% | 67% | 41% | 35% |
| **Level², 350** | **250** | **71% / 68%** | **71%** | **71%** | **40%** |
| Level², 380 | 280 | 74% / 70% | 74% | 74% | 39% |
| Level^1.5, 135 | 103 | 74% / 71% | 74% | 74% | 39% |

- **At 150 and 180 even parties fall behind** (41% and 39%): the best party gets a star the even one can't
  match. At 350 the cap no longer forces a choice between a star and depth, and every plan buys close to the
  same party (on average a Level 10 and Levels around 5–6 across the eight).
- **That means the plans no longer measure a trade-off**: the "even" plan is a price ceiling that stops binding at
  350. The choice left is which players, which the cap still limits (five Level 10s cost 500).
- **The projection scale is 0.98** at 350 (it was 1.12 at 116): projections of the richest parties run slightly
  ahead of what they deal.
- **Never naming a Champion** still loses most runs (40%).

## What users see

- **Start a Solo run** from the leagues list, shown once the API says Solo is available.
- **Build your party:** the pool with names, teams, positions, hero classes, Levels, costs and projections, sorting and
  filters by position and class, the budget left, the Quest party's projection a week, and the five monsters ahead with
  their weaknesses.
- **Best for the price** (2026-11-17), the pool's first sort, on the build page and the market: prices follow Level,
  but projections vary a lot within one, so heroes are ranked by how far their projection is above the average at
  their Level, and each shows it ("+6 vs Lv"). The monsters are set against a party that reads projections this way
  (see "HP").
- **The quest board:** Co-op's board for one party: the monster, HP, deadline, lives, this week's damage, kickoff
  locks and "N of M games final" while the week is live.
- **Party:** the Quest party, bench, Champion and swaps left this week.
- **Finale:** victory or defeat, every chapter, and the run's best moments (biggest week, the hero who dealt the most,
  natural 20s).
- **How it works:** a Solo section.
- **My leagues:** the run as a card, like a league, with the current monster and lives.

## Out of scope for now

- Leaderboards and shared runs (everyone who starts the same week facing the same monsters).
- Several runs at once, and Classic-based Solo with hidden past-season players.
- A Gridiron board or football lineup.
- Bots, trades and drafts.

## Ruleset

Solo gets its own ruleset version (roster of 8, Quest party of 5, 2 swaps a week, at most 2 defenses, the cost
table 1-100, a cap of 116, 8 weeks to start, the projection scale 1.12, chapter and boss factors 1.0, ±15%
variation), so later tuning never changes running campaigns. Version 4 (`SOLO_V1`) was the first budget; version 5
(`SOLO_V2`, 2026-11-11) is the same with a cap of 350 and a projection scale of 0.98, for new runs and runs still being
built.

**Launch switch:** Solo runs can be started only when the API's `SOLO_ENABLED` setting is `true`, off in production
until every build phase is done.

## API

Built 2026-11-10. The rules are pure (`api/src/modules/solo/soloRules.ts`: prices, the best-party search, windows,
monsters), shared by the server and the balancing simulation, and the Solo ruleset is version 4 (`SOLO_V1`). A run is
a league of one with `mode: "solo"`, so the calendar, week results, campaign board and finale are the league's own.

- **Starting:** `POST /api/leagues/solo` with `{ party: { name, crest } }`; refused (409) unless the API's
  `SOLO_ENABLED` setting is on, while the account has another run being built or played, before NFL week 1 has gone
  final, and once the first NFL week still to kick off is after week 10. `POST /api/leagues` with `mode: "solo"` is
  refused (400): runs aren't hosted.
- **Private:** a run is named "Solo run" and has one party. It has a PIN only because every league does: the PIN is
  never shown, previewed or accepted for joining, and there's no chat, draft, free agency, football lineup, matchup,
  standings or league settings.
- **The pool** fills when the run is first opened and follows the latest NFL week that has gone final (Tuesday
  morning, with the data in): every player and defense who has played, with Levels as deciles of each class and traits
  from last season. Players new to the pool get heroes; heroes already in it keep their names and looks. A game in
  progress never moves a Level.
- **`GET /api/leagues/:id/solo`** (only the run's player): the cap, prices by Level, the roster and party sizes, the
  Paladin limit, gold spent, swaps left this week, the NFL week the Levels reflect, when the run would start if
  confirmed now (its first NFL week, weeks and each monster's window) or why it can't, the five monsters with their
  weaknesses, and the whole pool (each hero's player, Level, price now, price paid, projection, kickoff and lock).
- **`POST /api/leagues/:id/solo/confirm`** with `{ heroIds, questParty, champion }`: 8 different heroes from the
  pool, at most 2 Paladins, under the cap at the prices of the moment (so if Levels moved since the pool was shown,
  the total is checked again); a Quest party of 5 from them; a Champion from the Quest party, or null. Week 1 is the
  first NFL week kicking off afterwards; the monsters' HP comes from the best party the cap could buy from the same
  pool, so every run starting that week faces the same strength. Prices paid are stored with each hero.
- **`POST /api/leagues/:id/solo/swaps`** with `{ swaps: [{ releaseHeroId, signHeroId }, …] }` (or a single
  `{ releaseHeroId, signHeroId }`): up to 2 per NFL week, counted until the week resolves; no hero may have kicked
  off or appear twice; once every swap is made the party is under the cap at the prices paid and within the Paladin
  limit, or nothing changes. Each signed hero takes their paired release's place in the Quest party *(default)*,
  and releasing the Champion leaves the party without one until another is named *(default)*. Swaps show in
  `GET /api/leagues/:id/moves` as `kind: "swap"`.
- **The Quest party and Champion** are set with Crossover's `PUT /api/leagues/:id/quest-party` and `PUT /champion`,
  with kickoff locks; the lineup's `quest.encounter` is the campaign's current monster.
- **Each game week** plays the Quest party's Crossover damage (class damage, natural 20s and 1s, Champion, synergies)
  with the monster's ×1.25 / ×0.75, against the current chapter, from the NFL week it follows. There's no Gridiron.
  The run completes as soon as the campaign is won or lost.
- **Abandoning:** `POST /api/leagues/:id/cancel`. A run still being built is canceled; once confirmed, it ends as a
  loss (`abandoned: true` on the campaign and finale) *(default, as above)*. Either way the account can start a new
  run.
- **`GET /api/leagues/:id/campaign`** and **`/results/:week`** are Co-op's, for one party, with the players' real
  points.
- **`GET /api/leagues/:id/finale`** returns `mode: "solo"`: victory or defeat, whether it was abandoned, every
  chapter, the weeks played and total damage, and the awards: Biggest Week, the hero who dealt the most, and the run's
  natural 20s with the hero who rolled the most *(default: the moments listed under "What users see")*.
- **My leagues:** the run is listed like a league, with the campaign in its outlook (chapter, monster, HP, lives) and
  the next battle naming the monster; there's no standing.
- **Rules:** `GET /api/rules` gains `solo` (whether it's available, roster and party sizes, the Paladin limit, prices,
  cap, swaps, first and last weeks, weeks needed, chapters, lives, class modifiers, the boss's name).
- **The simulation** (`npm run simulate:solo`) now plays the server's own prices, best-party search and monsters.

## App

Built 2026-11-10. Solo shows only once `GET /api/rules` says `solo.available`.

- **Starting:** My leagues offers **Start a Solo run** while no run is being built or played (`/solo/new`: the party's
  name and crest), then opens the new run's market.
- **Build your party** (`/leagues/:id/solo` while the run is forming): the gold left of the cap, when the run would
  start and each monster's window (or why it can't start now), the five monsters with their weaknesses, the party
  being built, and the pool. The pool filters by position (QB, RB, WR, TE, DEF) and class, searches player, hero and
  team names, sorts by Level, projection, price or name, and shows 40 heroes at a time. A hero who would break the cap,
  the roster size or the Paladin limit can't be signed, with the reason shown. The first 5 signed go to the Quest
  party and the rest to the bench; either can be moved, and ♛ names a Champion from the Quest party. Confirming asks
  first, then opens the quest board.
- **The market** (the same page once the run is under way): swaps left this week and the gold to spend; choose one
  hero to release, or two to pool their gold, then sign as many from the pool, in the same order. The gold to spend
  counts every release and signing chosen. Heroes who have kicked off can't be chosen, and a signing that would break
  the cap (at prices paid) or the Paladin limit is refused with the reason. The swaps are made, after asking, once each
  release has a signing; saying no takes back the last signing. If the party is left without a Champion, it says so.
- **Tabs:** Run, Party, Quest and Market. There's no Matchup, Heroes or Chat tab, and old matchup links go to the
  quest board.
- **Party:** Crossover's Party tab with the Quest party alone: the monster, Quest projection, Champion, synergies, the
  bench with each player's game and lock, and swaps left this week linking to the market.
- **Quest board:** Co-op's, for one party: the monster, HP, deadline and lives, this week's Quest party with each
  player's kickoff or lock, the chapters, and each played week told as the party's ("Your party dealt…"). There's no
  ranking of parties.
- **The run's home:** building the party, the campaign once it's under way, no PIN, draft, parties, standings or chat;
  **Cancel run** while building and **Abandon run** after (each asks first; abandoning is a loss), and **Start a new
  run** once it's over. The build page, which a run being built opens on and which has no tabs yet, has its own way
  back to My leagues and its own **Cancel run** (added 2026-11-11).
- **Finale:** victory, defeat or abandoned, chapters fallen, lives left, the run's damage and weeks, every chapter,
  and the awards (Biggest Week, Hero of the Run, Natural 20s).
- **My leagues:** the run's card is tagged Solo, opens the market while the party is being built ("Build your party"
  is also the spotlight), and shows the current monster, HP and lives while it's played. A run never asks to share a
  PIN.
- **How it works:** a Solo section.
- **Not shown:** "N of M games final" on the quest board during a live week: the campaign API doesn't report game-day
  progress for Solo yet (the Quest party's kickoffs and locks are shown).

## Build phases

1. **Spec review** (this document): done 2026-11-09.
2. **Balancing simulation:** the cap, costs, HP and difficulty factors, on real seasons: done 2026-11-10.
3. **API:** the `solo` mode, the pool with costs, building and confirming a party, swaps and locks, the scaled
   campaign, finale; tests on both sides of the visible-player line: built 2026-11-10 (see "API" above). Solo runs
   can be started only once `SOLO_ENABLED` is on.
4. **App:** start a run, build your party, the quest board, party and swaps, finale, How it works: built 2026-11-10
   (see "App" above).

Each phase is its own branch and pull request.
