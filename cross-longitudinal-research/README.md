# cross-longitudinal-research

This is a skill I wrote to turn a coding agent into a research analyst. Name any subject — a
product, a company, a person, a technology, an industry, an event — and it runs a six-step method
that ends in a 10,000–30,000-word report where every important claim carries a graded, dated
source, inferences are labeled as inferences, and anything it could not verify says 暂未核实
("not yet verified") instead of being invented. The analysis runs on two axes: 纵向 (vertical)
answers "how did it get here" — the context it was born into, the turning points, and which early
choices became today's assets versus today's baggage; 横向 (horizontal) answers "where does it
stand" — benchmarked against 2–4 comparables on the same dimensions, plus why users choose it and
why they leave. It closes with three structurally different futures, at least one of them
contrarian, each with warning signals you can actually track. That's it.

## the method

Six steps, no skipping: pin down the subject and scope, build the evidence base, run the vertical
axis, run the horizontal axis, synthesize, write. Evidence is graded as it comes in — A for
official filings and announcements, B for authoritative media, C for professional analysis, D for
forum chatter, which on its own can never support a key claim no matter how confident the poster
was. The vertical pass must surface at least three "early choice → today's consequence" causal
chains and gives failure analysis at least as much room as success; the horizontal pass fixes 5–8
comparison dimensions and does not change them mid-table. This is not a quick search summary — it
burns real time and real tokens for depth, and the payoff is a report you can audit line by line.

## quick start

```bash
git clone https://github.com/dharmvest/skills.git
mkdir -p ~/.agents/skills
cp -r skills/cross-longitudinal-research ~/.agents/skills/
# restart your agent — the skill is discovered automatically
```

Works with any agent that reads `~/.agents/skills` (ZCode, Claude Code, Codex, Cursor, ...).

## usage

Any of these triggers sets it off:

- "深度研究" (deep research) — the main one
- "横纵分析" (vertical-horizontal analysis)
- "行业分析" (industry analysis)
- "公司研究" (company research) / "竞品分析" (competitor analysis)
- "全面分析 X" (do a full analysis of X)

Example: you say 深度研究一下 Cursor ("deep-research Cursor"). A while later — deliberately a
while, that is the trade — a report comes back with this skeleton:

```
# 核心结论        one-line verdict + 3-5 falsifiable judgments, each sourced
# 关键时间线      10-20 turning points in a table; failures stay in
# 横向对比        Cursor vs Copilot vs Windsurf vs Claude Code, same six
                  dimensions, no goalpost-moving halfway through
# 详细分析        the vertical and horizontal write-ups, the bulk of the report
# 未来判断        three paths (one contrarian), each with observable warning signals
# 仍待确认的问题  everything it could not verify, why it matters, how to check it
```

Sources sit inline next to the facts they support — `[A: Apple Inc., FY2024 10-K, 2024-11-01]` —
and a quality gate refuses to ship the report if a claim lacks a source, facts and inferences got
blended, conflicting numbers were quietly averaged, or the word count drifted off target.

## files

```
SKILL.md                          the six-step pipeline, evidence rules, quality gate
references/research-dimensions.md dimension checklists and question templates, weighted
                                  by subject type (company / product / person / tech / industry / event)
references/evidence-guide.md      source grading, citation format, fact/inference/opinion separation
references/output-template.md     report skeleton with per-section word budgets and a pre-delivery checklist
```

SKILL.md pulls in each reference only when the matching step needs it, not upfront.

## license

MIT
