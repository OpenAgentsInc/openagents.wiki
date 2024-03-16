## Background

* [SWE-bench](https://www.swebench.com) is a benchmark suite for real-world software engineering.
  * "Can Language Models Resolve Real-World GitHub Issues?"
* [Cognition Labs / Devin](https://www.cognition-labs.com/introducing-devin) just claimed a 13.86% success rate.
  * It's not "official" til it's on the swebench.com leaderboard but we'll assume this is SOTA and the number to beat
  * Blog: [Devin SWE-bench summary](https://www.cognition-labs.com/post/swe-bench-technical-report)
  * GitHub: [Devin SWE-bench results & evaluation harness](https://github.com/CognitionAI/devin-swebench-results)

## Objective

This is what we want to beat:

![](https://assets-global.website-files.com/65f30674a34857d100420d82/65f32b86aa65c0d20b45ac11_Screenshot%202024-03-14%20at%201.52.58%20PM.png)

## Strategy

- Analyze Devin's results repo
  - What are the patterns of success/failure?
  - What can we learn of their approach?
    - Agentic loop with GPT-4, RAG, and ___?
  - What architecture/algorithms are needed for success - and how best to build them?

## Implementation

- [ ] Extend OpenAgents.com frontpage chat to allow chatting with the devin-swebench-results repo
  - [ ] Add semantic route / flag 
  - [ ] Build knowledge base of repo 
  - [ ] Iterate until deriving useful insights re algorithm worth implementing
- [ ] Extend OA chat with initial algorithm 
- [ ] Iterate until solving an issue Devin didn't, etc.