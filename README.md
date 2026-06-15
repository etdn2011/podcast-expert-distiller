# Podcast Expert Distiller

> 从播客/对话节目中蒸馏专家思维，构建可协作的 AI 专家团队

---

## 项目简介

**Podcast Expert Distiller** 是一个基于播客/对话节目的专家思维蒸馏系统。它可以从一期播客的文字稿中，系统性地提取人物的心智模型、决策逻辑、表达风格，生成可复用的 AI Skill 文件。

配合**总管系统**，可以自动将多个蒸馏后的专家组合为专家组，应对复杂问题。

---

## 核心特色

| 特色 | 说明 |
|------|------|
| **播客场景优化** | 针对对话/访谈场景，提取互动模式、口语化表达、情绪反应 |
| **联网验证** | 自动搜索验证播客中的观点，标注时效性 |
| **双模式输出** | 思维顾问模式（分析问题）+ 对话模拟模式（聊天互动） |
| **专家组协作** | 总管系统自动匹配最适合的专家或组建专家组 |
| **持续扩展** | 每提供一期播客，即可新增一位专家 |

---

## 文件结构

```
podcast-expert-distiller/
├── README.md                          # 本文件
├── distill-template.md                # 通用蒸馏模板（指导如何从播客生成 SKILL.md）
├── coordinator/
│   └── SKILL.md                       # 总管系统（自动匹配专家/专家组）
└── experts/                           # 蒸馏后的专家库（持续扩展）
    ├── allen-song-perspective/
    │   └── SKILL.md                   # Allen 宋捷仁（USPACE创始人）
    └── [future-experts]/              # 未来由你提供播客后生成
```

---

## 快速开始

### 1. 安装总管系统

将 `coordinator/SKILL.md` 放入你的 Claude skills 目录：

```bash
# macOS/Linux
mkdir -p ~/.claude/skills/podcast-expert-coordinator
cp coordinator/SKILL.md ~/.claude/skills/podcast-expert-coordinator/

# 安装专家
mkdir -p ~/.claude/skills/allen-song-perspective
cp experts/allen-song-perspective/SKILL.md ~/.claude/skills/allen-song-perspective/
```

### 2. 使用总管

直接对 Claude 说：

```
总管，帮我看看这个创业想法
```

总管会自动：
- 分析问题特征
- 匹配最适合的专家
- 验证观点时效性
- 给出回答

### 3. 直接使用专家

也可以直接调用某位专家：

```
用 Allen 的视角分析这个传统行业有没有机会
```

---

## 如何新增专家

当你有新的播客/访谈资料时，按以下步骤蒸馏新专家：

### Step 1: 准备素材

- 播客/访谈的完整文字稿
- （可选）该人物的其他公开资料

### Step 2: 按模板蒸馏

参考 `distill-template.md` 的七步法：

1. 人物画像提取
2. 心智模型提取（4-6个）
3. 决策启发式归纳（6-10条）
4. 对话动态模型提取（播客特有）
5. 表达 DNA 刻画
6. 联网验证与补充
7. 生成 SKILL.md

### Step 3: 放入专家库

```bash
mkdir -p experts/[人物名]-perspective
cp 生成的SKILL.md experts/[人物名]-perspective/
```

### Step 4: 更新总管专家库

在 `coordinator/SKILL.md` 的「专家库」表格中新增该专家信息。

---

## 当前专家库

| 专家 | 核心领域 | 关键能力 | 来源播客 |
|------|---------|---------|---------|
| [Allen宋捷仁](experts/allen-song-perspective/SKILL.md) | 创业/商业模式 | 白痴指数、第一性原理、传统行业颠覆 | 师父商学院EP43 |
| [Harry](experts/harry-brand-perspective/SKILL.md) | 品牌/电商/创业 | 四拆方法论、MVP+OKR、从模仿到创新 | 师父商学院 |
| [Charlie](experts/charlie-gm-perspective/SKILL.md) | 市场开拓/品牌管理 | 0到1策略、信任建立、选择不选的战场 | 师父商学院 |
| [陈修平Joey](experts/joey-chen-perspective/SKILL.md) | 内容创业/课程制作 | 叫好叫座一直卖、固定成本低、短影音行销 | 师父商学院 |
| [小船LittleBoat](experts/little-boat-perspective/SKILL.md) | 自媒体/知识变现 | 深耕1到100、Day1赚钱架构、数字游牧 | 师父商学院EP14 |
| [阮慕骅](experts/ruan-muhua-perspective/SKILL.md) | 投资/财务自由 | 双引擎系统、适应性假说、期望值公式 | 师父商学院 |

---

## 系统架构

```
用户问题
    ↓
[总管系统] 问题分析
    ↓
[匹配引擎] 计算专家置信度
    ↓
    ├─ >80% → 单专家回答
    ├─ 50-80% → 专家组圆桌讨论
    └─ <50% → 提示补充资料
    ↓
[时效性验证] 联网搜索验证
    ↓
[输出] 结构化回答
```

---

## 技术说明

### 基于的协议

- [Agent Skills 协议](https://agentskills.io/)
- 参考 [SOLO Expert Team](https://github.com/etdn2011/solo-expert-team) 的蒸馏方法论

### 增强模块

相比原 SOLO Expert Team，本系统增加了：

| 模块 | 说明 |
|------|------|
| 对话动态模型 | 从播客中提取互动模式（质疑反应、追问展开、话题切换） |
| 自动补充协议 | 运行时自动联网搜索补充最新信息 |
| 时效性验证 | 预置标注 + 运行时自动验证「那时可以，现在是否可以」 |
| 专家组协调 | 支持多专家组合为专家组，进行圆桌讨论 |

---

## 使用示例

### 示例 1：单专家快速分析

```
用户：我想做一个传统行业的新项目，怎么评估有没有机会？

总管：识别到最佳匹配——Allen宋捷仁（置信度92%）

Allen：先看白痴指数。末端售价除以成本...
```

### 示例 2：专家组圆桌讨论

```
用户：我想做一个充电桩+停车的项目，怎么设计商业模式？

总管：问题涉及多维度，组建专家组
- 队长：Allen（商业模式）
- 战略：Allen（资本策略）
- 挑战：Allen（风险质疑）

[圆桌讨论...]
```

### 示例 3：时效性验证

```
用户：Allen说充电桩不赚钱，现在还是这样吗？

总管：执行时效性验证...
✅ Allen 的核心逻辑仍有效（充电桩是入口，非利润中心）
📌 补充：2026年停充一体化已成行业标配
```

---

## 贡献指南

欢迎贡献新的专家 Skill！

### 提交新专家

1. Fork 本仓库
2. 按 `distill-template.md` 蒸馏新专家
3. 在 `experts/` 目录下创建新专家目录
4. 更新 `coordinator/SKILL.md` 的专家库表格
5. 更新本 README 的专家库表格
6. 提交 PR

### 质量要求

- 基于真实播客/访谈内容，非虚构
- 所有观点有来源支撑
- 执行联网验证，标注时效性
- 中文撰写

---

## 诚实边界

### 本系统能做到的

- 基于公开播客内容，提取人物的思维框架
- 联网验证观点的时效性
- 组合多个专家进行协作分析

### 本系统做不到的

- 替代真实专家的创造力和最新洞察
- 保证所有数据的绝对准确性
- 覆盖所有领域（专家库随资料扩展）

---

## 许可证

MIT License

---

> 基于真实播客内容蒸馏，仅供学习研究使用
> 所有专家基于公开信息提炼，不代表本人观点
