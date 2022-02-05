This folder is an interesting one! Similarly to our look at abstract classes, these are used to make sure all our code can be abstracted and referenced throughout the solution. However! This contains a bunch of `interface`(s), which can be applied to, say, a database, to, commonly, ***dynamically add information to a controller or command from outside its project.*** This way you do not need to add a reference to your databases from other projects.

Think of your solution like a tree! Your module can rely on other dependencies, for instance MASZ.Bot, but these dependencies cannot link back to your module, otherwise you'll have a dependency loop! As such, you'll need to create an interface that, reflexively, and dynamically, adds this information from modules that depend on the code in question.

For example,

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