Here we begin auditing our main codebase.

## Known issues
- Our Livewire [Chat component](https://github.com/OpenAgentsInc/openagents/blob/main/app/Livewire/Chat.php) has way too much logic in it. It is difficult to reason about and has little test coverage.
- Inconsistent logging: We use a mix of the Log facade, a LocalLogger that writes simple logs to database, and OpenObserve which is also used by our protocol nodes.