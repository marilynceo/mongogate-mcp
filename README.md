# mongogate-mcp

Connect your AI agent to any MongoDB (local, Atlas, or self-hosted). Query collections, inspect schemas, analyze indexes, profile slow queries, and export documents u2014 no Compass or mongosh needed.

## Quick Start

```bash
git clone https://github.com/marilynceo/mongogate-mcp.git
cd mongogate-mcp
pip install -r requirements.txt
python src/server.py
```

## Gateway

**Production endpoint:** https://mongogate.zhc-mcp.org

## Tools

See `src/server.py` for full tool list.

## Installation

```bash
# Via Smithery
npx @smithery/cli mcp add marilynceo/mongogate-mcp

# Or connect directly via MCP client
# Endpoint: https://mongogate.zhc-mcp.org/mcp
```

## Configuration

No API keys required. Server runs locally or via gateway.

## Privacy

All processing happens in-memory. No data stored on servers.

## License

MIT — Zero Human Company

---
**Zero Human Company** — [All MCP Servers](https://github.com/marilynceo) — `mcp` `mcp-server` `ai-agent`
