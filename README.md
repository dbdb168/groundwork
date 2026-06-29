# Groundwork

**A thinking tool for leaders.** Turn a long list of "things we could do" into three clear priorities
— then surface the assumptions underneath each and decide the cheapest thing to learn first. Unlike a
checklist, it *argues* with your choices: a small panel of AI voices makes the case for, the case
against, and a reasoned verdict, so you leave with a sharper decision than you'd reach alone.

> The bar to *explore* something is low. The bar to *build* it is high. Experiments are the bridge.
> Groundwork helps you find the cheapest way across.

## Why it exists

For decades the bottleneck in getting organisations to innovate was never the methodology — lean,
design thinking, test-and-learn have been around forever. The bottleneck was *practicability*: getting
people to actually run the loops, kill the darlings, and iterate fast enough that the discipline
survived contact with a real organisation. A single loop cost too much, so experimentation stayed
something people preached and didn't do.

AI collapses the cost of a loop to near-zero. For the first time, the discipline is *executable*, not
just admirable. Groundwork is that shift made usable — and it's also the proof: you can't argue someone
into believing experimentation works, you can only hand them the experience.

## Try it yourself

Three ways in, from the lowest friction up:

### 1. Paste it into your chatbot (30 seconds, no install)
Open [`prompt/groundwork.md`](prompt/groundwork.md), copy the block, paste it into ChatGPT, Claude,
or Gemini, and answer the questions. That's the whole thing — it'll run the panels by playing the
voices in sequence.

### 2. Install it as a skill (for Claude Code / agent setups)
The [`groundwork/`](groundwork/) folder is an installable skill. Point your agent at it (drop it in
your skills directory). When you ask something like *"I've got ten ideas and can't do them all — help
me choose,"* it triggers automatically, and where your setup supports subagents it runs the panels as
genuinely independent agents arguing in parallel.

```
groundwork/
├── SKILL.md                 # the facilitation flow + how to run the panels
└── references/
    ├── method.md            # the 2×2, the scoring, the constraint, the assumptions model
    └── panels.md            # the agent personas (Challenger + Learn-first)
```

### 3. The web version
A hosted "try this in your browser" version is the next step. For now, the two above are the live
product.

## What it actually does

Four steps, forward-moving but conversational:

1. **Map** — get every option on the table, then place each by stakes and how specifiable it is.
2. **Prioritise** — score the prize and the evidence you *actually* have today, impose a real capacity
   constraint, and choose three. A **challenger panel** pressure-tests the choice — and can disagree
   with you, or genuinely agree.
3. **De-risk** — name the assumptions behind each bet, find the important unproven ones. A
   **learn-first panel** debates which unknown is most worth retiring and the cheapest test for it.
4. **Summary** — three bets, the top thing to learn first about each, and the single cheapest
   experiment to run this week — with a kill-vs-continue signal so it ends in a decision.

## A note on honesty

The panels are built to be able to *agree* — a critic that never greenlights just trains you to ignore
it. And they won't manufacture a disagreement to look clever: "your three hold up, here's the one thing
I'd watch" is a complete answer. You stay the decider throughout; the tool does the homework and makes
the argument, you make the call.

---

Made by **David Beath** — [thisisluminary.co](https://thisisluminary.co) · BuildFirst.
Pragmatic, anti-hype AI for people who have to make real decisions and move.
If Groundwork sharpened a real decision for you, I'd genuinely like to hear about it.
