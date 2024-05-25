Here we begin auditing our main codebase.

## Known issues
- Our Livewire [Chat component](https://github.com/OpenAgentsInc/openagents/blob/main/app/Livewire/Chat.php) has way too much logic in it. It is difficult to reason about and has little test coverage.