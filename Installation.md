## Installing the main package

Via Package Manager

    Install-Package OpenCqrs
   
Or via .NET CLI

    dotnet add package OpenCqrs
    
Or via Paket CLI

    paket add OpenCqrs

## Installing a database provider package

In order to use the Event Sourcing functionalities, a database provider needs to be installed.
OpenCQRS currently supports the following database providers:

For CosmosDB:
- OpenCqrs.Store.Cosmos.Sql (DocumentDB)
- OpenCqrs.Store.Cosmos.Mongo

For Entity Framework Core:
- OpenCqrs.Store.EF.SqlServer
- OpenCqrs.Store.EF.MySql
- OpenCqrs.Store.EF.PostgreSql
- OpenCqrs.Store.EF.Sqlite

Via Package Manager

    Install-Package OpenCqrs.Store.Cosmos.Mongo
    
Or via .NET CLI

    dotnet add package OpenCqrs.Store.Cosmos.Mongo

Or via Paket CLI

    paket add OpenCqrs.Store.Cosmos.Mongo

## Installing a message bus provider package

In order to use the Message Bus functionalities, a provider needs to be installed.
OpenCQRS currently supports Azure Service Bus only.

Via Package Manager

    Install-Package OpenCqrs.Bus.ServiceBus
    
Or via .NET CLI

    dotnet add package OpenCqrs.Bus.ServiceBus

Or via Paket CLI

    paket add OpenCqrs.Bus.ServiceBus