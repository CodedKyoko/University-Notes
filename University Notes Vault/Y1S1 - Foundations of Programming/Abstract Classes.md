Consider the general *idea* of a Document
- It has a title
- It can be opened
- Each document type may export to a different format
Creating an unspecified generic document might not make sense.

So we use the `{cs} abstract` keyword.

>[!Example] The `abstract` Keyword
>```cs
>public abstract class Document {
>
>	public string title { get; }
>	
>	protected Document(string title) {
>	
>		this.title = title;
>	}
>}
>```
>
>`{cs} abstract` marks an incomplete base type
>- It cannot be instantiated (objects cannot be created by it) using `{cs} new Document()`
>- It can still have state, constructors and implemented methods
>  
>  An `{cs} abstract` method is a *requirement*.
>  
>  ```cs
>public abstract void Export();
>  ```
>But. It provides *no* body, a "concrete" class **must** implement it
>
>```cs
>public class Report : Document {
>
>	public Report(string title) : base(title) { }
>
>	public override void Export() {
>		Console.WriteLine($"Exporting report: {title}");
>	}
>}
>```
>

Like with regular classes you can put the children of an abstract class into an array of the type of the abstract class