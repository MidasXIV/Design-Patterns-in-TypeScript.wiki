<p>
  <h1 align="center">Repository Pattern</h1>
</p>

> The Repository Pattern is an encapsulation of **classes** which are responsible for the **data access logic** of your application. Implementing a Repository Pattern helps us write cleaner controllers with only a **single responsibility** thereby allowing us to decouple the logic of fetching / persisting our data from our controllers.

##### Repository pattern are often described as modification of a Façade pattern, this is because similar to a façade pattern implementation the repositories created using the repository patterns return an object that provide a simplified interface to a larger body of code, which in our case is to perform complex data access logic ( such as perform validation on incoming data to be stored in database, create if entry doesn't exist etc. ) and also retrieval of database objects.

***

### The easiest way to understand the intent of the Adapter pattern is to look at how controllers are generally written.

> Before we get to common controller implementations lets discuss common Jargons I encountered while trying to understand the pattern myself;
>   * What exactly is a **Controller** ? We can think of a Controller as a piece of code that executes when we reach an API endpoint; for example it is the function that executes when we make a GET request to a `https://our-api.com/domainObject/{id}` to fetch a domainObject (could be your Product, User etc. ) by Id.
>
>  * What do you mean a **Repository** ? We can think of Repository as an encapsulation of functions which handle the fetching and persisting of our DomainObjects. A repository is a class which handles all of CRUD responsibilities and also validation often referred as persistence.

The intent of the repository pattern is to move the resposibility of how to interact with our data from our controllers to our repositories. 

Let's say you wanted to use a method or a subroutine that someone else has written because it performs some function that you need, but you cannot incorporate the routine directly into your program;

As it maybe a third party software so you cannot make changes to their code and also you don’t want to solve the problem by changing your existing code. 

Or simply the interface or the way of calling the routine is not exactly consistent or equivalent to the way that is related objects need to use it.

***

### Steps to implementing the adapter pattern. 

> **AGENDA** : The Adapter pattern allows otherwise incompatible classes to work together by converting the interface of one class into an interface expected by the clients. 

1. First we **identify the component(s)** that want to be accommodated (i.e. **the client**), and the component that needs to adapt (i.e. **the adaptee**).

2. Then **identify the interface** that the client requires.

3. **Design a adapter/wrapper class** that can match the adaptee functions to the client's requirements.

4. The **adapter/wrapper** class "**has a**" instance of the **adaptee class**.

5. The **adapter/wrapper** class "**maps**" the client interface to the **adaptee interface**.

6. The client uses the **new** interface.

***

### Types of Adapter Pattern

There are actually two types of Adapter patterns:

1. **Object Adapter pattern** : 
  * The **composition** approach or the "**has a**" approach to implementing the adapter pattern. 
  * In this approach the adapter/wrapper class relies on one **object** of the **adaptee class**. 
  * So when a **adapter/wrapper class** object is **instantiated**, it must **instantiate a corresponding** **adaptee class** object. Anything the adapter/wrapper object is told to do will get **passed** to the **adaptee class** object.

2. **Class Adapter pattern** : 
  * The **inheritance** approach or the "**is a**" approach to implementing the adapter pattern. 
  * In this approach we create a new class which **derives publicly** *from* our **abstract class** to define it's interface and **derives privately** *from* our **existing class** to access it's implementation.
  * So in simpler terms **unlike** the **Object Adapter pattern** which creates an object of the adaptee class and simply passes any function invocation to the adaptee class object, the **Class Adapter pattern** since it **extends/derives** from the adaptee class it is able to call the methods of the adaptee class from within it's new interface. (basically call adaptee class methods from it's own custom methods without an object.)

***

<h3 align="center">When to use Adapter pattern over <b>other patterns</b></h3>

<h5 align="center">
When there's <b>preexisting</b> classes. (client and adaptee class)<br>
When there's a client class-interface the adapter must be designed to.
</h5>

<h6 align="center">To keep this article very simple and concise I'll try not to overload the article with other patterns.But at a very high level the <b>Facade</b> and the Adapter pattern seem similar. As they both have preexisting classes and at a high level we do create a wrapper class.<br>
But ultimately what you should keep in mind A Facade simplifies an interface while an Adapter converts a preexisting interface into another interface.<br>
More about Facade pattern in the next articles.</h6>

***


References

* https://khalilstemmler.com/articles/typescript-domain-driven-design/repository-dto-mapper/
* https://khalilstemmler.com/articles/tutorials/dependency-injection-inversion-explained/
