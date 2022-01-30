# Introduction

### The first step to creating a new feature is to create a project.

Each feature is stored in a separate project that allows you to write your features independently from other projects, for minimizing merge conflicts, and have them automatically loaded.

Features should be named `Dexter.FEATURE` for features specific to Dexter, else `MASZ.FEATURE` for features specific to MASZ.

#### Creating a new project

To create a new project, you will need to click the right mouse button on the solution, press `Add`, `New Project`, then click on `Class Library`.

Once you have created a new project, you'll need to be able to add it to Dexter. To do this, create a new class by right clicking the project, press `Add`, `New Item`, `Class`. Name the class the feature, followed my `Module`, such as `GuildAuditModule.cs` or `BotModule.cs`.

Then, override the default values for the Maintainer, Contributors, and Translators. Set your own name as the maintainer. If you work on anybody else's module, please append your name to the end of the Contributors list. It is not necessary to have any translators, and can be set to an empty array.

Try use your own Discord username for these.

**For example:**

```cs
using MASZ.Bot.Abstractions;

namespace Dexter.XYZ;

public class XYZModule : Module
{
	public override string Maintainer => "Ferox";

	public override string[] Contributors { get; } = { "XYZ Person" };

	public override string[] Translators { get; } = { "XYZ Translator" };
}
```

**Please note:** to use the Module class, your project __MUST__ contain a reference to `MASZ.Bot`, with preview features set to `True`. The following is an example of the project file, found via double clicking the project.

```xml
<Project Sdk="Microsoft.NET.Sdk">

	<PropertyGroup>
		<TargetFramework>net6.0</TargetFramework>
		<ImplicitUsings>enable</ImplicitUsings>
		<LangVersion>preview</LangVersion>
		<EnablePreviewFeatures>True</EnablePreviewFeatures>
	</PropertyGroup>

	<ItemGroup>
		<ProjectReference Include="..\MASZ.Bot\MASZ.Bot.csproj" />
	</ItemGroup>

</Project>
```

## Project Structure

#### Each project may follow the following folder structure:

### Abstractions

These are used for classes that are abstracted, dynamically loaded through the service provider, and commonly used by dependent projects aswell. For example, the `Bot` project has many abstract classes, such as `DataContext` and `Event`, which are loaded in through the `BotModule.cs` class in the base of the project. These are *usually* dynamically loaded in through the `AddServices`, a virtual method in `Module`.`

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

### Attributes

This defines any attributes that define behavior. These are commonly used to define who can/cannot use a command. For instance, the `RequireAttribute` in `MASZ.Bot` defines checks, such as Administrator checks.

For attributes that are used in defining whether or not a user can use a command, please extend the class by `PreconditionAttribute``. This will require you to add a method called `CheckRequirementsAsync` which will give you the context, command, and service provider.

**NOTE:** Make sure, if you are using the attribute as a precondition, you are using `Discord.Interactions` rather than `Discord.Commands`. Otherwise they wont work on slash commands.

### Controllers

This defines any controllers in the project. Controllers are REST endpoints where you can send data externally from Dexter to the web, and his own dashboard.

Controllers that do **not** require the user to have been logged in through Discord can be defined through implementing `BaseController`. HOWEVER, this is incredibly dangerous and will use Dexter to log in if you add any repositories, *essentially* giving this controller administrative permissions and bypassing any checks. This is incredibly dangerous for accessing and modifying data! Instead you should be using `AuthenticatedController`.

To create a controller, you can use the following structure:

```cs
namespace MASZ.Bot.Controllers;

[Route("api/v1/enums")]
public class BotEnumControllers : BaseController
{
}
```

To create an `AuthenticatedController`, the process is a little different. **If you are using any repositories, you will need to add them 

### Data

This is where your repositories and databases are stored. Your databases should be the name of the module, followed by `Database`, for example `BotDatabase`. Repositories should be named the DBSet it references, followed by `Repository`. Please check [Creating your first database](https://github.com/FeroxFoxxo/DexterMASZ/wiki/Creating-Your-First-Database) for more information.

### DTOs

Data Transferable Objects, DTOs, are used to communicate with the dashboard. They are what you should be using to send/receive data.

### Dynamics

This folder is an interesting one! Similarly to abstract classes, these are used to make sure all our code can be abstracted and referenced throughout the solution. However! This contains a bunch of `interface`(s), which can be applied to, say, a database, to, commonly, ***dynamically add information to a controller or command from outside its project.*** This way you do not need to add a reference to your databases from other projects.

For example, in adding the guild statistics, `AddGuildStats` is used, which is added to a class like `ModCaseCommentRepository`, and includes a `dynamic` called `stats` in its public method, which sets `stats.comments = await CountCommentsByGuild(guildId);`. Note that this dynamic is an `ExpandoObject`, so fields can be dynamically added to this class. Please reference preexisting 

Example dynamic interface:

```cs
namespace MASZ.Bot.Dynamics;

public interface AddGuildStats
{
	public Task AddGuildStatistics(dynamic stats, ulong guildId);
}
````

Usage in GuildDashboardController:

```cs

dynamic stats = new ExpandoObject();

foreach (var repo in _serviceCacher.GetInitializedAuthenticatedClasses<AddGuildStats>(_serviceProvider,
		 identity))
	await repo.AddGuildStatistics(stats, guildId);

return Ok(stats);
```

Usage in ModCaseCommentRepository:

```cs
public class ModCaseCommentRepository : Repository, AddGuildStats
{
	... 

	public async Task AddGuildStatistics(dynamic stats, ulong guildId)
	{
		stats.comments = await CountCommentsByGuild(guildId);
	}

	...
}
```