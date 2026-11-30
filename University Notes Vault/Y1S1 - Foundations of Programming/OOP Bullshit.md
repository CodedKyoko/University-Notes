# Polymorphism

Polymorphism means that the same operations or interface can be used with different types or implementations.

>[!Example]
>```cs
>void Announce(Animal animal) {
>>	animal.speak();
>}
>
>Announce(new Dog()); // calls Dog.speak()
>Announce(new Cat()); // calls Cat.speak()
>```

The call is written once, but the implementation used depends on the Object.

## Compile Time Polymorphism

The argument types and count select a method overload when the code is compiled.

See Method Overloading.

## Run Time Polymorphism

The object picks an overwritten method while the program is running.

# Method Overloading

Multiple methods in the same scope share a name but have different parameter lists.

The compiler chooses the applicable method from the argument types and count.
- The method perform the same broad operation
- The caller uses one familiar name for different kinds of input
- Example; `{cs} Console.WriteLine();` and constructor overloads.

>[!Example]
>```cs
>public class Printer {
>	public void Print(int value) {
>		Console.WriteLine($"Integer: {value}");
>	}
>	public void Print(string value) {
>		Console.WriteLine($"Text: {value}");
>	}
>}
>```
>The 2 methods have the same name but different parameter types.
>
>```cs
>Printer printer = new Printer();
>
>printer.Print(42); // Prints; Integer: 42
>printer.Print("Hello"); // Prints; Text: Hello
>```
>In this example, the Polymorphism happens at compile time.
>Other varieties in parameters are also valid (e.g. number of parameters, or order).

Overloads must differ by one of the following;
- Number of parameters
- Types of parameters
- Order of parameters
Anything else (e.g.);
- Return Type
- Parameter Names
- Access Modifiers
- `{cs} static` versus instance
Do not create a Method overload.

When several overloads match a call C# looks for the best match;
- An exact match is preferred to an implicit conversion.
- A call can be ambiguous if no single overload is better.
- Avoid chains of overloads that make a call difficult to understand.
- Optional parameters can sometimes be simpler than many overloads, but are not identical to them.

## Constructor Overloading

Class constructors can be overloaded to have multiple options for constructors to use.

>[!Example] 
>```cs
>public class Student {
>	public string name;
>	public int score;
>	
>	public Student(string name, int score) {
>		this.name = name;
>		this.score = score;
>	}
>	public Student(string name) : this(name, 0) {}
>}
>```
>this(name, 0) reuses the 2 argument constructor.

# Inheritance

A derived class acquires accessible members from a base class and can add specialised members.

- Avoids repeated shared state or behaviour
- Models an is-a relationship
- For example a `{cs} Dog` is an `{cs} Animal`
- in C# a class can inherit from one class.

>[!Example]
>```cs
>public class Animal {
>	public string name {get; set; } = "";
>
>	public void Eat() {
>		Console.WriteLine($"{name} is Eating");
>	}
>}
>public classs Dog : Animal {
>	public void Bark() {
>		Console.WriteLine($"{name} barks");
>	}
>}
>```
>
>```cs
>Dog dog = new Dog();
>dog.name = "Rex";
>dog.Eat(); // Rex is eating (Declared in Animal)
>dog.Bark(); // Rex barks (Declared in Dog)
>```

Inheritance includes all publicly accessible instance methods;
- public and protected fields, properties and methods
- members inherited further up the class heirarchy
it does *not* include
- private members as accessible members
- Constructors
- Static members as instance members; although they remain accessible via the type when appropriate.

>[!Note] Protected Modifier
>
>```cs
>public class BankAccount {
>	protected decimal balance {get; set; }
>}
>
>public class SavingAccount : BankAccount {
>	public void AddInterest() {
>		Balance *= 0.2m;
>	}
>}
>```
>
>protected is similar to private; but it allows the member of the class to be inherited (unlike private).

>[!Note]
>A derived class can also become a base class
>
>```cs
>public class Animal { }
>
>public class Mammal : Animal { }
>
>public class Dog : Mammal { }
>```

Inheritance allows a derived object to be used where its base type is expected.
- This is an example of Runtime Polymorphism

## Constructors

As mentioned before, Constructors are *not* inherited. However a derived instructor must call its base instructor.

>[!Example]
>```cs
>public class Animal {
>	public string name {get; }
>
>	public Animale(string name) {
>		this.name = name;
>	}
>}
>
>public class Dog : Animal {
>	public string breed { get; }
>
>	public Dog(string name, string breed) : base(name) {
>		this.breed = breed;
>	}
>}
>```
>The `{cs} base(name)` is called before the dog's own constructor.
>1. C# selects the Dog constructor from arguments
>2. It invokes the base instructor specified by `{cs} base(...)`
>3. The Animal constructor runs.
>4. The remaining body of the dog constructor runs { }
>   
>   If no base constructor is specified, C# attempts to call an accessible parameter-less base constructor.

## Virtual Methods / Overriding 

```cs
public class Animal {
	public string name { get; set; } = "";
	
	public virtual void Speak() {
		Console.WriteLine($"{name} is speaking");
	}
}
```
Virtual means an implementing class may provide its own implementation
```cs
public class Dog : Animal {
	public override void Speak() {
		Console.WriteLine($"{name} barks");
	}
}

public class Cat : Animal {
	public override void Speak() {
		Console.WriteLine($"{name} meows");
	}
}
```
Depending on which inherited type Speak is called on, a different result will be printed
```cs
Dog dog = new Dog();
dog.name = "Rex";
Cat cat = new Cat();
cat.name = "Milo"

dog.Speak(); // Rex barks
cat.Speak(); // Milo meows
```


A valid override must be:
- Be in a derived class
- Use the same method signature as the virtual base method (name)
- Replace the base declaration with a compatible return type
- The base method must be `{cs} virtual`, `{cs} abstract` or already `{cs} override` (Methods are **NOT** `{cs} virtual` by default.)

>[!Note] An override may extend the base behaviour
>```cs
>public class Dog : Animal {
>	public override void Speak() {
>		base.Speak();
>		Console.WriteLine($"{name} barks loudly");
>	}
>}
>```
>`{cs} base.Speak()` calls the implementation from `{cs} Animal`. Use it when you want to add *extra* behaviour.

>[!Note] Hiding Methods
>```cs
>public class BasePrinter {
>	public void Print() { Console.WriteLine("Base"); }
>}
>public class FancyPrinter : BasePrinter {
>	public new void Print() { Console.WriteLine("Fancy"); }
>}
>```
>new hides the original member, it does not provide "runtime dispatch".
>
>```cs
>FancyPrinter fancy = new FancyPrinter();
>BasePrinter baseReference = fancy;
>
>fancy.Print(); // Fancy
>baseReference.Print(); // Base
>```




