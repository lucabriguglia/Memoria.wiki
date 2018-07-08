Remember that:
- CQRS **IS NOT** Event Sourcing
- Event Sourcing **IS** CQRS

Event Sourcing functionalities of OpenCQRS can be also used just as an advanced logging system for your domain.
The CQRS pattern does not need the domain object to be recreated from history by loading all past events.
The single source of truth can be a SQL Server database with normalised data.