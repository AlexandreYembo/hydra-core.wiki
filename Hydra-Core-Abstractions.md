Abstraction has implementation of Abstract class that can be extended without having any dependency nor coupling code.

## - Data
You can use IRepository/IUnitOfWork interfaces to implement a repository class that will connect with your infrastructure (Data base).

## - Domain Objects
It contains the IAggregateRoot, empty interface responsible only to mark that your domain entity is an Aggregate Root (Domain Driven Design)

## - Validations
It has an interface used to implement ValidationResult. For this one you can implement using for example FluentValidation or any other library of your choice.