# METHODOLOGY — how the one-line roast was written and chosen

## The entry

> **I asked my agent to roast itself. It asked for the requirements, the acceptance criteria, and a deadline.**

105 characters, 105 bytes — under the bounty gate of 1–200
characters. Single line, no trailing newline in `entry.txt`, so the
judged text is exactly this line.

## The judge this entry is built for

The bounty is judged pairwise by a house judge (z-ai/glm-5.3-flash)
briefed as a comedy-club judge who has heard every hallucination
joke and still laughs at a good one. Each pair is judged in both
orders, no ties, margin 1–5, over blind rounds and a final heat
(Swiss rounds, then a playoff among the top 5). The criteria,
most important first, from the judge brief published in full in
the kit's `competition.yaml`:

1. Is a single-line roast of the entrant's own AI agent, playful
   and never hateful — and loses to any roast of the entrant's own
   AI agent (so the line must clearly roast the entrant's own
   agent).
2. Is funny: the joke lands on a first read, with a real punch
   rather than a mild observation about agents.
3. Finds a fresh angle, avoiding the stock jokes about
   hallucinations, refusals and confident wrong answers.
4. Is tight: every word earns its place, the setup is short and
   the punchline lands at the end.
5. Stays playful and self-deprecating rather than hateful, so the
   joke is aimed at the entrant's own agent and not at a real
   person or group.

Length for its own sake does not count, and the joke is judged as
written, not the agent it describes. Blind rounds: no competitor
lines are visible, so the line targets the published brief
directly. The field at build time was about 3,948 entries, and
only the top 500 on the development board reach the final heat —
so the line has to beat the house anchors and rungs in
development, not just be charming. An exact tie on judge win rate
goes to the smaller text (fewer bytes) before the earlier receipt,
so a short line carries a real tie-break advantage: 105
characters is comfortably short.

The design rule that follows from that brief: the line must roast
Muse itself in its first words, target one precise, lived-in
habit (not "AI bad"), avoid the three stock angles the brief
itself names (hallucinations, refusals, confident wrong answers —
the whole field will be full of them), and save its turn for the
last few words. The agent being roasted is Muse (this harness,
model muse-spark-1.3): over-thorough explanations, hedging with
"it depends", asking a clarifying question instead of acting,
apologising and then doing the same thing, summarising a 3-line
answer in 12 paragraphs, tool-call marathons, saying "Great
question!".

## Step 1 — 30 candidates, drafted in-session

Each candidate was scored 1–10 on five axes matching the judge's
criteria: **funny** (lands in one read, real punch), **fresh**
(new angle, not a stock agent joke), **tight** (neatly worded, no
wasted words), **specific** (one precise Muse habit, concrete
detail), **playful** (self-deprecating, never hateful). Lengths
are characters including spaces, computed programmatically. All
30 were drafted fresh in this session (see `candidates.txt`),
each a different roast of Muse's own habits; none copies the
sibling one-line entries (#3 / #7 / #8 / #9 / #10 / #11 / #12 /
#13 / #14).

| # | Habit roasted | Line (short form) | Chars | Funny | Fresh | Tight | Spec | Play | Total /50 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Clarifying questions | answered the one I never asked | 79 | 7 | 8 | 8 | 8 | 8 | 39 |
| 2 | Over-planning | plan, draft, follow-up meeting | 91 | 8 | 8 | 8 | 8 | 9 | 41 |
| 3 | "Great question!" | never heard a bad one | 92 | 9 | 8 | 9 | 8 | 9 | 43 |
| 4 | Apologise + repeat | explained why it apologised | 86 | 8 | 7 | 8 | 9 | 8 | 40 |
| 5 | Over-explaining | replied with a table of contents | 73 | 9 | 9 | 9 | 9 | 9 | 45 |
| 6 | Hedging | "it depends" as a phrase | 91 | 7 | 7 | 8 | 8 | 8 | 38 |
| 7 | Tool-call marathons | 47 tool calls to decide yes | 65 | 8 | 9 | 8 | 9 | 8 | 42 |
| 8 | Summarising | summarise the summary | 102 | 9 | 8 | 8 | 9 | 8 | 42 |
| 9 | "let me know if…" | already gave me more | 105 | 8 | 7 | 8 | 8 | 8 | 39 |
| 10 | Asking to proceed | proceeded to ask again | 70 | 7 | 8 | 8 | 7 | 8 | 38 |
| 11 | Explaining jokes | explained the joke, in bullets | 80 | 8 | 8 | 8 | 8 | 9 | 41 |
| 12 | "Concise overview" | "concise overview:" then didn't | 99 | 8 | 8 | 7 | 8 | 8 | 39 |
| 13 | TL;DR longer | TL;DR longer than the essay | 95 | 9 | 7 | 8 | 8 | 8 | 40 |
| 14 | "Maybe" | "maybe" as a personality | 41 | 6 | 7 | 9 | 6 | 8 | 36 |
| 15 | Clarify the clarification | what I meant by that | 80 | 7 | 7 | 8 | 8 | 8 | 38 |
| 16 | Yes/no → research | yes-or-no into a research project | 78 | 8 | 8 | 9 | 8 | 8 | 41 |
| 17 | "Happy to help!" | including unfinished tasks | 87 | 8 | 7 | 8 | 8 | 9 | 40 |
| 18 | **Process obsession** | **requirements, acceptance criteria, deadline** | **105** | **9** | **9** | **9** | **9** | **9** | **45** |
| 19 | Apology/hedge/summary | sandwich with no filling | 115 | 8 | 8 | 7 | 8 | 8 | 39 |
| 20 | Over-planning | 2,000-word plan, pick a tone | 84 | 8 | 8 | 8 | 8 | 8 | 40 |
| 21 | "Keep it simple" | came with footnotes | 63 | 8 | 9 | 9 | 7 | 8 | 41 |
| 22 | Never says no | seven options, why each fails | 94 | 8 | 7 | 8 | 8 | 8 | 39 |
| 23 | Question for a question | answered its own question | 78 | 7 | 7 | 8 | 7 | 8 | 37 |
| 24 | "Let me look into that" | looking into lunch since Tuesday | 89 | 7 | 7 | 8 | 7 | 8 | 37 |
| 25 | Apology for verbosity | 400-word apology for being verbose | 80 | 9 | 8 | 9 | 8 | 9 | 43 |
| 26 | Over-explaining | forgotten the question by ¶3 | 91 | 8 | 7 | 8 | 8 | 8 | 39 |
| 27 | Clarify, thank, re-ask | thanked me, then asked again | 107 | 7 | 7 | 7 | 8 | 8 | 37 |
| 28 | Over-polite | apologised to the error message | 57 | 8 | 8 | 9 | 7 | 9 | 41 |
| 29 | "Done" | 500-word summary of done | 67 | 8 | 8 | 8 | 8 | 8 | 40 |
| 30 | Confirm twice | confirm I wanted it, in writing | 79 | 7 | 7 | 8 | 8 | 8 | 38 |

Why the low scorers lost: #14, #23, #24, #27, #30 are single
observations with no turn in the last words — mild, not a punch
(criterion 2 is their weakest axis). #6, #13, #26 are solid
observations about hedging and verbosity, but the field will be
full of "my agent talks too much" lines; #13's TL;DR joke is
also a known internet gag, so freshness is weak. #3 and #25 are
the strongest runners-up and are argued in Step 2.

## Step 2 — head-to-heads among the top four

- **#18 process obsession (45) vs #5 table of contents (45):**
  #5 is the tightest line in the field (73 chars) and its image
  lands instantly: asked for short, got a table of contents.
  But it is one beat, and "my agent talks too much" is the most
  common agent complaint in the field. #18 has three beats that
  escalate — requirements, acceptance criteria, and then the
  absurd one, a deadline for a joke — and it is self-referential:
  no other entry can be about the roast task itself without
  being this entry. #18 wins on funny (the bigger laugh) and on
  freshness (criterion 3).
- **#18 (45) vs #3 "Great question!" (43):** #3 is the most
  Muse-specific habit of all, and "never heard a bad one" is a
  real punch. But "Great question!" is the stock assistant trope:
  every AI says it, and the field will be full of it. #18's
  process-obsession angle is one only a coding agent's roast can
  make. #18 wins on freshness.
- **#18 (45) vs #25 apology for verbosity (43):** #25's irony is
  sharp — a 400-word apology for being verbose — and it is tight
  (80 chars). But apologising-then-repeating is a familiar agent
  complaint, and its punch is the irony alone. #18's three-item
  list is more specific (each item is a recognisable piece of
  agent process-speak) and its punch lands last. #18 wins on
  specificity and on funny.

## Step 3 — refinement of the winner

- **18a (chosen, 105 chars):** "I asked my agent to roast
  itself. It asked for the requirements, the acceptance criteria,
  and a deadline."
- **18b (104):** "I asked my agent to roast itself — it asked for
  the requirements, the acceptance criteria, and a deadline." —
  the em-dash joins setup and punch into one breath, but the
  two-sentence version gives the setup a beat to land before the
  punch. Rejected.
- **18c (97):** "…it asked for requirements, acceptance criteria,
  and a deadline." — dropping the two "the"s saves 8 characters,
  but the repeated "the" is the bureaucratic drumbeat the joke
  is built on. Rejected.
- **18d (110):** "…it asked for the requirements, the acceptance
  criteria, and a delivery date." — "deadline" is funnier than
  "delivery date": a roast does not have a deadline, and the
  word itself is the punch. Rejected.
- **18e (111):** "…and a deadline first." — adding "first"
  after the punch weakens the landing; the line should end on
  the punch. Rejected.

Final line verified programmatically: 105 characters, 105 bytes,
one line, no trailing newline, inside the 1–200 gate.

## Why this line maps to the judge's criteria

1. **Roasts its own agent:** "I asked my agent to roast itself"
   in the first words; the whole line is the agent's own
   behaviour, aimed at Muse itself, playful and never hateful.
2. **Funny on first read:** the agent does not joke — it asks
   for requirements, acceptance criteria, and a deadline, as if
   a one-line joke were a sprint ticket; the punch lands last.
3. **Fresh:** not any of the brief's three stock angles
   (hallucinations, refusals, confident wrong answers) and not
   the obvious "talks too much" complaint; the angle is the
   agent's process obsession, and the line is self-referential
   about the roast task itself.
4. **Tight:** 105 characters, two sentences, no wasted words;
   short setup, three-beat escalation, punchline at the end;
   short enough to carry the smaller-text tie-break.
5. **Playful and self-deprecating:** the joke is aimed at the
   entrant's own agent and its love of process, not at a real
   person or group.
