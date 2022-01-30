Dexter has a variety of custom exceptions that define specific behavior, and also allow the printing of error codes to users.

As of now, this is one of the few areas of Dexter that has not been fully abstracted, due to the fact we cannot know what the error code for an exception should be otherwise.

As such, to create an exception you should first add it to the ApiError enum. If it is part of a project, you should comment it as such. For example,

```cs
public enum ApiError
{
	...
	// USER MAPS
	CannotBeSameUser,
	...
}
```

Then, inside `Exceptions`, you are able to create your own, custom, exception. These exceptions must extend `ApiException`, and the constructor must pass through the error message, aswell as the enum value.

**Note:** The exception message *can* be passed in from where the exception is made, through the constructor, but every exception **must** define its own, unique, ApiError.

For example,

```cs
namespace MASZ.UserMaps.Exceptions;

public class InvalidUserMapException : ApiException
{
	public InvalidUserMapException() : base("Cannot create user map for same user.", ApiError.CannotBeSameUser)
	{
	}
}
```