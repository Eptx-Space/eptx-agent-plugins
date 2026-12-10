# Eptx for AI agents

Remove image backgrounds, restore old or blurry photos, transcribe audio and video, remove noise from speech and make voiceovers from Claude Code, Codex, Antigravity, Cursor and any MCP client, processed on Eptx's own
hardware. Files are never used for training and are deleted after 24 hours unless you keep them.

You sign in with your Eptx account in the browser the first time the tools connect: no API key to paste.
Connecting needs a paid plan or a credit pack: https://eptx.space/pricing

## Install

**Claude Code**
```
/plugin marketplace add Eptx-Space/eptx-agent-plugins
/plugin install eptx@eptx
```
Then `/mcp` → eptx → Authenticate. Or without the plugin: `claude mcp add --transport http eptx https://api.eptx.space/mcp`

**Codex**
```
codex mcp add eptx --url https://api.eptx.space/mcp
codex mcp login eptx
```

**Antigravity**: install this repository as a plugin (Customizations → Plugins), or add to `mcp_config.json`:
`{ "mcpServers": { "eptx": { "serverUrl": "https://api.eptx.space/mcp" } } }`

**Cursor**: add this repository as a plugin, or add to `~/.cursor/mcp.json`:
`{ "mcpServers": { "eptx": { "url": "https://api.eptx.space/mcp" } } }`

**Any other MCP client**: `https://api.eptx.space/mcp` (Streamable HTTP, OAuth sign-in).

**Transcripts only?** `https://api.eptx.space/mcp/captions` (Eptx Captions) serves just transcription and the free account tools, with the same sign-in and prices.

## Tools
| Tool | Cost |
|---|---|
| `get_account`: balance, plan, limits, prices | free |
| `estimate_cost`: what a batch will cost | free |
| `create_upload`: upload a local file with curl | free |
| `remove_background`: transparent PNG/WebP/JPG, crop, background colour | 20 credits ($0.02) per image |
| `restore_photo`: fix blurry, grainy, old or damaged photos (up to 1080p) | 60 credits ($0.06) per image |
| `transcribe_audio`: text, SRT, VTT or JSON with timings | 200 credits ($0.20) per hour of audio |
| `remove_noise`: clean speech recordings | 120 credits ($0.12) per minute |
| `text_to_speech` + `list_voices`: voiceovers with named voices | 80 credits ($0.08) per 1,000 characters |
| `list_recent_results` / `get_result`: results from the last 24 hours | free |

Failed calls are refunded automatically. More photo and audio tools appear as they open.
The bundled `remove-backgrounds` skill teaches the agent the efficient flow: cost check first, uploads with curl,
retry-safe calls.

## Try
- "Remove the background of every product photo in ./images and save transparent PNGs next to them"
- "How many Eptx credits do I have, and what would 200 background removals cost?"
- "Transcribe interview.mp4 and save English subtitles as interview.srt"
- "Restore old-family-photo.jpg and save it as restored.png"
- "Cut out the person in hero.jpg, crop to them with a 5% margin, and save it as WebP"

## What's in this repository
| File | For |
|---|---|
| `plugin.json`, `mcp.json` | Agent Plugins standard (Codex, Cursor and other clients that follow it) |
| `.claude-plugin/` + `.mcp.json` | Claude Code plugin and marketplace |
| `.antigravity-plugin/` + `mcp_config.json` | Antigravity |
| `skills/remove-backgrounds/` | the shared skill |

Docs: https://eptx.space/developers#mcp · Support: contact@eptx.space · Privacy: https://eptx.space/privacy · MIT licensed
