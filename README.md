> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

> **⚠️ Archived.** This repository has moved to [FinamWeb/finam-trade-api](https://github.com/FinamWeb/finam-trade-api/blob/main/.ai/skills/README.md). Development continues there.

<div align="center">
<img src="./assets/logo.svg" alt="Logo" width="150" style="display: block; margin: 0 auto;"/>

# finam-skill — a plugin for Claude Code, Qwen Code, Codex, and Cursor

Skills for the Finam Trade API for Claude Code, Qwen Code, Codex, and Cursor.

This repository also acts as a marketplace for Claude (`finam-skill`), Codex (`finam-skill-marketplace`), and Cursor (`finam-cursor-marketplace`).

</div>

## Available skills

| Skill | Command | Description |
|-------|---------|-------------|
| trade-api | `/finam:trade-api` | Real-time quotes, order book, OHLCV candles, portfolio and orders via REST, gRPC, and WebSocket; instrument search and volatility scanning; placing and canceling orders; building scripts for algorithmic trading |

## Installation

### Claude Code

```bash
claude plugin marketplace add FinamWeb/finam-skill
claude plugin install finam@finam-skill --scope user
```

### Qwen Code

```bash
qwen extensions install FinamWeb/finam-skill
```

### Codex

```bash
codex plugin marketplace add FinamWeb/finam-skill
codex plugin add finam@finam-skill-marketplace
```

### Cursor

In Cursor, open the Agent chat and run:

```
/add-plugin https://github.com/FinamWeb/finam-skill
```

## Setup

After installation, configure two environment variables:

- `FINAM_API_KEY` — an API token from [api.finam.ru/docs/tokens](https://api.finam.ru/docs/tokens)
- `FINAM_ACCOUNT_ID` — your account number from [lk.finam.ru](https://lk.finam.ru/) (digits only, no `КлФ-` prefix)

**Claude Code** — add the following to `.claude/settings.local.json`:
```json
{ "env": { "FINAM_API_KEY": "...", "FINAM_ACCOUNT_ID": "..." } }
```

**Demo account** — you can open one on the [tokens page](https://api.finam.ru/docs/tokens). It stays valid for 2 weeks and behaves exactly like a real account.

## Usage examples

**Portfolio analysis:**
```
Give me a deep analysis of my portfolio. Show its structure and performance, and suggest a rebalancing.
```

**Market scanner:**
```
Find every financial-sector stock on the Moscow Exchange that rose more than 5%
over the week with trading volume above 500 million rubles.
```

**Momentum strategy:**
```
Implement a momentum strategy: buy the 10 stocks with the strongest momentum over the past month,
rebalancing once a week.
```

**Volatility scan:**
```
Pick the 10 most volatile securities on the Moscow Exchange and split the portfolio equally across them.
```

**Order management:**
```
Show my open orders and cancel all limit orders for SBER@MISX.
```

**Algo script:**
```
Write a Python script: if a stock has risen over the last 30 days, buy it;
otherwise sell. Use the Finam gRPC API.
```

## Project structure

```
finam-skill/
├── .agents/plugins/marketplace.json   # Codex marketplace registry
├── .claude-plugin/
│   ├── marketplace.json               # Claude Code marketplace registry
│   └── plugin.json                    # Claude Code manifest
├── .codex-plugin/plugin.json          # Codex manifest
├── .cursor-plugin/
│   ├── marketplace.json               # Cursor marketplace registry
│   └── plugin.json                    # Cursor manifest
├── qwen-extension.json                # Qwen Code manifest
├── assets/logo.svg
├── CLAUDE.md                          # Context for Claude Code
├── QWEN.md                            # Context for Qwen Code
└── skills/
    └── trade-api/
```
        ├── SKILL.md                   # Определение скилла
        ├── assets/                    # Списки бирж и топ-100 акций
        ├── references/docs/           # Официальная документация API (REST, gRPC, WebSocket)
        └── scripts/
            ├── asset_search.py        # Поиск инструментов по тикеру (glob) / названию
            └── scanner.py             # Сканирование топ-100 акций по волатильности, росту или объёму
```

## Лицензия

MIT

## Авторы

Alexander Panov — [github.com/Alexander-Panov](https://github.com/Alexander-Panov)

---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
