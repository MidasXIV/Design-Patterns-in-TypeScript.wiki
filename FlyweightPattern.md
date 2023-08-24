<p>
  <h1 align="center">Flyweight Pattern</h1>
</p>

> The Flyweight design pattern is a structural pattern that focuses on optimizing memory usage by sharing common data among multiple objects. It's used when you have a large number of similar objects that can share certain parts of their state, effectively reducing the memory footprint of your application.

The essence of the Flyweight pattern is all about **sharing**. When you have a lot of similar objects that have parts that can be shared among them, the Flyweight pattern helps you save memory by storing those shared parts separately. This way, you create the heavy parts only once and reuse them for multiple objects. It's like having a bunch of LEGO pieces that you use to build different structures without making duplicates of the same piece. Remember, if you notice a situation where objects have common parts that can be shared, the Flyweight pattern can be a smart way to make your program more efficient.

***

### The easiest way to understand the intent of the Chain of Responsibility pattern is to look at examples of where it is useful.

Imagine an organization where employees can submit leave requests, and these requests need to be approved at different levels of authority. The Chain of Responsibility pattern can be used to model this scenario.

The Flyweight design pattern is beneficial in scenarios where you have a large number of objects that share common properties and can be grouped into intrinsic and extrinsic states. This pattern is useful when you need to conserve memory and reduce the overhead associated with creating and managing many similar objects. Here are some cases where the Flyweight pattern can be beneficial:

1. **Large Number of Objects**: When you need to create a significant number of objects with similar attributes, and the objects can be categorized into intrinsic (shared) and extrinsic (unique) states.

2. **Memory Efficiency**: If the objects have a lot of shared properties or data, using the Flyweight pattern can help reduce memory usage by storing shared data in a centralized way.

3. **Performance Optimization**: The pattern can improve performance by minimizing the overhead of object creation and destruction. This is especially useful in resource-constrained environments.

4. **Stateless Objects**: When the objects don't have any intrinsic state that varies between instances, the Flyweight pattern can be used to share a single instance of the object.

5. **Caching and Reuse**: If the objects are frequently used and the cost of creating them is high, the pattern can help maintain a pool of reusable instances for better performance.

6. **User Interface Elements**: In graphical applications, elements such as icons, fonts, and images can be treated as flyweights. Common properties (like appearance) can be shared, while specific properties (like position) are unique.

7. **Text Processing**: For text editors or word processors, individual characters can be implemented as flyweights. Character shapes and fonts are shared, while the position and formatting are unique.

8. **Game Development**: In video games, reusable objects like particles, bullets, and enemies can be implemented using the Flyweight pattern. Common properties (like graphics) are shared, while specific properties (like position) differ.

9. **Network Communication**: In network-related applications, flyweights can be used to represent network connections or data packets. Shared protocol-related data can be centralized, while connection-specific data is unique.

10. **Database Systems**: When dealing with database records or result sets, shared metadata (like column names) can be treated as flyweights, while record-specific data is distinct.

Remember that the Flyweight pattern is most effective when there is a significant amount of shared data among objects and when the cost of object creation and management is relatively high. If objects don't share much data or if object creation is inexpensive, the benefits of the Flyweight pattern may be less pronounced.

#### How it works
* The client code requests a flyweight object from the flyweight factory, providing it with extrinsic data (such as character position).
* The flyweight factory checks if a flyweight object with the requested intrinsic state (e.g., font type) already exists in its pool.
* If the flyweight object exists, the factory returns it. If not, the factory creates a new flyweight object and adds it to the pool.
* The client uses the flyweight object to render the character, with the extrinsic data provided.

***

### Steps to implementing the Flyweight pattern. 

> **AGENDA** : The chain of responsibility relies on transforming particular behaviors into stand-alone objects called **handlers**. The pattern suggests you link these handlers to a chain, this is done by designing the handler interface such that it has a field for storing a reference to the next handler in the chain. Once we chain these handlers we can streamline processing of the request.
>
> * Provides flexibility to dynamically change the chain or add new handlers without affecting the client code.
> * Supports open/closed principle by allowing new handlers to be added without modifying existing code.

Let's consider a scenario where you're building a video game that involves a lot of trees in a forest. Each tree has its position, size, and type. However, the appearance of the leaves and the trunk's texture can be shared among multiple trees since they're identical.

**Step by Step Approach:**

1. **Identify Similarity:** First, recognize that many trees share common parts, like their leaves and trunk textures. These parts don't need to be duplicated for every tree, which is where the Flyweight pattern comes in.

2. **Divide into Intrinsic and Extrinsic Data:** Divide the tree properties into intrinsic (shared) and extrinsic (unique) data. Intrinsic data is the part that can be shared, like the texture of leaves or the trunk's color. Extrinsic data is unique to each tree, like its position and size.

3. **Create Flyweight Objects:** Create a class for the shared parts of the trees, such as the texture of leaves and trunk. These are the Flyweight objects. They should have methods to modify the intrinsic data and display the part when needed.

4. **Create a Factory:** Implement a Factory or Manager class responsible for creating and managing Flyweight objects. When you need a tree in the game, the factory either retrieves an existing Flyweight object with the required texture or creates a new one if it doesn't exist.

5. **Create Tree Objects:** For each individual tree in the game, create a Tree class that holds both intrinsic and extrinsic data. The intrinsic data (shared parts) is stored by referencing the Flyweight objects created earlier.

6. **Display Trees:** When displaying trees in the game, the Tree objects use their intrinsic data (shared parts) from the Flyweight objects. They combine this with their extrinsic data (position, size) to show the complete tree.

By using the Flyweight pattern in this scenario, you save memory and processing time. The shared parts of the trees are created only once and reused among different trees, reducing memory consumption and improving performance. This approach is especially useful when you have a large number of similar objects with common parts.

***

### Variations of Chain of Responsibility Pattern


***

<h3 align="center">When to use Flyweight pattern over <b>other patterns</b></h3>

