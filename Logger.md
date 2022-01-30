By default, Dexter comes with a built in logger provider that logs all the information to the console. This can be seen in the ConsoleLogger class in `MASZ.Bot`. However, this can be overridden if need be.

To override this logger, Dexter contains a method in the module called `AddLogging`. This gives the `ILoggingBuilder` to the project to modify on startup.

For instance, the `Bot` project uses this method to override the Microsoft logger as follows:

```cs
public override void AddLogging(ILoggingBuilder loggingBuilder)
{
	loggingBuilder.ClearProviders();
	loggingBuilder.AddProvider(new LoggerProvider());
}
```

To create your own logger, please reference Microsoft's documentation on the subject.