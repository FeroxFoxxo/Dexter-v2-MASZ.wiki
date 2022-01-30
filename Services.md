Services are singletons that extend upon the entire lifetime of the application.

Services can also be hosted, by running AddHostedService(), and thus you can run code on the application starting/stopping. These are used to login/out of Dexter when the user closes, aswell as flush the AuditLog(ger), etc.

Quite often, these services extend `Event`.