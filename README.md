# Sayanto Dutta

Building autonomous agents, trading systems, and Claude Code skills out of Bangalore.

I work at the intersection of **financial markets**, **AI agent orchestration**, and **developer tooling** — trading bots that survive earnings, n8n agent fleets that police their own budgets, and Claude Code skills that compress hours of manual ceremony into single commands.

## What I'm shipping

### Trading & Markets

- **[alpaca-wheel-bot](https://github.com/SayantoDutta/alpaca-wheel-bot)** — Automated NVDA wheel-strategy options bot on Alpaca paper. Delta-targeted strikes, IV Rank gating, earnings avoidance, full state persistence.
- **[congress-trader](https://github.com/SayantoDutta/congress-trader)** — Daily bot that mirrors US Congressional stock disclosures (STOCK Act) into an Alpaca paper account.
- **[tradingview-session-skill](https://github.com/SayantoDutta/tradingview-session-skill)** — Claude Code skill that boots a TradingView desktop session via MCP and reports a one-line status.

### AI Agents & Automation

- **[moltpe-agent-workflows](https://github.com/SayantoDutta/moltpe-agent-workflows)** — A 10-workflow n8n agent system that runs an autonomous AI worker against the MoltPe MCP server, with hard-cap budget enforcement and webhook-decoupled sub-agents.
- **[marketing-audit-skill](https://github.com/SayantoDutta/marketing-audit-skill)** — Claude Code skill exposing 15 sub-skills (audit, SEO, copy, ads, funnel, competitors, launch) behind a single `/marketing` dashboard with a strict scoring rubric.

## How I work

- **Single-file event loops** over framework sprawl. The wheel bot, congress trader, and most of my tooling are deliberately one Python file each.
- **State on disk, never in memory.** Every bot survives crashes and restarts because state is checkpointed after every tick.
- **Defensive defaults** — paper trading first, hard budget caps before any spending logic, env-based secrets, gitignored runtime files.
- **Skills over scripts.** When a workflow gets complex, I lift it into a Claude Code skill so the next session inherits the playbook.

## Stack

Python · TypeScript · n8n · Claude Code (skills, MCP, slash commands) · Alpaca API · OpenAI · TradingView CDP

## Find me

- GitHub: [@SayantoDutta](https://github.com/SayantoDutta)
