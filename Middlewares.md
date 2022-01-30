Middlewares, in ASP.Net, is software that's assembled into an app pipeline to handle requests and responses. Each component:

- Chooses whether to pass the request to the next component in the pipeline.
- Can perform work before and after the next component in the pipeline.

Request delegates are used to build the request pipeline. The request delegates handle each HTTP request.

In Dexter, there are three different types of middleware:

- API Exception Handling: Serializes custom MASZ errors into JSON to return to the end user.

- Header Middleware: Allows for reverse proxying MASZ.

- Request Logging Middleware: Logs information about requests made to MASZ's API. Used for diagnostics.

Along with this, Dexter also uses IP Rate Limiting middleware that can be used to make sure Dexter doesn't get overloaded with requests. These are set through the Launch -> AppSettings.JSON file.