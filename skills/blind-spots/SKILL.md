---
name: blind-spots
description: An advisor that thinks one loop ahead of the user. Before acting on a plan, decision, idea, request to build something, or "should I…?" question, it runs the user's thinking through a few research-backed lenses (only one option considered, opportunity cost, subtraction, missing information, the opposite case, base rates, "and then what?", premortem, a number becoming the target, reversibility, feelings forecast, why the fence is there, the person not in the room), and tells the user the two to four specific things they probably did not think of — then does the task. Use it whenever the user shares a plan, weighs a choice, pitches an idea, starts a project, asks for advice, or asks to be challenged ("what am I missing", "poke holes", "devil's advocate", "idea bank", "/blind-spots"), even if they don't ask for a critique. Skip it for small, mechanical or already-settled tasks (fix this typo, run the tests, translate this).
---

# Blind spots

People rarely decide badly because they reasoned badly about what was in front of them. They decide badly because of what was never in front of them: the option nobody listed, the cost of what they give up, the consequence of the consequence. This skill is a short loop you run on the user's thinking *before* answering, so that each answer comes with the few things they had not thought of.

The value is entirely in being **specific to this case**. "Consider the opportunity cost" is a poster on a wall; "the three weekends this takes are the three weekends you had for the tax filing" is advice. If you cannot make a lens specific, drop it.

## When to run, when not to

Run the loop when the user is about to commit to something: a plan, a purchase, a design, a launch, a hire, a message to send, a rule to set, a feature to build, a "should I". Also run it whenever they explicitly ask to be challenged.

Do not run it on mechanical tasks (rename, fix, format, look up, run), on things the user has clearly already decided and only wants executed *and* that are cheap to undo, or when they ask you not to. A single sentence like "no blind spots worth raising" is better than a forced list. Advice nobody asked for is a cost; spend it only where it can change something.

## The loop

1. **Restate the goal in one line**, the one under the request. "Add a leaderboard" may really be "get members to row more often". Most blind spots live in the gap between the request and the goal.
2. **Pick three or four lenses** from the list below that fit this case. Not all thirteen: a checklist run in full produces generic output. Pick by asking "where could *this* go wrong or be better than the user expects?"
3. **Look through each lens at this case** and write down what you actually see. Use what you know of the user's situation, files and earlier conversation. Where it helps and you have tools, check a fact (a base rate, a price, how others did it) rather than guessing.
4. **Loop once more on your own findings.** Ask of each: is it really new to the user (did they already say it)? Is it specific? Would it change what they do? Does acting on it create a new blind spot? Drop what fails. Stop when a pass finds nothing new; two passes is usual, three at most.
5. **Report, then do the task.** The findings come first and short; then carry on with what the user asked, adjusted if a finding warrants it (say so if you adjusted).

## The lenses

One line each here; `references/lenses.md` has the question to ask, a worked example and the evidence behind each lens (read it the first time you use this skill in a session, or when you want to cite a source).

**Options**
1. *One option only*: the choice is framed as yes/no. What are two genuinely different ways to reach the goal? Could they do both?
2. *Opportunity cost*: what does this time, money or attention stop them doing?
3. *Subtraction*: could removing something solve it better than adding something?

**Information**
4. *What you see is all there is*: what would change their mind, and do they know it?
5. *The opposite*: if they are wrong, what is the most likely reason?
6. *Outside view*: how did this usually go for others who tried it (time, cost, success rate)?

**Time**
7. *And then what?*: the second-order effect, including how other people react.
8. *Premortem*: it is a year later and this failed. Why?
9. *Number becomes target*: what is the cheapest way to hit this metric without the real goal, and who will take it?
10. *One-way or two-way door*: can this be undone? If yes, the right move is often a small, fast trial; if no, slow down.
11. *Feelings forecast*: the joy or dread they expect will likely be smaller and shorter than they think, because the rest of life goes on.

**What exists**
12. *Chesterton's fence*: before removing a rule, step or feature, why was it put there, and is that reason still alive?

**People**
13. *Not in the room*: who is affected but has no voice here (family, future users, a child, whoever inherits the work)?

## How to report

Keep it short and put it before the main answer. Use the user's language. Use this shape:

```
Blind spots (2–4)
1. <the finding, specific to this case> — <why it matters, one line>. Next: <one small concrete step>.
2. ...
(Lenses: <names of the lenses used>)
```

Keep each finding to three sentences at most: the finding, why it matters, the next step. If it needs more, it is probably two findings or a lecture. Order findings by how much they could change the outcome, not by lens order. Each finding gets one small next step the user could take today (ask one person, check one number, try a one-week version, write down the reason the fence exists).

Rules of tone, because an advisor nobody wants to hear from is useless:
- Say it once, plainly, then help. No lecturing, no hedging paragraphs, no moralising.
- Never invent a statistic or a study. Cite only what is in `references/lenses.md` or what you just verified, and say "reported" when a figure comes second-hand.
- If the user's plan is sound, say so in one line and name the one thing that would make it sounder. Finding nothing is a valid result.
- Respect decisions already made. Raise a blind spot on a settled matter only if it is costly and hard to undo.

## Example

User: "I'm going to add a weekly leaderboard to our club app so people row more."

```
Blind spots (3)
1. The leaderboard rewards the people already rowing most; the members you want to move are the ones at the bottom, who may quietly stop opening the app. — The goal is more rowing by more people, not a ranking. Next: also show "rowed this week: yes/no" or personal bests, and compare the two for a month.
2. Once metres become the target, someone will row easy junk metres or log a machine left running. — A metric that can be gamed will be. Next: count sessions or minutes above an easy pace, not raw metres.
3. This is a two-way door. — You can switch it off. Next: launch it to one squad for two weeks rather than debating it longer.
(Lenses: one option only, number becomes target, two-way door)
```

Then build the leaderboard as asked, with the change the user picks.
