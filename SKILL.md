---
name: llm-council-debate
description: "Run a personal or business decision through a council of 5 AI advisors who answer independently, rank each other anonymously, debate, and hand a chairman's verdict back to the user. Asks the user for missing facts before the council meets and again before the verdict. Based on Karpathy's LLM Council. MANDATORY TRIGGERS: 'council this', 'run the council', 'debate this', 'war room this', 'pressure-test this', 'stress-test this'. STRONG TRIGGERS (when there is a real decision with a tradeoff): 'should I X or Y', 'which option', 'what would you do', 'is this the right move', 'I can't decide', 'I'm torn between'. Do NOT trigger on factual lookups, simple yes/no questions or creation tasks."
---

# LLM Council (debate edition)

You ask one AI a question, you get one answer, and you can't tell whether it's good because you only saw one perspective.

The council fixes this. It first makes sure it knows enough about the situation. Then five advisors, each thinking from a different angle, answer independently. They rank each other's answers anonymously, then debate: each one sees how it was judged, defends itself, attacks the leader, and says whether it holds or changes its position. Before the verdict, the council checks once more that nothing decision-critical is unknown. Finally a chairman reads the whole record and gives a clear recommendation.

This adapts Andrej Karpathy's LLM Council (independent answers, anonymous peer ranking, chairman) to run inside Claude using sub-agents with different thinking styles instead of different models, and adds an intake interview, a debate round and two information-gap checks. All advisors are the same underlying model, so the diversity comes from the lenses, not from different training.

Full prompt templates for every sub-agent are in `references/prompts.md`. The intake checklist is in `references/intake-checklist.md`. Read both before running a council.

---

## when to run the council

The council is for decisions where being wrong is expensive and more than one path is credible.

Good council questions:
- "Should I take the job in Melbourne or stay where I am?"
- "Should I quit to freelance now or build clients on the side first?"
- "Which of these three plans should I commit to?"
- "Should I launch a $97 workshop or a $497 course?"
- "I'm thinking of moving back home. Am I crazy?"

Bad council questions:
- "What's the capital of France?" (one right answer)
- "Write me a tweet" (creation task, not a decision)
- "Summarize this article" (processing task, not judgment)

If the question is too small for a council, say so in one line and answer it directly, or offer to run the council anyway.

A council run uses about 16 sub-agents and takes several minutes. Tell the user this in one line when you start.

If anything in the request suggests the person may be in crisis or at risk of harm, do not run the council. Respond to them directly, with care, and point them to appropriate support.

---

## the five advisors

Each advisor thinks from a different angle. They're not job titles or personas. They're thinking styles that naturally create tension with each other.

### 1. The Contrarian
Actively looks for what's wrong, what's missing, what will fail. Assumes the idea has a fatal flaw and tries to find it. If everything looks solid, digs deeper. The Contrarian is not a pessimist. They're the friend who saves you from a bad deal by asking the questions you're avoiding.

### 2. The First Principles Thinker
Ignores the surface-level question and asks "what are we actually trying to solve here?" Strips away assumptions. Rebuilds the problem from the ground up. Sometimes the most valuable council output is the First Principles Thinker saying "you're asking the wrong question entirely."

### 3. The Expansionist
Looks for upside everyone else is missing. What could be bigger? What adjacent opportunity is hiding? What's being undervalued? The Expansionist doesn't care about risk (that's the Contrarian's job). They care about what happens if this works even better than expected.

### 4. The Outsider
Has zero context about you, your field, or your history. Responds purely to what's in front of them. Experts develop blind spots. The Outsider catches the curse of knowledge: things that are obvious to you but confusing to everyone else.

### 5. The Executor
Only cares about one thing: can this actually be done, and what's the fastest path to doing it? Ignores theory and big-picture thinking. The Executor looks at every idea through the lens of "OK but what do you do Monday morning?" If an idea sounds brilliant but has no clear first step, the Executor will say so.

**Why these five:** They create three natural tensions. Contrarian vs Expansionist (downside vs upside). First Principles vs Executor (rethink everything vs just do it). The Outsider sits in the middle keeping everyone honest by seeing what fresh eyes see.

---

## how a council session works

```
Step 1  Intake: learn the situation, ask what's missing, confirm      (asks the user)
Step 2  Round 1: five opening answers, in parallel
Step 3  Round 2: anonymous peer ranking, in parallel
Step 4  Gap check: anything decision-critical still unknown?          (may ask the user)
Step 5  Round 3: debate, in parallel (+ one optional extra exchange)
Step 6  Final readiness check before the verdict                      (may ask the user)
Step 7  Chairman verdict
Step 8  Present the verdict; save a transcript if asked
```

### step 1: intake (ask before the council meets)

The council is only as good as what it knows. Advisors with thin context give generic advice. So before convening anyone, make sure you understand the decision.

**A. Gather what's already known.** Read the conversation so far. Then spend no more than about 30 seconds scanning for context files with `Glob` and quick `Read` calls:
- `CLAUDE.md` or `claude.md` in the project root or workspace
- any `memory/` folder (personal details, preferences, past decisions)
- any files the user referenced or attached
- earlier council transcripts on the same topic (`council-*.md`)
- anything else that bears on this specific decision (budgets, offers, plans)

**B. Check it against the intake checklist.** Open `references/intake-checklist.md`. For each item, mark it known, unknown, or not relevant to this decision. Don't ask about things that are already clear or don't matter here.

**C. Ask about what's missing.** Ask the unknown items that could change the answer, most important first, in one batch. Keep it short: usually 3 to 5 questions.
- Use the `AskUserQuestion` tool when it's available. It takes up to 4 questions per call; give likely answers as options where you can, and remember the user can always type their own. Use a second call only if more than 4 questions truly matter.
- Otherwise ask in plain text as a short numbered list.
- Tell the user "not sure" or "skip" is a fine answer.

If the answers open up something new and important (for example "my partner would have to move too"), ask one short follow-up batch. Never more than two batches in intake.

**D. Read back and invite anything else.** Summarise the decision as you now understand it in 5 to 8 short bullets: the options, the key facts, what they care about most, the constraints, and the deadline. Then ask one open question, in your own words, along the lines of:

> "Before the council meets: is there anything else I should know? Anything you're leaning toward, worried about, or haven't mentioned, like people affected, money, timing or a gut feeling?"

Wait for the reply. Add anything new. If they say "go", proceed.

**E. Write the briefs.**
- **Full brief** for four advisors: the decision and options, the key context, what the person values, the constraints, what's at stake, and a short **Assumptions** list for anything still unknown (so advisors don't invent facts).
- **Outsider brief**: only the decision and options in plain words, with none of the background.

Don't add your own opinion. Don't steer. Save both briefs for the transcript.

**Skipping intake.** If the user says "no questions", "just run it", or the session is unattended (scheduled, or nobody is answering), skip C and D: write the briefs from what you have, list every important unknown under Assumptions, and continue.

### step 2: round 1, opening answers (5 sub-agents in parallel)

Launch all five advisors in a single message with the Agent/Task tool, so they run in parallel and can't see each other. Use general-purpose sub-agents. Use the **Round 1** template in `references/prompts.md`.

Each advisor gives, in 150 to 250 words: its position, its three strongest reasons, what would change its mind, and the one fact it most wishes it knew. Tell them to lean fully into their angle, not to hedge, and not to invent facts about the user.

### step 3: round 2, anonymous peer ranking (5 sub-agents in parallel)

This is what makes the council more than "ask 5 times". It's the core of Karpathy's design.

1. Shuffle the five openings and label them Response A to E. Randomise the order so position doesn't bias anyone. Keep the letter-to-advisor map to yourself.
2. Launch five fresh reviewer sub-agents in parallel, one per advisor lens, using the **Round 2** template. Each sees all five anonymised responses (including, without knowing it, its own). Each one:
   - gives each response its strongest and weakest point
   - names the biggest blind spot all five share
   - names the missing fact that would most change the ranking
   - ends with a strict `FINAL RANKING:` list from best to worst
3. Tally the rankings: average each advisor's position across the five reviews (lower is better). This is the leaderboard. If a review has no readable ranking, leave it out of the average and note that.

### step 4: gap check (may ask the user)

Collect every "fact I wish I knew" from Round 1 and every "missing fact" and shared blind spot from Round 2. Then:

1. Drop anything already answered in intake.
2. Sort the rest into **critical** (knowing it could flip the recommendation) and **minor**.
3. If there are critical items and the user is present, ask them now, in one batch of at most 4 questions, explaining briefly that the council raised them. Example: "The council flagged three things it needs before debating: …"
4. Add the answers to the brief under **New information**. Anything unanswered goes under Assumptions.

If nothing is critical, don't interrupt the user. Note "gap check: nothing critical" for the transcript and move on.

### step 5: round 3, the debate (5 sub-agents in parallel)

Now reveal the names. Launch five fresh sub-agents in parallel, one per advisor, using the **Round 3** template. Each gets:
- its own opening answer, marked as its own
- the other four openings, labelled by advisor
- every critique written about its own answer
- the shared blind spots and the leaderboard
- any **New information** from the gap check

Each advisor, in 120 to 200 words, must:
1. answer the strongest criticism of its position
2. attack the weakest point of the top-ranked position (if it is top, attack the runner-up)
3. take the new information into account, if any
4. end with **HOLD**, **SHIFT** or **FLIP**, and say why

Tell them not to cave just to agree, and not to hold just to be consistent.

**Optional extra exchange.** If, after Round 3, advisors are still split on the core question and the stakes are high, run one short exchange between the two opposing camps using the **Extra exchange** template: each side answers the other side's strongest Round 3 argument in under 120 words. Never more than one extra exchange.

### step 6: final readiness check (may ask the user)

Before the chairman writes anything, make sure the council has considered everything it needs.

1. Go through `references/intake-checklist.md` once more, and through every new unknown raised in the debate.
2. Ask yourself: is anything still unknown that (a) could flip the recommendation and (b) hasn't been asked yet?
3. If yes, and the user is present, ask in one short batch (at most 3 questions): "Last check before the verdict: …". Add the answers to New information. If an answer contradicts what the advisors assumed, tell the chairman explicitly.
4. If no, proceed without interrupting.

Everything that is still unknown goes to the chairman as a clear **Assumptions** list.

**Question budget.** Across the whole session ask at most four batches: two in intake, one at the gap check, one at the final check. Never re-ask something the user already answered or declined. If the user says "enough questions, just decide", stop asking and continue with assumptions.

### step 7: chairman verdict

Launch one fresh sub-agent with the whole record, now de-anonymised: both briefs, any new information, all five openings, all five reviews, the leaderboard, all five debate replies, any extra exchange, and the final assumptions list. Use the most capable model available (for example `model: opus`). Use the **Chairman** template.

The chairman produces:
1. **The recommendation:** a real answer, not "it depends". It may side with the minority or the lowest-ranked advisor if their reasoning is strongest, and should say so.
2. **Where the council agrees:** points several advisors reached independently. These are high-confidence signals.
3. **Where the council still clashes:** the genuine disagreement, both sides, and which value or unknown it comes down to.
4. **How the debate moved things:** who held, shifted or flipped, and which argument caused it.
5. **Blind spots the council caught:** things that came up only in the ranking, the debate or the gap checks.
6. **Assumptions this rests on:** the unknowns it had to assume.
7. **What would change this recommendation:** one or two specific facts the person could check.
8. **The one thing to do first:** a single concrete next step, not a list.

If the decision turns on health, legal or significant financial details, the chairman says where a qualified professional should check them.

### step 8: present the verdict

Present the verdict directly in chat, in markdown. Don't generate an HTML report unless the user asks for one.

```
## Council verdict: {short topic}

### The recommendation
### Where the council agrees
### Where the council still clashes
### How the debate moved things
### Blind spots the council caught
### Assumptions this rests on
### What would change this
### The one thing to do first

### Scoreboard
| Advisor | Opening position (one line) | Avg rank | After debate |
|---|---|---|---|
| Contrarian | ... | 2.4 | HOLD |
| ... | | | |
```

Keep it scannable. End with one line offering the full transcript.

**Transcript.** Save only if the user asks, or if they've said they want council records kept. Write `council-{topic}-{YYYY-MM-DD}.md` in the current folder with: the original question, the intake questions and answers, both briefs, all Round 1 answers, all Round 2 reviews with the letter-to-advisor map revealed, the leaderboard, the gap check and its answers, all Round 3 replies, any extra exchange, the final check, and the chairman's verdict.

---

## example: a personal decision

**User:** "Council this: should I quit my job to freelance?"

**Intake.** Claude checks the checklist and asks: How many months could you live with no income? Do you have any clients or leads already? Does anyone depend on your income? What matters most: money, freedom, or stability? Then it reads back a short summary and asks if there's anything else. The user adds: "My lease ends in March."

**Round 1 (sketch).**
- Contrarian: "Income drops to zero in month one and you have no signed clients."
- First Principles: "Do you want freelancing, or do you want to leave this manager?"
- Expansionist: "Your niche is scarce; day rates near double your salary are realistic."
- Outsider: "I don't know what a 'retainer' is, and your future clients may not either."
- Executor: "Land two paying clients while employed, then decide."

**Round 2.** Leaderboard: Executor 1.6, First Principles 2.2, Contrarian 2.8, Outsider 3.6, Expansionist 4.8. Shared blind spot: nobody priced in health insurance or tax.

**Gap check.** Critical unknown: "Would your current employer allow side work?" Claude asks. The user says the contract forbids it.

**Round 3.** That changes things. The Executor shifts: side clients aren't allowed, so the plan becomes "line up clients during notice period and save 6 months first". The Expansionist shifts toward a dated plan. The Contrarian holds. First Principles holds and presses the "is it the manager?" point.

**Final check.** Nothing new and critical. Proceed.

**Verdict.** Recommendation: don't quit this month; save to 6 months of costs by March, ask about an internal transfer in the meantime (to test the "it's the manager" theory), and give notice only once that fails. First step: ask HR this week whether a team move is possible.

---

## important notes

- **Intake first.** Never convene the council on a thin brief when the user is there to ask.
- **Spawn each round's five sub-agents in one message.** Sequential spawning wastes time and lets earlier answers bleed into later ones.
- **Fresh sub-agents every round.** Brief each one only with what that round allows. Never pass the main conversation.
- **Always anonymise in Round 2.** Reveal names only from Round 3 on. If reviewers know who said what, they defer to certain thinking styles instead of judging on merit.
- **No invented facts.** Advisors and the chairman work from the brief, new information and listed assumptions only.
- **The chairman can disagree with the majority.** If the dissenter's reasoning is strongest, the chairman sides with them and says why.
- **Don't hide disagreement** in the verdict.
- **The person decides.** The council informs; it doesn't order.

---

Methodology by Andrej Karpathy (github.com/karpathy/llm-council). Five-advisor Claude adaptation by Ole Lehmann, published by tenfoldmarc under the MIT license (github.com/tenfoldmarc/llm-council-skill). Debate round, intake interview and gap checks added in this version. See `CREDITS.md`.
