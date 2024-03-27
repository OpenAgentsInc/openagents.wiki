* draft

## Roadmap

- [x] PoC implementation of node-to-node protocol based on on [NIP-90](https://github.com/nostr-protocol/nips/blob/master/90.md)  :  https://github.com/OpenAgentsInc/nostr-poc
- [ ] `openagents/runtime` image
    - A docker image exposing the basic tools needed for an OpenAgents node (eg. nostr connector)
- [ ] `openagents/extism-runtime` image
    - A docker image based on `openagents/runtime` that runs jobs defined as a main extism plugin and a list of dependencies
- [ ] Finalize first version of OpenAgents node-to-node protocol
- [ ] Define a way for a node to be registered at OpenAgents and act as an entry node for a certain task
    - Semantic Route?
    - LLM tool?
    - ???
- [ ] Restore current OpenAgents behavior on top of the new protocol
- [ ] Implement Event Auditors
    - Initially only OpenAgents will be a trusted auditor, but more can be added in the future
    - Auditors can be asked to verify and co-sign an event by the nodes
    - Auditors can check things like 
        - The user exists and has a paid subscription
        - The user has enough funds to pay for the job
        - The job is not a spam
        - The job is only using allowed resources (eg. whitelisted images)
        - The job is not malicious
    - The auditors will publish an event with the result of the audit
    - Nodes are free to ignore the audit results or decide which auditor to interrogate and trust
- [ ] Implement monetization on top of the new protocol
    - Might be part of the audit process or something separate
    - Might be built around NIP-90 payment-required	feedback
- [ ] `openagents/node-manager` image
    - Implement the node manager (see [Nodes vs Node Managers](#nodes-vs-node-managers))
- [ ] Runtime images for common languages  
    - Should run only on isolated environment (such as Node Manager based environments)
    - Can be used to run custom code that is not compile to extism runtime
    - Can be used for code-gen         
- [ ] Finalize and propose a job request type for the OpenAgents protocol in the NIPs repo
- [ ] Encryption
    - Some Jobs might have sensitive inputs and outputs. There should be a way to specify optional encryption to make the data readable only to certain trusted nodes and not to everyone connected to the nostr relays.
    - NIP-90 supports encryption
    - Ideally it should encrypt the job for a group of several nodes (eg. all nodes owned by a trusted party) to keep the protocol flexible

## Overview
![image](https://github.com/OpenAgentsInc/openagents/assets/4943530/4cc36c7b-b86f-4feb-8678-85a434e6d37b)

- All communication between nodes happens through nostr
- Nodes and developers are identified by their nostr pub key
   - Nodes owned by the same entity can share the keys (?)
- Whitelists (as part of the Auditor implementation?) are used to control permissions. Eg. a node pub key could be whitelisted to execute and submit jobs, a developer pub key could be whitelisted to register an action. The way these whitelists are built is beyond the design and up to discussion. Initially they might be comprised of pub keys controlled by OpenAgents apis and eventually they could be extended to selected partners.
- Every node should run on its own docker container that provides all the capabilities needed, including nostr access
- Nodes can delegate tasks to other nodes, extending the chain of execution. Nodes will actively listen for a 'Job Feedback' signal from the subsequent node. Subsequently, upon receiving this feedback, nodes are required to propagate the response retroactively by triggering a 'Job Feedback' event of their own and optionally a replacement 'Job Result' event. This process will continue until the original requester is reached. See [ Execution flow](#execution-flow) for more details.



## Nodes vs Node Managers
![image](https://github.com/OpenAgentsInc/openagents/assets/4943530/73237ce9-ebb7-42cc-8184-379611adb961)

A node is a software that listens on nostr for specific job requests that it can handle and execute them. All jobs executed by a node must be isolated by the runtime environment.
 
A node manager is a special type of node that listen for multiple job requests and spawn the required nodes to handle them. Every job is executed in an isolated container that lives only for the duration of the job. The node manager is responsible for managing the nodes and the resources they use. The node manager must ensure a proper isolation for the containers, since they can run untrusted code (see. gVisor for a possible solution).


## Implicit Agents
![image](https://github.com/OpenAgentsInc/openagents/assets/4943530/fa346ca3-8ac5-47e0-a565-5681c3eab03b)
The agents in this design are an abstract concept, they are not defined in code but rather they are the result of the path the request will take. 
The agent developer can create and register a trigger event template at OpenAgents that will trigger a job request of a predefined kind with a predefined set of arguments, some of which might be dynamically inferred from the user input.
The node that will handle the aforementioned job request will be the first node of the chain, from there the node will be able to extend the chain by publishing additional job requests as children of the original job request or return a result to the previous node of the chain (the user if it's the first node) using a combination of nip-90 Job Result and Job Feedback events.


## Example Interaction Flow
![image](https://github.com/OpenAgentsInc/openagents/assets/4943530/42c22f9a-e504-46ab-afb6-41963e670ea1)

### As an extism agent developer
1. Decide which task you want to tackle
2. Create an extism plugin that handles the execution flow for the `openagents/extism-runtime` image  
    - The main extism plugin can
        - perform some work on the input
        - delegate sub-tasks to other nodes
        - use one or more plugins specified as dependencies
        - return the result
3. Create a trigger event template for an `openagents/extism-runtime` job using the execution flow plugin and dependencies
4. Register an action at OpenAgents that will trigger the event

### As an agent no-code designer
1. You decide which task you want to tackle
2. You lookup the list of public nodes
3. You craft an trigger event template that will send a job for the node you need 
4. You register an action at OpenAgents that will trigger the event

### Other interactions
TBD but should be similar to `extism agent developer` with  the additional requirement of registering the image at the Auditor if a custom image is needed.


## Execution flow
See [NIP90-5003-draft.md](https://github.com/OpenAgentsInc/nostr-poc/blob/master/NIP90-5003-draft.md)