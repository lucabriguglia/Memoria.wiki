By using the SendAsync<IDomainCommand, IAggregateRoot> method, the dispatcher will automatically publish the events returned by the handler and save those events to the event store (alongside aggregate and commands).

First, create a command and an event:

```C#
public class CreateProduct : DomainCommand
{
    public string Title { get; set; }
}

public class ProductCreated : DomainEvent
{
    public string Title { get; set; }
}
```

Next, create a domain object that inherits from AggregateRoot.
This is how a Procuct class might look like:

```C#
public class Product : AggregateRoot
{
    public string Title { get; private set; }

    public Product()
    {            
    }

    public Product(Guid id, string title) : base(id)
    {
        if (string.IsNullOrEmpty(title))
            throw new ApplicationException("Product title is required.");

        AddAndApplyEvent(new ProductCreated
        {
            AggregateId = Id,
            Title = title
        });
    }

    public void UpdateTitle(string title)
    {
        if (string.IsNullOrEmpty(title))
            throw new ApplicationException("Product title is required.");

        AddAndApplyEvent(new ProductTitleUpdated
        {
            AggregateId = Id,
            Title = title
        });
    }

    public void Apply(ProductCreated @event)
    {
        Id = @event.AggregateId;
        Title = @event.Title;
    }

    public void Apply(ProductTitleUpdated @event)
    {
        Title = @event.Title;
    }
}
```

Note that the empty constructor is required in order to create a new object.
After every command is executed, an event is added to the pending list of events and applied to the domain object by calling the AddAndApplyEvent method.
The Apply methods are also used to load the object from history when GetById method of the Repository is called.

Create the first handler:

```C#
public class CreateProductHandlerAsync : IDomainCommandHandlerAsync<CreateProduct>
{
    public async Task<IEnumerable<IDomainEvent>> HandleAsync(CreateProduct command)
    {
        await Task.CompletedTask;

        var product = new Product(command.AggregateId, command.Title);

        return product.Events;
    }
}
```

Send the command using the dispatcher:

```C#
var command = new CreateProduct
{
    AggregateId = Guid.NewGuid(),
    Title = "My brand new product"
};

await _dispatcher.SendAsync<CreateProduct, Product>(command)
```

At this stage, we might want to create our read model.
It can be achieved by sending a message to a bus or by creating an event handler that will be called after the execution of the command:

```C#
public class ProductCreatedHandlerAsync : IEventHandlerAsync<ProductCreated>
{
    public async Task HandleAsync(ProductCreated @event)
    {
        await Task.CompletedTask;

        var model = new ProductViewModel
        {
            Id = @event.AggregateId,
            Title = @event.Title
        };

        FakeReadDatabase.Products.Add(model);
    }
}
```

The aggregate and the first event have been saved to the event store and the product can be retrieved from history using the repository.

New commands, events and handlers can now be added:

```C#
public class UpdateProductTitle : DomainCommand
{
    public string Title { get; set; }
}

public class ProductTitleUpdated : DomainEvent
{
    public string Title { get; set; }
}

public class UpdateProductTitleHandlerAsync : IDomainCommandHandlerAsync<UpdateProductTitle>
{
    private readonly IRepository<Product> _repository;

    public UpdateProductTitleHandlerAsync(IRepository<Product> repository)
    {
        _repository = repository;
    }

    public async Task<IEnumerable<IDomainEvent>> HandleAsync(UpdateProductTitle command)
    {
        var product = await _repository.GetByIdAsync(command.AggregateId);

        if (product == null)
            throw new ApplicationException("Product not found.");

        product.UpdateTitle(command.Title);

        return product.Events;
    }
}

public class ProductTitleUpdatedHandlerAsync : IEventHandlerAsync<ProductTitleUpdated>
{
    public async Task HandleAsync(ProductTitleUpdated @event)
    {
        await Task.CompletedTask;

        var model = FakeReadDatabase.Products.Find(x => x.Id == @event.AggregateId);
        model.Title = @event.Title;
    }
}
```

As per prevoius example, the dispatcher can be used to update the product.

```C#
await dispatcher.SendAsync<UpdateProductTitle, Product>(new UpdateProductTitle
{
    AggregateId = productId,
    Title = "Updated product title"
});
```

A new event is saved and the read model is updated using the event handler.
Next time the aggregate is loaded from history using the repository, two events will be applied in order to recreate the current state.

Note the two optional properties can be set in the domain commands that will automatically be saved in the domain events(both string):
- UserId
- Source