# Changelog

## 0.5.1 — 2026-12-27

- **Works with titles and images set in OpenDeck 2.14.2 or later.** OpenDeck now keeps what you set in
  its own editor apart from what plugins set, and shows yours first. The server only knew the plugins'
  part, so on those keys a new title or image didn't show, previews and descriptions were out of date,
  and moving a key or copying a profile lost the image. Replacing a title or image that was set in
  the editor needs a restart, so it's staged instead of applied live. Older versions of OpenDeck still work.
- Security updates: Pillow 13.0.0, certifi and opentelemetry-api. Also the MCP SDK 2.4.1, httpx 0.29.0 and
  websockets 17.4.

Upgrading: re-register with `uvx opendeck-mcp@0.5.1`; reinstall the plugin from its new zip.

## 0.5.0 — 2026-11-06

- **New plugin IDs: `io.github.kastro5.opendeck-mcp` and `io.github.kastro5.opendeck-mcp-bridge`.**
  The `dev.kastro5` ones implied a domain this project doesn't own; `io.github.kastro5` is tied to
  the GitHub account, like the MCP Registry name. Installs under the old IDs keep working: their
  device records are still read, the plugin carries its address and port over, the next apply
  replaces an old bridge, and an old plugin copy can be removed from the agent like any other.
  Remove the old OpenDeck MCP plugin in OpenDeck's Plugins tab when installing the new one; while
  both are there, the new one says the port is taken by the old one.

Upgrading: re-register with `uvx opendeck-mcp@0.5.0`; install the plugin from its new zip.

## 0.4.1 — 2026-10-19

- **Error messages reach the agent.** The MCP SDK replaced any error that wasn't its own `ToolError`
  with a bare "Error executing tool X", so the agent never saw messages such as "unknown device",
  "OpenDeck's config folder wasn't found (override with OPENDECK_CONFIG_DIR)" or an apply conflict.
  They now come through, with secrets redacted.
- A `Dockerfile` for MCP directories (Glama) that check the server starts and lists its tools.

Upgrading: re-register with `uvx opendeck-mcp@0.4.1`; reinstall the plugin from its new zip.

## 0.4.0 — 2026-10-15

- **OpenDeck plugin.** The server also ships as an OpenDeck plugin
  (`dev.kastro5.opendeck-mcp.sdPlugin`, Windows and Linux) that needs no uv or terminal. OpenDeck
  starts it, and it serves MCP over HTTP on 127.0.0.1:8765. The gear in OpenDeck's Plugins tab opens
  a page with the `claude mcp add` command, the address to listen on, and a token reset. Applying
  and restoring go through a detached helper, because restarting OpenDeck restarts the plugin; the
  next tool call reports the result. It records device geometry itself, so the bridge plugin isn't
  installed alongside it.
- Stopping OpenDeck no longer mistakes system processes that report a bare name (Windows'
  "Registry") for plugins when run from a plugin's folder.

Upgrading: re-register with `uvx opendeck-mcp@0.4.0` (see the README). The plugin is a separate,
optional install.

## 0.3.1 — 2026-10-15

- Published on PyPI (`uvx opendeck-mcp`) and listed in the MCP Registry as
  `io.github.kastro5/opendeck-mcp`; releases are published by GitHub Actions on version tags.

Upgrading: re-register with `uvx opendeck-mcp@0.3.1` (see the README).

## 0.3.0 — 2026-10-15

- **Icons.** `make_icon` makes a key image from text, an emoji (Twemoji), a brand logo (Simple
  Icons, in the brand's colour) or a symbol (Material Design Icons), and saves it as a PNG to pass
  as `image`. `find_icons` searches the icon sets by name, alias and tag.
- **Folders.** `make_folder` creates a sub-profile, a key that opens it and a Back key inside, with
  titles placed under the icons.
- `get_app_rules` lists the exact names of the apps you have open, as OpenDeck matches them (the
  executable's description on Windows), so app rules no longer need a trip through OpenDeck's UI.
- Staged moves to another profile no longer show a stray space in their description.

Upgrading: re-register with `@v0.3.0` (see the README).

## 0.2.0 — 2026-10-15

- **Instant edits.** `update_key` now changes a key's title, image and settings in the running
  OpenDeck without restarting it, when the key is on the profile a connected device is showing.
  Settings reach the plugin the same way OpenDeck's own settings panel sends them. Everything else
  is still staged, and the result says which happened. A new `mode` parameter (`auto`, `live`,
  `staged`) overrides the choice.
- New `undo_live` tool: puts back the titles, images and settings changed by instant edits. Images
  are saved as bytes before each edit, so a custom key image can always be restored.
- **Home Assistant awareness.** `ha_search` finds entities by name, domain or area,
  `ha_describe_entity` shows an entity's state and services and prints ready-made settings for a
  Home Assistant key, and `ha_call_service` calls a service on request (after a confirmation step).
  The server uses the login already saved in the Home Assistant plugin, and the token never appears
  in any output.
- `describe_action` now explains the Home Assistant plugin's key settings.
- **Pictures of the deck.** `render_profile` draws a profile the way OpenDeck draws it (icons,
  titles with their font, colour, stroke and alignment, background colours, the wide key, dials and
  touchpoints), with staged keys outlined, or before and after side by side. OpenDeck's title fonts
  are downloaded once from Google Fonts; offline, a system font with the same metrics is used.
- **HTTP transport.** `opendeck-mcp serve --host <ip>` serves over streamable HTTP for clients on
  other machines, with a bearer token on every request and Host-header checks, and it refuses to
  listen on every interface unless told to. `install-autostart` starts it hidden at each Windows
  logon (from the Startup folder; no admin rights), `token` prints the client's `claude mcp add`
  command, and `uninstall-autostart` removes it. Running `opendeck-mcp` with no arguments still
  serves stdio.
- README: upgrading, other MCP clients, network use and stored files, troubleshooting.
- New dependencies: `websockets`, `resvg-py` (SVG icons in previews).

Upgrading: re-register with `@v0.2.0` (see the README). The bridge plugin updates itself on the next
apply.

## 0.1.0 — 2026-10-14

First release.

- Read devices, profiles, keys, plugins, plugin settings (redacted), logs and app rules.
- Stage key edits (set, update, clear, move/swap/copy), Multi/Toggle Action children and delays,
  profile create/duplicate/rename/delete/select, app switching rules and plugin settings.
- Preview staged changes as a per-key diff with warnings; apply them with OpenDeck stopped, a backup,
  verification and an automatic rollback; undo with `restore_backup`.
- Search the OpenAction catalogue and the Elgato archive; install, update and remove plugins after
  inspecting them.
- Companion *OpenDeck MCP Bridge* plugin that records device geometry.
- Tested on Windows 11 with OpenDeck 2.14.1.
