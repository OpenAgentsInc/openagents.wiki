We are building a visual scripting language for AI agent workflows.

It borrows concepts from flow-based programming and visual scripting projects like Unreal Engine blueprints.

### Taxonomy:
- **Edge** - The connection between pins across different nodes, representing the actual data flow or control signal transmission path.
- **Graph** - A diagram of nodes and pins representing a workflow's execution logic and data flow.
- **Node** - The fundamental building block. Can include:
  - **API Endpoints**: For interacting with web services.
  - **WASM Plugins**: For executing WebAssembly modules.
  - **Control Flow**: For directing the execution path through conditional statements, loops, and decision-making constructs.
  - **Data Parsing**: For transforming and managing data.
  - **Third-party Integrations**: For leveraging external services and systems.
  Each node interacts with others via defined interfaces called Pins, facilitating a modular and flexible design approach.
- **Pin** - Interface point on a node, enabling data transmission and execution command flow across nodes. Defines relationships and pathways for information and control signal movement within a workflow.
  - **Input Pin**: Allows data to be received into a node, serving as the entry point for data or control signals.
  - **Output Pin**: Enables a node to send data out, propagating results, signals, or control flow to subsequent nodes.