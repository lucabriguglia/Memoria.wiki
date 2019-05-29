Kledex supports Azure Service Bus and RabbitMQ and commands/events can be automatically sent to the bus.

**Azure Service Bus**

First you need to create your own namespace and queue(s)/topic(s) on Azure.
Queues and Topics are **NOT** currently created automatically by Kledex, so you need to create them manually in Azure Portal.

Please, follow the instruction contained in the following page: https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-dotnet-get-started-with-queues.

Once you have your connection string and queue(s) are created, you need to update the configuration in the appsettings.json file by inserting the connection string:

```JSON
{
  "ServiceBusConfiguration": {
    "ConnectionString": "your-azure-service-bus-connection-string"
  }
}
```

Using this functionality is really simple.
Your event class just needs to implement either the IBusQueueMessage interface or the IBusTopicMessage interface:

```C#
public class SomethingHappened : IEvent, IBusQueueMessage
{
    public DateTime? ScheduledEnqueueTimeUtc { get; set; }
    public string QueueName { get; set; } = "something-happened";
}
```

Where QueueName is obviously the name of the queue you want your message to be sent to, and ScheduledEnqueueTimeUtc is an optional property that can be used to specify when the message needs to be visible to the consumer. If ScheduledEnqueueTimeUtc is not set, the message will be delivered immediately.

A message can be also sent directly using the IBusMessageDispatcher interface in the OpenCqrs.Bus namespace:

```C#
var command = new DoSomething(); // It needs to implement either the IBusQueueMessage interface or the IBusTopicMessage interface
await _busMessageDispatcher.DispatchAsync(command)
```

