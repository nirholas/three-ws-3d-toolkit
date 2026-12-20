# Changelog

## Unreleased (0.1.1)

From a live Grok Build run against the 0.1.0 release:

- `screenshot_scene`: new `missing_decoder` finding. A meshopt-, Draco- or KTX2-compressed model loaded without its decoder (common right after `optimize_model`) used to show up only as `empty_scene`, with the cause in the console log. The finding now ranks first, names the extension and gives the exact line to add.
- `screenshot_scene`: renders into render targets (PMREMGenerator, shadow and reflection passes, post-processing passes) are no longer counted as frames or reported as the page camera. A page that crashed after building its environment map was reported with PMREM's internal `fov -90` cube camera. `no_render_calls` now says when the renderer drew only off-screen.
- `optimize_model`: when the output needs a decoder, the result names the three.js line for it, and says that `<model-viewer>` needs `meshoptDecoderLocation` for meshopt files.
- README: Grok Build gives an MCP server 30 s to start. On an empty npm cache the first `npx` start can take longer, so run `install-browser` first (it fills the cache), or set `GROK_MCP_STARTUP_TIMEOUT_SECS=120`.

## 0.1.0 (2026-12-19)

First release: ten MCP tools (`inspect_model`, `render_model`, `validate_model`, `check_budget`, `optimize_model`, `convert_model`, `compare_models`, `audit_models`, `generate_embed`, `screenshot_scene`), four skills and five slash commands, as a plugin for Grok Build, Claude Code and Cursor, and as a hosted server at `https://3d-toolkit.three.ws/mcp`.
