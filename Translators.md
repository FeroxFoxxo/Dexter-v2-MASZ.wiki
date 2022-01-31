Translators are classes that extend the `Translator` class. They all start with the name of the feature, and end with `Translator`. They are typically split up into three sub-classes:

**Default** - Miscellaneous translations, for instance, for commands.

**Notification** - Translations for announced events for a guild.

**Enum** - Translations for enums, usually for enum controllers so the frontend knows the translated forms of these values.

For instance, the bot class might have the following: `BotEnumTranslator` [Enum], `BotNotificationTranslator` [Notification], `BotTranslator` [Default].

The `PreferredLanguage` of a translator is set by the code. For commands, this is set *before* execution. If you are wishing to set the language from outside a command, for instance in a service, you may use the `translation.SetLanguage();` command.

Note, you should be taking in the *Translation* class, rather than a *Translator* class, in your constructor, if your class is scoped. Otherwise, you should use a scope to get this class.

The Translation class has a method called `.Get<T>()`, where T is the type of the *translator* you wish to get.

For instance, `translations.Get<BotTranslator>()`.