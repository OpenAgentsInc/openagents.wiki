An agent must build a working knowledge of a given codebase.

The knowledge will change over time.

The onetime bulk collection of knowledge about a codebase we will call an Audit.

Before an agent takes any action in a codebase it must perform an Audit.

Audits will adapt the concept of reflections from the Generative Agents paper, to derive higher level insights from observations.

For example, an agent may observe:
- A file/folder hierarchy including potentially all file contents
- A history of GitHub commits
- A list of outstanding or solved GitHub issues & pull requests
- (Eventually) out-of-repo knowledge like external documentation

Any and all such knowledge may be relevant to a given action taken by an agent, but most of which would not fit in the context window of a given LLM call.

To retrieve relevant material to feed into an LLM call's context, we will vector-embed all of the above, as well as the reflections upon those observations.

Reflections may include statements describing a code author's _**inferred intent**_. 

It may for example become clear strictly from GitHub commit messages (for example "try to fix this fucking thing" and "try it another way"), paired with the diffs for those commits, what a user is struggling with and what would be a much appreciated fix.

Zooming out: the cadence of features a user adds to codebase, paired with knowledge derived from perhaps a README about the overall intent of the project, may enable an agent to suggest highly specific & desired advancements in a codebase.

First we need to generate those higher level observations.

Let's revisit the Generative Agents paper: