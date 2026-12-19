# Listing kit

Ready-to-paste copy and assets for each venue. Nothing here has been submitted yet; each venue needs the maintainer's account.

Status (re-checked 2026-12-19 at `b633d2d`): the repo is public. `@three-ws/3d-toolkit@0.1.0` is on npm (`latest`), and its `package.json` carries `mcpName`. The plugin listings start the MCP server with `npx -y @three-ws/3d-toolkit@0.1.0`. From an empty npm cache that gave: initialize in 10 s, 10 tools, `install-browser` (297 MB), then `inspect_model` and a six-view `render_model` of `Fox.glb`. `https://3d-toolkit.three.ws/mcp` is live: initialize in 0.28 s, 8 tools, landing page, and `/health` reports 0.1.0. Every venue below is ready to submit.

The repo's `main` is ahead of npm 0.1.0. Commit `efe7df1` added a `missing_decoder` finding to `screenshot_scene`, and the `web-3d-debugging` skill and the README now mention it. The plugin still runs the published 0.1.0, which does not have that finding (that check reports `empty_scene` instead). It goes away once 0.1.1 is published and `.mcp.json`, the manifests and `server.json` are re-pinned.

| Venue | File | Submit at | Ready |
|---|---|---|---|
| grok-build.directory (plugin) | `grok-build-directory.md` | https://grok-build.directory/plugins/new | Ready. The site has no form for a bare MCP server URL (`/mcp/new` redirects to `/plugins/new`); the hosted server goes on grok-bot.directory instead |
| Cursor Marketplace | `cursor-marketplace.md` | https://cursor.com/marketplace/publish | Ready |
| xAI official Grok Build catalog (`xai-org/plugin-marketplace`) | `xai-plugin-marketplace/` | fork + PR (see `xai-plugin-marketplace/HOW-TO.md`) | Ready (patch pinned to `b633d2d` against catalog `8685721`; re-run `make-patch.sh` if the catalog or this repo moves before you open the PR) |
| Official MCP Registry (`io.github.nirholas/three-ws-3d-toolkit`) | `mcp-registry.md` | `mcp-publisher publish` from the repo root | Ready (`mcp-publisher validate` passes; the published package carries `mcpName`; needs `mcp-publisher login github` as `nirholas`) |
| grok-bot.directory | `grok-bot-directory.md` | https://grok-bot.directory/submit?kind=app | Automatic after the grok-build.directory plugin listing. Optional hosted server listing: after that one |

Assets in `assets/` (see `assets/ABOUT.md`): `logo.png` (512×512, dark plate), `logo.svg`, four 1600×1000 screenshots (`01-see-any-model.png`, `02-why-blank-probe.png`, `03-optimize-proof.png`, `04-embed-code.png`) and `demo.mp4` (53.4 s, a real Grok Build session: the agent finds and fixes a black canvas, then optimizes the GLB with visual proof). Copy rules followed everywhere: no "first", "only" or "zero" claims (other 3D tools for agents exist); no implied relationship with xAI, Cursor, X, Google or Khronos; no crypto, tokens or payments; no em or en dash characters.

**One listing per repo.** grok-build.directory and grok-bot.directory share one database, keyed by GitHub repo. Submit the repo once on grok-build.directory; it appears on grok-bot.directory automatically when it is "addable" (it is: 4 skills with bodies and one portable `npx` MCP server). Listing the hosted URL as a second entry is likely to be flagged as a duplicate by the directory's scan; see `grok-bot-directory.md`.
