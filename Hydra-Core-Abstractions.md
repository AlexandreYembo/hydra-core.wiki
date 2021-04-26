Abstraction has implementation of Abstract class that can be extended without having any dependency nor coupling code.

## - Data
You can use IRepository/IUnitOfWork interfaces to implement a repository class that will connect with your infrastructure (Data base).
### How to use Repository and UnitOfWork interface:
You can have Your interface Repository, where your are going to implement all methods that you need (Insert, Update, Delete, Find).
```c#
  public interface IExampleRepository :  IRepository<ExampleData>
    {
        Task<PagedResult<ExampleData>> GetAll(int pageSize, int pageIndex, string query = null);
        Task<ExampleData> GetById(Guid id);

        void Insert(ExampleData entity);
        void Update(ExampleData entity);
    }
```
[You can see the Repository Example here!](https://github.com/AlexandreYembo/hydra-core/blob/master/dotnet3.1/Examples/Hydra.Core.Example.Data/Repositories/ExampleRepository.cs)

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

##### Important: IAggregateRoot also is declared in `IRepository` interface. Again, it means that all domain entity that has this interface is an aggregate root. At the end, you want to provide your entity to save in the repository, you must need to add ```IAggregateRoot``` to mark the entity. If you entity is not aggregate root, you should consider it as child of an aggregate root, so for that you should assign this interface.

## - Queries
Queries have models that you can apply for Query repositories.

## - Validations
It has an interface used to implement ValidationResult. For this one you can implement using for example FluentValidation or any other library of your choice.