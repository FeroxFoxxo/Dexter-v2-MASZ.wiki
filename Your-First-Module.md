# Introduction

### The first step to creating a new feature is to create a project.

Each feature is stored in a separate project that allows you to write your features independently from other projects, for minimizing merge conflicts, and have them automatically loaded.

Features should be named `Dexter.FEATURE` for features specific to Dexter, else `MASZ.FEATURE` for features specific to MASZ.

## Creating a new project

To create a new project, you will need to click the right mouse button on the solution, press `Add`, `New Project`, then click on `Class Library`.


**Please note:** to use the Module class, your project __MUST__ contain a reference to `MASZ.Bot` or a project that *itself* has a reference to `Bot`, for instance the `Punishment` project, *if your project requires this as a dependency*, with preview features set to `True`. The following is an example of the project file, found via double clicking the project.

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

## Creating your module's information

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

After you create your module, to add it to Dexter you will need to append the class to the end of the `ImportModules.cs` list inside of the `Launch` project.

## Further information

This module class contains a variety of methods that you can override to run in your module. This includes:

`AddLogging`
`AddPreServices`
`AddServices`
`ConfigureServices`
`PostBuild`

Aswell as the following methods for the inbuilt, WebModule class:

`AddAuthorizationPolicy`
`PostWebBuild`