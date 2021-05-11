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

#### Registering the dependency injection for Command Handler:
```c#
services.AddScoped<IRequestHandler<YourCommand, CommandResult<YourResultCommand>>, YourCommandHandler>()
```

```c#
services.AddScoped<IMediatorHandler, MediatorHandler>();
services.AddScoped<IRequestHandler<TestCommand, CommandResult<TestCommandResult>>, TestCommandHandler>();
            
services.AddMediatR(typeof(Startup));
```

### Integration
Integration are events used to communicate between 2 or more services that are listening it in the Message Queue.
To create an integration event you must need to have the follow structure in your commandHandler:
```c#
  public class UserSaveIntegrationEvent : IntegrationEvent
```

You can see the structure here: [UserSaveIntegrationEvent](https://github.com/AlexandreYembo/hydra-ecommerce-integrations/blob/main/Hydra.User.Integration/Messages/UserSaveIntegrationEvent.cs)