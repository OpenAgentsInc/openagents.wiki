We are building a visual scripting language for AI agent workflows.

It borrows concepts from flow-based programming and visual scripting projects like Unreal Engine blueprints.

### Taxonomy:
- **Node** - The fundamental building block within the language. Represents a wide array of functionalities, including but not limited to:
  - **API Endpoints**: For interacting with web services.
  - **WASM Plugins**: For executing WebAssembly modules.
  - **Control Flow**: For directing the execution path through conditional statements, loops, and decision-making constructs.
  - **Data Parsing**: For transforming and managing data.
  - **Third-party Integrations**: For leveraging external services and systems.
  Each node interacts with others via defined interfaces called Pins, facilitating a modular and flexible design approach.
- **Pin** - Interface points on a node, enabling data transmission and execution command flow across nodes. Defines relationships and pathways for information and control signal movement within a workflow.
  - **Input Pin**: Allows data to be received into a node, serving as the entry point for data or control signals.
  - **Output Pin**: Enables a node to send data out, propagating results, signals, or control flow to subsequent nodes.