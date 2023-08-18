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

Here are a few design patterns that are similar to the Command pattern, along with explanations of when to use the Command pattern over each of them:

1. **Observer Pattern:**
   - Observer Pattern is used to establish a one-to-many dependency between objects, where changes in one object trigger updates in dependent objects.
   - Use Command Pattern over Observer Pattern when you need to encapsulate and manage actions or behaviors associated with user commands, especially when undo/redo and parameterization are essential.

2. **Strategy Pattern:**
   - Strategy Pattern defines a family of interchangeable algorithms, allowing clients to switch between different strategies without altering their code.
   - Use Command Pattern over Strategy Pattern when you want to encapsulate user actions as distinct objects, enabling undo/redo and command history management.

3. **Template Method Pattern:**
   - Template Method Pattern defines the structure of an algorithm and lets subclasses implement specific steps of that algorithm.
   - Use Command Pattern over Template Method Pattern when you need to encapsulate and manage user actions with more flexibility, allowing for dynamic execution and parameterization.

4. **Chain of Responsibility Pattern:**
   - Chain of Responsibility Pattern establishes a chain of objects that can process incoming requests, with each object in the chain having the ability to either handle the request or pass it to the next object.
   - Use Command Pattern over Chain of Responsibility Pattern when you want to encapsulate user actions as separate command objects, enabling the execution of specific actions and maintaining command history.

5. **Visitor Pattern:**
   - Visitor Pattern separates an algorithm from the object structure on which it operates, allowing new operations to be added without modifying the classes of the elements.
   - Use Command Pattern over Visitor Pattern when you need to encapsulate user actions as executable commands, providing a way to store, execute, and manage commands.

6. **State Pattern:**
   - State Pattern allows an object to change its behavior when its internal state changes, enabling the object to appear as if it has changed its class.
   - Use Command Pattern over State Pattern when you want to encapsulate and manage user actions as separate command objects, especially when undo/redo functionality is required.

7. **Interpreter Pattern:**
   - Interpreter Pattern defines a grammar for interpreting a language and provides an interpreter to execute the grammar.
   - Use Command Pattern over Interpreter Pattern when you need to encapsulate and execute user actions with parameterization and command history, without the need for language interpretation.

In summary, while these design patterns share some similarities with the Command pattern, the Command pattern is particularly suitable for encapsulating user actions as command objects, supporting undo/redo, parameterization, and history management. It provides a structured approach to managing user interactions in scenarios where user commands need to be treated as first-class objects in the application's design.

