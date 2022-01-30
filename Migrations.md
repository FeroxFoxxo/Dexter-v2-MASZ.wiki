In real world projects, data models change as features get implemented: new entities or properties are added and removed, and database schemas need to be changed accordingly to be kept in sync with the application. The migrations feature in EF Core provides a way to incrementally update the database schema to keep it in sync with the application's data model while preserving existing data in the database.

At a high level, migrations function in the following way:

- When a data model change is introduced, the developer uses EF Core tools to add a corresponding migration describing the updates necessary to keep the database schema in sync. EF Core compares the current model against a snapshot of the old model to determine the differences, and generates migration source files; the files can be tracked in your project's source control like any other source file.

- Once a new migration has been generated, it can be applied to a database in various ways. EF Core records all applied migrations in a special history table, allowing it to know which migrations have been applied and which haven't.

Microsoft has a great tutorial on how you can add migrations to your applications [over here](https://docs.microsoft.com/en-us/ef/core/managing-schemas/migrations/?tabs=dotnet-core-cli). Put simply though, each project that has a database **must** include migrations for that database. Migrations are *project dependent*, as to minimize merge conflicts across the solution.

The command to first create migrations for your project is as follows:

Inside of Visual Studio, open Tools -> NuGet Package Manager -> Package Manager Console.

Once inside of the console, enter the following line to create your first migration:

`Add-Migration InitialCreate -Context DATABASE`

Replacing `DATABASE` with the name of your database class.

Please follow Microsoft's guide on creating further migrations, as it will go into much better detail than what we can pack into this small wiki page.