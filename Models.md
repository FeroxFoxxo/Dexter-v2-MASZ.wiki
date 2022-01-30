### What is a model?

- A model is a normal C# class.
- A model is responsible for handling data and business logic.
- A model represents the shape of the data.
- A model is responsible for handling database related changes

What a model might look like:

```cs
namespace MASZ.Bot.Models;

public class ApiToken
{
	[Key] public int Id { get; set; }
	public string Name { get; set; }
	public byte[] TokenSalt { get; set; }
	public byte[] TokenHash { get; set; }
	public DateTime CreatedAt { get; set; }
	public DateTime ValidUntil { get; set; }
}
```

**Note:** each model must have a `[Key]` attribute.

Models can also have multiple other attributes, such as:

- `[JsonIgnore]`, if you don't want a property to be serialized to JSON if you are sending it through a controller.
- `[NotMapped]`, if you don't want Entity Database to map a property to the database (EFCore is an ORM).

Models can also store:

- `Ulong[]`s, though these will be converted and stored as JSON when mapped in a database.
- `String[]`s, though these will be converted and stored as JSON when mapped in a database.