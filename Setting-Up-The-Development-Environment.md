## Dependencies

Make sure you have the following dependencies available:

* Windows

* Visual Studio 2022 Community **Preview**

    * .NET Desktop Development checked in the Workloads tab.

    * ASP.Net and web development checked in the Workloads tab.

    * .NET 6.0 Runtime.

## Cloning the repository

To clone the Dexter repository, please click *Clone a Repository* inside Visual Studio in the Welcome screen, setting the repository to be a GitHub repository with the URL of `https://github.com/FeroxFoxxo/DexterMASZ`. Click "Open" and it should clone the repository.

## Updating Discord.Net

By default, Dexter runs the NIGHTLY version of Discord.NET rather than one on NUGET to support new API changes to Discord. To set Discord.NET to pull from nightly, follow the instructions bellow.

1. Go to Tools -> NuGet Package Manager -> Package Manager Settings.

2. Click on `Package Sources` and add a new package source called `Discord.Net` with the repository of `https://www.myget.org/F/discord-net/api/v3/index.json` by clicking the green plus sign at the top. Click OK.

3. Go to Tools -> NuGet Package Manager -> Manage NuGet packages for solution.

4. Go to the `Updates` tab and select `Include prerelease`.

5. Click on the checkbox next to Discord.NET (if available) and click the `Install` button next to the prerelease version you wish to update to if you already are not on the current version of Discord.NET.

## Setting Up The Bot Token

Setup for Dexter is simple. All the configuration JSON files represent the configurations needed for Dexter DEV on the official development server. From here, assuming you have access to this server, all you need to do is parse in the token as a command line argument. If you do not have access to this server you are free to edit the JSON configuration files to suit your purpose, provided that in your push request they remain unchanged.

To parse the token as a command line argument, please go to `Project > Dexter Properties > Debug > Application arguments`. Here please parse in your token by writing `--token` followed by your token.

E.G. a token of `NjEzXXX` would be parsed as `--token NjEzXX` in the `Application arguments` dialogue.

## Starting Dexter

To initialize Dexter, please click the `Start` button at the top of the Visual Studio toolbar. This will build the program and launch it.

Once it has initialized, it will print `Gateway: Ready` and the ASCII art at the top should change to the name of the bot. The title of the console should also change accordingly, showing related information.

To enable notifications for when Dexter has booted, please enable the `EnableStartupAlert` field in the `BotConfiguration.JSON` file. This will post into the channel specified in `ModerationLogChannelID`. This boolean value will be overrriden to true if a JSON configuration has not been implemented. You can find out more about JSON configurations in the [Storing Data wiki](https://github.com/Frostrix/Dexter/wiki/Storing-Data).