Brainstorming a plugin system.

Examples:
- Each of our [agent modules](https://github.com/OpenAgentsInc/openagents/wiki/Agent-Modules) should comprise multiple plugins
  - Actions
    - Given a code snippet, check to see if it is valid code
    - Given a PHPUnit test, check to see if it passes

Tech:
- WASM via [Extism](https://extism.org/)
  - Enables plugins to be written in ~10 languages and consumed in either our Laravel backend or React frontend (or any third-party apps)
- [L402](https://github.com/lightninglabs/L402) for distributed bitcoin payments
  - Good [intro](https://github.com/lightninglabs/L402/blob/master/introduction.md)

Structure:
- The plugin registry will itself be a plugin (See [plugin-registry](https://github.com/OpenAgentsInc/plugin-registry) repo)
  - May fetch available plugins from Nostr
- Initial buildout in [playground](https://github.com/OpenAgentsInc/playground) repo (Tauri app)
  - Now being pulled into Laravel app
- ~~Plugin registry website will be a web app separate subdomain, plugins.openagents.com~~
  - ~~HTMX/Rust app?~~
  - Nah we'll do this in Laravel now we know we can reliably load WASM/Extism plugins there
