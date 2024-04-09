# What we propose to build

An agent works like an algorithm divided into steps.

The steps are user programmable.

The agent starts from the first step and moves to the next one as soon as the previous step is completed.

Each step sends an event to Nostr.

Each event can call a node (extism plugin). The steps can also be prompts for the AI ​​model. AI models can run on extism plugins or can be standalone nodes.

The nodes run on Nostr and are always listening for a request (job).

The agent workflow is complete once all steps have been completed and final output is returned.

# Roadmap (Team review needed)

1) Develop the UI.

2) Develop CRUDs for plugin registry (XTP)

3) Integration of UI with XTP

4) Integration with nostr system by Riccardo

5) Implementing Agent workflow (connecting the steps via ID through nostr events etc...)

6) Implementing Agents-in-Agents (Agent as a step/node)


# How we use Nostr

A step (node) sends a job request. The job request returns an ID, which is intercepted by the next step which, before triggering, will wait in the order:

1. Feedback (status).

1. A result, which will be the input of the next step.

Users authenticate themselves with the service provider. The service provider reports events for all nodes and users connected to it and takes care of the communication between nodes.

We will need a marketplace for service providers and also a way to announce service providers, with their privacy policies etc...

