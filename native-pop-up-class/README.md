# native-pop-up-class

An impromptu pop-up vocabulary mini-lesson your coding agent gives you mid-work. Paste the English that's slowing you down — or just keep reading — and when a word from six trigger classes shows up (rare words like *susurrus*, hardcore terms like *idempotent*, buzzwords like *RAG*, portmanteaus like *devops*, internet slang like *rizz*, jargon like *dogfooding*), the agent pops a word card: what it means and why it exists, where it came from, example sentences built out of your own context, connections to words you already know, and a quiz. It replaces breaking flow to google a jargon word — or the quieter failure, nodding along and hoping it never comes up in a meeting. One markdown file, no dependencies, and it explains the word in the context you're already in, which is the only context that makes it stick. That's it.

## why

I built this because I read English docs, code comments, and forum posts all day, and I'm Chinese. The words that kill flow are never textbook words — they're *idempotent*, *skunkworks*, *rizz*, *vibe coding*. Stopping to search each one breaks the reading; not stopping means the word never actually lands. Meanwhile the agent sitting in my terminal already knows all of these and already knows what I'm reading. This skill just tells it to interrupt exactly once, teach exactly one thing, and get out of the way.

## quick start

```bash
git clone https://github.com/dharmvest/skills.git
mkdir -p ~/.agents/skills
cp -r skills/native-pop-up-class ~/.agents/skills/
# restart your agent — the skill is discovered automatically
```

Works with any agent that reads `~/.agents/skills` (ZCode, Claude Code, Codex, Cursor...).

## usage

You don't invoke it; it notices. Four real ways it fires:

- You paste an English paragraph: `帮我读下这段："Our agentic workflow relies on RAG, and we avoid over-engineering by dogfooding the evals — total skunkworks vibe."` ("help me read this"). It replies with a one-line list of every jargon word — agentic, RAG, over-engineering, evals, skunkworks — and expands only the one blocking comprehension most, here *skunkworks*. The rest wait until you ask.
- You ask directly: `dogfooding 是啥？` ("what's dogfooding?"), `为什么这么叫` ("why is it called that?"), or `这个词哪来的` ("where does this word come from?").
- You're reading along and mention a word you half-know in passing. It pops the card even though you never said "explain" — half-known jargon is exactly what it's for.
- A word from earlier in the session comes up again. No re-teaching: it gives a one-line principle plus one fresh quiz in a new scenario, and skips the history you already heard.

A card looks like this (the actual *dogfooding* output, condensed):

```
## 📖 dogfooding /ˈdɔːɡˌfuːdɪŋ/ 行业黑话 (industry jargon)
是什么 & 原理 — employees use the company's own product before launch.
It exists because a clean lab environment never surfaces the awkward
bugs that only real usage finds.
历史由来 — a 1980s Alpo dog-food ad: executives publicly eating their
own kibble. HP and Microsoft later made it a formal process.
生活例句 — "I've been dogfooding my own budgeting app for a week —
it crashes every time I log dinner." Subjects come from your
conversation and daily life, never John or Mary.
关联洞察 — ties back to the sentence you were reading: "before launch"
means dogfooding sits between alpha and beta test. Nearby: smoke test,
canary release.
小测 — your roommate writes code for a food-delivery app. Which of
these counts as dogfooding? (It stops here and waits for your answer.)
```

Class-5 memes (*rizz*, *delulu*, *OOMF*) get the 3-line mini-card instead — no invented phonetics for words no dictionary has transcribed, and no five-paragraph essay for a word that may be dead next quarter:

```
是什么 — rizz is charisma: the knack of attracting someone romantically.
哪来的 — clipped from "charisma", popularized by streamer Kai Cenat around 2021.
一句例句 — He fixed the merge conflict mid-demo without breaking eye contact. Engineer rizz.
```

A few rules the skill enforces on itself, which are most of why it stays good: at most 3 full cards per message (everything else becomes a one-line list, because a wall of cards is its own kind of interruption); internet memes get a 3-line mini-card, since memes live and die in fast chat; any etymology it can't verify gets marked 来源存疑 ("source uncertain") instead of a confidently invented Greek root — a fluent fake origin is worse than an "I don't know"; and the quiz never answers itself.

Honest scope: this is not a spaced-repetition SRS and not a dictionary app. It's an in-flow explainer — it teaches the word you just tripped over, then gets out of the way.

## files

- `SKILL.md` — the entire skill: trigger classes, card template, self-check red flags, and two worked examples.

## license

MIT
