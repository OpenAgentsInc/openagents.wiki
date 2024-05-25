Here we begin auditing our main codebase.

## Known issues
- Our Livewire [Chat.php component](https://github.com/OpenAgentsInc/openagents/blob/main/app/Livewire/Chat.php) has way too much logic in it. It is difficult to reason about and has little test coverage.
- We load the Agent Store summary in the empty Chat screen, including multiple heavy database calls that should be cached or lazy loaded.
- We have complex & inconsistent handling of selectedModel/selectedAgent across Chat.php, ModelDropdown.php, ModelSelector.php, SelectedModelOrAgentTrait.php. Multiple components and classes across the app need to access the currently selected model or agent and it is difficult to identify the source of truth.
- Inconsistent logging: We use a mix of the Log facade, a LocalLogger that writes simple logs to database, and OpenObserve which is also used by our protocol nodes. All are instantiated separately each invocation and should be consolidated (IoC?)

## RAG Handshake
- 