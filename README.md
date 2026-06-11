# 🏛 Admin Skills for OpenClaw

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Skills](https://img.shields.io/badge/Skills-2-blue)](.)
[![OpenClaw](https://img.shields.io/badge/Platform-OpenClaw-FF4500)](https://openclaw.ai)

> 行政办公 AI 技能套件 — 让 AI 成为你的行政助手。
>
> 两个核心 Skill，覆盖行政办公 80% 的日常文档场景。针对中国行政体系场景优化，含 15 种公文模板、GB/T 9704 格式标准、AI 易犯错误清单。

## 📦 包含的 Skill

### 1. ✍️ official-doc-writer — 行政公文起草

覆盖 **15 种公文类型**的全流程生成工具。

| 功能 | 说明 |
|------|------|
| 📝 15种公文 | 通知/请示/函件/纪要/报告/通报/批复/公告/通告/讲话稿/致辞/总结/计划/制度/红头 |
| 🎚 三档模式 | 精简(内部群发) / 标准(日常工作) / 详尽(对外正式) |
| ✏️ 改写模式 | 口语化草稿 → 正式公文，保留全部事实信息 |
| 📋 批量生成 | 同一模板多抬头批量输出 |
| 📎 Word即贴 | 输出纯文本，复制粘贴到 WPS/Word 无需二次排版 |
| 🔄 对话修改 | "改正式一点""缩一下""加一段"等自然语言指令 |

**使用示例**：

```
用户：帮我写个通知，下周三下午3点在301会议室召开安全生产工作会议，
      各部门负责人参加，落款单位办公室。

AI 输出：
关于召开安全生产工作会议的通知

各部门：

为贯彻落实安全生产工作要求，现将有关事项通知如下：

一、会议时间
2026年6月17日（周三）下午3:00

二、会议地点
301会议室

三、参会人员
各部门负责人

四、会议要求
请各部门负责人提前准备安全生产相关汇报材料。

特此通知。

单位办公室
2026年6月11日
```

### 2. 📊 weekly-report-generator — 周报/月报生成

把散乱的周工作记录 → 结构化汇报。

| 功能 | 说明 |
|------|------|
| 📊 四档格式 | Word即贴 / IM即贴(企业微信等) / 简报 / 详尽+时间轴 |
| 🗓 时间轴视图 | 按日排列本周里程碑 |
| 📈 自定义面板 | 设定本单位关注KPI，自动沿用 |
| 🔗 事项关联 | 自动标注因果/协同关系 |
| 🎨 表达引擎 | 每周轮换句式，避免"千篇一律" |
| 📋 十大归类 | 自动将散乱信息分类到文书/会议/后勤/人事等板块 |

**使用示例**：

```
用户：写周报。周一安全会，周二处理22份文件，周三市里检查，
      周四修打印机，周五整理档案。下周消防演练。

AI 输出：
本周工作汇报（6月8日 — 6月12日）

一、本周摘要
本周围绕安全生产、市级检查接待及文书管理有序推进，
完成既定计划3项，处理文件22份。

二、重点事项时间轴
  周一 — 安全生产专题会议
  周二 — 文书集中处理（22件）
  周三 — 市级检查接待
  周四 — 打印机维修
  周五 — 档案室整理启动

三、重点工作
📋 会议活动
  安全生产专题会 [█████ 100%]
📁 文书管理
  文件处理22件 [█████ 100%]
  档案室整理 [█████ 100%]
📞 对外协调
  市级检查接待 [█████ 100%]
🔧 后勤保障
  打印机维修 [█████ 100%]

四、数据面板
文件处理 22件 | 会议组织 1场 | 检查接待 1次 | 设施维护 1项

...

下周计划
（一）组织消防演练 ⭐
（二）档案室整理第二阶段
```

## 🚀 安装与使用

### 前置条件

- [OpenClaw](https://openclaw.ai) 已安装

### 安装

```bash
# 克隆仓库
git clone https://github.com/Verchiel666/admin-skills.git

# 将 Skill 文件夹复制到 OpenClaw 的 skills 目录
# 或通过 OpenClaw Skill Workshop 导入
```

### 使用

安装后在 OpenClaw 对话中直接说出触发词，AI 自动识别并调用对应 Skill：

| 你要做什么 | 这样说 |
|-----------|--------|
| 起草通知 | "帮我写个通知，..." |
| 起草请示 | "起草一份请示，..." |
| 整理会议纪要 | "整理会议纪要，..." |
| 改写草稿 | "把这段改成正式通知" |
| 写周报 | "写周报..." |
| 写月报 | "整理月度工作汇报..." |

## 📁 项目结构

```
admin-skills/
├── README.md
├── LICENSE
├── .gitignore
├── official-doc-writer/
│   ├── SKILL.md              # 核心 Skill 文件
│   ├── references/
│   │   ├── doc-templates.md   # 15套公文模板
│   │   ├── gotchas.md         # AI易犯错误清单
│   │   └── editing-commands.md # 对话修改指令表
│   └── examples/
│       └── evals.md           # 评估测试用例
└── weekly-report-generator/
    ├── SKILL.md               # 核心 Skill 文件
    └── references/
        ├── data-panel.md       # 数据面板模板
        └── example-report.md   # 标准周报示例
```

## 🎯 设计理念

遵循 [Anthropic 官方 Skill 最佳实践](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/skills)：

- **三级渐进披露** — 100字description → 300行 SKILL.md → 按需加载 references
- **Gotchas 防错** — 记录"AI 默认走偏的路径"，这是 Skill 最有价值的单文件
- **解释为什么** — 用"为什么重要"替代"MUST do X"
- **评估用例** — 每个 Skill 配有可验证的测试用例

## 🤝 贡献

欢迎提 Issue 和 PR：

| 你想做什么 | 怎么做 |
|-----------|--------|
| 报告 AI 输出错误 | 提交 Issue，描述输入+错误输出+期望输出 |
| 贡献新公文模板 | PR 到 references/ |
| 贡献新的 gotcha | PR 到 gotchas.md |
| 报告使用问题 | 提 Issue |

## 📄 许可

MIT License © 2026 Verchiel

---

⭐ 如果帮到了你，Star 支持一下！
