# Introduction

### The first step to creating a new feature is to create a project.

Each feature is stored in a separate project that allows you to write your features independently from other projects, for minimizing merge conflicts, and have them automatically loaded.

Features should be named `Dexter.FEATURE` for features specific to Dexter, else `MASZ.FEATURE` for features specific to MASZ.

#### Creating a new project

To create a new project, you will need to click the right mouse button on the solution, press `Add`, `New Project`, then click on `Class Library`.

Once you have created a new project, you'll need to be able to add it to Dexter. To do this, create a new class by right clicking the project, press `Add`, `New Item`, `Class`. Name the class the feature, followed my `Module`, such as `GuildAuditModule.cs` or `BotModule.cs`.

Then, override the default values for the Maintainer, Contributors, and Translators. Set your own name as the maintainer. If you work on anybody else's module, please append your name to the end of the Contributors list. It is not necessary to have any translators, and can be set to an empty array. Please use your Discord username for these.

**For example:**

```cs
using MASZ.Bot.Abstractions;

namespace Dexter.XYZ;

public class XYZModule : Module
{
	public override string Maintainer => "XYZ Maintainer";

	public override string[] Contributors { get; } = { "XYZ Contributor" };

	public override string[] Translators { get; } = { "XYZ Translator" };
}
```

**Please note:** to use the Module class, your project __MUST__ contain a reference to `MASZ.Bot` or a project that *itself* has a reference to `Bot`, for instance the `Punishment` project, *if you project requires this as a dependency*, with preview features set to `True`. The following is an example of the project file, found via double clicking the project.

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

### Attributes

This defines any attributes that define behavior. These are commonly used to define who can/cannot use a command. For instance, the `RequireAttribute` in `MASZ.Bot` defines checks, such as Administrator checks.

For attributes that are used in defining whether or not a user can use a command, please extend the class by `PreconditionAttribute`. This will require you to add a method called `CheckRequirementsAsync` which will give you the context, command, and service provider.

**NOTE:** Make sure, if you are using the attribute as a precondition, you are using `Discord.Interactions` rather than `Discord.Commands`. Otherwise they wont work on slash commands.

### Commands

Each command class should be named the command. For example, `Cleanup` or `Feature`. This command should implement `Command<T>`. For instance, `Cleanup : Command<Cleanup>`.

Each slash command should have various attributes defined to its usage. Commonly, to create a slash command you need the `SlashCommand` attribute. Other attributes include the `Require` attribute for permissions, or the `Summary` attribute for defining a parameter.

These slash commands follow the same logic that the official `Discord.Net` slash commands do. Please visit their documentation to understand how to create, use, and limitations of them [here](https://discordnet.dev/).

For example,

```cs
namespace MASZ.Utilities.Commands;

public class Cleanup : Command<Cleanup>
{
	[Require(RequireCheck.GuildModerator)]
	[SlashCommand("cleanup", "Cleanup specific data from the server and/or channel.")]
	public async Task CleanupCommand(
		[Summary("mode", "which data you want to delete")]
		CleanupMode cleanupMode)
	{
		...
	}
}
```

**NOTE:** if you are using any repositories in your command that are authenticated, you should *verify your identity*. To do this, simply run the `.AsUser(Identity);` method.

### Controllers

This defines any controllers in the project. Controllers are REST endpoints where you can send data externally from Dexter to the web, and his own dashboard.

Controllers that do **not** require the user to have been logged in through Discord can be defined through implementing `BaseController`. **However**, this is incredibly dangerous and will use Dexter to log in if you add any repositories, *essentially* giving this controller administrative permissions and bypassing any checks. This is incredibly dangerous for accessing and modifying data! Instead you should be using `AuthenticatedController`.

To create a ``BaseController``, you can use the following structure:

```cs
namespace MASZ.Bot.Controllers;

[Route("api/v1/enums")]
public class BotEnumControllers : BaseController
{
}
```

To create an `AuthenticatedController`, the process is a little different. **If you are using any repositories, you will need to add them to the base() constructor for them to be authenticated.** For instance,

```cs
namespace MASZ.Bot.Controllers;

[Route("api/v1/token")]
public class TokenController : AuthenticatedController
{
	private readonly TokenRepository _tokenRepo;

	public TokenController(IdentityManager identityManager, TokenRepository tokenRepo) :
		base(tokenRepo)
	{
		_tokenRepo = tokenRepo;
	}
}
```

**Note:** Both of these *require* you to add the [Route] to the controller. This **must** start with ``api/v1``, followed by your endpoint.

To create an endpoint, you can use a variety of different attributes. To learn more, please visit [the official Microsoft documentation](https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/routing?view=aspnetcore-6.0#http-verb-templates).

Simply, to create a REST endpoint you can use a variety of attributes describing the verb of the HTTP request. For instance, `[HttpPost]` `[HttpDelete]` `[HttpGet]` etc.

Each method must return an `IActionResult`, stating whether the request was successful. This may be asynchronous aswell, by using `public async Task<IActionResult>`.

To get data sent within a DTO, please use the `[FromBody]` attribute in your parameter. For instance, `CreateToken([FromBody] TokenForCreateDto tokenDto)`.

To get information of a variable, as part of the controller, for instance if you were trying to get a modcase, the controller route might look like the following:

`[Route("api/v1/guilds/{guildId}/cases/")]`

In this route, the guild id is variable. Such, we define it through {}'s. To get this variable within our method, you can use the `[FromRoute]` attribute. For example, `CreateItem([FromRoute] ulong guildId)`.

There are a variety of different attributes to use in these methods, so please reference the Microsoft documentation if you need to.

To return data, you can use a method like `return Ok()`.

#### Authentication

As part of authenticated controllers, users may only be able to do certain things based on who they are. This is defined through their *identity*.

To authenticate repositories, as well as get the current identity, you **must** run ``var identity = await SetupAuthentication();`` in your method. Note, you do not *need* to use the identity if you're just authenticating your repositories, and you can set it to a wildcard character, but you *must* run this command.

To make sure someone only has a certain permission, you're able to run `await identity.RequirePermission(DiscordPermission.Moderator, guildId);`. This will throw a 404 error if the user does not have the required permission to run this controller.

For example,
```cs
[HttpDelete("{caseId}/restore")]
public async Task<IActionResult> RestoreModCase([FromRoute] ulong guildId, [FromRoute] int caseId)
{
	var identity = await SetupAuthentication();

	await identity.RequirePermission(DiscordPermission.Moderator, guildId);

	var modCase = await _modCaseRepository.RestoreCase(guildId, caseId);

	return Ok(modCase);
}
```

### Data

#### Databases

This is where your repositories and databases are stored.

Your databases should be the name of the module, followed by `Database`, for example `BotDatabase`. You should only have **one database per project**. These databases should **only contain `DbSet`(s), and the methods used to interface with them.

DbSet(s) are simply tables that use a model to be generated. Please refer to the `Models` discussion below.

To initialize a database, you will need to both add a `DataContext<T>`, where `T` is the type of your database, as well as the `DataContextCreate` interface. This interface will require you to add a static method, which is used to ad the context to the service provider on startup.

**NOTE: `DbSet`(s) should NEVER be referenced outside of the Database class, and these methods INSIDE the database class should **only** be used by the repository class that is for the `DbSet` that method uses.

These databases can also override the model creation by using the `OverrideModelCreating` method. **Please do NOT use the normal `OnModelCreating` method as this will override important module building that the base, DataContext, uses, such as the schema definition and the converters for structures like `ulong[]`.

For example,

```cs
namespace MASZ.Punishments.Data;

public class PunishmentDatabase : DataContext<PunishmentDatabase>, DataContextCreate
{
	public PunishmentDatabase(DbContextOptions<PunishmentDatabase> options) : base(options)
	{
	}

	public DbSet<CaseTemplate> CaseTemplates { get; set; }

	public static void AddContextToServiceProvider(Action<DbContextOptionsBuilder> optionsAction,
		IServiceCollection serviceCollection)
	{
		serviceCollection.AddDbContext<PunishmentDatabase>(optionsAction);
	}

	public override void OverrideModelCreating(ModelBuilder builder)
	{
		builder.Entity<ModCaseComment>()
			.HasOne(c => c.ModCase)
			.WithMany(c => c.Comments)
			.IsRequired()
			.OnDelete(DeleteBehavior.Cascade);
	}

	public async Task SaveCaseTemplate(CaseTemplate template)
	{
		await CaseTemplates.AddAsync(template);
		await SaveChangesAsync();
	}
}
```

#### Repositories

Repositories should be named the DBSet it references, followed by `Repository`. Repositories should extend `Repository`.

These repositories can implement classes used for adding dynamic information to controllers, such as the `AddGuildStats` interface. Please see `Dynamics` below for more information.

They should also take in `discordRest` in its constructor. This is what sets the current identity to the bots, although can be overridden by the AuthenticatedController, or in a command by using `GuildConfigRepository.AsUser(Identity);`

If a repository *references other repositories within itself,* it must use ``repo.AsUser(Identity);` in its constructor. The user will not be dynamically set in these repositories, and thus need to be done manually.

For instance,

```cs
public class ModCaseCommentRepository : Repository, AddGuildStats
{
	private readonly ModCaseRepository _modCaseRepository;
	private readonly PunishmentDatabase _punishmentDatabase;

	public ModCaseCommentRepository(PunishmentDatabase punishmentDatabase,
		ModCaseRepository modCaseRepository, DiscordRest discordRest) : base(discordRest)
	{
		_eventHandler = eventHandler;
		_modCaseRepository = modCaseRepository;

		_modCaseRepository.AsUser(Identity);
	}

	public async Task AddGuildStatistics(dynamic stats, ulong guildId)
	{
		stats.comments = await CountCommentsByGuild(guildId);
	}

	public async Task<int> CountCommentsByGuild(ulong guildId)
	{
		return await _punishmentDatabase.CountCommentsForGuild(guildId);
	}
}
```

### DTOs

Data Transferable Objects, DTOs, are used to communicate with the dashboard. They are what you should be using to send/receive data. They should be named the model, followed by the action, then `Dto`.

DTOs should define different properties about the incoming data, to make sure requirements are met. They do not extend anything, because they are directly used by the controller.

For instance,

```cs
namespace MASZ.Punishments.DTOs;

public class CaseTemplateForCreateDto
{
	[Required(ErrorMessage = "TemplateName field is required", AllowEmptyStrings = false)]
	[MaxLength(100)]
	public string TemplateName { get; set; }
}
```

### Dynamics

This folder is an interesting one! Similarly to abstract classes, these are used to make sure all our code can be abstracted and referenced throughout the solution. However! This contains a bunch of `interface`(s), which can be applied to, say, a database, to, commonly, ***dynamically add information to a controller or command from outside its project.*** This way you do not need to add a reference to your databases from other projects. For example,

Example interface:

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

### Enums

Self explanatory, this class contains all the enums for the project. Please note, the project *should not* contain enums outside of this class for the sake of organization.

Enums should be defined as public. For example, `public enum CaseCreationType {}`.

### Events

Typically, the `Events` folder contains a *maximum* of three classes, though may contain more regarding circumstance.

These may include, though are optional:

#### Announcer

This class *announces* events that have happened __to a guild__. Such as the *mod notification webhook*. It typically will extend `Event`, and will have a service provider and the event handler for that project. For instance,

```cs
namespace MASZ.Punishments.Events;

public class PunishmentEventAnnouncer : Event
{
	private readonly PunishmentEventHandler _eventHandler;
	private readonly ILogger<PunishmentEventAnnouncer> _logger;
	private readonly IServiceProvider _serviceProvider;

	public PunishmentEventAnnouncer(PunishmentEventHandler eventHandler,
		ILogger<PunishmentEventAnnouncer> logger, IServiceProvider serviceProvider)
	{
		_eventHandler = eventHandler;
		_logger = logger;
		_serviceProvider = serviceProvider;
	}

	public void RegisterEvents()
	{
		_eventHandler.OnModCaseCommentCreated += async (a, b) => await AnnounceComment(a, b, RestAction.Created);

		_eventHandler.OnModCaseCommentUpdated += async (a, b) => await AnnounceComment(a, b, RestAction.Updated);

		_eventHandler.OnModCaseCommentDeleted += async (a, b) => await AnnounceComment(a, b, RestAction.Deleted);
	}

	private async Task AnnounceComment(ModCaseComment comment, IUser actor, RestAction action)
	{
		// NOTE: TO ACCESS SCOPED SERVICES YOU MUST USE A SCOPE

		using var scope = _serviceProvider.CreateScope();

		_logger.LogInformation(
			$"Announcing comment {comment.Id} in case {comment.ModCase.GuildId}/{comment.ModCase.CaseId}.");

		var guildConfig = await scope.ServiceProvider.GetRequiredService<GuildConfigRepository>()
			.GetGuildConfig(comment.ModCase.GuildId);

		if (!string.IsNullOrEmpty(guildConfig.ModInternalNotificationWebhook))
		{
			_logger.LogInformation(
				$"Sending internal webhook for comment {comment.ModCase.GuildId}/{comment.ModCase.CaseId}/{comment.Id} to {guildConfig.ModInternalNotificationWebhook}.");

			try
			{
				var embed = await comment.CreateCommentEmbed(action, actor, scope.ServiceProvider);
				await DiscordRest.ExecuteWebhook(guildConfig.ModInternalNotificationWebhook, embed.Build());
			}
			catch (Exception e)
			{
				_logger.LogError(e,
					$"Error while announcing comment {comment.ModCase.GuildId}/{comment.ModCase.CaseId}/{comment.Id} to {guildConfig.ModInternalNotificationWebhook}.");
			}
		}
	}
}
```

#### Audit

This class sends a message directly to the audit logger of the bot, to notify that an action has been made. It should not be as detailed as an annouuncer, just stating that something has run. This is only for the use of the site admins, and should also extends and implement `Event`, taking reference to the `AuditLogger` service and the related event handler. For example, 

```cs
namespace MASZ.Punishments.Events;

public class PunishmentEventAudit : Event
{
	private readonly AuditLogger _auditLogger;
	private readonly PunishmentEventHandler _punishmentEventHandler;

	public PunishmentEventAudit(AuditLogger auditLogger, PunishmentEventHandler punishmentEventHandler)
	{
		_auditLogger = auditLogger;
		_punishmentEventHandler = punishmentEventHandler;
	}

	public void RegisterEvents()
	{
		_punishmentEventHandler.OnFileUploaded += OnFileUploaded;
	}

	private Task OnFileUploaded(UploadedFile fileInfo, ModCase modCase, IUser actor)
	{
		_auditLogger.QueueLog(
			$"**File** `{fileInfo.Name}` uploaded to case {modCase.GuildId}/{modCase.CaseId} by <@{actor.Id}>.");
		return Task.CompletedTask;
	}
}
```

#### Event Handler

This class contains a list of events that other classes can invoke internally. This is used if multiple classes, perhaps from different projects, need to hook into the same event. It should extend `InternalEventHandler`. For instance,

```cs
namespace MASZ.UserNotes.Events;

public class UserNoteEventHandler : InternalEventHandler
{
	internal readonly AsyncEvent<Func<UserNote, IUser, Task>> UserNoteCreatedEvent = new();

	public event Func<UserNote, IUser, Task> OnUserNoteCreated
	{
		add => UserNoteCreatedEvent.Add(value);
		remove => UserNoteCreatedEvent.Remove(value);
	}
}
```

To hook into this event, you can use ``_eventHandler.yourevent += METHOD``.

To run this event, you can use ``_eventHandler.yourevent.Invoke(yourdata);``. Note, you must be `using MASZ.Bot.Extensions;``.