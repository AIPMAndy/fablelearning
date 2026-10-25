# FableLearning - 寓言学习法

围绕抽象概念创作寓言故事，通过具体场景间接传达深层含义。

## 特点

- ✅ **防套路**：内置意象/地名/结构/角色/开头黑名单，避免陈词滥调
- ✅ **现代化**：鼓励现代职业场景（理赔员、外卖站长、二手房中介）和非人类视角
- ✅ **可验证**：输出包含概念解析和理解检验问题，确保真正掌握

## 使用方法

### 在 Hermes Agent 中使用

1. 安装技能：
```bash
mkdir -p ~/.hermes/skills/creative
cd ~/.hermes/skills/creative
git clone https://github.com/AIPMAndy/fablelearning.git
```

2. 在对话中调用：
```
用寓言解释"沉没成本谬误"
```

### 输出格式

1. **寓言正文**（1000字以内）：不出现概念名称，让情节本身承载意义
2. **概念解析**：讲清楚概念定义，逐一对应故事元素
3. **检验问题**：理解检验 + 迁移检验，确保真正掌握

## 示例

**输入**：用寓言解释"沉没成本谬误"

**输出**：
- 寓言正文（800字，修车师傅的故事）
- 概念解析（行为经济学，决策时不理性地考虑已付出成本）
- 检验问题（具体场景判断 + 生活案例迁移）

## 技术细节

查看完整的创作框架和质量自检清单：[SKILL.md](SKILL.md)

<!-- andy-author-card:start -->
## 作者 / About the author

**AI 酋长 Andy（Andy Liu，GitHub/X @AIPMAndy）**：前腾讯/百度 AI 产品专家，大模型独角兽前 VP，现专注 AI + 产品方法论创业。

微信 `AIPMAndy`（备注「fablelearning」） · [X @AIPMAndy](https://x.com/AIPMAndy) · [Telegram @AIPMAndy](https://t.me/AIPMAndy) · [个人官网 metaver.vip](https://metaver.vip/)

*AI Chief Andy (Andy Liu, @AIPMAndy on GitHub and X) is a former Tencent and Baidu AI product expert and former VP at an LLM unicorn, now a serial entrepreneur focused on AI and product methodology.*

### 作者的其他项目

- [AndySoul](https://github.com/AIPMAndy/AndySoul)：CLAUDE.md / AGENTS.md 规则模板，让 Claude Code、Codex、Cursor 少犯错
- [DNA Memory](https://github.com/AIPMAndy/dna-memory)：Claude Code、Codex 共用的本地 AI Agent 记忆 MCP
- [SafeSkill](https://github.com/AIPMAndy/safeskill)：装 AI Skill 之前，先扫危险命令、提示注入和密钥泄露
- [OpenClaw Skills 中文精选](https://github.com/AIPMAndy/awesome-openclaw-skills-CN)：OpenClaw Skills 分类整理，附国产模型接入指南
- [Grok Bot 中文攻略](https://aipmandy.github.io/grok-bot-handbook/)：AI Agent 中文教程

<!-- andy-author-card:end -->

## 许可

MIT License

## 作者

Andy - AI 产品专家，前腾讯/百度
