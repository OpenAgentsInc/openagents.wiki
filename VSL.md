We are building a visual scripting language for AI agent workflows, leveraging concepts from flow-based programming and Unreal Engine blueprints.

### Taxonomy:
- **Graph** - Represents a workflow's logic and data flow using interconnected nodes and pins.
- **Node** - The core unit, capable of:
  - **API Endpoints**: Web service interactions.
  - **WASM Plugins**: WebAssembly module execution.
  - **Control Flow**: Execution path direction via conditional statements and loops.
  - **Data Parsing**: Data transformation and management.
  - **Third-party Integrations**: External services and systems usage.
- **Pin** - Connection interfaces on nodes for data and command flow. Types include:
  - **Input Pin**: Receives data or control signals.
  - **Output Pin**: Sends out data, results, or control signals.
- **Edge** - Connects pins across nodes to define data flow and control paths.
- **Variable** - Stores and manages data within the workflow. Types include:
  - **Global Variable**: Accessible throughout the workflow.
  - **Local Variable**: Scoped to specific nodes or areas.
- **Event** - Triggers actions in the workflow. Types include:
  - **User Input Event**: Initiated by user actions.
  - **System Event**: Initiated by system conditions.
- **Function** - Encapsulates reusable logic sequences, facilitating task execution.
- **Comment/Annotation** - Documents graph components for clarity and maintenance.

This taxonomy fosters a modular, flexible design, enabling complex AI agent workflow creation and management.
