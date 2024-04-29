<p>
  <h1 align="center">Factory Pattern</h1>
</p>

> The Factory Pattern is a **creational design pattern** that means it's a type of design pattern that deals with the creation of objects. It helps to decouple the creation logic of classes to the class that decides which class to be instantiate. It has one popular variant called the **Abstract Factory Pattern** which similar to the factory pattern also helps in creating objects, it provides a way to create families of related or dependent objects, It allows you to create objects without specifying the concrete classes. 
>
> A common description of the factory pattern is "The Factory Pattern is a creational design pattern that provides an interface for creating objects in a superclass, but allows subclasses to alter the type of objects that will be created."
>
> What this means is The abstract Factory class has methods (**provides an interface**) that need need to be implemented via the classes that implement it (**called subclasses**), but the objects of those classes are different, thereby altering the type of objects that will be created.
> In general, both patterns provide a way to decouple the creation of objects from the specific classes of objects. The Factory Pattern is useful when you need to create objects of different classes, while the Abstract Factory Pattern is useful when you need to create families of related objects.

In essence, the Factory pattern is used to loosen the coupling between code that decides which object should be created from the code that does the object creation. It's a pattern that helps you create objects in a way that's flexible, reusable, and maintainable.

***

## The easiest way to understand the intent of the Factory pattern is to look at examples of where it is useful or is used.

***

## Steps to implementing the said pattern in typescript.

***

### How it works

***
## Variants
<p>
  <h1 align="center">Abstract Factory Pattern</h1>
</p>



## When to use the said pattern over other patterns similar to it.