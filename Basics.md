There is a single interface to be used, **IDispatcher** in OpenCqrs namespace.
Note that all handlers are available as asynchronous as well as synchronous.

There are 3 kinds of messages:
- [Commands](https://github.com/OpenCQRS/OpenCQRS/wiki/Commands) (single handler)
- [Events](https://github.com/OpenCQRS/OpenCQRS/wiki/Events) (multiple handlers)
- [Queries](https://github.com/OpenCQRS/OpenCQRS/wiki/Queries) (single handler that returns a result)

Mapping between Dispatcher Method and Message Handler:

| Method | Handler |
| --- | --- |
| SendAsync<TCommand> | ICommandHandlerAsync |
| SendAsync<TCommand, TAggregate> | ICommandHandlerWithDomainEventsAsync |
| SendAndPublishAsync<TCommand> | ICommandHandlerWithEventsAsync |
| SendAndPublishAsync<TCommand, TAggregate> | ICommandHandlerWithDomainEventsAsync |
