# Retired

Retired on 2026-12-03. The Rental Ninja Hub MCP server now serves the `rental-ninja-crm` plugin's skills itself.

- Connect Claude: Hub → Settings → AI assistants (https://rental-ninja.com/hub/settings/mcp).
- Hosts that don't load MCP skills, such as the Claude Desktop Code tab, read them with the Hub's `get_hub_skill` tool.
- Skills and the video kit live in `rental-ninja/ninja`: `Modules/Hub/resources/skills` and `Modules/Hub/resources/video-kit`.

To remove the plugin from Claude: **Plugins** → **Show all** → **Other plugins** → **rental-ninja-crm** → **⋯** → **Remove**. It removes the plugin's Hub and Kaneo connectors too: add them back from the AI assistants page.
