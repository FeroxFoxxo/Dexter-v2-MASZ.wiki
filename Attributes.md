This defines any attributes that define behavior. These are commonly used to define who can/cannot use a command. For instance, the `RequireAttribute` in `MASZ.Bot` defines checks, such as Administrator checks.

For attributes that are used in defining whether or not a user can use a command, please extend the class by `PreconditionAttribute`. This will require you to add a method called `CheckRequirementsAsync` which will give you the context, command, and service provider.

**NOTE:** Make sure, if you are using the attribute as a precondition, you are using `Discord.Interactions` rather than `Discord.Commands`. Otherwise they wont work on slash commands.