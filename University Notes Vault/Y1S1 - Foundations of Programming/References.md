Value Type: A Variable Directly contains a value such as an int or a struct
Reference Type: A variable contains a reference that can locate an object, such as a class, string or array.

>[!Example] Copying a Reference
>```cs
>ScoreEntry first = new ScoreEntry {name = "Alex", score = 80};
>
>ScoreEntry second = first;
>second.score = 90;
>
>Console.WriteLine(first.score); // prints 90
>```
>Both variables refer to the same ScoreEntry object.

>[!Warning] A Reference is not an object!
>Think of a reference like a route to an object.
>- Two routes lead to the same object
>- A variable can be updated to refer to another object
>- The caller still works via the languages managed object model
>- Most C# code never actually needs an actual memory address.

>[!Note] The meaning of Null
>```cs
>ScoreEntry? entry = null;
>
>if (entry is null) {
>	Console.WriteLine("No Score is available);
>}
>```
>`{cs} null` means that a reference does not currently refer to an object

>[!Warning] NullReferenceException
>De-Referencing a reference that is `{cs} null` causes a runtime failure.
>- Check whether absence is possible
>- Give unavailable data an explicit representation
>- Do not use `{cs} null!` merely to silence warnings
>- Prefer returning a useful documented result, or throwing a meaningful exception over using `{cs} null`

>[!Note] Meow?
>Adding a ? to a variable type means its nullable.
>```cs
>string name = "Alex" // may not be null
>string? name = null; // may be null
>```
>
>- An ordinary `{cs} int` always contains an integer.
>- `{cs} int?` can contain an integer or have no value.
>- This is shorthand for `{cs} Nullable<int>`.
>- Use it when absence has a meaningful distinction from a normal integer, such as zero.

>[!Checking for Null]
>You can use many different things to see if a value is null
>`{cs} .hasValue`
>`{cs} is null` and `{cs} is not null` 
>all return boolean values that can be used for pattern matching.
>```cs
>int? result = null;  
> if (result.HasValue) {  
>	Console.WriteLine(result.Value);  
>} else {  
>	Console.WriteLine("No result was supplied.");  
>}
>```
>```cs
>ScoreEntry? entry = LoadEntry();  
>if (entry is not null) {  
>	Console.WriteLine(entry.Name);  
>}
>```

>[!Null Conditionals]
>```cs
>int length = entry?.Name.Length ?? 0;  
>string displayName = entry?.Name ?? "Unknown";
>```
>?. performs the following access only when the object is not null.  
>?? supplies a fallback when the left-hand expression is null.  
>Make the fallback meaningful rather than hiding an unexpected state


