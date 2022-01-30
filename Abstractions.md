
### Abstractions

These are used for classes that are abstracted, dynamically loaded through the service provider, and commonly used by dependent projects aswell. For example, the `Bot` project has many abstract classes, such as `DataContext` and `Event`, which are loaded in through the `BotModule.cs` class in the base of the project. These are *usually* dynamically loaded in through the `AddServices`, a virtual method in `Module`, though in some cases may be loaded in through `AddPreServices`.

To add abstracted classes to the service provider:

```cs
foreach (var type in serviceCacher.GetClassTypes<Translator>())
	services.AddScoped(type);
```

Note that you can both have `Transient`, `Scoped`, or `Singleton` classes. Typically, you'll be using scoped classes, which are disposed after it goes out of scope, or singletons, which have lives that span across the entire lifetime of the program.

To use a scoped class, please use:

```cs
using var scope = _serviceProvider.CreateScope();
var database = scope.ServiceProvider.GetRequiredService<PunishmentDatabase>();
```

**NOTE:** Controllers and commands *already get scoped*, so there's no need to use this code outside of, say, an Event, shown further below.
