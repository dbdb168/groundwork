# Groundwork — the mechanics

Read this before Step 1. It holds the 2×2, the scoring, the constraint that forces a real choice, and
the assumptions model. Use the numbers as defaults; adapt to the person's context.

## Step 1 — the Map (stakes × specifiability)

Place each option on a 2×2:

- **Vertical axis — stakes:** how much rides on getting it right (high at the top).
- **Horizontal axis — specifiability:** how precisely the task can be described (low on the left,
  high on the right).

The four quadrants, with a default effort to seed the conversation:

| Quadrant | Position | Meaning | Default effort |
|---|---|---|---|
| **Automation** | low stakes · high spec | Productivity and cost. The task is well-defined and cheap to get wrong — the easiest wins. | ~3 weeks |
| **Augmentation** | low stakes · low spec | Quality, not speed. Help a human do better work; the task is fuzzy but low-risk. | ~6 weeks |
| **Agency** | high stakes · high spec | Throughput and scale. Well-defined but consequential — bigger build, bigger payoff. | ~12 weeks |
| **Off-index** | high stakes · low spec | Keep it human. High consequence *and* hard to specify — not where AI should lead today. | — |

**Treat the effort numbers as a weak prior, not a rule.** The axes measure stakes and
specifiability, which don't determine *build size* — a tidy Automation task can be a big build, and a
high-stakes Agency task can be small. The defaults are just somewhere to start the conversation;
expect to override most of them once you know the real work. The quadrant tells you *what kind* of bet
it is; it does not tell you how long it takes.

Off-index items don't get carried into prioritisation — naming them as "keep human, for now" is
itself a useful outcome. Cast wide before placing; the point of mapping is to see the whole field
before narrowing.

## Step 2 — the scoring and the constraint

For each *placed* option (everything except Off-index):

- **Prize (1–5):** how big the win if it works.
- **Evidence (1–5):** hard proof you can point to *today, for this exact case* — a prior result, your
  own data, a real test. **Not** how confident you feel. Low evidence isn't a "no"; it just means you'd
  be betting, and that's worth knowing before you commit.
- **Effort (weeks):** start from the quadrant default, adjust to reality.

**Sizing the prize honestly (lean-light business case).** If the prize score is just a gut number,
push gently with a few questions and let the answers move it: Who is the user, and what job/pain does
this relieve for them? How decisively does it relieve it — a painkiller or a vitamin? What is one unit
of the win worth, and how many units a year? What does AI change about the cost of delivering it? You
are not building a spreadsheet — you are making the prize defensible enough to say out loud in a room
of senior people.

**The constraint that forces a real decision.** Set a team **capacity** in weeks (default 16, but ask
— and ask how many things they can genuinely carry *at once*). Then choose **three** options that
satisfy all four lock rules:

1. **Exactly three** chosen.
2. **Within capacity** — total effort of the three ≤ capacity.
3. **At least one quick win** — one of the three is ≤ 4 weeks of effort.
4. **No more than one big bet** — a big bet is prize ≥ 4 *and* evidence ≤ 2. More than one and you're
   gambling the whole portfolio.

*Why three?* It's a forcing function, not a magic number — enough for a portfolio with a risk
gradient (a sure thing alongside a bet), few enough to force a real trade-off. If the team can
honestly only carry two at once, honour that; the rules serve the constraint, not the reverse.

**When the rules can't all be satisfied at once** — which happens, e.g. the only big-prize option is
also the one that blows capacity — don't force a bad trio. The tension *is* the insight; surface it,
then work this move-set in order (softest bend first):

1. **Re-scope the most expensive bet** to a narrower pilot — one segment, one line of business, one
   team — to cut its effort. This is the best move: it usually keeps the big prize *and* makes a
   cleaner experiment.
2. **Relax "exactly three" to two**, rather than padding the slot with a weak third just to hit the
   number. Two real bets beat three where one is filler.
3. **Raise capacity** — but only if the number was a guess, not a real limit. Don't invent time.
4. **Bend the big-bet cap last.** It's the rule protecting you from gambling the quarter on things you
   can't yet stand behind; relax it only with eyes fully open.

Always name the **opportunity cost**: the highest-prize option they placed but did *not* pick. Walking
past a big prize should be a conscious choice, not an accident.

## Step 3 — the assumptions model

For each chosen bet, name the **assumptions** that must be true for it to work — especially the boring,
obvious ones, which are often the ones that bite. Score each:

- **Importance:** high or low — *does the idea fail if this turns out to be wrong?*
- **Evidence (for this exact case):** **direct** (you have real proof), **indirect** (a benchmark or
  strong analogy), or **belief only** (you're assuming). This is the same idea as the 1–5 evidence
  score in Step 2, just sharper per assumption: roughly, **4–5 ≈ direct, 3 ≈ indirect, 1–2 ≈ belief
  only**. If a bet you scored low on evidence has assumptions you're now marking "direct," that's a
  flag to revisit one of the two — they should tell the same story.

**Learn-first = important AND not directly evidenced.** Order them desirability before
feasibility/viability: a "will they actually want / accept / use it?" assumption that's belief-only
outranks a "can we build it?" assumption, because behaviour is the harder thing to change and the more
expensive thing to get wrong.

For each learn-first assumption, the goal is the *cheapest* test that turns belief into evidence —
not a build. A role-play, a fake-door, a scripted prototype, a benchmark someone else already ran. The
test only has to be realistic enough to provoke a genuine reaction, not realistic enough to ship.

## Step 4 — the output shape

- **Where to focus:** the three bets — prize / evidence / effort each, and total weeks committed.
- **What to learn first:** per bet, the top learn-first assumption and the cheapest test for it.
- **The next move:** the single cheapest experiment to run this week, plus what a *kill* vs *continue*
  signal would look like — so the experiment can actually end in a decision. When more than one
  experiment competes for "first," pick the one that is cheapest *and* most binary *and* finishable
  this week. If those pull apart, prefer the test that most cheaply attacks the riskiest assumption
  behind the *biggest-prize* bet — fail fast on the expensive thing, not the safe one.
