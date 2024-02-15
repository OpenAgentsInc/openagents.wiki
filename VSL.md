We are building a visual scripting language for AI agent workflows.

It borrows concepts from flow-based programming and visual scripting projects like Unreal Engine blueprints.

Taxonomy:
- Node - The basic building block; may include API endpoints, WASM plugins, conditional logic, data parsing, and third-party integrations
- Pin - A point of connection on a node for inputs and outputs. They represent the data flow and dependencies between nodes.
  - **Input Pin**: Used to receive data into a node.
  - **Output Pin**: Used to send data out from a node.