The core framework is the basis for everything in *mela-command*. This guide is an introduction to the basic structures and semantics of the project.

For this purpose, let's write a simple CLI application that has a few fun commands and a few utilities. 

## The Basics

Commands in *mela-command* are defined by the interface `CommandCallable`. This interface has several methods: a few that return information about the command and a `call(CommandArguments, CommandContext)` method that defines what the command actually does when called. The information methods may all return `null`; they are solely there for user convenience (if you want to write a help command, you might want to have access to command description, help messages and so on). The only method ever called by the core framework is `call(CommandArgument, CommandContext)`. 

In most cases, rather than implementing `CommandCallable` directly, it is more convenient to extend the abstract class `CommandCallableAdapter` which implements all of the information methods and only requires you to implement the call method.

For our CLI, here is a command that displays the version of our application:

```java
public final class VersionCommand extends CommandCallableAdapter {

  private static final String VERSION = "1.0.0";
  
  public VersionCommand() {
    super(Arrays.asList("version", "v"), 
        "Displays the version of the application", null, "\"version\" or \"v\"");
  }    
  
  @Override
  public void call(CommandArguments arguments, CommandContext context) {
    if (arguments.hasNext()) {
      System.err.println("This command takes no arguments!")
    } else {
      System.out.printf("Current version is: %s%n", VERSION);
    }
  } 
}
```

Let's walk through the super constructor call there.

- `Arrays.asList("version", "v")` denotes the *labels* of the command, i.e. what someone has to type in order to execute it. The parameter takes any `Iterable<String>`, but note that duplicate labels are erased. It is even possible to provide an empty Iterable, the semantics of that are explained further below.

- `"Displays the version of the application"` is the description String. It should contain a short one-ish-sentence description of the command, but may also be `null` if not required.

- The command help message in this case is `null`. Usually, it would contain a more detailed description and explanation of how to use the command. Because the version is so simple, there is no need for it.

- `"\"version\" or \"v\""` is the *usage* attribute. It should give a quick and concise overview of how to use the command and its syntax. Like the two before, it is also nullable.

This is as simple as it gets. No arguments, no context required.

## The Commands

The application should support the following commands:

- `version` - displays the version of the application

- `fun` 

  - `randomise <text>` - randomises the characters in the middle of a word, e.g. "hello world" -> "hlelo wlord"

  - `leetify <text>` - transforms the given text to leet speak, e.g. "hello world" -> "h3110 w0r1d"

  - `mock <text>` - "mocks" the text like the spongebob meme, e.g. "hello world" -> "hELlO WoRLd"

- `util`

  - `encode <text>` - "encodes" the given text in binary

  - `decode <binary>` - "decodes" the given binary numbers to a string again 

- And finally, a general command that displays all available commands and is executed if any unknown command is typed.

We've already written the `version` command. Let's continue with the setup before writing any of the other commands.

## The Setup

To implement and use the above commands, we need some sort of general structure that allows us to execute commands in the first place.

For this purpose, we are going to use an infinite loop and a `java.util.Scanner`:

```java
Scanner scanner = new Scanner(System.in);
while (true) {
  String command = scanner.nextLine();
  // dispatch command
}
```

Simple enough. To dispatch commands, we need a `CommandDispatcher`. We are going to use the default implementation `DefaultDispatcher`.

Now, creating a `DefaultDispatcher` requires an argument: a `CommandGroup`.

### CommandGroup

Next to `CommandCallable` and `CommandDispatcher`, `CommandGroup` is one of the essential interfaces of *mela-command*. A group is a tree-like structure where each group instance is a node of that structure. Besides any amount of children, each group has a set of `CommandCallable`s and names/identifiers. Their main purpose is to enable "sub commands" - i.e., allowing to write commands that share a common command prefix (like in our example `fun` or `util`) as if they didn't have that prefix. 

As an example, this is what the above command structure would look like:

```
                                   ┌────────────────┐
                                   │ <root> (group) │
                                   └───────┬────────┘
                  ┌───────────────────────┬┴──────────────┬──────────┐
           ┌──────┴──────┐         ┌──────┴───────┐  ┌────┴────┐  ┌──┴───┐
           │ fun (group) │         │ util (group) │  │ version │  │ help │
           └──────┬──────┘         └──────┬───────┘  └─────────┘  └──────┘
     ┌────────────┴┬───────────┐          │
┌────┴────┐  ┌─────┴─────┐  ┌──┴───┐  ┌───┴────┐
│ leetify │  │ randomise │  │ mock │  │ encode │
└─────────┘  └───────────┘  └──────┘  └────────┘
```

The result of this is that although the leetify-command is only labelled `leetify`, it is executed using `fun leetify`, the `encode` command is executed using `util encode` and so on.

Unless you use [Guice](Guice_Guide), `CommandGroup`s are generally created by using an `ImmutableGroupBuilder`, which lets us emulate the structure above:

```java
CommandGroup root = ImmutableGroup.builder()
    .add(new VersionCommand()) // these commands are in the root group
    .add(new HelpCommand())
    .group("fun", "f") // any amount of names possible
      .add(new LeetifyCommand())
      .add(new RandomiseCommand())
      .add(new MockCommand())
    .parent() // goes up one step (in this case, to the root)
    .group("util", "u")
      .add(new EncodeCommand())
    .root() // goes back to the root group from any depth
    .build(); 
```

When you type this code in an IDE, you might notice that the `add(...)` method accepts `Object`, not just `CommandCallable`. This is because of the compile API that provides interfaces to transform generic `Object`s to `CommandCallable`s. As we only use the core framework in this guide and we implement `CommandCallable` directly, no transformation is required. The `build()` method internally calls `compile(new IdentityCompiler())`, which does no more than checking whether the objects we added as commands are instances of `CommandCallable`.

**Important: Before calling `build()` or `compile(...)`, you should go back to the root group (as shown in the snippet), because those methods only consider the current group and its children and would therefore not return the root group otherwise!**

### Command Dispatching

Now we can create a `CommandDispatcher`:

```
CommandDispatcher dispatcher = DefaultDispatcher.create(root);
Scanner scanner = new Scanner(System.in);
while (true) {
  String command = scanner.nextLine();
  dispatcher.dispatch(command, CommandContext.create());
}
```

The dispatch method usually throws an exception if the input cannot be resolved to a command. Here, it is different, because any input can be resolved to the general help command, so no exception will be thrown. You will see why later.

You may also notice that the method takes an additional argument: an instance of `CommandContext`. Let's talk about this parameter a bit more.

### Command Contexts

The `CommandContext` class is used to store arbitrary data that relates to command execution. Without it, *mela-command* wouldn't be generally applicable.

The usefulness of command contexts is easier illustrated when considering usages of mela that relate to other frameworks. Consider a messenger bot that dispatches commands using *mela-command*.  There, the command context can be used to store the user who executed the command, the server and channel it was executed on and other things that are only implied by a command execution, but not actually provided as arguments. It's similar for Minecraft Spigot plugins: the context would typically contain the sender of the command.

Furthermore, contexts are mutable, meaning that attributes can be added before and during the mapping process. This is mainly relevant when using the bind framework, but it also allows the dispatcher to put the parsed command input into the context, for example.

In CLI applications, there is little to no context to worry about, especially in such a small application that doesn't interact with the system any more than printing results to the console. You can see a possible CLI usage of contexts in the [bind framework guide](Bind_Framework_Guide).

But because `CommandContext` serves such an important role in *mela-command*, it should not be forgotten here. Fortunately, it's as simple as putting values in a map and moreover very convenient:

```java
CommandContext context = CommandContext.create();
// most entries follow this recommended pattern: type of the value, generic key (mostly string), value
context.put(int.class, "answer", 42); 
// that makes it easy and type safe to retrieve values
Optional<Integer> value = context.get(int.class, "answer"); // contexts return optionals!
int answer = value.orElseThrow(AssertionError::new);
```

Internally, this type:key combination is realised using a composite key structure. You don't need to use those type-safe methods, as there is also `put(Object, Object)`, but the former is recommended, especially if the value is intended for users to retrieve.


