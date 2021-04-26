This repository has a base implementation of DDD (Domain Driven Design).

## Entity
Entity has the definition of an entity in DDD. In addition it has a collection of Event that is used to dispatch during a data commit.
[Click here to see the entity class](https://github.com/AlexandreYembo/hydra-core/blob/master/dotnet3.1/Framework/Hydra.Core.Domain/DomainObjects/Entity.cs)

## Domain Exception
This class you can use if you want to throw an exception that is part of the Domain object.
[Click here to see the Domain Exception](https://github.com/AlexandreYembo/hydra-core/blob/master/dotnet3.1/Framework/Hydra.Core.Domain/DomainObjects/DomainException.cs)

## Assertion Concern
It is used to implement validation and when fails throw a Domain Exception.
[Click here to see the Assertion Concern](https://github.com/AlexandreYembo/hydra-core/blob/master/dotnet3.1/Framework/Hydra.Core.Domain/DomainObjects/AssertionConcern.cs)


##### Configuring Dependency injection in your application.
```c# 
services.AddScoped<INotificationHandler<DomainNotification>, DomainNotificationHandler>();
```