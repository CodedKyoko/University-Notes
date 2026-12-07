>[!Note] What is an Interface?
>An `{cs} interface` declares a set of capabilities that an implement type *must* provide.
>
>---
>It allows code to depend on *functionality* without depending on a particular class.

>[!Example] Defining an Interface
>
>```cs
>public interface IPrintable {
>	void Print();
>}
>```
>- Interface names conventionally begin with I
>- `{cs} Print()`  is a Requirement
>- *No* Constructor is defined in the `{cs} interface`
>- Interfaces can require properties (variables) and methods.

>[!Example] Implementing an Interface
>```cs
>public class Report : IPrintable {
>
>	public void Print() {
>		Console.WriteLine("Printing the report");
>	}
>}
>```
>The class provides a public implementation with the required signature

Totally unrelated types can share the same Interface, and hence the same capabilities.

Like with classes, you can put 2 classes made from the same Interface into a list of the Interface's type.

A class may implement several interfaces (separated by commas):
`{cs} public class Report : Iprintable, IExportable {`

A method can ask for an object of an Interfaces data type, ie `{cs} IPrintable`; aka, its asking for the *functionality* or *capability* of that Interface, not the interface itself. Any Object that implements the Interface, will be compatible with the method.


