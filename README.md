# Jacard retail Skills

Agent [Skills](https://code.claude.com/docs/en/skills) for the **Jacard** retail MCP servers. Two capabilities, each a hosted MCP server plus a skill that teaches an agent to use it well:

| Skill (repo) | MCP server | What it does |
|---|---|---|
| [jacard-copper-core-skill](https://github.com/Olympus-Skills/jacard-copper-core-skill) | Jacard Copper Core | Retail catalog search (keyword / semantic / hybrid), inventory, product detail, collections, and readonly SQL over `llm_*` views |
| [jacard-deep-copper-skill](https://github.com/Olympus-Skills/jacard-deep-copper-skill) | Jacard Deep Copper | Batch LLM extraction — schema-shaped per-product results and/or aggregate answers over SQL-selected product sets |

The **MCP servers** expose the tools; the **skills** are usage guidance. Install the MCP first, then the matching skill.

---

## 1. Install the MCP servers

Both are public MCP endpoints (Streamable HTTP) fronted by the Heimdall gateway. You need an API key (`hmk_…`) — request one from the Jacard/Heimdall operator. The same key works on both servers.

**Claude Code:**

```bash
claude mcp add --transport http jacard-copper-core-mcp \
  https://heimdall-pt3i.onrender.com/copper/mcp \
  --header "Authorization: Bearer hmk_YOUR_KEY"

claude mcp add --transport http jacard-deep-copper-mcp \
  https://heimdall-pt3i.onrender.com/deep/mcp \
  --header "Authorization: Bearer hmk_YOUR_KEY"
```

**Generic MCP client (JSON config):**

```json
{
  "mcpServers": {
    "jacard-copper-core-mcp": {
      "type": "http",
      "url": "https://heimdall-pt3i.onrender.com/copper/mcp",
      "headers": { "Authorization": "Bearer hmk_YOUR_KEY" }
    },
    "jacard-deep-copper-mcp": {
      "type": "http",
      "url": "https://heimdall-pt3i.onrender.com/deep/mcp",
      "headers": { "Authorization": "Bearer hmk_YOUR_KEY" }
    }
  }
}
```

**Verify:** call the `get_key_info` tool (free — it doesn't consume your budget). It returns your allowed store slugs, limits, and remaining budget. `GET /health` on either endpoint is public and needs no key.

> Tip: register the servers under the names above (`jacard-copper-core-mcp`, `jacard-deep-copper-mcp`) so the tool references in each skill line up.

---

## 2. Install the skills

Install with the [`skills`](https://www.skills.ws) CLI — each skill is its own repo:

```bash
npx skills add https://github.com/Olympus-Skills/jacard-copper-core-skill
npx skills add https://github.com/Olympus-Skills/jacard-deep-copper-skill
```

The CLI detects your coding agent and installs into it (e.g. `.claude/skills/`). The skills are guidance for using the MCP tools well, so connect the matching MCP (step 1) first.

---

## This repository

An aggregator: each skill lives in its own repo and is included here as a git **submodule**. Clone with the skills populated:

```bash
git clone --recursive https://github.com/Olympus-Skills/skills.git
# or, in an existing clone:
git submodule update --init --recursive
```

> Install skills with `npx skills add <skill-repo-url>` (step 2) — **not** by pointing the CLI at this aggregator repo. The `skills` CLI does not fetch submodules, so it would see empty skill folders here.
