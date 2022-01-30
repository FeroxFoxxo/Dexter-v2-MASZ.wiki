Extensions are static classes that are able to *extend* upon the functionality of a class, without that method needing to be in the class.

Examples of extension methods may include:

`SearchContains` - extends upon a string to search and see if a variable exists in that string.

`EmbedCreator` - extends upon, something like a model, and generates an embed for it, for instance, for an announcer or a command.

`IdentityPermissions` - extends upon an identity to define if it has a permission that is required, but not part of the base Identity class.

These are created through setting the class, and method to being public and static, and then setting the variable you want to extend to be **this**.

For example,

```cs
namespace MASZ.Punishments.Extensions;

public static class SearchContains
{
	public static bool Search(this string search, ModCaseTableEntry obj, Translation translator)
	{
		if (obj == null)
			return false;

		return search.Search(obj.ModCase, translator) ||
		       search.Search(obj.Moderator) ||
		       search.Search(obj.Suspect);
	}
}
```