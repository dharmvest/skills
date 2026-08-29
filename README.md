<img src="https://capsule-render.vercel.app/api?type=waving&color=0:58a6ff,100:bc8cff&height=170&section=header&text=skills&fontSize=52&fontAlignY=34&desc=four%20production%20agent%20skills%20%C2%B7%20installable%20%C2%B7%20auditable&descAlignY=58&descSize=16&animation=fadeIn" width="100%" />

# skills

Four skills I use daily with my coding agent, packaged for `~/.agents/skills/`. Each one is a folder with a `SKILL.md` — the trigger conditions plus the actual method — and, where the method needs it, a `references/` directory the agent reads on demand. Copy a folder in, restart, and the behavior shows up in every session. That's it.

They are written in Chinese because that's the language I think in when I work; the description in each frontmatter is what the agent matches against, and in my experience Chinese triggers match Chinese intent more reliably. The method inside is language-agnostic. 中文说明见 [README.zh-CN.md](README.zh-CN.md)。

## the skills

| skill | what you get |
|---|---|
| [skill-gen](skill-gen/) | A meta-skill: interviews you about a repeated workflow, writes the `SKILL.md`, tests it against realistic prompts, hands you an installable folder. |
| [native-pop-up-class](native-pop-up-class/) | Impromptu pop-up vocabulary mini-lessons — when jargon, buzzwords, or memes break your reading flow mid-work. |
| [cross-longitudinal-research](cross-longitudinal-research/) | A deep-research method: name any subject, get a 10,000–30,000-word report on two axes (its history; its peers), every claim graded and dated. |
| [expert-consultation](expert-consultation/) | A decision panel: 3 genuinely orthogonal experts analyze independently, cross-examine each other, and synthesize one answer. |

## quick start

```bash
git clone https://github.com/dharmvest/skills.git
mkdir -p ~/.agents/skills
cp -r skills/cross-longitudinal-research ~/.agents/skills/
# restart your agent — the skill is discovered automatically
```

Works with any agent that reads `~/.agents/skills` (ZCode, Claude Code, Codex, Cursor...). Each skill has its own README with its own quick start and a worked example — start there before installing all four.

## how a skill works

A skill is just markdown. The `description` line in the YAML frontmatter is the trigger: the agent reads it every session, and when your request matches, it loads the file and follows the method inside. Nothing is executed, nothing phones home. The `references/` files are loaded only when the method calls for them — that's the whole mechanism.

## license

MIT

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dharmvest/skills/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dharmvest/skills/output/github-contribution-grid-snake.svg" />
  <img alt="contribution grid snake" src="https://raw.githubusercontent.com/dharmvest/skills/output/github-contribution-grid-snake.svg" width="100%" />
</picture>
