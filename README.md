# Nanobot AI

一个功能强大的 AI 智能体框架，支持多渠道集成、技能扩展和智能交互。

## 功能特性

- 🤖 **多渠道支持** - 集成 Slack、Discord、Telegram、WeChat、DingTalk、Feishu 等多个通讯平台
- 🧠 **智能代理** - 基于 LLM 的对话引擎，支持上下文管理和记忆系统
- 🛠️ **可扩展技能系统** - 模块化的技能框架，支持自定义扩展
- ⚡ **异步处理** - 高性能事件驱动架构
- 🔧 **灵活的配置** - YAML/JSON 配置支持，热更新能力
- 📅 **定时任务** - 内置 Cron 调度和心跳服务
- 🔐 **安全可靠** - 内置网络安全、会话管理、数据隔离

## 系统架构

```
nanobot/
├── agent/           # 核心代理引擎
├── channels/        # 通讯渠道集成
├── providers/       # LLM 提供商（OpenAI、Anthropic、Azure 等）
├── skills/          # 可扩展的技能模块
├── api/             # REST API 接口
├── config/          # 配置管理
├── command/         # 命令路由
├── cli/             # 命令行工具
└── templates/       # 提示词模板和代理配置
```

## 快速开始

### 安装

```bash
pip install nanobot-ai
```

### 配置

创建配置文件 `config.yaml`:

```yaml
agent:
  provider: openai
  model: gpt-4

channels:
  - type: slack
    token: ${SLACK_BOT_TOKEN}
  - type: telegram
    token: ${TELEGRAM_BOT_TOKEN}

skills:
  - name: weather
  - name: github
  - name: cron
```

### 运行

```bash
nanobot run
```

## 支持的渠道

- Slack
- Discord
- Telegram
- WeChat (微信)
- DingTalk (钉钉)
- Feishu (飞书)
- Microsoft Teams
- Matrix
- Email
- WebSocket
- WeCom (企业微信)
- QQ
- MoChat

## 支持的 LLM 提供商

- OpenAI (GPT-4, GPT-3.5)
- Azure OpenAI
- Anthropic Claude
- GitHub Copilot
- OpenAI 兼容 API

## 技能扩展

创建自定义技能模块：

```
skills/
└── my_skill/
    ├── SKILL.md         # 技能文档
    └── scripts/
        └── main.py      # 实现代码
```

## 开发

### 克隆仓库

```bash
git clone https://github.com/yourusername/nanobot-ai.git
cd nanobot-ai
```

### 安装开发依赖

```bash
pip install -e ".[dev]"
```

### 运行测试

```bash
pytest
```

## 配置项

### 环境变量

```bash
# LLM 配置
OPENAI_API_KEY=your_key
OPENAI_API_BASE=https://api.openai.com/v1

# 渠道 Token
SLACK_BOT_TOKEN=xoxb-...
TELEGRAM_BOT_TOKEN=123456:ABC-DEF...

# 其他配置
LOG_LEVEL=INFO
DEBUG=false
```

## 文档

- [完整文档](./docs)
- [API 参考](./docs/api)
- [技能开发指南](./docs/skills)
- [贡献指南](./CONTRIBUTING.md)

## License

MIT License - 详见 [LICENSE](./LICENSE) 文件

## 支持

- 📧 Email: support@example.com
- 💬 Issues: [GitHub Issues](https://github.com/yourusername/nanobot-ai/issues)
- 💡 Discussions: [GitHub Discussions](https://github.com/yourusername/nanobot-ai/discussions)

## 致谢

感谢所有贡献者和开源社区的支持！

---

Made with ❤️ by the Nanobot team
