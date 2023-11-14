**Why**
- We need an agent to act on knowledge it wasn't trained on.

**What**
- Retrieval-Augmented Generation is a technique where an AI first finds relevant information from a large database, then uses this information to generate an informed response.

**How**
- Data must be stored in a database such that the agent can find information relevant to a query
  - Each `File` will have one (or more?) `Embedding`
  - Should `File` have `Chunk` that has `Embedding`?