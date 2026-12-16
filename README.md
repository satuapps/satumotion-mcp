# SatuMotion Remote MCP Server

Generate crisp, deterministic **1080p 60fps** animated explainer videos (`16:9` YouTube and `9:16` Shorts, Reels, TikTok) directly from **Claude Code**, **Claude Desktop**, **Cursor**, **Windsurf**, **Codex**, **OpenCode**, or **n8n**.

- **Hosted Streamable HTTP Endpoint:** `https://satumotion.com/mcp`
- **Discovery Manifest:** `https://satumotion.com/.well-known/mcp.json`
- **Interactive Config Generator:** [satumotion.com/tools/mcp-config-generator](https://satumotion.com/tools/mcp-config-generator)
- **Live Asset Explorer (12,550+ subjects):** [satumotion.com/atlas](https://satumotion.com/atlas)
- **2026 Video Generation Cost Benchmark:** [satumotion.com/research/video-generation-cost-benchmark-2026](https://satumotion.com/research/video-generation-cost-benchmark-2026)

## Why SatuMotion MCP Instead of GPU Diffusion APIs?

- **Zero generative flicker:** Every subject, label, number, and diagram is rendered deterministically in Rust, Cairo, and FFmpeg.
- **10x to 30x lower cost per minute:** Eliminate 3x to 5x GPU prompt re-roll waste with exact pre-render credit quoting (`satumotion_quote_render`) and automatic refund on failed jobs.
- **7 unified visual styles:** `studio.lumen` (Lumen 2.5D), `studio.flat` (Flat 2D), `studio.whiteboard` (Whiteboard Ink), `studio.blueprint` (Dark Blueprint), `studio.clay3d` (Clay 3D), `studio.isometric3d` (Isometric 3D), and `studio.pbr3d` (Cinematic PBR 3D).
- **12,550+ animated subjects & 1,200 camera presets** searchable directly by your AI agent.
- **Human-in-the-loop editing:** Every storyboard created via MCP can be fine-tuned shot by shot inside the browser 5-track studio at [satumotion.com/studio](https://satumotion.com/studio).

## Quick Setup (Zero Local Binary Needed)

1. Sign up free at [satumotion.com](https://satumotion.com/login?mode=register) (includes 60 seconds of free test render credits).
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
| `satumotion_account_status` | Check account plan tier, remaining render seconds, and quota limits |
| `satumotion_list_styles` | List all supported 2D, 2.5D, and 3D styles and cleared music moods |
| `satumotion_search_assets` | Full-text search across 12,550+ deterministic animated identities |
| `satumotion_search_cameras` | Search 1,200 cinematic camera presets across 12 motion families |
| `satumotion_create_storyboard` | Generate or assemble a validated multi-shot storyboard project |
| `satumotion_quote_render` | Calculate exact render credit cost before spending credits |
| `satumotion_render_video` | Queue a 1080p 60fps `16:9` and/or `9:16` MP4 + SRT render job |
| `satumotion_get_render` | Poll job status, download MP4/SRT URLs, and fetch the `STM-LIC` license certificate |

## Support & Commercial Terms

- Website: [https://satumotion.com](https://satumotion.com)
- Commercial Audio & Visual License: [https://satumotion.com/audio-license](https://satumotion.com/audio-license)
- Terms of Service: [https://satumotion.com/terms](https://satumotion.com/terms)
- Parent Brand: [satuapps](https://satuapps.com) · Support: `hi@satuapps.com`
