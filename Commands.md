The dispatcher will automatically publish any events returned by the handler unless the property PublishEvents is to false on a global or a command level.

First, create a command that inherits from the Command class:

```C#
public class DoSomething : Command
{
}
```

Second, create an event that inherits from the Event class:

```C#
public class SomethingHappened : Event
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

    public async Task<IEnumerable<IEvent>> HandleAsync(DoSomething command)
    {
        await _myService.MyMethodAsync();
        return new List<IEvent>{new SomethingHappened()}; 
    }
}
```

And finally, send the command using the dispatcher:

```C#
var command = new DoSomething();
await _dispatcher.SendAsync(command)
```
