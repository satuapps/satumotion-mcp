# SatuMotion Remote MCP Server

[![mcptry](https://mcptry.com/badge/com.satumotion/satumotion-mcp)](https://mcptry.com/servers/com.satumotion/satumotion-mcp)

Create deterministic 2D and 3D animated explainers from Claude Code, Claude Desktop, Cursor, Windsurf, Codex, OpenCode, or n8n. The `full` profile exports **1080p at 60 fps** in landscape (`16:9`) or portrait (`9:16`).

- **Hosted Streamable HTTP Endpoint:** `https://satumotion.com/mcp`
- **Discovery Manifest:** `https://satumotion.com/.well-known/mcp.json`
- **Interactive Config Generator:** [satumotion.com/tools/mcp-config-generator](https://satumotion.com/tools/mcp-config-generator)
- **Live Asset Explorer (26,482+ assets):** [satumotion.com/atlas](https://satumotion.com/atlas)
- **Directory listings:** [MCP Try](https://mcptry.com/servers/com.satumotion/satumotion-mcp) and [MCP Servers](https://mcpservers.org/servers/satumotion-com-mcp)
- **2026 Video Generation Cost Benchmark:** [satumotion.com/research/video-generation-cost-benchmark-2026](https://satumotion.com/research/video-generation-cost-benchmark-2026)

## From storyboard to export

1. Search **26,482+ assets** and **1,200 camera presets** for the IDs to use in your shots.
2. Choose from **25 visual styles** with `satumotion_list_styles`. Create a storyboard from a topic, a script, or explicit shots. Review it in [Studio](https://satumotion.com/studio).
3. Call `satumotion_quote_render` to check the cost in Credits. On the free plan, choose one aspect ratio and a duration of up to 30 seconds. A 30-second `full` export with standard narration costs 300 Credits before discounts.
4. After approval, call `satumotion_render_video` with the quoted settings. Reuse the same idempotency key on retries. Poll `satumotion_get_render` for the result.

## Quick Setup (Zero Local Binary Needed)

1. Sign up at [satumotion.com](https://satumotion.com/login?mode=register) for **1,000 free Credits**.
2. Open [Dashboard](https://satumotion.com/dashboard) and mint a scoped `stm_live_...` Bearer API key.
3. Add the remote server to your client:

### Claude Code CLI
```bash
claude mcp add --transport http satumotion https://satumotion.com/mcp \
  --header "Authorization: Bearer stm_live_YOUR_API_KEY"
```

### Claude Desktop / Cursor
```json
{
  "mcpServers": {
    "satumotion": {
      "type": "http",
      "url": "https://satumotion.com/mcp",
      "headers": {
        "Authorization": "Bearer stm_live_YOUR_API_KEY"
      }
    }
  }
}
```

### OpenCode
```json
{
  "mcp": {
    "satumotion": {
      "type": "remote",
      "url": "https://satumotion.com/mcp",
      "headers": {
        "Authorization": "Bearer stm_live_YOUR_API_KEY"
      }
    }
  }
}
```

## Exposed MCP Tools (8 Production Tools)

| Tool | Purpose |
| :--- | :--- |
| `satumotion_account_status` | Check the account plan, available and reserved Credits, and active renders |
| `satumotion_list_styles` | List visual styles, sets, shot controls, render profiles, and narration options |
| `satumotion_search_assets` | Search 26,482+ assets by keyword or collection |
| `satumotion_search_cameras` | Search 1,200 camera presets by keyword or motion family |
| `satumotion_create_storyboard` | Generate or assemble a validated multi-shot storyboard project |
| `satumotion_quote_render` | Calculate the export cost without reserving Credits |
| `satumotion_render_video` | Reserve Credits and queue a landscape, portrait, or dual-format export |
| `satumotion_get_render` | Check job status and retrieve available MP4, subtitle, and license links |

## Support & Commercial Terms

- Website: [https://satumotion.com](https://satumotion.com)
- Commercial Audio & Visual License: [https://satumotion.com/audio-license](https://satumotion.com/audio-license)
- Terms of Service: [https://satumotion.com/terms](https://satumotion.com/terms)
- Support: `hi@satuapps.com`

SatuMotion SaaS — authored by satuapps (satuapps.com)
