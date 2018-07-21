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
- OpenCqrs.Store.CosmosDB.Sql (DocumentDB)
- OpenCqrs.Store.CosmosDB.MongoDB

For Entity Framework Core:
- OpenCqrs.Store.EF.SqlServer
- OpenCqrs.Store.EF.MySql
- OpenCqrs.Store.EF.PostgreSql
- OpenCqrs.Store.EF.Sqlite

Via Package Manager

    Install-Package OpenCqrs.Store.CosmosDB.MongoDB
    
Or via .NET CLI

    dotnet add package OpenCqrs.Store.CosmosDB.MongoDB

Or via Paket CLI

    paket add OpenCqrs.Store.CosmosDB.MongoDB

## Installing a message bus provider package

In order to use the Message Bus functionalities, a provider needs to be installed.
OpenCQRS currently supports Azure Service Bus only.

Via Package Manager

    Install-Package OpenCqrs.Bus.ServiceBus
    
Or via .NET CLI

    dotnet add package OpenCqrs.Bus.ServiceBus

Or via Paket CLI

    paket add OpenCqrs.Bus.ServiceBus