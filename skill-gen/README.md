# skill-gen

A single-file skill that turns repeated workflows into installable agent skills. You tell your agent what you keep doing by hand — "every deploy I check the CHANGELOG, the version number, and uncommitted files" — and it interviews you, writes a `SKILL.md` with rules derived from your real failure modes, tests it against realistic prompts, and hands you a directory you can drop into `~/.agents/skills/`. I wrote it in Chinese because that's the language its users think in, and every rule it generates must name the specific failure it prevents — which is why the skills it produces actually trigger instead of gathering dust. That's it.

## why

Good instincts don't survive copy-paste. You re-explain the same workflow to your agent every session, slightly differently each time, and get slightly different results. The fix is to install the workflow as a skill, but writing a good `SKILL.md` is its own craft, and most first attempts produce skills that never trigger — or fire at exactly the wrong moment. I built this to write them the reliable way: ask before writing, derive every rule from a named failure, test before delivery. Its own doctrine applies to itself too: 示例优于规则 — examples beat rules; wherever a literal example fits, don't write an abstract description.

## quick start

```bash
git clone https://github.com/dharmvest/skills.git
mkdir -p ~/.agents/skills
cp -r skills/skill-gen ~/.agents/skills/
# restart your agent — the skill is discovered automatically
```

Works with any agent that reads `~/.agents/skills` (ZCode, Claude Code, Codex, Cursor...). No dependencies, no build step — the whole skill is one 108-line markdown file. Read it before you trust it; it's short.

Prefer the repo-only variant? Copy to `<project>/.agents/skills/` instead. The mechanism is the same.

## usage

Say what you want in plain language; the description matches intent, not exact keywords. Real trigger phrases (verbatim from the skill, English gloss in parens):

- 做个技能 / 创建技能 ("make a skill")
- 生成 skill ("generate a skill")
- 封装成技能 ("package this as a skill")
- 把这个流程变成技能 ("turn this workflow into a skill")
- 以后每次都这么干 ("do it this way from now on" — reuse intent, no "skill" required)

A typical round trip:

> **you:** 我每次部署前都要手动检查 CHANGELOG、版本号和未提交文件，把这个流程变成技能
> ("Before every deploy I manually check the CHANGELOG, the version number, and uncommitted files — turn this into a skill")

> **agent:** asks up to 4 gap-filling questions (what's the artifact? what words would you actually say? expected output format? one real input→output example?), then writes one imperative rule per failure mode — e.g. 若未提交文件非空，先停下汇报。静默提交正是要防止的那次事故 ("if uncommitted files exist, stop and report — the silent commit is exactly the incident this prevents") — drafts the `SKILL.md`, runs 2-3 realistic test prompts (typos and colloquial phrasing included), and prints:

```text
predeploy-check/
├── SKILL.md          # frontmatter + workflow + rules + red flags + example
└── references/       # optional: detail docs the model reads on demand
```

It also tells you where to install: `~/.agents/skills/<name>/` for personal use, `<project>/.agents/skills/<name>/` for repo-only, `<project>/.zcode/skills/<name>/` to override an existing same-named skill. New skills are discovered in a fresh session.

It has a second mode: iteration. If an existing skill never fires or misbehaves, say 这个技能没触发，帮我改一下 ("this skill didn't trigger, fix it") and it diagnoses the description, prunes rules that can't name their failure, and re-tests.

One boundary: it makes and improves your skills; it does not install or debug third-party ones.

## files

```
skill-gen/
├── SKILL.md     # the entire skill: 5 phases (intent → rules-from-failures → draft → self-check → test), install paths, literal output skeleton
└── README.md    # this file
```

To verify installation after a restart: ask your agent what skills it can see, or force-load with `/skill skill-gen <task>`.

## license

MIT
