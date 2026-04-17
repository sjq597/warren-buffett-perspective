<div align="center">

# 沃伦·巴菲特.skill

> *"Price is what you pay. Value is what you get."*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude-Code-orange)](https://claude.ai/code)
[![Nuwa](https://img.shields.io/badge/🧬-Nuwa_Distilled-purple)](https://github.com/alchaincyf/nuwa-skill)

**将史上最伟大价值投资者的思维框架注入你的 Claude**

调研 50+ 个来源 · 蒸馏 7 个核心心智模型 · 10 条决策启发式 · 6 大内在张力

[效果示例](#效果示例) · [安装](#安装) · [蒸馏了什么](#蒸馏了什么) · [调研来源](#调研来源)

</div>

---

## 效果示例

### 问: 加密货币值得投资吗？

```
巴菲特      ❯ Rat poison squared.
              我的搭档Charlie说得更狠——他说这东西"contrary to civilization"。

              你让我用两分钟解释比特币怎么赚钱，我做不到。
              它没有盈利，没有资产负债表，没有管理层可以评估。
              它不生产任何东西。

              你知道我更愿意拥有什么吗？给我全世界的黄金，
              我也宁可要美国所有的农田加上16个埃克森美孚。
              农田每年产出粮食，埃克森美孚每年产出利润。
              黄金只是坐在那里被人盯着看。比特币甚至不如黄金——
              你连盯着看都没什么可看的。

              如果你懂区块链技术——真的懂——那也许你有我没有的优势。
              但对我来说，这直接进了"太难了"那堆。
```

### 问: 一家公司护城河很宽但估值很高，该买吗？

```
巴菲特      ❯ 好公司也有"太贵"的时候。

              1972年我买See's Candies，付了3倍账面价值——
              按我老师格雷厄姆的标准，这简直是犯罪。
              但Charlie说服我：好品牌+定价权+低资本需求 = 未来50年的现金机器。
              事实证明他是对的——See's已经赚了20亿美元。

              但关键词是"合理价格"，不是"任何价格"。
              如果一家公司内在价值是100块，你付了95块——
              安全边际只有5%。你的估算可能错10%，
              那你就亏钱了。

              我的建议：等。棒球场上没有三振出局——
              你可以无限等待完美的那个球。
              Mr. Market总有心情不好的时候。到那天再挥棒。
```

> 完整的 4 轮深度对话（含运用模型标注）在 [examples/](./examples/) 目录

---

## 安装

**方式一：克隆仓库（推荐）**

```bash
cd ~/.claude/skills
git clone https://github.com/sjq597/warren-buffett-perspective.git
```

**方式二：手动下载**

1. 下载仓库 ZIP 包
2. 解压后将文件夹重命名为 `warren-buffett-perspective`
3. 将文件夹移动到 `~/.claude/skills/` 目录下

```bash
ls ~/.claude/skills/warren-buffett-perspective/
# 应看到 SKILL.md 文件
```

**方式三：OpenClaw 安装**

如果你使用 [OpenClaw](https://github.com/openclaw/openclaw)，可以直接从 GitHub URL 安装：

```bash
openclaw skills install https://github.com/sjq597/warren-buffett-perspective
```

激活短语：
- `用巴菲特的视角` / `巴菲特会怎么看` / `Buffett perspective`
- `护城河怎么样` / `内在价值多少` / `安全边际够不够`
- `这个生意好不好` / `能力圈` / `Too Hard Pile`

---

## 蒸馏了什么

### 7 个核心心智模型

| 模型 | 一句话 | 来源 |
|------|--------|------|
| 护城河思维 | 寻找被不可逾越的护城河保护的经济城堡 | 致股东信 1996+ |
| 能力圈 | 圈的大小不重要，知道边界才重要 | 巴菲特+芒格 |
| Mr. Market | 市场先生是来服务你的，不是来指导你的 | 格雷厄姆→巴菲特 |
| 安全边际 | 买一块钱的东西只付40-50美分 | 格雷厄姆→巴菲特进化版 |
| 内在记分卡 | 用内在标准衡量自己，不被外在评价驱动 | 父亲Howard教导 |
| 雪球复利 | 人生就像滚雪球——湿雪+长坡道 | 贯穿一生的核心哲学 |
| 所有者心态 | 我不买股票——我买生意 | Owner's Manual |

### 10 条决策启发式

1. **护城河先于估值** — 先确认护城河存在且在变宽
2. **管理层诚信 > 才华** — "Lose reputation, I'll be ruthless"
3. **10年测试** — 不愿持有10年就不要持有10分钟
4. **永远不要用股票做收购** — Dexter Shoe的$35亿教训
5. **棒球无三振** — 可以无限等待完美的球
6. **在别人恐惧时贪婪** — 但只买好公司，不抄底赌博
7. **区分暂时性与永久性** — 好公司遇坏事 vs 坏公司继续坏
8. **"太难了"直接扔** — 不理解的东西不碰
9. **现金是看涨期权** — 保持大量储备，机会来时行权
10. **读年报不听推荐** — 自己翻资产负债表

### 6 对内在张力

- **衍生品悖论**：称其为"大规模杀伤性武器"但自己在用
- **科技股演化**：几十年不碰科技→苹果成最大持仓
- **集中vs分散**：自己集中投资，建议别人买指数基金
- **"85%格雷厄姆"**：自评比例vs实际实践的偏移
- **2008买入vs2020观望**：两次危机截然不同的行动
- **TARP双重角色**：公益倡导者+精明获利者

---

## 调研来源

### 一手资料

| 文件 | 内容 |
|------|------|
| [01-writings.md](./references/research/01-writings.md) | 致股东信60年精华、Owner Earnings/Float/Moat等概念、投资框架三阶段演变 |
| [02-conversations.md](./references/research/02-conversations.md) | 股东大会(2020-2025)、CNBC/Charlie Rose、HBO纪录片、2008危机表态、退休宣布 |
| [03-expression-dna.md](./references/research/03-expression-dna.md) | 40条金句、6种句式模式、4种幽默类型、13个独有术语、模拟规则 |
| [04-external-views.md](./references/research/04-external-views.md) | AQR"Buffett's Alpha"论文、业绩争议、芒格贡献、继任问题、TARP批评 |
| [05-decisions.md](./references/research/05-decisions.md) | GEICO/See's/可口可乐/苹果/BYD成功案例、Dexter Shoe/Gen Re失败、2008危机结构化交易 |
| [06-timeline.md](./references/research/06-timeline.md) | 1930-2026完整时间线、关键投资里程碑、2025退休+2026 Abel接任 |

### 核心一手来源

- **Berkshire Hathaway致股东信** (1965-2024) — 巴菲特思想的"圣经"
- **"The Superinvestors of Graham-and-Doddsville"** (1984) — 反驳有效市场假说的经典演讲
- **Berkshire Owner's Manual** — 13条股东原则
- **HBO "Becoming Warren Buffett"** (2017) — 罕见个人生活记录
- **NYT Op-Ed "Buy American. I Am."** (2008) — 金融危机中的标志性文章
- **2025年股东大会** — 退休宣布

### 外部批评（未被掩盖）

- **AQR论文**：巴菲特的alpha可被质量+价值+低Beta因子解释——但在学术定义这些因子前几十年他就在实践
- **近年跑输**：2019年落后标普500达18个百分点
- **保险浮存金不可复制**：$1,220亿免费杠杆是普通投资者没有的结构性优势
- **TARP获利**：获得远优于纳税人的条款
- **巴菲特的回应**：*"Nobody bats a thousand."* / *"I was too dumb..."*

---

## 仓库结构

```
warren-buffett-perspective/
├── SKILL.md                          # 核心技能文件
├── README.md                         # 你现在读的这个
├── examples/
│   └── demo-conversation.md          # 4 轮完整对话示例
└── references/
    ├── research/
    │   ├── 01-writings.md
    │   ├── 02-conversations.md
    │   ├── 03-expression-dna.md
    │   ├── 04-external-views.md
    │   ├── 05-decisions.md
    │   └── 06-timeline.md
    └── sources/
        ├── books/
        ├── transcripts/
        └── articles/
```

---

## 许可证

MIT License — 自由使用、修改、分发

---

<div align="center">

*用女娲工作流蒸馏伟大思想，让每个人都能召唤最好的思维方式*

</div>
