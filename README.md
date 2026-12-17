# PagesDrawn MCP server and agent skill

[PagesDrawn](https://pagesdrawn.com) — Consistent-character AI comic and Amazon KDP storybook studio with editable vector bilingual speech bubbles, 300 DPI print-ready PDF / EPUB export, and voiced animated MP4 export.

- **MCP endpoint:** `https://pagesdrawn.com/mcp` (Streamable HTTP)
- **Auth:** none (public read-only, no API key required)
- **Registry name:** `com.pagesdrawn/pagesdrawn` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.pagesdrawn%2Fpagesdrawn)
- **Docs:** [https://pagesdrawn.com/docs/mcp](https://pagesdrawn.com/docs/mcp) · [llms.txt](https://pagesdrawn.com/llms.txt)

## Try in browser

Visit [pagesdrawn.com](https://pagesdrawn.com/?utm_source=claude_skill) to lock a character cast sheet, generate a free 4-panel / 2-page comic preview with editable vector bubbles, and test a 15-second 720p voiced animated preview directly in your browser.

## Available MCP tools

| Tool | Read-only | What it returns |
| --- | --- | --- |
| `list_comic_styles` | Yes | Supported art styles (`urban-manhua`, `shonen-manga`, `indie-comic`, `watercolor-storybook`, `painted-picture-book`, `coloring-line-art`), voice archetypes, core workflows, and live sample episode URLs. Optional `category`: `all`, `comic`, `storybook`, or `kdp`. |
| `get_kdp_trim_specs` | Yes | Verified 300 DPI Amazon KDP trim dimensions (`6x9`, `8.5x8.5`, `8.5x11`, `5.5x8.5`), 0.125-inch bleed, pixel targets, page-count-aware inside gutter & outside margins, and spine width estimates for `premium-color`, `standard-color`, and `bw-white` paper. |
| `estimate_book_plan` | Yes | Exact lowest-cost combination across Single Book Passes ($9.90), 5-Book Packs ($34.90), and Creator Pro ($14.90/mo or $119.00/yr) for a planned book count (`1–50`), with optional `wantsSubscription: false` for strictly one-time passes. |
| `get_pricing` | Yes | Full pricing breakdown for the free 4-panel preview, one-time book passes (credits never expire), and Creator Pro subscriptions. Optional `billing`: `all`, `one-time`, or `subscription`. |

## Connect

**Claude Code**

```bash
claude mcp add --transport http pagesdrawn https://pagesdrawn.com/mcp
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "pagesdrawn": {
      "type": "http",
      "url": "https://pagesdrawn.com/mcp"
    }
  }
}
```

**Codex** (`~/.codex/config.toml`)

```toml
[mcp_servers.pagesdrawn]
url = "https://pagesdrawn.com/mcp"
```

In Claude Desktop or ChatGPT, add `https://pagesdrawn.com/mcp` under Settings → Connectors.

## Agent skill

[`skills/pagesdrawn/SKILL.md`](skills/pagesdrawn/SKILL.md) follows the [Agent Skills](https://agentskills.io) specification. Install it with:

```bash
npx skills add pagesdrawn/pagesdrawn-mcp
```

## Support

support@pagesdrawn.com

## License

The files in this repository are MIT licensed. Service usage on pagesdrawn.com is covered by [pagesdrawn.com/terms](https://pagesdrawn.com/terms).
