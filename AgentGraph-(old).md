AgentGraph is our node graph GUI library for visualizing and editing AI agent workflows, inspired by [litegraph.js](https://github.com/jagenjo/litegraph.js) and [leva](https://github.com/pmndrs/leva).

We're developing AgentGraph in this repo and will extract it to a standalone npm package once it's usable by other projects.

![etc](https://github.com/OpenAgentsInc/openagents/assets/14167547/dbb9ac4a-e313-4e48-bf19-dd345f5ca785)

## Tech
- HTML Canvas
- React
- TypeScript
- Zustand
- use-gesture
- react-spring
- Radix & styled-components

## Misc architecture
- `<Canvas />` component fills available space with auto-resizing web canvas
- `<Node />` 
  - each field is a `path` that may be visible or hidden
  - from paths a `Tree` is built
  - TreeWrapper loops through tree, rendering relevant Control or a Folder
  - Control decides which component to render based on the path
- `<Component />` can be one of
  - Boolean, Button, String, Select


## Todos
- [x] Draggable Nodes on Canvas
- [x] Fields as text inputs
- [ ] Concierge agent chat uses Nodes
- [ ] Fields editable
- [ ] Nodes collapsible
- [ ] Arrows connecting nodes with entry `next_node`
- [ ] Nodes can be reordered
- [ ] Nodes can be added/removed