AgentGraph is our node graph GUI library for visualizing and editing AI agent workflows, inspired by [litegraph.js](https://github.com/jagenjo/litegraph.js) and [leva](https://github.com/pmndrs/leva).

We're developing AgentGraph in this repo and will extract it to a standalone npm package once it's usable by other projects.

## Tech
- HTML Canvas
- TypeScript
- Zustand
- react-spring
- Radix/shad UI

## Misc architecture
- `<Canvas />` component fills available space with auto-resizing web canvas
- `<Node />` 