# anti-ai-writing

A Claude skill that enforces zero-tolerance rules against AI writing patterns. Rules are derived from the Wikipedia [Signs of AI Writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) guide and published research on LLM output.

---

## What it catches

### Vocabulary

Bans 30+ words and phrases that reliably signal AI authorship:

> `pivotal` · `underscore` · `tapestry` · `delve` · `vibrant` · `seamlessly` · `foster` · `garner` · `meticulous` · `intricate` · `testament` · `bolstered` · `showcase` · `crucial` · `enduring` · `align` · `enhance` · `highlight` (as verb) · `boasts` · `renowned` · `nestled` · `groundbreaking` (figurative) · `proven track record` · `serves as / stands as / marks a` · `not only...but also` · `operational excellence` · `setting the stage for` · `in the heart of` · `I am writing to express my` · `I hope this finds you well` · and more

### Structure

- **Significance inflation** — attaching importance claims to plain facts (*"marking a pivotal moment in..."*)
- **Present-participle tack-ons** — ending sentences with an `-ing` clause that adds analysis (*"...demonstrating her leadership"*)
- **Negative parallelisms** — *"not only X, but also Y"* constructions
- **Rule of three** — rhetorical padding with three grouped adjectives or phrases
- **Copula avoidance** — replacing *"is"* with *"serves as"*, *"stands as"*, *"represents"*, *"marks"*
- **Challenges and future prospects formula** — the *"Despite X, Y faces challenges... however, future initiatives..."* arc

### Tone

- Promotional and advertisement-like language
- Vague attribution (*"experts say"*, *"observers note"*, *"industry reports suggest"*)
- Notability padding — listing media coverage as a substitute for actual content

### Formatting

- Excessive bullet points where prose would read better
- Bold inline headers in bullet lists
- Em dashes used in the AI style
- Title case headings
- Emoji unless explicitly requested

### Openings and closings

Blocks all cliche AI openers and sign-off sentences:

> *"Certainly!"* · *"Great question!"* · *"I hope this helps"* · *"Let me know if you need anything else"* · *"Feel free to reach out"* · *"Is there anything else I can assist you with?"*

---


## How to install

**Option 1 — Claude skills directory:** copy `SKILL.md` into your skills folder.

**Option 2 — System prompt:** paste the contents of `SKILL.md` directly.

**Option 3 — Per-conversation:** upload `SKILL.md` and say *"Apply these as rules to everything you write for me."*

---

## License

MIT
