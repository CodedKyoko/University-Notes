>[!Note] What is Abstraction?
>
>Abstraction means exposing the essential behaviour and information needed by a caller while hiding unnecessary implementation details.
>
>A caller (to the method) should depend on what an operation does, not *how* it does it,

>[!Example]
>
>A caller needs an operation, such as export (for a pdf).
>- The caller should not need to build the pdf's bytes
>- It should not need to know how the pages are eranged
>- Those details can remain with the exporting class

C# Provides tools that help with abstraction:
- Access modifiers hide internal members
- public methods expose useful operations
- [[Abstract Classes]] share state and behaviour while *forcing* specialisation
- [[Interfaces]] describe a capability independently of a hierarchy
Abstraction is broader than just the `abstract` keyword.



