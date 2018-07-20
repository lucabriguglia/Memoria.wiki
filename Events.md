First, create an event that implements the IEvent interface:

```C#
public class SomethingHappened : IEvent
{
}
```

Next, create one or more handlers:

```C#
public class SomethingHappenedHandlerAsyncOne : IEventHandlerAsync<SomethingHappened>
{
    private readonly IServiceOne _serviceOne;

    public SomethingHappenedHandlerAsyncOne(IServiceOne serviceOne)
    {
        _serviceOne = serviceOne;
    }

    public async Task HandleAsync(SomethingHappened @event)
    {
        await _serviceOne.CreateSomethingElseAsync();
    }
}

public class SomethingHappenedHandlerAsyncTwo : IEventHandlerAsync<SomethingHappened>
{
    private readonly IServiceTwo _serviceTwo;

    public SomethingHappenedHandlerAsyncTwo(IServiceTwo serviceTwo)
    {
        _serviceTwo = serviceTwo;
    }

    public async Task HandleAsync(SomethingHappened @event)
    {
        await _serviceTwo.CreateSomethingElseAsync();
    }
}
```

And finally, publish the event using the dispatcher:

```C#
var @event = new SomethingHappened();
await _dispatcher.PublishAsync(@event)
```