This library has the responsibility to implement commands and events used to communicate services via Message bus or internal via Mediator Handler.

### Registering the dependency injection:
```c#
services.AddScoped<IMediatorHandler, MediatorHandler>();
services.AddScoped<IRequestHandler<TestCommand, CommandResult<TestCommandResult>>, TestCommandHandler>();
            
services.AddMediatR(typeof(Startup));
```