Users of OpenAgents.com receive streaming notifications from the server via server-sent events.

The streaming will be managed by one component included in a persistent layout:

```
<div hx-ext="sse" sse-connect="/stream">
    <div sse-swap="event1"></div>
    <div sse-swap="event2"></div>
</div>
```
