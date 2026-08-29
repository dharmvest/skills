<img src="https://capsule-render.vercel.app/api?type=waving&color=0:58a6ff,100:bc8cff&height=170&section=header&text=skills&fontSize=52&fontAlignY=34&desc=four%20production%20agent%20skills%20%C2%B7%20installable%20%C2%B7%20auditable&descAlignY=58&descSize=16&animation=fadeIn" width="100%" />

# skills

四个我每天在编码 agent 里真实使用的技能，打包放进 `~/.agents/skills/` 即装即用。每个技能是一个文件夹：`SKILL.md` 写清触发条件和具体方法论，方法需要的地方配 `references/` 目录供 agent 按需加载。拷进去，重启 agent，行为就在每次会话里出现了。就这么简单。（English readme: [README.md](README.md)）

每个 README 里的示例均可在对应 `SKILL.md` 中逐条溯源——这正是这个仓库最重要的性质：可审计。

## 技能列表

| 技能 | 一句话 |
|---|---|
| [skill-gen](skill-gen/) | 元技能：访谈你的重复工作流，写出 `SKILL.md`，用真实场景测试，交付可安装的技能文件夹。 |
| [native-pop-up-class](native-pop-up-class/) | 生词即兴弹窗小课堂——读英文文档/帖子时被黑话、buzzword、热梗打断，当场生成词卡。 |
| [cross-longitudinal-research](cross-longitudinal-research/) | 横纵分析法深度研究：任选对象，产出 1 万～3 万字报告，纵向挖历史、横向比同类，每个论点带分级溯源。 |
| [expert-consultation](expert-consultation/) | 专家会诊：3 个真正正交的专家视角独立分析、交叉质疑，最后综合成一条可执行的答案。 |

## 快速开始

```bash
git clone https://github.com/dharmvest/skills.git
mkdir -p ~/.agents/skills
cp -r skills/cross-longitudinal-research ~/.agents/skills/
# 重启你的 agent —— 技能会被自动发现
```

任何读取 `~/.agents/skills` 的 agent 都能用（ZCode、Claude Code、Codex、Cursor……）。每个技能有自己的 README，含独立的快速开始和完整示例——建议先读再装。

## 技能是怎么工作的

技能就是 markdown。YAML frontmatter 里的 `description` 是触发器：agent 每次会话都读它，你的请求一旦匹配，它就加载文件并按里面的方法执行。没有代码被执行，没有数据外发。`references/` 文件只在方法需要时才加载——机制就这么多。

## 许可

MIT

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dharmvest/skills/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dharmvest/skills/output/github-contribution-grid-snake.svg" />
  <img alt="contribution grid snake" src="https://raw.githubusercontent.com/dharmvest/skills/output/github-contribution-grid-snake.svg" width="100%" />
</picture>
