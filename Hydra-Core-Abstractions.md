Abstraction has implementation of Abstract class that can be extended without having any dependency nor coupling code.

## - Data
You can use IRepository/IUnitOfWork interfaces to implement a repository class that will connect with your infrastructure (Data base).

## - Domain Objects
It contains the IAggregateRoot, empty interface responsible only to mark that your domain entity is an Aggregate Root (Domain Driven Design)

### How to use an Aggregate Root:
For example in your domain entity you can define:
```c# 
    public class MyDomainEntity: Entity, IAggregateRoot 
    {
        public int Id { get; set; }
        public string Name { get; set; }
    }
```

To inheritance of `Entity` you must need to create a reference in your project with the library: [Hydra.Core.Domain](https://github.com/AlexandreYembo/hydra-core/tree/master/dotnet3.1/Framework/Hydra.Core.Domain)

## - Validations
It has an interface used to implement ValidationResult. For this one you can implement using for example FluentValidation or any other library of your choice.