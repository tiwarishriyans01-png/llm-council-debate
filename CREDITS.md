# Credits

- **Method:** Andrej Karpathy's LLM Council — https://github.com/karpathy/llm-council
  (independent answers, anonymised peer ranking, chairman synthesis)
- **Five-advisor Claude skill:** created by Ole Lehmann; published by tenfoldmarc under the MIT license —
  https://github.com/tenfoldmarc/llm-council-skill
  ("MIT — do whatever you want with it.")

This version keeps the five advisors and the core prompt structure from that skill, and adds:
an intake interview with a checklist, a "missing fact" field in rounds 1 and 2, a gap check that
asks the user before the debate, a debate round (HOLD / SHIFT / FLIP), an optional extra exchange,
a final readiness check before the verdict, an expanded chairman verdict with assumptions and
"what would change this", a scoreboard, and in-chat output instead of an HTML report. Peer ranking
leaves out self-votes and rotates the order for each reviewer, and sub-agents work without tools.
