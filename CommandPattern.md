<p>
  <h1 align="center">Command Pattern</h1>
</p>

> The Command pattern creates objects to represent actions or requests, separating the sender from the performer of the action. This separation enhances flexibility in customization and supports features like queuing of actions and undo/redo functionality. It simplifies code, promotes reusability, and enables advanced features in applications.

***

### The easiest way to understand the intent of the Command pattern is to look at examples of where it is useful.

**Example Scenario: Discord Bot Command Handling**

Imagine you're the creator of a popular Discord bot that adds exciting features to servers. Users interact with your bot by sending messages, and you want to enhance their experience by introducing a range of slash commands, each triggering a specific action. To achieve this, you decide to apply the Command pattern.

In this scenario, the Command pattern becomes a powerful tool for efficiently managing and executing user requests. Here's how it unfolds:

**1. Command Objects for User Actions:**
You define command objects for each distinct action your bot can perform. For instance, you create command classes like GreetCommand, PlayMusicCommand, FetchDataCommand, and so on. Each command class adheres to a common Command interface, requiring the implementation of an execute/run() method.

**2. Bot Interaction with User Inputs:**
When users send messages to the Discord server, your bot's command handling system processes the messages. It detects if a message contains a slash command (e.g., "/greet," "/play," "/fetch"), indicating the user's intended action.

**3. Command Execution:**
Upon identifying a command in the user's message, the bot's command handling system instantiates the corresponding command object. For example, if the user types "/greet," the system creates an instance of the GreetCommand class.

**4. Execution and Response:**
The bot executes the command by invoking its execute() method. This method performs the specific action associated with the command. For instance, the GreetCommand might send a friendly greeting to the user's server.

**5. Flexible Extension and Maintenance:**
New command classes can be added easily as your bot's capabilities expand. Whether it's introducing mini-games, searching the web, or managing server settings, each command is encapsulated within its class, promoting a clean and modular codebase.

**6. Scalability and User Experience:**
As your bot's functionality grows, the Command pattern ensures that the addition of new features doesn't complicate the overall structure. Each command is a self-contained unit, promoting code reusability and easing the integration of user-requested actions.

**7. Undo/Redo and User Interaction:**
By maintaining a history of executed commands, you're not only able to fulfill user requests but also provide undo and redo functionality. Users can reverse previous actions or reapply them, enhancing their interaction with your bot.

In summary, the Command pattern empowers your Discord bot to handle user interactions seamlessly and dynamically. It encapsulates user actions as distinct command objects, simplifying the management of bot functionalities and allowing for easy expansion and enhancement. Whether it's welcoming users, playing music, or retrieving data, your bot's command handling system efficiently translates user intents into meaningful actions.

***

### Steps to implementing the command pattern. 

> **AGENDA** : Create execution of various actions within a software application, by encapsulating these actions as command objects, 

1. **Define the Command Interface**: Create an interface called `Command` that defines the structure and behavior of command objects. This interface should include properties for command names, a help method, and a run method for executing the command.

```typescript
export default interface Command {
  readonly commandNames: string[];
  help(commandPrefix: string): string;
  run(parsedUserCommand: Message): Promise<void>;
}
```

2. Implement **Concrete Command Classes** that implement the `Command` interface. Each class should define its specific command names, a help message, and the logic to execute the command.

```typescript
export class GreetCommand implements Command {
  commandNames = ["greet", "hello"];

  help(commandPrefix: string): string {
    return `Use ${commandPrefix}greet to get a greeting.`;
  }

  async run(message: Message): Promise<void> {
    await message.reply("hello, User!");
  }
}

export class TimeCommand implements Command {
  commandNames = ["time"];

  help(commandPrefix: string): string {
    return `Use ${commandPrefix}time to get the current time.`;
  }

  async run(message: Message): Promise<void> {
    const now = new Date();
    await message.reply(`${now.getHours()} : ${now.getMinutes()}`);
  }
}
```

3. Create an **Invoker** or in our case Command Registry, set up a command registry to manage and map user commands to their corresponding command objects. This registry will aid in command execution and help provide consistent responses to users.

```typescript
export class CommandRegistry {
  private commands: Map<string, Command> = new Map();
  private history: Command[] = [];

  run(command: Command): void {
     command.run();
     this.history.push(command);
  }
}

```

4. Create a **Client** in your application's logic, parse user input (e.g., messages or user commands) and use the command registry to retrieve and execute the corresponding command.

```typescript
const registry = new CommandRegistry();

const greetCommand = new GreetCommand();
const timeCommand = new TimeCommand();

registry.run(timeCommand);
registry.run(greetCommand);
```

***

<h3 align="center">When to use Command pattern over <b>other patterns</b></h3>

The decision to use the Builder pattern over other patterns depends on the specific requirements and constraints of your project. While the Builder pattern is valuable in certain scenarios, there are situations where it may be a better choice compared to other patterns:

1. **Builder vs. Telescoping Constructors (Anti-Pattern)**:
   - Use Builder when you have a class with multiple optional parameters or configurations that can lead to confusing and error-prone telescoping constructors.
   - Telescoping constructors become unwieldy as the number of parameters increases, whereas the Builder pattern provides a more structured and readable way to initialize objects.

2. **Builder vs. Factory Method**:
   - Use Builder when you need to create complex objects with multiple configurable attributes or parts.
   - Factory Method is more suitable when you want to delegate the responsibility of object creation to subclasses, providing a way to create different types of related objects.

3. **Builder vs. Prototype**:
   - Use Builder when you want to construct complex objects step by step, specifying different attributes and configurations during the construction process.
   - Prototype is more suitable when you need to create copies of existing objects efficiently, especially when the creation process is resource-intensive.

4. **Builder vs. Abstract Factory**:
   - Use Builder when you need to create complex objects with a specific configuration.
   - Abstract Factory is more suitable when you want to provide an interface for creating families of related or dependent objects, adhering to a common theme.

5. **Builder vs. Singleton**:
   - Use Builder when you want to construct multiple instances of a complex object with various configurations.
   - Singleton is used to ensure that a class has only one instance and provides a global point of access to that instance.

6. **Builder vs. Decorator**:
   - Use Builder when you want to construct a complete object with various attributes and configurations.
   - Decorator is more suitable when you want to dynamically add responsibilities or behaviors to objects without altering their structure.

In summary, use the Builder pattern when you need to create complex objects step by step, with multiple configurable attributes or parts. The Builder pattern excels in scenarios where the construction process involves a combination of parameters, optional settings, and a clear separation between object construction and representation. While other design patterns also address object creation and initialization, the Builder pattern's focus on gradual and controlled construction makes it a valuable choice in specific situations.

