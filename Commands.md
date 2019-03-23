# OUT OF DATE (_THIS PAGE REFERS TO VERSION 5.3.0_)

## Simple Usage

First, create a command that implements the ICommand interface:

```C#
public class DoSomething : ICommand
{
}
```

Next, create the handler:

```C#
public class DoSomethingHandler : ICommandHandlerAsync<DoSomething>
{
    private readonly IMyService _myService;

    public DoSomethingHandler(IMyService myService)
    {
        _myService = myService;
    }

    public async Task HandleAsync(DoSomething command)
    {
        await _myService.MyMethodAsync();
    }
}
```

And finally, send the command using the dispatcher:

```C#
var command = new DoSomething();
await _dispatcher.SendAsync(command)
```

## With Events

By using the SendAndPublishAsync method, the dispatcher will automatically publish the events returned by the handler.

First, create a command that implements the ICommand interface and an event that implements the IEvent interface:

```C#
public class DoSomething : ICommand
{
}

public class SomethingHappened : IEvent
{
}
```

Next, create the handler:

```C#
public class DoSomethingHandler : ICommandHandlerWithEventsAsync<DoSomething>
{
    private readonly IMyService _myService;

    public DoSomethingHandler(IMyService myService)
    {
        _myService = myService;
    }

    public async Task<IEnumerable<IEvent>> HandleAsync(DoSomething command)
    {
        await _myService.MyMethodAsync();
        return new List<IEvent>{new SomethingHappened()};
    }
}
```

And finally, send the command and publish the events using the dispatcher:

```C#
var command = new DoSomething();
await _dispatcher.SendAndPublishAsync(command)
```