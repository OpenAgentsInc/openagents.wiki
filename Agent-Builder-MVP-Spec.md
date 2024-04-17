# Current release

Our 2024-04-08 chat UI release focuses on three data models - User, Thread, Message - with the user able to select a different `model` per message.

# Upcoming releases

We have two upcoming releases:
* End of April - Agent Builder Phase 1
* End of Q2 - Agent Builder Phase 2

## Agent Builder Phase 1

Here we add support for Agent and File, enabling our own version of the "GPT Builder" / "GPT Store" functionality

Agents can be created with:
- name
- description
- instructions 
- welcome_message

Agent `HasMany` Files

Files are converted to vector embeddings and added to the agent's knowledge base enabling RAG

Stretch goal: User can also add Links to an Agent's knowledge base. Links are converted to Markdown and vectorized similar to files

Agents will be listed for discovery on the OpenAgents Store along with usage stats to determine revenue share

Stretch goal #2: In addition to be being available in our UI, Agents can be interacted with via API

### Pages needed

- Create Agent

![vid45](https://github.com/OpenAgentsInc/openagents/assets/93095163/248dcf2b-0baa-41a4-96f0-3c10242e89c7)

An intermediate implementation that is easy to implement and incremental compared to phase 2, would be to interpret the individual Agents that can be created from the UI of phase 1 as "steps", modifying the creation page as follows.

This would allow individual agents, trained by separate knowledge sources, to operate in sequence and return an output optimized from the point of view of input entropy.

### Pages needed for an eventual phase 1.5

- Create Agent

![Screenshot 2024-04-17 alle 20 10 56](https://github.com/OpenAgentsInc/openagents/assets/93095163/6d3cf49d-a19c-409f-b809-f1291240171c)

## Agent Builder Phase 2

Here we add support for Run, Node, Flow, Plugin via a drag-and-drop editor.

### What we propose to build

An agent works like an algorithm divided into steps.

The steps are user programmable.

The agent starts from the first step and moves to the next one as soon as the previous step is completed.

Each step sends an event to Nostr.

Each event can call a node (extism plugin). The steps can also be prompts for the AI ​​model. AI models can run on extism plugins or can be standalone nodes.

The nodes run on Nostr and are always listening for a request (job).

The agent workflow is complete once all steps have been completed and final output is returned.

### Pages needed

![AO Plugin Workflow (2)](https://github.com/OpenAgentsInc/openagents/assets/93095163/4c6db7d9-378b-4694-b0e6-02c042d91b40)

### How we use Nostr

A step (node) sends a job request. The job request returns an ID, which is intercepted by the next step which, before triggering, will wait in the order:

1. Feedback (status).

1. A result, which will be the input of the next step.

Users authenticate themselves with the service provider. The service provider reports events for all nodes and users connected to it and takes care of the communication between nodes.

We will need a marketplace for service providers and also a way to announce service providers, with their privacy policies etc...

# Roadmap (Team review needed)

1) Develop the UI.

2) Develop CRUDs for plugin registry (XTP)

3) Integration of UI with XTP

4) Integration with nostr system by Riccardo

5) Implementing Agent workflow (connecting the steps via ID through nostr events etc...)

6) Implementing Agents-in-Agents (Agent as a step/node)
