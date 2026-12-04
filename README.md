> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

<h1 align="center">PersonalTradingAgents</h1>

<p align="center">
  A local AI research workbench for individual A-share investors.
  <br />
  Portfolio-driven · Multi-source data · Multi-agent debate · Local knowledge base · Daily review
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0.115%2B-009688?logo=fastapi&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=111">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white">
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a>
  · <a href="#project-design">Project Design</a>
  · <a href="#features">Features</a>
  · <a href="#acknowledgments">Acknowledgments</a>
  · <a href="#license">License</a>
  · <a href="#disclaimer">Disclaimer</a>
</p>

> PersonalTradingAgents is not an automated trading bot, and not a stock-picking tool. It is meant for personal research, decision support, and review, and does not constitute investment advice of any kind.

![PersonalTradingAgents Home](docs/assets/homepage.png)

## Why This Project

At the current stage, AI cannot fully judge market direction on a person's behalf — and it should not make the final trading decision for anyone. The genuinely valuable use is to let AI help us organize information, raise counterarguments, identify risks, and double-check emotional judgments.

The point of PersonalTradingAgents is not "letting AI trade for you," but helping you write down what you know and think, so it becomes a knowledge base and methodology you can review.

The hardest part of personal investment research is not getting AI to answer "how do you see this stock" once. It is maintaining a research process you can keep reviewing over the long run:

- Which materials did I look at today, and can I pick up the thread tomorrow?
- Why did I buy or sell a stock back then, and what was my risk assessment at the time?
- How do market data, announcements, news, research reports, concepts, and capital flows all enter the same analysis chain?
- Can the LLM's conclusion be traced back through the intermediate steps, instead of ending up as a single "bullish/bearish"?
- Can my portfolio, trade records, research conclusions, and API keys stay on my own machine?
- When I get emotional, can the system hold me back with facts, risks, and historical records?

The goal of PersonalTradingAgents is to bring the TradingAgents-style multi-agent research paradigm into a personal A-share workflow, and to string together "portfolio, materials, analysis, review, knowledge base."

## Project Design

![PersonalTradingAgents Workflow](docs/assets/workflow.png)

The design focus here is not "looking more like a brokerage report," but "fitting long-term personal use":

- **Today's Direction**: screen out directions worth following further from sector leads, policy signals, capital preferences, and the watchlist.
- **AI Analysis**: the heart of the system. Agents break down materials, add perspectives, raise objections, review risk, and form an action plan.
- **Knowledge Base**: keep accumulating trade logs, research materials, analysis conclusions, and personal methodology, so they provide context for the next judgment.

These three modules form a loop: Today's Direction supplies the input, AI Analysis forms a stage-by-stage judgment, and the Knowledge Base records both the process and the results — which in turn shapes the next round of direction screening.

### AI Analysis Flow

![AI Analysis Workflow](docs/assets/ai_analysis.png)

## Features

| Capability | Description |
| --- | --- |
| Multi-source A-share data | Data sources or adapter modules such as Eastmoney, Sina, Tencent, THS, CNINFO, CLS, Baidu Concept, Xueqiu, Tushare, and yfinance |
| Multi-agent research | Separate roles for market, news, sentiment, fundamentals, policy, capital, research debate, risk control, and trading plan |
| Sector discovery | Policy, news, capital, market breadth, industry/concept ranking, validation, deep dive, and report generation |
| Portfolio management | Local holdings, trade records, trading fees, daily checks, and portfolio status |
| Knowledge base | raw source materials, wiki readable pages, derived indexes |
| Web workbench | React + FastAPI, covering pages for individual stocks, analysis, portfolio, trade log, knowledge base, sectors, and settings |
| Notification channels | WeCom, Feishu, and email notification settings, off by default |

## Quick Start

### Requirements

- Python 3.10+
- Node.js 18+
- Windows PowerShell, macOS, or Linux shell

### 1. Install backend dependencies

```powershell
python -m pip install -e .
```

### 2. Install frontend dependencies

```powershell
cd web
npm install
cd ..
```

### 3. Create local configuration

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

macOS / Linux:

```bash
cp .env.example .env
```

Edit `.env` and configure at least one LLM Provider:

```env
LLM_PROVIDER=openai
DEEP_THINK_MODEL=gpt-4o
QUICK_THINK_MODEL=gpt-4o-mini
OPENAI_API_KEY=your_api_key_here
```

Other providers are also supported, including DeepSeek, Anthropic, Google, Azure OpenAI, OpenRouter, Kimi, Qwen, Zhipu, and MiniMax. See `.env.example` for the available fields.

### 4. Start

Windows PowerShell:

```powershell
.\start.ps1
```

macOS / Linux:

```bash
chmod +x ./start.sh
./start.sh
```

Once it's running, open:

- Web workbench: http://localhost:5173
- API docs: http://127.0.0.1:8000/docs
- Health check: http://127.0.0.1:8000/api/health

To start only the backend:

```powershell
python main.py
```

## Common Pages

| Path | Purpose |
| --- | --- |
| `/` | Home |
| `/stock` | Stock details |
| `/analysis` | Analysis tasks |
| `/portfolio` | Portfolio and holdings |
| `/trades/daily` | Daily trade log |
| `/data/knowledge/raw` | Raw materials |
| `/knowledge/manual` | Manual material entry |
| `/wiki` | Local Wiki |
| `/wiki/ingest` | Wiki ingestion |
| `/wiki/lint` | Wiki lint |
| `/sectors` | Sector discovery |
| `/
生成知识库文件后，你可以直接用 [Obsidian](https://obsidian.md) 打开 `data/knowledge` 文件夹进行浏览和编辑。知识库采用 Markdown 文件组织，兼容 Obsidian 的链接、标签和图谱视图。

此外，你也可以借助其他 AI Agent（如 Claude Code、Cursor 等）直接与本地 Wiki 进行交互，让 LLM 基于你的个人研究材料回答问题、补充分析或生成新的研究笔记。

## 本地数据与隐私

本项目默认把个人运行数据保存在 `data/` 目录，并通过 `.gitignore` 排除。请不要提交以下内容：

```text
.env
data/
web/knowledge/
*.db
*.sqlite
*.sqlite3
*.log
*.err.log
*.out.log
```

这些文件可能包含 API Key、持仓、交易记录、每日交易日志、LLM 输出、研究结论、本地 Wiki、缓存和通知 webhook。

公开仓库中建议只保留源码、文档、前端资源、`.env.example`，以及 `data/knowledge/schema/*.md` 这类不包含个人数据的规则文件。

## 致谢

本项目首先向 [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) 致敬。

TradingAgents 提出了用多智能体模拟投研机构协作的核心范式：分析师收集信息，研究员进行多空辩论，交易员形成计划，风控角色讨论风险，组合经理做最终决策。PersonalTradingAgents 的 Agent 思路深受 TradingAgents 启发，并在此基础上尝试面向 A 股个人投资者做本地化、持仓化和知识库化扩展。

本项目的知识库设计也受到 Andrej Karpathy 分享的 [Obsidian Wiki 工作流](https://x.com/karpathy/status/2039805659525644595) 启发——通过简单约定的文本笔记结构、派生索引和持续沉淀，把散落的信息整理成可检索、可追溯的个人知识系统。

如果这个项目对你有帮助，也请了解并支持 TradingAgents 原项目。

## 许可证

PersonalTradingAgents 是 [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) 的 fork 项目，延续原项目的 Apache License 2.0 授权方式发布。

在遵守 Apache 2.0 条款的前提下，你可以使用、修改和分发本项目代码。关于来源声明、版权保留和修改说明，请阅读 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。

## 免责声明

PersonalTradingAgents 仅用于个人研究、信息整理和交易复盘。

本项目不是自动交易系统，也不提供荐股、投顾、资产管理或任何形式的收益承诺。

系统产出的分析报告、交易信号、风险提示和复盘结论均由 AI 自动生成，可能存在错误、遗漏、延迟、偏差或不完整。

所有输出都应作为研究素材，而不是直接买卖依据。

请结合自身风险承受能力、资金情况、投资期限和交易规则独立判断；如需专业意见，请咨询具备相应资质的专业机构或从业人员。

作者和贡献者不对因使用、修改、部署、依赖或传播本工具及其输出内容而产生的任何投资损失承担责任。

股市有风险，投资需谨慎。


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
