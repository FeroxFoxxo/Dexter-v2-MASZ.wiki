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
