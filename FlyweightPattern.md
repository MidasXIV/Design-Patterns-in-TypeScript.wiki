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

1. **Chain Can Break:**
   In this variation, the primary goal is to ensure that the event or request goes through all the handlers in the chain. If a handler decides that it cannot handle the event (e.g., it rejects the event based on certain conditions), the chain is broken, and the event does not proceed further in the chain. This variation is useful when you want the event to follow a strict sequential path through the handlers.

   For example, consider a purchase approval process. The chain of handlers consists of different levels of authority, such as team leads, managers, and executives. If any handler in the chain rejects the purchase request, the approval process is halted, and the request is not forwarded to higher levels of authority.

2. **Non-Breaking Chain:**
   In this variation, the primary objective is to ensure that the event is processed by each handler in the chain, regardless of whether a handler rejects the event or not. Each handler performs its specific processing on the event, and the chain continues to the next handler in sequence. The idea here is to provide a uniform processing experience for each handler without breaking the chain.

   For instance, consider a logging system where events are passed through different logging handlers. Even if one handler determines that it cannot log the event due to a specific condition, the event still proceeds to subsequent handlers for their logging activities.

3. **Exclusive Handler Execution:**
   This variation focuses on a scenario where only one specific handler from the chain is allowed to execute the request. The chain of handlers may consist of various handlers, but only one handler is chosen to process the request based on certain criteria. Once the appropriate handler is found, it exclusively handles the event, and the chain is terminated.

   A real-world example could be a network communication system where incoming data packets need to be processed by a specific protocol handler based on the packet type. Once the suitable protocol handler is identified, it processes the packet according to the protocol's requirements.

These variations offer flexibility in how the Chain of Responsibility pattern can be applied based on the requirements of your system. Depending on the context, you can choose whether the chain should break, continue non-breaking, or select a specific handler for exclusive execution of the request. Each variation caters to different scenarios and use cases, allowing you to design a chain of handlers that suits your specific needs.

***

### Advantages Over Conventional if-else / switch Statements:

1. **Open/Closed Principle:**
   The Chain of Responsibility pattern follows the Open/Closed Principle by allowing new handlers to be added without altering existing code. In contrast, adding new cases to if-else or switch statements can lead to changes in the existing code, violating this principle.

2. **Enhanced Flexibility:**
   The pattern offers greater flexibility by enabling the creation of complex, flexible, and dynamic chains of handlers. This is particularly useful in scenarios with intricate decision-making logic.

3. **Reduced Code Duplication:**
   The Chain of Responsibility pattern reduces code duplication by centralizing the handling logic within the handlers. This prevents the need to repeat similar conditional statements in multiple parts of the codebase.

4. **Simplification of Client Code:**
   Client code becomes cleaner and easier to read since it only needs to send the request to the first handler in the chain, without worrying about the details of each handler.

5. **Scalability and Reusability:**
   The pattern scales well as the number of handlers increases. It allows you to reuse existing handlers in different chains, enhancing code reusability.

6. **Easier Maintenance:**
   Changes to the handling logic can be isolated within individual handlers, reducing the risk of introducing bugs or affecting other parts of the application.

Overall, the Chain of Responsibility pattern provides a more modular, flexible, and maintainable solution compared to both other design patterns and the traditional if-else or switch statement approach. It's particularly advantageous in scenarios where there is a need for multiple processing steps, complex decision-making, or a potential for future changes in the handling logic.

<h3 align="center">When to use Flyweight pattern over <b>other patterns</b></h3>

