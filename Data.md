### Databases

**PLEASE NOTE:** Changes to models in databases ***require*** you to update the migrations for those models. Please make sure you familiarize yourself with how to create migrations in EFCore after this article, and further, what a model actually is, which we use for DbSet<>, through the information on the right-hand sidebar.

Each update to a database must have migrations generated for it. This can be done in the PowerShell Visual studio NUGET window by using ``Add-Migration MIGRATION NAME -Context DATABASE NAME`` and switch your project to the project the database exists in.

This is where your repositories and databases are stored.

Your databases should be the name of the module, followed by `Database`, for example `BotDatabase`. You should only have **one database per project**. These databases should **only contain `DbSet`(s), and the methods used to interface with them.

**NOTE:** Each DbSet will be the database's name, followed by the name of the set. For example, `bot_appsettings`.

DbSet(s) are simply tables that use a model to be generated. Please refer to the `Models` discussion below.

To initialize a database, you will need to both add a `DataContext<T>`, where `T` is the type of your database, as well as the `DataContextCreate` interface. This interface will require you to add a static method, which is used to ad the context to the service provider on startup.

**NOTE:** `DbSet`(s) should NEVER be referenced outside of the Database class, and these methods INSIDE the database class should **only** be used by the repository class that is for the `DbSet` that method uses.

These databases can also override the model creation by using the `OverrideModelCreating` method. **Please do NOT** use the normal `OnModelCreating` method as this will override important module building that the base, DataContext, uses, such as the schema definition and the converters for structures like `ulong[]`.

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

### Repositories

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
