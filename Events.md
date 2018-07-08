First, create an event:

```C#
public class SomethingHappened : IEvent
{
}
```

Next, create one or more handlers:

```C#
public class SomethingHappenedHandlerAsyncOne : IEventHandlerAsync<SomethingHappened>
{
    private readonly IMyService _myService;

    public SomethingHappenedHandlerAsyncOne(IMyService myService)
    {
        _myService = myService;
    }

    public Task HandleAsync(SomethingHappened @event)
    {
        await _myService.MyMethodAsync();
    }
}

public class SomethingHappenedHandlerAsyncTwo : IEventHandlerAsync<SomethingHappened>
{
    private readonly IMyService _myService;

    public SomethingHappenedHandlerAsyncTwo(IMyService myService)
    {
        _myService = myService;
    }

    public Task HandleAsync(SomethingHappened @event)
    {
        await _myService.MyMethodAsync();
    }
}
```

And finally, publish the event using the dispatcher:

```C#
var @event = new SomethingHappened();
await _dispatcher.PublishAsync(@event)
```