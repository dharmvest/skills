# expert-consultation

Hard decisions deserve better than one confident opinion from a single brain — including mine. So
this skill makes your agent convene a panel: 3 genuinely complementary expert perspectives, picked
from thinking paradigms rather than job titles, that analyze your problem independently,
cross-examine each other, and get synthesized into one executable plan. It kills single-perspective
blind spots by construction: every panel must pass a "remove one expert and you lose essential
information" test before it's allowed to speak. Built for strategy calls, org problems, product
direction, negotiations, and major life choices. That's it.

## why 3 perspectives

Asking a model to "wear three hats" mostly gets you one opinion in three fonts — the hats share the
same evaluation criteria, so they agree. This skill picks experts that are orthogonal by design: one
structural view (systems, incentives, cycles), one action view (execution, people, short-term
feasibility), one external view (risk, boundaries, non-consensus).

Each expert must redefine the problem in its own language, commit to a concrete path, and name the
falsifiable evidence that would change its mind. Then they collide: verified common ground, real
disagreements traced down to the underlying assumptions, pointed questions across the table. The
final recommendation is not the average of three positions — it's a new plan that absorbs each
perspective's core insight, with applicability conditions, the single biggest risk, explicit exit
thresholds, and a first action you can start within 48 hours.

## quick start

No build step, no dependencies, nothing but markdown.

```bash
git clone https://github.com/dharmvest/skills.git
mkdir -p ~/.agents/skills
cp -r skills/expert-consultation ~/.agents/skills/
# restart your agent — the skill is discovered automatically
```

Works with any agent that reads `~/.agents/skills` (ZCode, Claude Code, Codex, Cursor...).

## usage

No config, no slash commands. Any of these triggers it:

- 「专家会诊」("expert consultation")
- 「多视角分析」("multi-perspective analysis")
- 「帮我决策」("help me decide")
- 「这个问题怎么看」("what's your take on this")
- 「给我几个不同角度」("give me a few different angles")

Real example. You paste: `这个 offer 要不要接，帮我决策` ("should I take this offer — help me
decide"). If one critical fact is missing, the agent asks exactly one question first, then convenes
the panel the library recommends for major personal choices:

- **宏观周期视角** (macro-cycle) — is this industry riding a wave or fighting one, and how much window is left?
- **组织与人才视角** (org & talent) — will this team actually grow you, and where is the capability gap?
- **风险与概率视角** (risk & probability) — probability-weighted, is the worst case survivable?

Each analyzes alone, then they cross-examine: the org view tells the macro view what it's ignoring
about your actual leverage, the risk view probes both. The synthesis is one recommendation — plus
the conditions it needs to be right, the one risk that kills it, the number at which you walk away,
and the 48-hour first move.

One honest scope note: this is not for questions that already have answers. Ask it something with a
known best move and the skill itself refuses the consultation and just answers.

## files

One prompt plus two references the agent loads on demand:

- `SKILL.md` — the consultation protocol: pre-flight check, panel selection, independent analysis,
  cross-examination, synthesis, and a quality gate the output must clear before delivery.
- `references/perspective-library.md` — 11 perspectives sorted by thinking paradigm, rules for
  genuine vs. fake complementarity, and recommended panels per problem type.
- `references/consultation-templates.md` — output templates for the four phases, the writing rules
  for each part, and the pre-delivery checklist.

## license

MIT
