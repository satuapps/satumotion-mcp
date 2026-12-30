# SatuMotion Remote MCP Server

[![mcptry](https://mcptry.com/badge/com.satumotion/satumotion-mcp)](https://mcptry.com/servers/com.satumotion/satumotion-mcp)

Order a finished animated film from a description in Claude Code, Claude Desktop, Cursor, Windsurf, Codex, OpenCode or n8n. The agent tells you the price in Credits first, places the order after your yes and brings the MP4: 15 to 60 seconds, landscape (`16:9`) or portrait (`9:16`), 480p to 4K, narrated in English or Indonesian or without a narrator.

- **Hosted Streamable HTTP Endpoint:** `https://satumotion.com/mcp`
- **Discovery Manifest:** `https://satumotion.com/.well-known/mcp.json`
- **Interactive Config Generator:** [satumotion.com/tools/mcp-config-generator](https://satumotion.com/tools/mcp-config-generator)
- **Live Asset Explorer (more than 26,000 assets):** [satumotion.com/atlas](https://satumotion.com/atlas)
- **Directory listings:** [MCP Try](https://mcptry.com/servers/com.satumotion/satumotion-mcp) and [MCP Servers](https://mcpservers.org/servers/satumotion-com-mcp)
- **2026 Video Generation Cost Benchmark:** [satumotion.com/research/video-generation-cost-benchmark-2026](https://satumotion.com/research/video-generation-cost-benchmark-2026)

## Order a film

1. Describe the film. The agent tells you the price before it orders: seconds times the rate of the resolution, 8 Credits per second at 1080p.
2. You say yes. The agent calls `satumotion_create_film` with the agreed number in `approved_credits` and gets a `film_id` at once. A higher price is refused, and the answer names it.
3. The film and its final video are made in one go. `satumotion_get_film` shows the script and a picture of each scene, then the MP4 link. Seven films that we timed in December 2026 took 6 minutes and 21 seconds on average.
4. For a change, use `satumotion_revise_film`. It makes a new film with a price of its own, so the agent asks you again.

Only when a film shows its price once more does it wait for `satumotion_confirm_film`, for example after a failed export.

Try: *Make a 20 second film in 16:9 that explains why the ground smells good after rain. Tell me the price first, and wait for my yes before you order it.*

See finished films with the orders behind them: [prompt examples](https://satumotion.com/guides/ai-animation-prompt-examples).

## Or build your own storyboard

1. Search **more than 26,000 assets** and **1,200 camera presets** for the IDs to use in your shots.
2. Choose from **25 visual styles** with `satumotion_list_styles`. Create a storyboard from a topic, a script, or explicit shots. Review it in [Studio](https://satumotion.com/studio).
3. Call `satumotion_quote_render` to check the cost in Credits. On the free plan, choose one aspect ratio and a duration of up to 30 seconds. A 30-second 1080p export with standard narration costs 240 Credits.
4. After approval, call `satumotion_render_video` with the quoted settings and the agreed price in `approved_credits`. Reuse the same idempotency key on retries. Poll `satumotion_get_render` for the result.

## Quick Setup (Zero Local Binary Needed)

1. Sign up at [satumotion.com](https://satumotion.com/login?mode=register) for **1,000 free Credits**.
2. Open [Dashboard](https://satumotion.com/dashboard) and mint a scoped `stm_live_...` Bearer API key.
3. Add the remote server to your client:

### Claude Code CLI
```bash
claude mcp add --transport http satumotion https://satumotion.com/mcp \
  --header "Authorization: Bearer stm_live_YOUR_API_KEY"
```

### Claude Desktop

Claude Desktop starts local programs from its configuration file, so use the free bridge [mcp-remote](https://github.com/punkpeye/mcp-remote) (needs Node.js):

```json
{
  "mcpServers": {
    "satumotion": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://satumotion.com/mcp", "--header", "Authorization:${AUTH_HEADER}"],
      "env": { "AUTH_HEADER": "Bearer stm_live_YOUR_API_KEY" }
    }
  }
}
```

### Cursor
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

## MCP tools (13)

| Tool | Purpose |
| :--- | :--- |
| `satumotion_create_film` | Order a film from a description, at the price you agreed to |
| `satumotion_get_film` | Follow a film: script, pictures and finished files |
| `satumotion_revise_film` | Order a changed version, at a price of its own |
| `satumotion_confirm_film` | Agree again, only when a film shows its price once more |
| `satumotion_retry_film` | See the price again after a failed export |
| `satumotion_account_status` | Check the account plan, available and reserved Credits, and active renders |
| `satumotion_list_styles` | List visual styles, sets, shot controls, render profiles, and narration options |
| `satumotion_search_assets` | Search more than 26,000 assets by keyword or collection |
| `satumotion_search_cameras` | Search 1,200 camera presets by keyword or motion family |
| `satumotion_create_storyboard` | Generate or assemble a validated multi-shot storyboard project |
| `satumotion_quote_render` | Calculate the export cost without reserving Credits |
| `satumotion_render_video` | Export at the price you agreed to: landscape, portrait, or both |
| `satumotion_get_render` | Check job status and retrieve available MP4, subtitle, and license links |

## Support & Commercial Terms

- Website: [https://satumotion.com](https://satumotion.com)
- Commercial Audio & Visual License: [https://satumotion.com/audio-license](https://satumotion.com/audio-license)
- Terms of Service: [https://satumotion.com/terms](https://satumotion.com/terms)
- Support: `hi@satuapps.com`

SatuMotion SaaS — authored by satuapps (satuapps.com)
