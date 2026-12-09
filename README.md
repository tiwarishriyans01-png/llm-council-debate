# LLM Council (debate edition) — a Claude Code skill

Bring a hard decision to a council of five AI advisors. They answer independently, rank each other anonymously, debate, and a chairman hands you a clear verdict. Before the council meets, and again before the verdict, it asks you for anything it needs to know.

Based on [Andrej Karpathy's LLM Council](https://github.com/karpathy/llm-council), running entirely inside Claude Code with sub-agents. No extra API keys.

## How it works

```
Your decision
   │
   ▼
Intake ─────────── asks what's missing (options, money, deadline, people, priorities…)
   │               then: "anything else I should know?"
   ▼
Round 1 ────────── 5 advisors answer in parallel, can't see each other
   │
   ▼
Round 2 ────────── answers shuffled to A–E, each advisor critiques + ranks them → leaderboard
   │
   ▼
Gap check ──────── anything decision-critical still unknown? asks you
   │
   ▼
Round 3 ────────── debate: defend yourself, attack the leader, HOLD / SHIFT / FLIP
   │               (+ one extra exchange if still split)
   ▼
Final check ────── last chance to ask about anything that could flip the answer
   │
   ▼
Chairman ───────── reads everything, writes the verdict
   │
   ▼
Your verdict + scoreboard
```

### The five advisors

| Advisor | Asks |
|---|---|
| **Contrarian** | What will fail? |
| **First Principles Thinker** | Is this even the right question? |
| **Expansionist** | What upside are you missing? |
| **Outsider** | (knows nothing about you) What's only obvious from the inside? |
| **Executor** | What do you actually do on Monday morning? |

### What you get back

- **The recommendation**: a real answer, not "it depends"
- **Where the council agrees** and **where it still clashes**
- **How the debate moved things**: who held, shifted or flipped, and why
- **Blind spots** the council caught
- **Assumptions** it had to make, and **what would change the answer**
- **The one thing to do first**
- **A scoreboard** of each advisor's position, rank and debate outcome

## Install

```bash
git clone https://github.com/tiwarishriyans01-png/llm-council-debate.git ~/.claude/skills/llm-council-debate
```

Restart Claude Code.

## Use

```
council this: should I take the job in Melbourne or stay where I am?
```

Other triggers: "run the council", "debate this", "pressure-test this", "I'm torn between…".

A run uses about 16 sub-agents and takes a few minutes, so save it for decisions that matter. Say "no questions, just run it" to skip the intake interview.

## Files

| File | What it is |
|---|---|
| `SKILL.md` | The full process |
| `references/intake-checklist.md` | What the council checks it knows before deciding |
| `references/prompts.md` | The prompt for every sub-agent, round by round |
| `CREDITS.md` | Sources and what this version changed |

## Credits

Method by [Andrej Karpathy](https://github.com/karpathy/llm-council). Five-advisor Claude skill by Ole Lehmann, published by [tenfoldmarc](https://github.com/tenfoldmarc/llm-council-skill) under MIT. This version adds the intake interview, gap checks, debate round and scoreboard.

## License

MIT
