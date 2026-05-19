# AI热点猎手 (ai-hotspot-hunter)

一个用于 Claude Code 的 Skill，自动抓取 AI 领域最新热点，生成推荐选题，并输出大众科普风格的新闻快讯。

## 功能

- **热点抓取**：搜索全网最新 AI 热点（学术论文、行业新闻、社交媒体、AI 公司领导人访谈），时效 24-48 小时
- **选题推荐**：生成 3-5 个推荐选题，附推荐理由和价值说明，涵盖技术突破类、产业应用类、领导人访谈类
- **新闻生成**：根据选定选题，生成 500-800 字大众科普风格新闻快讯

## 安装

将此仓库克隆到 `~/.claude/skills/` 目录：

```bash
git clone https://github.com/3534580893-cc/ai-hotspot-hunter.git ~/.claude/skills/ai-hotspot-hunter
```

## 使用方法

在 Claude Code 中直接描述需求即可触发：

```
帮我看看今天 AI 领域有什么热点，生成几个选题
```

```
我选择第二个选题，帮我写一篇新闻快讯
```

## 工作流程

```
第一步：抓取热点 → 输出 5-8 个热点事件
    ↓
第二步：生成选题 → 输出 3-5 个推荐选题 + 推荐理由
    ↓
第三步：生成快讯 → 输出完整新闻快讯（用户选择选题后）
```

## 关注领域

- 大模型 / LLM 最新进展
- 学术研究（arXiv、NeurIPS、ICML、CVPR 等）
- AI 产品发布与行业应用
- AI 公司领导人访谈（Sam Altman、Demis Hassabis、Dario Amodei 等）

## 文件结构

```
ai-hotspot-hunter/
├── SKILL.md                          # Skill 主文件
├── assets/
│   └── news_template.md              # 新闻快讯模板
└── references/
    ├── news_writing_guide.md         # 写作风格指南
    └── topic_template.md             # 选题结构模板
```
