Brainstorming a plugin system.

Examples:
- Each of our [agent modules](https://github.com/OpenAgentsInc/openagents/wiki/Agent-Modules) should comprise multiple plugins
  - Actions
    - Given a code snippet, check to see if it is valid code
    - Given a PHPUnit test, check to see if it passes

Tech:
- WASM via [Extism](https://extism.org/)
  - Enables plugins to be written in ~10 languages and consumed in either our Laravel backend or React frontend
- [L402](https://github.com/lightninglabs/L402) for distributed bitcoin payments
  - Good [intro](https://github.com/lightninglabs/L402/blob/master/introduction.md)