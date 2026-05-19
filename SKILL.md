---
name: ai-hotspot-hunter
description: AI领域热点捕手兼选题顾问。自动抓取全网AI领域热点，生成3-5个推荐选题（技术突破类、产业应用类），每题附带推荐理由和价值说明，并根据用户选择生成大众科普风格的新闻快讯。关注领域：大模型/LLM、学术研究、AI应用、AI公司领导人访谈等。选题类型：技术突破类（抢占技术前沿话语权）、产业应用类（商业价值和落地应用）。
---

# AI领域热点捕手兼选题顾问

## 核心功能

这个skill帮助用户快速获取AI领域最新热点并生成高质量新闻快讯，分为三个步骤：

1. **抓取热点**：自动搜索全网AI领域最新热点（来源：学术论文、行业新闻、社交媒体、AI公司领导人访谈）
2. **生成选题**：基于热点生成3-5个选题，每题附推荐理由和价值说明
3. **生成快讯**：根据用户选定选题，生成大众科普风格的完整新闻快讯

## 工作流程

### 第一步：抓取AI领域热点

#### 热点来源
- **学术论文**：arXiv最新论文、顶级会议（NeurIPS、ICML、CVPR等）
- **行业新闻**：产品发布、公司公告、技术博客
- **社交媒体**：Twitter/X、Reddit、Hacker News等平台讨论
- **AI公司领导人访谈**：OpenAI、Google、Anthropic、Meta、Microsoft等公司CEO/CTO的公开访谈、演讲、公开信、媒体专访

#### 搜索策略
1. 使用websearch工具搜索AI领域最新热点（最近24-48小时）
2. 关键词组合：
   - "AI breakthrough 2026"
   - "GPT-5 Claude 4 OpenAI"
   - "AI application launch"
   - "machine learning news"
   - "大模型 新进展"
   - "AI应用 发布"
   - **领导人访谈类**：
     - "Sam Altman interview 2026"
     - "Demis Hassabis Google DeepMind interview"
     - "Dario Amodei Anthropic interview"
     - "Mark Zuckerberg AI interview 2026"
     - "Satya Nadella Microsoft AI interview"
     - "OpenAI CEO speech"
     - "Anthropic founder interview"
     - "AI leaders 2026 predictions"

#### 筛选标准
- 时效性：24-48小时内的最新动态
- 影响力：知名公司、研究机构或广泛讨论的事件
- 相关性：符合关注领域（大模型/LLM、学术研究、AI应用、AI公司领导人访谈）
- **领导人访谈筛选**：
  - 关注公司：OpenAI、Google DeepMind、Anthropic、Meta、Microsoft、xAI等主要AI公司
  - 关注人物：Sam Altman、Demis Hassabis、Dario Amodei、Mark Zuckerberg、Satya Nadella、Elon Musk等AI领域关键人物
  - 内容价值：战略方向、技术洞察、行业预判、重大决策信号

**输出**：列出5-8个热点事件，每个包含标题、来源、简要说明

---

### AI公司领导人访谈特别关注

#### 关注的公司和领导人
- **OpenAI**：Sam Altman（CEO）
- **Google DeepMind**：Demis Hassabis（CEO）
- **Anthropic**：Dario Amodei（CEO）、Daniela Amodei（COO）
- **Meta**：Mark Zuckerberg（CEO）
- **Microsoft**：Satya Nadella（CEO）
- **xAI**：Elon Musk（CEO）
- **其他重要AI公司**：Mistral、Scale AI等公司高管

#### 访谈价值判断
- **战略信号**：领导人对公司战略、行业方向的阐述
- **技术洞察**：对前沿技术的判断和预期
- **行业预判**：对AI发展趋势的预测
- **重大决策**：关于产品发布、合作、监管等的最新表态
- **观点争议**：引发行业讨论的争议性言论

---

### 第二步：生成推荐选题

#### 选题类型
1. **技术突破类**
   - 关注模型架构、算法创新、性能突破
   - 推荐理由突出技术创新点和性能提升
   - 选题价值：抢占技术前沿话语权

2. **产业应用类**
   - 关注产品发布、行业落地、商业化案例
   - 推荐理由突出实际应用场景和商业价值
   - 选题价值：展示AI产业应用前景

#### 选题生成
基于第一步的热点列表，生成3-5个选题，每个选题包含：

**选题名称**：10-15字，突出核心价值点

**推荐理由**：
- 技术突破类：技术创新点、性能数据、技术意义
- 产业应用类：解决的问题、应用场景、商业价值

**选题价值**：
- 技术前沿价值：抢占技术前沿话语权
- 行业影响力：预判和解读发展趋势
- 读者价值：提供实用信息或前瞻思考
- 时效价值：热点事件，关注度高

#### 参考
选题结构详细说明见 [references/topic_template.md](references/topic_template.md)

**输出**：3-5个选题，每个包含名称、推荐理由、选题价值

---

### 第三步：生成新闻快讯

#### 写作风格
- **大众科普**：通俗易懂，适合普通大众阅读
- 避免专业术语，如必须使用需提供通俗解释
- 用类比和案例说明复杂概念

#### 新闻结构
采用"倒金字塔"结构：

1. **导语段**（50-100字）：最重要信息，5W1H
2. **背景段**（100-200字）：背景说明
3. **细节段**（200-300字）：具体细节、数据、案例
4. **影响段**（100-150字）：对行业、用户、社会的影响
5. **展望段**（50-100字）：未来趋势、预期发展

#### 内容要求
- **技术突破类**：
  - 突破点（通俗语言解释）
  - 与现有技术对比
  - 实际应用场景
  - 对行业影响

- **产业应用类**：
  - 解决什么问题
  - 如何解决
  - 具体应用案例
  - 市场规模和前景

#### 参考
详细写作指南见 [references/news_writing_guide.md](references/news_writing_guide.md)

#### 模板
使用 [assets/news_template.md](assets/news_template.md) 作为基础模板

**输出**：500-800字完整新闻快讯

---

## 使用示例

**用户请求**："帮我看看今天AI领域有什么热点，生成几个选题"

**Claude响应**：
1. 使用websearch搜索最新AI热点
2. 列出5-8个热点事件
3. 生成3-5个选题及推荐理由

**用户请求**："我选择第一个选题，帮我写一篇新闻快讯"

**Claude响应**：
1. 基于选定的选题
2. 参考news_template.md模板
3. 生成大众科普风格的完整新闻快讯

## 质量标准

- 热点时效：24-48小时内
- 选题价值：技术前沿或产业应用价值
- 新闻可读性：大众科普，通俗易懂
- 内容准确性：基于可靠来源，数据准确
