#Installation

## Installing main package

Via Package Manager

    Install-Package OpenCqrs
   
Or via .NET CLI

    dotnet add package OpenCqrs
    
Or via Paket CLI

    paket add OpenCqrs

## Installing database provider package

In order to use the Event Sourcing functionalities, a database provider needs to be installed.
OpenCQRS currently supports the following database providers:
- CosmosDB SQL (DocumentDB)
- CosmosDB MongoDB
- SqlServer
- MySql
- PostgreSql
- Sqlite

Via Package Manager

    Install-Package OpenCqrs.Store.CosmosDB.MongoDB
    
Or via .NET CLI

    dotnet add package OpenCqrs.Store.CosmosDB.MongoDB


Or via Paket CLI

    paket add OpenCqrs.Store.CosmosDB.MongoDB