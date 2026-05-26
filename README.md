# AI Agent Infrastructure

Autonomous AI agent system running 24/7 on dedicated VPS. Multi-model routing, crypto research automation, and intelligent task execution.

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                   9Router (v0.4.45)                   │
│         Intelligent Multi-Model Router               │
├─────────────────────────────────────────────────────┤
│  Combo: free_smart_fallback                          │
│  ├── NVIDIA NIM (primary)                            │
│  ├── Kiro (fallback)                                 │
│  └── OpenRouter (last resort)                        │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│              Hermes Agent (v2.4.1)                    │
│         Autonomous Task Execution Engine             │
├─────────────────────────────────────────────────────┤
│  Skills: crypto-ops, nft-minter, batch-ops           │
│  Gateway: Telegram (real-time commands)              │
│  Cron: scheduled monitoring & automation             │
│  Memory: persistent cross-session context            │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│              Execution Layer                          │
├─────────────────────────────────────────────────────┤
│  • Multi-chain wallet management (EVM + Solana)      │
│  • Airdrop automation (daily check-ins, bridges)     │
│  • NFT monitoring & auto-mint                        │
│  • DeFi position tracking                            │
│  • Smart money / whale alerts                        │
└─────────────────────────────────────────────────────┘
```

## Features

### Multi-Model Routing (9Router)
- Custom OpenAI-compatible router with intelligent fallback chains
- Combo system: define model priority per task type
- Zero-cost inference via free tier aggregation
- Auto-failover on rate limits (429) and service errors (5xx)

### Autonomous Crypto Operations
- **Wallet Management**: Create, import, batch-manage across EVM + Solana
- **Airdrop Automation**: Multi-wallet daily tasks, bridge activity, protocol interactions
- **NFT Minting**: Auto-detect mint windows, gas optimization, batch execution
- **DeFi Monitoring**: Position health, yield tracking, liquidation alerts
- **On-chain Intelligence**: Whale tracking, mempool analysis, smart money signals

### Agent Capabilities
- Natural language task execution via Telegram
- Persistent memory across sessions
- Skill-based architecture (load specialized knowledge on-demand)
- Cron scheduling for recurring tasks
- Sub-agent delegation for parallel workloads

## Stack

| Component | Technology |
|-----------|-----------|
| Agent Runtime | Hermes Agent (Python) |
| Model Router | 9Router (Node.js) |
| Chains | Ethereum, Base, Arbitrum, Optimism, Solana |
| Web3 | web3.py, eth_account, solana-py |
| Messaging | Telegram Bot API |
| Scheduling | Built-in cron + systemd |
| Database | SQLite (router config, session store) |
| VPS | Contabo Cloud VPS (Ubuntu 24.04) |

## Daily Token Usage

Average daily consumption across all models:
- Reasoning tasks: ~1.5M tokens
- Code generation: ~800K tokens  
- Research & analysis: ~1.2M tokens
- Monitoring & alerts: ~500K tokens
- **Total: ~4M tokens/day**

## Models Used

| Model | Use Case | Provider |
|-------|----------|----------|
| Claude Sonnet 4 | Complex reasoning, code review | OpenRouter |
| DeepSeek V3 | Fast inference, simple tasks | NVIDIA NIM |
| Qwen 3 Coder | Code generation | Kiro |
| MiniMax M2.5 | Long context processing | NVIDIA NIM |
| GLM-5 | Chinese language tasks | NVIDIA NIM |
| **Xiaomi MiMo V2.5** | *Planned: reasoning + multimodal* | *MiMo Platform* |

## Integration Plan for Xiaomi MiMo

Planning to integrate MiMo V2.5 as a primary model in the routing pipeline:

1. **Reasoning tasks** — MiMo V2.5 Reasoning for math/code/logic
2. **Multimodal** — MiMo V2.5 Multimodal for image analysis (NFT art, chart reading)
3. **Cost optimization** — Replace paid model calls with MiMo free credits
4. **9Router combo** — Add as high-priority node in `free_smart_fallback` chain

Expected impact: 60-70% of daily token usage can shift to MiMo, reducing dependency on rate-limited free tiers.

## License

Private infrastructure. Not for redistribution.
