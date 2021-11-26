**SOLID Principle** : https://www.baeldung.com/solid-principles<br/>
**Brief definition:** https://javatechonline.com/solid-principles-the-liskov-substitution-principle/<br/>
**Liskov Substitution :** https://www.baeldung.com/java-liskov-substitution-principle<br/>
**Difference b/w Design Principles and Design Pattern:** https://www.tutorialsteacher.com/articles/difference-between-design-principle-and-design-pattern

**SRP**: The single responsibility principle is a computer programming principle that states that every module or class should have responsibility over a single part of the functionality provided by the software, and that responsibility should be entirely encapsulated by the class. All its services should be narrowly aligned with that responsibility.
E.g
Martin defines a responsibility as a reason to change, and concludes that a class or module should have one, and only one, reason to be changed (i.e. rewritten). As an example, consider a module that compiles and prints a report. Imagine such a module can be changed for two reasons. First, the content of the report could change. Second, the format of the report could change. These two things change for very different causes; one substantive, and one cosmetic. The single responsibility principle says that these two aspects of the problem are really two separate responsibilities, and should therefore be in separate classes or modules. It would be a bad design to couple two things that change for different reasons at different times.

The reason it is important to keep a class focused on a single concern is that it makes the class more robust. Continuing with the foregoing example, if there is a change to the report compilation process, there is greater danger that the printing code will break if it is part of the same class
**Resource**:https://en.m.wikipedia.org/wiki/Single_responsibility_principle

```java
Substitutability is a principle in object-oriented programming stating that, in a computer program, if S is a subtype of T, then objects of type T may be replaced with objects of type S

Let's do a simple example in Java:

Bad example
public class Bird{
    public void fly(){}
}
public class Duck extends Bird{}
The duck can fly because it is a bird, but what about this:

public class Ostrich extends Bird{}
Ostrich is a bird, but it can't fly, Ostrich class is a subtype of class Bird, but it shouldn't be able to use the fly method, that means we are breaking the LSP principle.

Good example
public class Bird{}
public class FlyingBirds extends Bird{
    public void fly(){}
}
public class Duck extends FlyingBirds{}
public class Ostrich extends Bird{} 
```

## OOA and OOD
Object Oriented Analysis (OOA) is the first technical activity performed as part of object oriented software engineering.<br/>
https://science.jrank.org/programming/ObjectOriented_Design_OOD.html<br/>
https://cybarlab.com/ooa

## Cohesion and Coupling:
https://dare2compete.com/blog/difference-between-cohesion-and-coupling-in-software-engineering