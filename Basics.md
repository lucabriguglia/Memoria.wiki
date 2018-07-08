There is a single interface to be used, IDispatcher in OpenCqrs namespace.
Note that all handlers are available as asynchronous as well as synchronous.

There are 3 kinds of messages:
- [Commands](https://github.com/OpenCQRS/OpenCQRS/wiki/Commands) (single handler)
- [Events](https://github.com/OpenCQRS/OpenCQRS/wiki/Events) (multiple handlers)
- [Queries](https://github.com/OpenCQRS/OpenCQRS/wiki/Queries) (single handler that returns a result)



| Method                                                      | Handler                                            |
|:-----------------------------------------------------------:|:--------------------------------------------------:|
| SendAsync<TCommand>(TCommand command)                       | ICommandHandlerAsync<TCommand>                     |
| SendAsync<TCommand, TAggregate>(TCommand command)           | ICommandHandlerWithWithDomainEventsAsync<TCommand> |
| SendAndPublishAsync<TCommand>(TCommand command)             | ICommandHandlerWithWithEventsAsync<TCommand>       |
| SendAndPublishAsync<TCommand, TAggregate>(TCommand command) | ICommandHandlerWithWithDomainEventsAsync<TCommand> |

