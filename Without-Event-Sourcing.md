Remember that:
- CQRS **IS NOT** Event Sourcing
- Event Sourcing **IS** CQRS

Event Sourcing functionalities of OpenCQRS can also be used just as an advanced logging system for your domain.
The CQRS pattern does not need the domain object to be recreated from history by loading all past events.
The single source of truth can be a SQL Server database with normalised data.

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

Next, create a domain object that implements IAggregateRoot, the aggregate does not need to inherits from AggregateRoot.
This is how a Procuct class might look like:

```C#
public class Product : IAggregateRoot
{
    public Guid Id { get; private set; }
    public string Title { get; private set; }

    public Product()
    {            
    }

    public Product(Guid id, string title)
    {
        if (string.IsNullOrEmpty(title))
            throw new ApplicationException("Product title is required.");

        Id = id,
        Title = title
    }

    public void UpdateTitle(string title)
    {
        if (string.IsNullOrEmpty(title))
            throw new ApplicationException("Product title is required.");

        Title = title
    }
}
```

Create the handler:

```C#
public class CreateProductHandlerAsync : ICommandHandlerWithDomainEventsAsync<CreateProduct>
{
    private readonly IProductRepository _repository;

    public CreateProductHandlerAsync (IProductRepository repository)
    {
        _repository = repository;
    }

    public async Task<IEnumerable<IDomainEvent>> HandleAsync(CreateProduct command)
    {
        var product = new Product(command.AggregateId, command.Title);

        await _repository.CreateProduct(product);

        return new List<IDomainEvent>
        {
            new ProductCreated
            {
                AggregateId = product.Id,
                Title = product.Title
            }
        };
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
await _dispatcher.SendAndPublishAsync<CreateProduct, Product>(command)
```

The read model(s) can be created the same way we would have done using Event Sourcing, using event handlers.

The main difference here is that we are using a normal repository for saving the aggregate but at the same time we have the complete history of all the changes that happened to the domain (all events are automatically saved anyway by the dispatcher).
