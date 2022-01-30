# Introduction

Dexter is bundled with a very barebone Dependency Injection service. It is recommended that you use DI when writing your modules.

In the constructor of your module, any parameters will be filled in by the IServiceProvider that you've passed.

Any publicly settable properties will also be filled in the same manner.

## The Launch Project

The Launch project is the entrance of the program. It is where all modules are created and injected into all of their respected classes and where the bot starts up.

The following classes can be injected, as are loaded up through reflection. These are commonly injected in the `BotModule` class, through the `AddPreServices` and `AddServices` overridden methods.

- An instance of the `DiscordSocketClient` and `InteractionService`.
- All database classes, i.e. classes extending `DbContext`, with data objects from their SQLite databases, as scoped dependencies.
- All repository classes, i.e. classes extending `Repository`, with references to their scoped `DbContext` counterparts.
- All translator classes extending `Translator`, used to translate parts of MASZ into different languages.
- All services extending `Event`.
- All event handlers extending `EventHandler`.

### Example of dependency injection

```cs
// After setting up dependency injection, modules will need to request
// the dependencies to let the library know to pass 
// them along during execution.

// Injection via constructor
public class GuildAuditLogger : Event
{
	private readonly DiscordSocketClient _client;
	private readonly InviteEventHandler _eventHandler;
	private readonly IServiceProvider _serviceProvider;

	public GuildAuditLogger(DiscordSocketClient client, IServiceProvider serviceProvider,
                InviteEventHandler eventHandler)
	{
		_client = client;
		_serviceProvider = serviceProvider;
		_eventHandler = eventHandler;
	}
}
```

### Dexter Dependencies

The conventional scheme for Dexter is to inject the properties through public getters and setters. This makes the code easier to read.