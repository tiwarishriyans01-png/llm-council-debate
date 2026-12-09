---
name: llm-council-debate
description: "Run a personal or business decision through a council of 5 AI advisors who answer independently, rank each other anonymously, debate, and hand a chairman's verdict back to the user, asking for missing facts along the way. RUN IT on: 'council this', 'run the council', 'war room this', 'pressure-test this', 'stress-test this', or 'debate this' when it refers to a decision. OFFER IT in one line and wait for a yes (don't run it) when the user faces a real decision with a tradeoff and says things like 'should I X or Y', 'which option', 'what would you do', 'is this the right move', 'I can't decide', 'I'm torn between'. Do NOT use for factual lookups, simple yes/no questions, creation tasks, or arguing both sides of a topic or motion."
---

# LLM Council (debate edition)

You ask one AI a question, you get one answer, and you can't tell whether it's good because you only saw one perspective.

The council fixes this. It first makes sure it knows enough about the situation. Then five advisors, each thinking from a different angle, answer independently. They rank each other's answers anonymously, then debate: each one sees how it was judged, defends itself, attacks the leader, and says whether it holds or changes its position. Before the verdict, the council checks once more that nothing decision-critical is unknown. Finally a chairman reads the whole record and gives a clear recommendation.

This adapts Andrej Karpathy's LLM Council (independent answers, anonymous peer ranking, chairman) to run inside Claude using sub-agents with different thinking styles instead of different models, and adds an intake interview, a debate round and two information-gap checks. All advisors are the same underlying model, so the diversity comes from the lenses, not from different training.

Full prompt templates for every sub-agent are in `references/prompts.md`. The intake checklist is in `references/intake-checklist.md`. Read both before running a council.

---

## when to run the council

The council is for decisions where being wrong is expensive and more than one path is credible.

**Run it** when the user asks for it: "council this", "run the council", "war room this", "pressure-test this", "stress-test this", or "debate this" about a decision.

**Offer it first** when the user is weighing a real decision but didn't ask for the council ("should I X or Y", "what would you do", "I'm torn between…"). Give a short direct take if that helps, then one line such as: "Want me to run this through the council? It takes a few minutes and I'll ask you a few questions first." Run it only on a yes.

**Don't run it** for questions with one right answer, creation or processing tasks, or "debate this" in the sense of arguing both sides of a topic or motion. Just do those directly.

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
- "Debate this: social media does more harm than good" (a motion to argue, not a decision)

If the question is too small for a council, say so in one line and answer it directly, or offer to run the council anyway.

A council run uses 16 sub-agents (18 if the extra exchange runs) and takes several minutes. Tell the user this in one line when you start.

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
Step 1  Intake: learn the situation, ask what's missing, read back    (asks the user, at most 2 pauses)
Step 2  Round 1: five opening answers, in parallel
Step 3  Round 2: anonymous peer ranking, in parallel
Step 4  Gap check: anything decision-critical still unknown?          (may ask the user)
Step 5  Round 3: debate, in parallel (+ one optional extra exchange)
Step 6  Final readiness check before the verdict                      (may ask the user)
Step 7  Chairman verdict
Step 8  Present the verdict; save a transcript if asked
```

### ground rules for every sub-agent

- **Fresh every round.** Give each sub-agent only what its template includes. Never pass the main conversation.
- **No tools.** Use general-purpose sub-agents, but every template tells them not to use tools and to work only from their prompt. This keeps the run fast and keeps every advisor working from the same facts. If the decision rests on a public fact that can be checked (market rates, a visa rule, a price), look it up yourself during intake or the gap check and put it in the brief with its source, so every advisor gets the same checked fact.
- **Failures** are handled as described in "when a sub-agent fails" below.

### step 1: intake (ask before the council meets)

The council is only as good as what it knows. Advisors with thin context give generic advice. So before convening anyone, make sure you understand the decision. Intake stops for the user at most twice.

**A. Gather what's already known.** Read the conversation so far. Then make at most a few quick lookups (`Glob` and a handful of `Read` calls) for context files:
- `CLAUDE.md` or `claude.md` in the project root or workspace
- any `memory/` folder (personal details, preferences, past decisions)
- any files the user referenced or attached
- earlier council transcripts on the same topic (`council-*.md`)
- anything else that bears on this specific decision (budgets, offers, plans)

If the decision obviously rests on a checkable public fact and you have web search, look it up now.

**B. Check it against the intake checklist.** Open `references/intake-checklist.md`. For each item, mark it known, unknown, or not relevant to this decision. Don't ask about things that are already clear or don't matter here.

**C. Pause 1: ask about what's missing.** Ask the unknown items that could change the answer, most important first, in one batch. Keep it short: usually 3 to 5 questions. End the batch with one open question, in your own words, along the lines of:

> "Anything else the council should know? Anything you're leaning toward, worried about, or haven't mentioned, like people affected, money, timing or a gut feeling?"

- Use the `AskUserQuestion` tool when it's available. It takes up to 4 questions per call; give likely answers as options where you can, and remember the user can always type their own. Make the open question a free-text question if the tool supports one; otherwise ask it in plain text with the call. If more than 4 things truly matter, keep the less important ones for pause 2.
- Otherwise ask in plain text as a short numbered list.
- Tell the user "not sure" or "skip" is a fine answer.

**D. Pause 2: read back.** Summarise the decision as you now understand it in 5 to 8 short bullets: the options, the key facts, what they care about most, the constraints, and the deadline. If the answers opened up something new and important (for example "my partner would have to move too"), add at most 2 follow-up questions here. Then ask: "Is this right? Correct anything, or say go."

Wait for the reply. Add anything new. On "go" or a correction, proceed. Don't read back a second time.

**E. Write the briefs.**
- **Full brief** for four advisors: the decision and options, the key context, what the person values, the constraints, what's at stake, any facts you looked up (with their source), and a short **Assumptions** list for anything still unknown (so advisors don't invent facts).
- **Outsider brief**: only the decision and options in plain words, with none of the background.

Don't add your own opinion. Don't steer. Save both briefs for the transcript.

**Skipping intake.** If the user says "no questions", "just run it", or the session is unattended (scheduled, or nobody is answering), skip C and D: write the briefs from what you have, list every important unknown under Assumptions, and continue.

### step 2: round 1, opening answers (5 sub-agents in parallel)

Launch all five advisors in a single message with the Agent/Task tool, so they run in parallel and can't see each other. Use the **Round 1** template in `references/prompts.md`: the Outsider gets the Outsider brief, the other four get the full brief.

Each advisor gives, in 150 to 250 words: its position, its three strongest reasons, what would change its mind, and the one fact it most wishes it knew. Tell them to lean fully into their angle, not to hedge, and not to invent facts about the user.

### step 3: round 2, anonymous peer ranking (5 sub-agents in parallel)

This is what makes the council more than "ask 5 times". It's the core of Karpathy's design.

1. **Assign letters at random.** Give the five openings the letters A to E in a random order. If you have a shell, use it rather than choosing an order yourself, because models are poor at picking at random:
   ```bash
   printf '%s\n' Contrarian "First Principles" Expansionist Outsider Executor | shuf
   ```
   The first line out is Response A, the second is B, and so on. Keep the letter-to-advisor map to yourself.
2. **Rotate the order for each reviewer.** Every reviewer sees the same letters, but starting at a different one: reviewer 1 sees A B C D E, reviewer 2 sees B C D E A, reviewer 3 sees C D E A B, reviewer 4 sees D E A B C, reviewer 5 sees E A B C D. Each response then appears in each position exactly once, so position bias cancels out instead of hitting every reviewer the same way. It doesn't matter which lens gets which rotation.
3. **Launch five fresh reviewer sub-agents in parallel**, one per advisor lens, using the **Round 2** template. Each sees all five anonymised responses (including, without knowing it, its own) and is told that some advisors had less context on purpose, so the Outsider isn't marked down for missing background. Each one replies in a fixed format:
   - one line per letter, A to E: strongest point and weakest point
   - the biggest blind spot all five share
   - the missing fact that would most change its ranking
   - a strict `FINAL RANKING:` list from best to worst
4. **Tally the leaderboard, leaving out self-votes.** Hiding the names doesn't hide much: each lens has a recognisable style, and a reviewer tends to favour the answer that sounds like its own lens. So for each review, remove the response written by the reviewer's own advisor from its ranking and renumber the other four from 1 to 4. Then average each advisor's renumbered positions across the four reviews by the other lenses. Lower is better: 1.0 is best, 4.0 is worst. This is the leaderboard.
   - **Ties:** the advisor with more first places ranks higher; if still tied, the one with more top-two places; if still tied, list them as tied.
   - If a review has no readable ranking, retry it once (see "when a sub-agent fails"). If it's still unreadable, leave it out of the average and note that.

### step 4: gap check (may ask the user)

Collect every "fact I wish I knew" from Round 1 and every "missing fact" and shared blind spot from Round 2. Then:

1. Drop anything already answered in intake.
2. Sort the rest into **critical** (knowing it could flip the recommendation) and **minor**.
3. If a critical item is a public fact you can check, look it up instead of asking, and add it with its source.
4. If critical items remain and the user is present, ask them now, in one batch of at most 4 questions, explaining briefly that the council raised them. Example: "The council flagged three things it needs before debating: …"
5. Add the answers to the brief under **New information**. Anything unanswered goes under Assumptions.

If nothing is critical, don't interrupt the user. Note "gap check: nothing critical" for the transcript and move on.

### step 5: round 3, the debate (5 sub-agents in parallel)

Now reveal the names. Launch five fresh sub-agents in parallel, one per advisor, using the **Round 3** template. Each gets:
- its brief: the full brief for four advisors, the Outsider brief again for the Outsider
- its own opening answer, marked as its own
- the other four openings, labelled by advisor
- every critique written about its own answer: its letter's line from each of the five reviews (the fixed format makes this a copy-and-paste, not a judgement call)
- the shared blind spots and the leaderboard
- any **New information** from the gap check

The Outsider keeps the short brief so it can still say what looks unclear from outside. It will pick up some background from the other answers and from New information, and that's fine: its job in the debate is to react to the arguments, not to learn the whole backstory.

Each advisor, in 120 to 200 words, must:
1. answer the strongest criticism of its position
2. attack the weakest point of the top-ranked position (if it is top, attack the runner-up; if there's no leaderboard, attack the position most opposed to its own)
3. take the new information into account, if any
4. end with **HOLD**, **SHIFT** or **FLIP** and why, then its final position in one sentence

Tell them not to cave just to agree, and not to hold just to be consistent.

**Optional extra exchange.** If, after Round 3, advisors are still split on the core question and the stakes are high, run one short exchange between the two opposing camps using the **Extra exchange** template. Pick the highest-ranked advisor on each side; each answers the other side's strongest Round 3 argument in under 120 words. Never more than one extra exchange.

### step 6: final readiness check (may ask the user)

Before the chairman writes anything, make sure the council has considered everything it needs.

1. Go through `references/intake-checklist.md` once more, and through every new unknown raised in the debate.
2. Ask yourself: is anything still unknown that (a) could flip the recommendation and (b) hasn't been asked yet?
3. If it's a public fact you can check, look it up. If it isn't and the user is present, ask in one short batch (at most 3 questions): "Last check before the verdict: …". Add the answers to New information. If an answer contradicts what the advisors assumed, tell the chairman explicitly.
4. If nothing qualifies, proceed without interrupting.

Everything that is still unknown goes to the chairman as a clear **Assumptions** list.

**Question budget.** Across the whole session, stop for the user at most four times: the intake questions (pause 1), the read-back (pause 2), the gap check, and the final check. Most runs need fewer: skip the gap check and final check whenever nothing critical is open. Never re-ask something the user already answered or declined. If the user says "enough questions, just decide", stop asking and continue with assumptions.

### step 7: chairman verdict

Launch one fresh sub-agent with the whole record, now de-anonymised: both briefs, any new information, all five openings, all five reviews with the letter-to-advisor map, the leaderboard, all five debate replies, any extra exchange, the final assumptions list, and a note of any reply that is missing. Use the most capable model available (for example `model: opus`). Use the **Chairman** template; it is the one place the verdict's structure is defined.

The chairman must give a real recommendation, not "it depends". It may side with the minority or the lowest-ranked advisor if their reasoning is strongest, and should say so. If the decision turns on health, legal or significant financial details, it says where a qualified professional should check them.

### step 8: present the verdict

Present the verdict directly in chat, in markdown. Don't generate an HTML report unless the user asks for one.

Put the chairman's sections under a title, in the chairman's order, one heading level down, then add the scoreboard:

```
## Council verdict: {short topic}

[the chairman's sections, as ### headings]

### Scoreboard
| Advisor | Opening position (one line) | Opening avg rank | After debate | Final position (one line) |
|---|---|---|---|---|
| Contrarian | ... | 2.50 | HOLD | ... |
| ... | | | | |
```

"Opening avg rank" is the Round 2 leaderboard (1 best, 4 worst, self-votes left out), so it reflects the openings, not the debate. Mark any advisor whose reply is missing as "no reply".

Keep it scannable. End with one line offering the full transcript.

**Transcript.** Save only if the user asks, or if they've said they want council records kept. Write `council-{topic}-{YYYY-MM-DD}.md` in the current folder with: the original question, the intake questions and answers, both briefs, all Round 1 answers, all Round 2 reviews with the letter-to-advisor map and each reviewer's rotation revealed, the leaderboard, the gap check and its answers, all Round 3 replies, any extra exchange, the final check, any retried or failed sub-agents, and the chairman's verdict.

### when a sub-agent fails

A sub-agent has failed if it errors, times out, returns nothing, or breaks its format badly enough that you can't use it (a Round 2 review with no readable ranking, a Round 3 reply with no HOLD, SHIFT or FLIP). Running a little over the word limit is fine.

- **Retry once** with the same prompt. For a format problem, add one line restating the required format.
- **If it fails again:**
  - **Round 1:** continue with four advisors. Run Round 2 with four responses (letters A to D) and four reviewers, skipping the missing advisor's lens; averages then run from 1 to 3. Leave the missing advisor out of Round 3 and show it as "no reply" on the scoreboard.
  - **Round 2:** leave that review out of the average and note it. If fewer than three reviews are usable, skip the leaderboard and tell the Round 3 advisors and the chairman there isn't one.
  - **Round 3:** treat that advisor's opening as its final position and mark it "no reply" on the scoreboard.
  - **Extra exchange:** skip it and record "not run".
  - **Chairman:** write the verdict yourself from the record, following the Chairman template's structure, and tell the user you did.
- Tell the chairman about every gap, and record every retry and gap in the transcript.

---

## example: a personal decision

**User:** "Council this: should I quit my job to freelance?"

**Intake.** Pause 1: Claude checks the checklist and asks: How many months could you live with no income? Do you have any clients or leads already? Does anyone depend on your income? What matters most: money, freedom, or stability? And is there anything else the council should know? The user answers: about four months of savings; two former colleagues have asked about hiring them, nothing signed; no dependants; freedom matters most. They add: "My lease ends in March." Pause 2: Claude reads back six bullets, and the user says "go".

**Round 1 (sketch).**
- Contrarian: "Four months of runway and nothing signed. If both leads fall through, you're job-hunting by month three."
- First Principles: "Do you want freelancing, or do you want to leave this manager?"
- Expansionist: "Two people want to hire you before you've marketed at all. That's real demand. Missing fact: what day rates look like in your field."
- Outsider: "I don't know what a 'retainer' is, and your future clients may not either."
- Executor: "Turn the two leads into paid work while employed, then decide."

**Round 2.** Leaderboard (1 best, 4 worst, self-votes left out): Executor 1.25, First Principles 2.0, Contrarian 2.5, Outsider 3.0, Expansionist 3.75. Shared blind spot: nobody priced in health insurance or tax.

**Gap check.** Critical unknown: "Would your current employer allow side work?" Claude asks. The user says the contract forbids it.

**Round 3.** That changes things. The Executor shifts: side work isn't allowed, so the plan becomes "get the two leads to commit in writing to a start date after your notice period, and save to 6 months of costs first". The Expansionist shifts toward a dated plan. The Contrarian holds. First Principles holds and presses the "is it the manager?" point.

**Final check.** Nothing new and critical. Proceed.

**Verdict.** Recommendation: don't quit this month. Save to 6 months of costs by March, get the two leads to commit in writing, ask about an internal transfer in the meantime (to test the "it's the manager" theory), and give notice only once that fails. First step: ask HR this week whether a team move is possible.

---

## important notes

- **Intake first.** Never convene the council on a thin brief when the user is there to ask.
- **Spawn each round's five sub-agents in one message.** Sequential spawning wastes time and lets earlier answers bleed into later ones.
- **Fresh sub-agents every round, with no tools.** Brief each one only with what that round allows. Never pass the main conversation. Look up checkable facts yourself and put them in the brief.
- **Always anonymise in Round 2.** Reveal names only from Round 3 on. Styles still give some identities away, which is why self-votes are left out of the leaderboard and the order is rotated for each reviewer.
- **Don't penalise the Outsider for missing context.** It is kept in the dark on purpose.
- **No invented facts.** Advisors and the chairman work from the brief, new information and listed assumptions only.
- **The chairman can disagree with the majority.** If the dissenter's reasoning is strongest, the chairman sides with them and says why.
- **Don't hide disagreement** in the verdict.
- **The person decides.** The council informs; it doesn't order.

---

Methodology by Andrej Karpathy (github.com/karpathy/llm-council). Five-advisor Claude adaptation by Ole Lehmann, published by tenfoldmarc under the MIT license (github.com/tenfoldmarc/llm-council-skill). Debate round, intake interview and gap checks added in this version. See `CREDITS.md`.
