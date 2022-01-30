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
