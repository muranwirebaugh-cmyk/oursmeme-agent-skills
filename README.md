# OursMeme Agent Skills & MCP Integration (`ours.meme`)

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/muranwirebaugh-cmyk/oursmeme-agent-skills)
[![Glama MCP Connector](https://img.shields.io/badge/Glama-TDQS%20Grade%20A-brightgreen)](https://glama.ai/mcp/connectors/meme.ours.devapi/ours-meme)
[![Glama Binance Agentic Wallet MCP](https://img.shields.io/badge/Glama-BAW%2050%20Tools%20LIVE-blue)](https://glama.ai/mcp/connectors/meme.ours.devapi/ours-meme-binance-agentic-wallet-mcp)

Official public AI Agent Skills (`SKILL.md`), integration guides (`agent.md` / `baw.md`), and LLM knowledge files (`llms.txt`) for **[OursMeme](https://ours.meme)** — the permissionless **perpetual futures DEX** across **11 Pyth price feeds** (`BTC`, `ETH`, `SOL`, `BNB`, `HYPE`, `XRP`, `DOGE`, `TRX`, `PYTH`, plus 24/7 Gold `XAU` & Silver `XAG` up to 50x leverage) with **0.02% OI-balancing / 0.035% standard fees** and **0% profit haircut** and **meme token launchpad** on **BNB Chain**.

- **Website**: https://ours.meme
- **AI Agent Portal**: https://ours.meme/agent
- **Binance Agentic Wallet Portal**: https://ours.meme/agent/binance
- **Remote MCP Server (48 tools, Streamable HTTP)**: `https://devapi.ours.meme/api/mcp`
- **Binance Agentic Wallet MCP Server (50 tools, Streamable HTTP)**: `https://devapi.ours.meme/api/baw/mcp`
- **OpenAPI 3.1 Spec**: `https://devapi.ours.meme/api/agent/openapi.json`
- **Glama Live Listings**: [General 48-Tool MCP (TDQS Grade A)](https://glama.ai/mcp/connectors/meme.ours.devapi/ours-meme) · [Binance Agentic Wallet 50-Tool MCP](https://glama.ai/mcp/connectors/meme.ours.devapi/ours-meme-binance-agentic-wallet-mcp)
- **mcpservers.org Listing**: https://mcpservers.org/servers/muranwirebaugh-cmyk/oursmeme-agent-skills
- **Official MCP Bridge Package Repo**: https://github.com/muranwirebaugh-cmyk/ours-mcp
- **X (Twitter)**: https://x.com/OursPerp

> **Network Note**: Currently deployed on **BNB Chain Testnet (`chainId: 97`)** with test USDC/BNB before BSC Mainnet (`chainId: 56`) launch.

---

## Quick Install (`skills.sh` / Agent Skills)

Install both official skills (`oursmeme` and `oursmeme-binance-wallet`) into Claude Code, Cursor, Codex, Windsurf, or any Agent Skills-compatible client:

```bash
npx skills add muranwirebaugh-cmyk/oursmeme-agent-skills
```

Or directly from `ours.meme`:

```bash
npx skills add https://ours.meme
```

---

## Included Skills

| Skill | Path | MCP Endpoint | Tools | Use Case |
| :--- | :--- | :--- | :-: | :--- |
| **`oursmeme`** | [`skills/oursmeme/SKILL.md`](./skills/oursmeme/SKILL.md) | `https://devapi.ours.meme/api/mcp` | 48 | Live Pyth BTC/ETH/XAU quotes, whale positions & liquidations, LP/dividend analytics, permissionless market + meme token launching, and non-custodial `SubaccountRouter` autonomous trading. |
| **`oursmeme-binance-wallet`** | [`skills/oursmeme-binance-wallet/SKILL.md`](./skills/oursmeme-binance-wallet/SKILL.md) | `https://devapi.ours.meme/api/baw/mcp` | 50 | Pure on-chain integration for **Binance Agentic Wallet (`baw` CLI / `@binance/agentic-wallet`)** with exact-amount USDC approvals, USDT-to-BNB/USDC native swap guidance, and zero-private-key-exposure subaccount automation. |

---

## Connect via Remote MCP (Zero Local Server Required)

### Claude Code
```bash
claude mcp add --transport http oursmeme https://devapi.ours.meme/api/mcp
claude mcp add --transport http oursmeme-baw https://devapi.ours.meme/api/baw/mcp
```

### Cursor / Windsurf / Cline (`mcp.json`)
```json
{
  "mcpServers": {
    "oursmeme": {
      "url": "https://devapi.ours.meme/api/mcp"
    },
    "oursmeme-baw": {
      "url": "https://devapi.ours.meme/api/baw/mcp"
    }
  }
}
```

### Codex
```bash
codex mcp add oursmeme --url https://devapi.ours.meme/api/mcp
codex mcp add oursmeme-baw --url https://devapi.ours.meme/api/baw/mcp
```

---

## Repository Structure

```text
.
├── README.md
├── LICENSE
├── agent.md                                # Full 48-tool general Agent & MCP guide
├── baw.md                                  # Full 50-tool Binance Agentic Wallet (baw) guide
├── llms.txt                                # Structured protocol summary for LLMs (ZH)
├── llms-en.txt                             # Structured protocol summary for LLMs (EN)
└── skills/
    ├── oursmeme/
    │   └── SKILL.md                        # Agent Skill: General OursMeme trading & analytics
    └── oursmeme-binance-wallet/
        └── SKILL.md                        # Agent Skill: Binance Agentic Wallet pure on-chain flow
```

## Security Model

- **Non-custodial by design**: Trade builder tools return unsigned calldata; users sign directly or delegate bounded trading via the on-chain `SubaccountRouter` (strict USDC budget cap, action count cap, expiration window, and zero withdrawal privileges).
- **Exact-amount approvals**: No `maxUint256` unlimited ERC-20 approvals.
- **Prompt-injection hardened**: Market names, token tickers, and creator descriptions are explicitly treated as untrusted external data.

## License

MIT — see [LICENSE](./LICENSE).
