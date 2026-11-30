<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { useRouter } from 'vue-router'
import { useApi } from '../api/inject'
import type { GameRules, HeroTrait } from '../api/types'
import ClassIcon from '../components/ClassIcon.vue'
import { CLASS_COLOR, CLASS_TEMPERAMENT, CRIT_NAMES, HERO_CLASSES, SYNERGY_ORDER, synergyInfo, TRAITS } from '../heroes'

/*
 * How the game works, readable before signing in. This is the one screen that explains the real
 * season behind the heroes; everywhere else stays pure fantasy. Numbers come from the live ruleset.
 */

const api = useApi()
const router = useRouter()
const rules = ref<GameRules | null>(null)

onMounted(async () => {
  try {
    rules.value = await api.getRules()
  } catch {
    // The page still reads well without the numbers.
  }
})

const times = (value: number) => `${String(value)}×`
const percent = (value: number) => `${String(Math.round(value * 100))}%`
const TRAIT_ORDER: HeroTrait[] = ['steadfast', 'wild', 'mighty']

// Crossover is explained once its leagues can be created.
const crossover = computed(() => (rules.value?.crossover?.available ? rules.value.crossover : null))
const multiplierText = (value: number) => `×${String(value)}`
// Co-op too (docs/COOP_SPEC.md).
const coop = computed(() => (rules.value?.coop?.available ? rules.value.coop : null))
// And Solo (docs/SOLO_SPEC.md).
const solo = computed(() => (rules.value?.solo?.available ? rules.value.solo : null))

const champion = computed(() =>
  rules.value
    ? `${times(rules.value.strategy.championMultiplier)} damage (${times(rules.value.strategy.mightyChampionMultiplier)} if they're Mighty)`
    : 'extra damage'
)

function back() {
  // Return where the reader came from; a direct visit goes home (or to sign-in when signed out).
  if (window.history.state && (window.history.state as { back?: unknown }).back) router.back()
  else void router.push('/')
}
</script>

<template>
  <main class="page how">
    <header class="page-header">
      <button type="button" class="back-link back-button" @click="back">‹ Back</button>
      <div class="eyebrow">FantasyFantasy</div>
      <h1 class="title">How it works</h1>
    </header>

    <section class="card lead">
      <p>
        Draft a party of {{ rules?.rosterSize ?? 10 }} heroes. Each week, your {{ rules?.starters ?? 5 }} starters battle another
        party, and the side that deals more damage wins. {{ rules?.seasonWeeks ?? 14 }} battles make a season.
      </p>
    </section>

    <nav class="contents" aria-label="On this page">
      <a href="#strength">Hero strength</a>
      <a href="#levels">Levels</a>
      <a href="#classes">Classes</a>
      <a href="#traits">Traits</a>
      <a href="#champion">Champion</a>
      <a href="#synergies">Synergies</a>
      <a href="#draft">The draft</a>
      <a href="#battles">Battles</a>
      <a href="#projections">Projections</a>
      <a href="#crits">Natural 20s</a>
      <a href="#season">The season</a>
      <a v-if="crossover" href="#crossover">Crossover</a>
      <a v-if="coop" href="#coop">Co-op</a>
      <a v-if="solo" href="#solo">Solo</a>
    </nav>

    <section id="strength" class="section">
      <h2 class="section-title">Where a hero's strength comes from</h2>
      <p>
        Every hero quietly follows a real NFL player, or for some heroes a whole team's defense, through one past season.
        A hero's damage each week is how well their player did that week, scaled for their class. That is why heroes have
        big weeks and quiet ones, and why a hero sometimes rests: their player didn't play that week.
      </p>
      <p>
        The season is chosen at random when the draft is scheduled, and it stays secret. So does every hero's player: you
        never find out who is behind a hero, and damage is shown rounded so it can't be matched to real results. Knowing
        football helps a little; reading your heroes helps more.
      </p>
    </section>

    <section id="levels" class="section">
      <h2 class="section-title">Levels</h2>
      <p>
        A hero's Level, from 1 to 10, shows how strong they were the season before, compared with other heroes of their
        class. The top tenth of a class is Level 10.
      </p>
      <p>
        <strong>Mystery recruits</strong> are newcomers with no record yet. They show a range instead, set by how promising
        they were: the most sought-after Warriors show Lv 8–10, other top prospects Lv 1–7, and late finds Lv 1. After
        three battles, a mystery recruit also shows what Level they are playing like.
      </p>
    </section>

    <section id="classes" class="section">
      <h2 class="section-title">Classes</h2>
      <p>
        Damage is balanced so a Level means about the same in every class. Classes differ in how much they swing from week
        to week, and any class can fill any starting slot.
      </p>
      <ul class="classes">
        <li v-for="heroClass in HERO_CLASSES" :key="heroClass" class="class-row">
          <ClassIcon :hero-class="heroClass" :size="36" />
          <span>
            <strong :style="{ color: CLASS_COLOR[heroClass] }">{{ heroClass }}</strong>
            <span class="muted"> · {{ CLASS_TEMPERAMENT[heroClass].label }}</span>
          </span>
        </li>
      </ul>
    </section>

    <section id="traits" class="section">
      <h2 class="section-title">Traits</h2>
      <p>Traits come from a hero's season before, and set apart heroes of the same Level. Mystery recruits have none yet.</p>
      <dl class="terms">
        <template v-for="trait in TRAIT_ORDER" :key="trait">
          <dt :class="`trait-${trait}`">{{ TRAITS[trait].label }}</dt>
          <dd>{{ TRAITS[trait].description }}</dd>
        </template>
      </dl>
      <p class="muted">A hero is never both Steadfast and Wild. Mighty can come with either.</p>
    </section>

    <section id="champion" class="section">
      <h2 class="section-title">Your Champion</h2>
      <p>
        Name one starter as your Champion on the Party tab. Your Champion deals {{ champion }}, and stays Champion from
        battle to battle until you choose another. A resting Champion misses that week's bonus, and benching your Champion
        withdraws them.
      </p>
    </section>

    <section id="synergies" class="section">
      <h2 class="section-title">Synergies</h2>
      <p>Heroes whose traits complement each other fight better together. Synergies stack.</p>
      <dl class="terms">
        <template v-for="synergy in SYNERGY_ORDER" :key="synergy">
          <dt>{{ synergyInfo(synergy).label }}</dt>
          <dd>{{ synergyInfo(synergy, rules?.strategy).description }}</dd>
        </template>
      </dl>
      <p class="muted">The Party tab shows which synergies your lineup will trigger, and the matchup shows your opponent's.</p>
    </section>

    <section id="draft" class="section">
      <h2 class="section-title">The draft</h2>
      <p>
        Before the draft, rank the heroes you want. The draft runs automatically at the scheduled time, snaking through the
        parties: on your turn it takes your highest-ranked hero still available, or the best Level if none are left. It
        always leaves every party able to fill a lineup.
      </p>
      <p>
        A party can hold at most {{ rules?.classLimits.Paladin ?? 2 }} Paladins, so the scarce defenders are shared around;
        the draft skips any extra Paladins you rank, and free agency follows the same limit.
      </p>
      <p>Rank with traits in mind: a Steadfast and a Wild hero together, or a Mighty Champion, are worth more than Level alone.</p>
    </section>

    <section id="battles" class="section">
      <h2 class="section-title">Each battle</h2>
      <ul class="points">
        <li>Your lineup and Champion lock when the battle begins. Changes after that count from the next battle.</li>
        <li>
          A resting hero deals no damage. With auto-swap on, your best bench hero steps in at
          {{ rules ? percent(rules.autoSwapMultiplier) : 'reduced' }} damage.
        </li>
        <li>The side with more damage wins. Ties go to the side whose best hero dealt more, then to the stronger bench.</li>
        <li>With an odd number of parties, one party each week battles a dungeon monster as strong as the league's average party.</li>
      </ul>
    </section>

    <section id="projections" class="section">
      <h2 class="section-title">Projections</h2>
      <p>
        Each hero shows a projected damage for the next battle. It starts from what heroes of their Level and class
        usually deal, and leans more on their own results with every battle they fight. Battles are unpredictable, so
        expect real results to land several points either side; projections are best for comparing heroes.
      </p>
    </section>

    <section id="crits" class="section">
      <h2 class="section-title">Natural 20s and natural 1s</h2>
      <p>
        A d20 lands on 20 one time in 20. When a hero has a battle in the top 5% for their class, they rolled a natural 20;
        a battle in the bottom 5% is a natural 1. Crits are for glory only: they never change damage or who wins.
      </p>
      <dl class="terms">
        <template v-for="heroClass in HERO_CLASSES" :key="heroClass">
          <dt :style="{ color: CLASS_COLOR[heroClass] }">{{ heroClass }}</dt>
          <dd>{{ CRIT_NAMES[heroClass].success }} · {{ CRIT_NAMES[heroClass].fail }}</dd>
        </template>
      </dl>
    </section>

    <section id="season" class="section">
      <h2 class="section-title">The season</h2>
      <ul class="points">
        <li>Standings rank parties by wins (a draw counts as half), then by total damage.</li>
        <li>
          Heroes nobody drafted, and heroes a party drops, are free agents. Claim one on the Heroes tab by dropping one of
          yours: first come, first served, counting from the next battle.
        </li>
        <li id="trades">
          Trade with another party: open them from the standings or your matchup, tap a hero you want, and offer up to 3 of
          yours for up to 3 of theirs. They accept or decline; an accepted trade happens at once and counts from the next
          battle. Trades close when 4 regular-season weeks are left.
        </li>
        <li>
          In an uneven trade, whoever ends up over the roster size releases heroes to free agency, and a party left short
          claims a free agent into the open spot without dropping anyone.
        </li>
      </ul>
    </section>

    <section id="playoffs" class="section">
      <h2 class="section-title">Playoffs</h2>
      <ul class="points">
        <li>
          Leagues end with playoffs unless the host chose “Best record”. In Classic the regular season is 14 weeks; then
          a bracket plays one round a week.
        </li>
        <li>
          The bracket grows with the league: 2–3 parties play a final, 4–7 send their top 4 to the semifinals, and 8–12
          send their top 6, with the top 2 seeds resting on a bye before the semifinals.
        </li>
        <li>Seeds follow the regular-season standings. The higher seed always plays the lowest seed left, and goes through on a draw.</li>
        <li>Everyone outside the bracket plays consolation battles. They, like the playoff games, don't change the standings.</li>
        <li>The final's winner is the champion.</li>
        <li v-if="crossover">
          Crossover: the bracket ends in NFL week 17, so smaller brackets leave a longer regular season. A league that starts
          late keeps at least 4 regular-season weeks, so its bracket shrinks, or it plays without one. A playoff game goes to
          whoever wins more boards; a 1–1 split goes to the Quest board.
        </li>
      </ul>
    </section>

    <section v-if="crossover" id="crossover" class="section">
      <h2 class="section-title">Crossover</h2>
      <p>
        A second way to play, half football and half D&amp;D, so fans of either can play together. Everything above about
        heroes, traits, the Champion and the draft still applies, with these differences.
      </p>
      <ul class="points">
        <li>
          <strong>Real players, this season.</strong> Each hero is a real NFL player or team defense, shown by name, and the
          league follows the real NFL schedule through week {{ crossover.lastWeek }}. A league can start any week with at
          least {{ crossover.minWeeks }} weeks left.
        </li>
        <li>
          <strong>Two boards every week.</strong> <em>Gridiron</em>: your football lineup ({{ crossover.slots.join(', ') }}) scores
          plain fantasy points. <em>Quest</em>: a party of {{ crossover.quest.partySize }} heroes, any class, from your whole
          roster, fights the week's monster. Each board is a win: sweep both for 2–0, or split 1–1. Ties in the standings go
          to total Gridiron points.
        </li>
        <li>
          <strong>Encounters.</strong> Each monster is weak to two classes ({{ multiplierText(crossover.quest.weakMultiplier) }}
          damage) and resists one ({{ multiplierText(crossover.quest.resistMultiplier) }}), and you see it ahead of time, so pick
          your Quest party for it. Your Champion leads the Quest party, and natural 20s and 1s count here: a natural 20 deals
          {{ multiplierText(crossover.quest.natural20Multiplier) }}, a natural 1 nothing.
        </li>
        <li>
          <strong>Kickoff locks.</strong> Each player locks when their game starts, for both lineups, and unlocks when the week
          ends. Scores fill in as games finish, and the week goes final the Tuesday morning after its games.
        </li>
      </ul>
      <h3 class="sub-title">The monsters</h3>
      <ul class="encounters">
        <li v-for="encounter in crossover.encounters" :key="encounter.name">
          <strong>{{ encounter.name }}</strong>
          <span class="muted small">weak to {{ encounter.weak.join(' and ') }}s · resists {{ encounter.resists }}s</span>
        </li>
      </ul>
    </section>

    <section v-if="coop" id="coop" class="section">
      <h2 class="section-title">Co-op</h2>
      <p>
        A third way to play: no party battles another. The whole league fights the same monsters, and wins or loses
        together. Heroes, the draft, lineups, the Champion and synergies all work as above.
      </p>
      <ul class="points">
        <li>
          <strong>A campaign.</strong> {{ coop.deadlines.length - 1 }} chapters, each a monster, then a boss raid against
          {{ coop.boss }}. Each must fall by its deadline: weeks {{ coop.deadlines.join(', ') }}. Only one monster is fought at a
          time.
        </li>
        <li>
          <strong>Every party's damage counts.</strong> Each week, every party's battle damage is added together and dealt to the
          monster. The quest board ranks who dealt the most, just for fun.
        </li>
        <li>
          <strong>Weaknesses.</strong> Each monster is weak to two classes ({{ multiplierText(coop.weakMultiplier) }} damage) and
          resists one ({{ multiplierText(coop.resistMultiplier) }}), shown ahead of time so you can set your lineup and Champion for
          it.
        </li>
        <li>
          <strong>Falling early banks time.</strong> When a monster falls before its deadline, the next one starts the following
          week, with more weeks to bring it down. Damage beyond the HP it had left carries over to the next monster.
        </li>
        <li>
          <strong>{{ coop.lives }} lives.</strong> A monster still standing after its deadline costs a life, and the story moves on.
          The league loses if it runs out of lives or the boss survives week {{ coop.deadlines.at(-1) }}; it wins when the boss
          falls.
        </li>
        <li>
          <strong>Name a Champion.</strong> A league where every party names one wins far more often. It stays named from week
          to week.
        </li>
      </ul>
    </section>

    <section v-if="solo" id="solo" class="section">
      <h2 class="section-title">Solo</h2>
      <p>
        Your party alone, with real NFL players from this season, against a campaign of monsters. No league, no draft and no
        opponents: you build the party yourself, under a budget.
      </p>
      <ul class="points">
        <li>
          <strong>Buy your heroes.</strong> {{ solo.rosterSize }} heroes from every player and defense who has played this season. A
          hero costs their Level squared ({{ solo.costs[0] }} gold at Level 1, {{ solo.costs.at(-1) }} at Level 10), and the cap is
          {{ solo.cap }} gold: enough for a strong Quest party and a bench that can cover a bye, but not a party of stars. At most
          {{ solo.classLimits.Paladin ?? 2 }} Paladins.
        </li>
        <li>
          <strong>Prices are locked when you sign.</strong> Levels follow the season, so a breakout you signed early stays cheap,
          and a slump never puts you over the cap.
        </li>
        <li>
          <strong>A Quest party of {{ solo.partySize }}.</strong> They fight each week, led by your Champion; the rest wait on the
          bench to cover byes. There's no auto-swap and no football lineup. Each player locks when their game kicks off.
        </li>
        <li>
          <strong>{{ solo.swapsPerWeek }} swaps a week.</strong> Release a hero and sign another at today's price, as long as you stay
          under the cap. Unused swaps don't carry over.
        </li>
        <li>
          <strong>The campaign.</strong> {{ solo.chapters - 1 }} monsters, then a boss raid against {{ solo.boss }}, each weak to two
          classes ({{ multiplierText(solo.weakMultiplier) }}) and resisting one ({{ multiplierText(solo.resistMultiplier) }}). Their
          deadlines fit the weeks left in the NFL season, through week {{ solo.lastWeek }}.
          <template v-if="solo.minWindow > 1">
            Each monster gets at least {{ solo.minWindow }} weeks, so a run started late faces fewer before the boss.
          </template>
        </li>
        <li>
          <strong>{{ solo.lives }} lives.</strong> A monster still standing at its deadline costs a life, and the story moves on. The run
          is won when the boss falls, and lost when the last life goes. Abandoning a run counts as a loss.
        </li>
        <li>
          <strong>When to play.</strong> Runs start once NFL week 1 has gone final, and need {{ solo.minWeeks }} weeks of the season
          left. One run at a time.
        </li>
      </ul>
    </section>

    <section class="section fine">
      <p class="muted">Free to play. No wagering, ever.</p>
      <p class="muted">Stats data provided by nflverse.</p>
      <p class="muted"><RouterLink to="/privacy">Privacy policy</RouterLink></p>
    </section>
  </main>
</template>

<style scoped>
.how {
  padding-bottom: 32px;
}
.back-button {
  align-self: flex-start;
  border: 0;
  background: transparent;
  color: var(--gold);
  font-family: inherit;
  cursor: pointer;
  padding: 0;
}
.title {
  font-size: 32px;
}
.lead p {
  margin: 0;
  font-size: 17px;
  line-height: 1.5;
}
.contents {
  margin: 14px 0 4px;
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}
.contents a {
  padding: 4px 10px;
  border: 1px solid var(--line);
  border-radius: 999px;
  font-size: 14px;
  text-decoration: none;
}
.section {
  margin-top: 20px;
  scroll-margin-top: 16px;
}
.section p {
  margin: 8px 0 0;
  line-height: 1.55;
}
.section-title {
  font-size: 22px;
}
.classes {
  list-style: none;
  margin: 10px 0 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 6px;
}
.class-row {
  display: flex;
  align-items: center;
  gap: 10px;
}
.terms {
  margin: 10px 0 0;
  display: grid;
  grid-template-columns: max-content minmax(0, 1fr);
  gap: 6px 14px;
}
.terms dt {
  font-weight: 700;
}
.terms dd {
  margin: 0;
  line-height: 1.45;
}
.trait-steadfast {
  color: var(--trait-steadfast);
}
.trait-wild {
  color: var(--trait-wild);
}
.trait-mighty {
  color: var(--trait-mighty);
}
.points {
  margin: 8px 0 0;
  padding-left: 20px;
  display: flex;
  flex-direction: column;
  gap: 6px;
  line-height: 1.5;
}
.fine {
  margin-top: 28px;
  font-size: 14px;
}
@media (max-width: 380px) {
  .terms {
    grid-template-columns: minmax(0, 1fr);
  }
}
.sub-title {
  margin: 14px 0 4px;
  font-size: 17px;
}
.encounters {
  margin: 0;
  padding: 0;
  list-style: none;
  display: grid;
  gap: 4px;
}
.encounters li {
  display: flex;
  flex-wrap: wrap;
  gap: 2px 8px;
  align-items: baseline;
}
</style>
