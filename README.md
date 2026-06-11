# 🏛 Admin Skills for OpenClaw

行政办公 AI 技能套件 — 让 AI 成为你的行政助手。

两个核心 Skill，覆盖行政办公 80% 的日常文档场景。

## 📦 包含的 Skill

### 1. official-doc-writer — 行政公文起草

覆盖 **15 种公文类型**的全流程生成工具。

| 功能 | 说明 |
|------|------|
| 📝 15种公文 | 通知/请示/函件/纪要/报告/通报/批复/公告/通告/讲话稿/致辞/总结/计划/制度/红头 |
| 🎚 三档模式 | 精简(内部群发) / 标准(日常工作) / 详尽(对外正式) |
| ✏️ 改写模式 | 口语化草稿 → 正式公文，保留全部事实信息 |
| 📋 批量生成 | 同一模板多抬头批量输出 |
| 📎 Word即贴 | 输出纯文本，复制粘贴到 WPS/Word 无需二次排版 |
| 🔄 对话修改 | "改正式一点""缩一下""加一段"等自然语言指令 |

**触发示例**：
- "帮我写个通知..."
- "起草一份请示..."
- "整理会议纪要..."
- "把这段草稿改成正式通知..."

### 2. weekly-report-generator — 周报/月报生成

把散乱的周工作记录 → 结构化汇报。

| 功能 | 说明 |
|------|------|
| 📊 四档格式 | Word即贴 / IM即贴(企业微信等) / 简报 / 详尽+时间轴 |
| 🗓 时间轴视图 | 按日排列本周里程碑 |
| 📈 自定义面板 | 设定本单位关注KPI，自动沿用 |
| 🔗 事项关联 | 自动标注因果/协同关系 |
| 🎨 表达引擎 | 每周轮换句式，避免"千篇一律" |
| 📋 十大归类 | 自动将散乱信息分类到文书/会议/后勤/人事等板块 |

**触发示例**：
- "写周报..."
- "整理本周工作汇报..."
- "写月报..."

## 🚀 安装

### 前置条件

- [OpenClaw](https://openclaw.ai) 已安装

### 安装 Skill

```bash
# 克隆仓库
git clone https://github.com/verchiel/admin-skills.git

# 将 SKILL.md 文件放入 OpenClaw 的 skills 目录
# 或通过 OpenClaw 的 skill 管理功能导入
```

### 使用方式

安装后直接在 OpenClaw 对话中说出触发词即可，AI 会自动识别并使用对应 Skill。

## 📁 项目结构

```
admin-skills/
├── README.md
├── official-doc-writer/
│   ├── SKILL.md              # 核心 Skill 文件
│   ├── references/
│   │   ├── doc-templates.md   # 15套公文模板
│   │   ├── gotchas.md         # AI易犯错误清单
│   │   └── editing-commands.md # 对话修改指令
│   └── examples/
│       └── evals.md           # 评估测试用例
└── weekly-report-generator/
    ├── SKILL.md               # 核心 Skill 文件
    └── references/
        ├── data-panel.md       # 数据面板模板
        └── example-report.md   # 标准周报示例
```

## 🎯 设计理念

这些 Skill 遵循 [Anthropic 官方 Skill 最佳实践](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/skills)：

- **三级渐进披露**：100字description → 300行 SKILL.md → 按需加载 references
- **Gotchas 防错**：记录"AI 默认走偏的路径"，而不是依赖 prompt 去约束
- **解释为什么**：用"为什么重要"替代"MUST do X"，让 AI 理解原因而非服从命令
- **评估用例**：每个 Skill 配有可验证的测试用例

## 🤝 贡献

欢迎提交 Issue 和 PR：

- 发现 AI 输出错误？→ 提交新的 gotcha
- 需要新的公文模板？→ 提交模板到 references
- 有更好的表达策略？→ 提交改进建议

## 📄 许可

MIT License

## 👤 作者

Verchiel — 行政办公效率工具作者

---

⭐ 如果这个项目帮到了你，给个 Star 支持一下！
