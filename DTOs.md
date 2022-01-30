Data Transferable Objects, DTOs, are used to communicate with the dashboard. They are what you should be using to send/receive data. They should be named the model, followed by the action, then `Dto`.

DTOs should define different properties about the incoming data, to make sure requirements are met. They do not extend anything, because they are directly used by the controller.

For instance,

```cs
namespace MASZ.Punishments.DTOs;

public class CaseTemplateForCreateDto
{
	[Required(ErrorMessage = "TemplateName field is required", AllowEmptyStrings = false)]
	[MaxLength(100)]
	public string TemplateName { get; set; }
}
```
