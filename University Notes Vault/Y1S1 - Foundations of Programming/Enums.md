A piece of code may have a small, fixed set of values.
- A document can be a `{cs} draft`
- A raw integer or arbitrary string is easy to use incorrectly
- An Enum gives the allowed values meaningful names.

>[!Example] Declaring an Enum
>```cs
>public enum DocumentStatus {
>	Draft, // 0 
>	UnderReview, // 1
>	Approved, // 2
>	Archived // 3
>}
>```
>An Enum is a distinct value type containing named constants.
>
>Under the hood each value of the enum relates to an integer.
>
>You can assign arbitrary values when needed:
>```cs
>public enum Priority {
>	Low = 10
>	Medium = 20
>	High = 30
>}
>```
>Choose explicit values deliberately; Most ordinary application code can use the defaults.

>[!Example] Using an Enum
>```cs
>DocumentStatus status = DocumentStatus.Draft;
>status = DocumentStatus.UnderReview;
>Console.WriteLine(status);
>```
>The compiler checks that the "qualified name" belongs to the enum type.


>[!Note] Branching with an Enum
You can use a switch statement to decide to do x when the enum is y, and z when the enum is a
>>[!Example]
>>```cs
>>string GetMessage(DocumentStatus status) {  
>>	return status switch {  
>>		DocumentStatus.Draft => "Still editing",  
>>		DocumentStatus.UnderReview => "Awaiting review",  
>>		DocumentStatus.Approved => "Approved",  
>>		DocumentStatus.Archived => "Read-only",  
>>		_ => "Unknown status"  
>>	};  
>>}
>>```

