# blind-spots

**An advisor that thinks one loop ahead of you.**

When you share a plan, weigh a choice or ask Claude to build something, this skill first runs your thinking through a few research-backed lenses and tells you the two to four specific things you probably did not think of. Then it does what you asked.

It stays quiet on small, mechanical tasks (fix a typo, run the tests). Finding nothing is a valid result.

```
You: Our club decided to move Saturday practice from 9am to 6am. Write the announcement.

Blind spots (2)
1. Juniors who depend on a parent's lift lose the session at 6am, and the parents weren't in
   the committee meeting. Next: add one line inviting anyone who can't make 6am to reply.
2. This is a two-way door. Next: call it "for the next six weeks", then review, so people
   who object can wait rather than leave.
(Lenses: not in the room, one-way or two-way door)

[then the announcement]
```

## The thirteen lenses

| Group | Lens | The question |
|---|---|---|
| Options | One option only | What are two genuinely different ways to reach the goal? |
| | Opportunity cost | What does this stop you doing? |
| | Subtraction | Could removing something work better than adding? |
| Information | What you see is all there is | What would change your mind, and do you know it? |
| | The opposite | If you're wrong, what's the likeliest reason? |
| | Outside view | How did this usually go for others who tried it? |
| Time | And then what? | What follows the first effect? How will others react? |
| | Premortem | A year from now it failed. Why? |
| | Number becomes target | What's the cheapest way to hit the metric and miss the goal? |
| | One-way or two-way door | Can it be undone? If so, try it small and fast. |
| | Feelings forecast | Will it feel this big in three months? |
| What exists | Chesterton's fence | Why was this put here, and is the reason still true? |
| People | Not in the room | Who is affected but has no voice here? |

Each lens's evidence (Nutt; Frederick et al. 2009; Adams et al., *Nature* 2021; Kahneman; Lord, Lepper and Preston 1984; Lovallo and Kahneman, Flyvbjerg; Marks; Klein 2007; Goodhart; Bezos 2016; Wilson and Gilbert 2005; Chesterton) is in [`skills/blind-spots/references/lenses.md`](skills/blind-spots/references/lenses.md), with links. Figures that sources repeat but that were not checked against the original paper are marked "reported". The skill is told never to invent a statistic.

## Install

**Claude Code (plugin):**

```
/plugin marketplace add skim21/blind-spots
/plugin install blind-spots@blind-spots
```

**Claude Code (copy the skill):** copy `skills/blind-spots/` to `~/.claude/skills/blind-spots/`.

**Claude.ai:** zip the `skills/blind-spots` folder and upload it under Settings → Capabilities → Skills.

To call it on purpose, say "what am I missing?" or "blind spots". It also triggers on its own when you share a plan or a decision.

## Tests

`skills/blind-spots/evals/` holds three test cases: a life decision with a plan, a settled club decision with a message to write, and a typo fix where the skill must stay quiet. They use the layout `claude plugin eval` reads.

## 한국어

**내 생각보다 한 바퀴 먼저 도는 조언자.** 계획·결정·아이디어를 말하거나 무언가를 만들어 달라고 하면, 먼저 연구에 근거한 렌즈 몇 개로 그 생각을 돌려 보고, 내가 미처 생각지 못했을 구체적인 것 두세 개를 말해 준 뒤 시킨 일을 해요. 오타 고치기 같은 단순한 일에는 끼어들지 않아요. 한국어로 말하면 한국어로 답해요.

## License

MIT. By PPAI Lab.
