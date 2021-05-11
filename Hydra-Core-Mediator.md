This library has the responsibility to implement commands and events used to communicate services via Message bus or internal via Mediator Handler.

### Creating a new command using MediatR:
You command must declare a command type to be recognized as a command in the CommandHandler:
```c#
 public class TestCommand : Command<TestCommandResult>
``` 
Then once you have it declared you can create your command Handler by declaring the ```TestCommand ```, You can see the example of the CommandHandler implentation here: [TestCommandHandler](https://github.com/AlexandreYembo/hydra-core/blob/master/dotnet3.1/Examples/Hydra.Core.Example.Domain/Commands/TestCommandHandler.cs)
```c#
 public class TestCommandHandler : CommandHandler,
                                        IRequestHandler<TestCommand, CommandResult<TestCommandResult>>
    {
        public Task<CommandResult<TestCommandResult>> Handle(TestCommand request, CancellationToken cancellationToken)
        {
         
        }
    }
```
Where Command provide an income parameter and the result itself expects a ```CommandResult``` with your object that you want to provide any more details.

### Registering the dependency injection for Command Handler:
```c#
services.AddScoped<IRequestHandler<YourCommand, CommandResult<YourResultCommand>>, YourCommandHandler>()
```

```c#
services.AddScoped<IMediatorHandler, MediatorHandler>();
services.AddScoped<IRequestHandler<TestCommand, CommandResult<TestCommandResult>>, TestCommandHandler>();
            
services.AddMediatR(typeof(Startup));
```