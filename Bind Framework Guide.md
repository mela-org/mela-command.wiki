The bind framework is the other big part of *mela-command* and probably the reason why you are reading about this project in the first place. This guide is an introduction to the framework and its standard library.

Just like in the core framework guide, we're going to write a small CLI application, this time a more complex one: a little file explorer and manager.

## Prerequisites

It is assumed you know the basics of *mela-command*, i.e. the core framework. Everything that is already explained in the [core framework guide](Core-Framework-Guide) will not be repeated here.

To try along with this code, you need to include `mela-command-provided` (the bind framework standard library) in your project. For Gradle/Maven setup, see [here](Setup).

## Commands

Unlike in the core framework, command classes using the bind framework need not implement `CommandCallable`.  In fact, command classes can be pretty much anything.

This is because the bind framework uses annotations instead of type hierarchies. Each command method - which there can be any amount of per class - needs to be annotated with the `@Command` annotation.

Just like in the other guide, let's start with a version command. This time though, we're going to group it together with the exit command in one class.

```java
public class ApplicationCommands {

  private static final String VERSION = "1.0.0";

  @Command(
      labels = {"version", "v"},
      desc = "Displays the version of the application",
      help = "Simply type \"version\" or \"v\".",
      usage = "[version|v]"
  )
  public void displayVersion(@Remaining String ignored) {
    System.out.printf("Current version is: %s%n", VERSION);
  }

  @Command(
      labels = {"exit", "bye"},
      desc = "Exits the application",
      help = "Type \"exit\" and the programme will stop.",
      usage = "[exit|bye]"
  )
  public void exit(@Remaining String ignored) {
    System.out.println("Goodbye");
    System.exit(0);
  }
}
```

The `@Command` annotation has the exact same parameters as the contructor of `CommandCallableAdapter`, just that "description" is shortened to "desc". Every parameter also has a default value. For the labels, it's an empty array (again, that means that the command is the default command of a group and can be called by its group name), for the information parameters, it's the empty String, which is semantically equivalent to `null` in the core framework. The reason why they're empty rather than `null` is that annotations don't permit `null` values.

You can see an odd thing, if you look at the method declarations. They both have a parameter that's never used.

This is because argument parsing works differently for the bind framework. In the core framework, the arguments are passed directly to the command and you can decide what to do with them. This is not the case in the bind framework, where the framework handles the arguments. In the other guide, we just didn't use the arguments. In this one however, if we were to declare the methods with no parameters, the result would be different, because the bind framework throws an exception if any arguments are left unused. Otherwise, user input could possibly be ignored silently. 

This means that to make a command that "doesn't care" about any additional arguments and just ignores them, we need to declare a parameter that consumes all arguments that are left. The bind framework standard library provides the `@Remaining` annotation, which does exactly that by passing all remaining arguments combined to the mapper for the parameter. The mapper in our case simply consumes the next String. The result of this is that no arguments are left and no exception is thrown, no matter how many arguments are provided.

## Example CLI Commands

The file explorer should support the following commands:

- `version` - displays the version of the application

- `cd <directory>` - changes the working directory (by resolving the given one against it)

- `list <directory>` - lists all files and directories in the given directory or if no directory is given, in the current directory.

- `file` commands:

  - `create <file>` - creates an empty file with the given name + its parent directories if they don't exist

  - `show <file>` - displays the content of a file in plain text

  - `edit <file> <text>` - edits the given file, replacing all of its content with the given text

  - `delete <file>` - deletes the given file or directory

  - `move <from> <to>` - moves the "from" file or directory to the "to" file or directory

- `help <command>` - displays general help or information about the given command

## CLI Command Loop

We are going to use a similar loop as in the core framework guide. Still, a few things are different this time.

```java
Scanner scanner = new Scanner(System.in);
Path workingDirectory = Paths.get(".").toAbsolutePath().normalize();
CommandContext context = CommandContext.create();
context.put(Path.class, "working", workingDirectory);
while (true) {
  System.out.printf("%s > ", context.get(Path.class, "working")
      .orElseThrow(AssertionError::new));
  String command = scanner.nextLine();
  try {
    dispatcher.dispatch(command, context);
  } catch (UnknownCommandException e) {
    System.out.println("Unknown command. Use \"help\" for help.");
  }
}
```

For the first time, there is a real usage for `CommandContext`. In this case, we reuse a single instance to keep track of the current working directory. At the beginning, it's just going to be the directory in which the application was started (`.`). We always want to use it as an absolute path and without any "special" names like `.` for current directory or `..` for parent directory, so we call `toAbsolutePath()` and `normalize()` in succession.

The working directory is stored in the `CommandContext` using the type:key combination of `Path.class` and `"working"` . This will later be important to resolve user inputted paths.

## Bindings

Before we continue, we should probably clear up some questions about the basic idea behind the bind framework.

The bind framework is, as the name indicates, based on so-called bindings. To show what this means, let me give you a command example:

```java
@Command(...)
@Requires(permission = "user.ban")
public void ban(

  @Context("server") Server server,

  @Flag("-time") @Default("1y") Duration time,

  User target,

  @Maybe String reason

) {

  server.ban(target, time);

  target.sendMessage("You have been banned.");

  if (reason != null) {

    target.sendMessage("Reason: " + reason);

  }
}
```

This is just a hypothetical command, the APIs used are made up.

Now, when the bind framework encounters this method, it recognises that it's a command method (because of the annotation) and now has to figure a few things out:

1. Possible command interceptor bindings. `CommandInterceptor`s use annotations that target the command method. For each method annotation, mela checks whether there is a binding to a `CommandInterceptor` instance. If so, that interceptor will be run before each time the command is executed. `@Requires` in this example could be bound to an interceptor that checks whether the executor has the permission "user.ban" and otherwise would throw an exception.

2. The parameters. Those are the most important part, because they define how the arguments are parsed. Each parameter can (optionally) be annotated with `@Description` for a parameter description and `@Name` for a parameter name. If no description is provided, it will default to `null`, if no name is provided, it will default to the name of the parameter as declared in the class file. Both of those are built-in and can be used for further information in help commands, for example. Apart from that, the bind framework also checks for two additional things:

   1. Parameter type bindings. Each parameter type needs to have an appropriate `ArgumentMapper` binding, otherwise mela does not know how to parse and map the argument and therefore throws an error. In this case, there would need to be a binding for `Duration`, `User` and `String` (technically for `Server` too, but since it's a value present in `CommandContext`, i.e., that needs no mapping, the standard library circumvents this requirement). No type has a built-in binding, not even `String`. The most common bindings that are often reused across projects are implemented in the bind framework standard library (aka the provided module).

   2. Possible mapping interceptor bindings. Each parameter and each parameter type (yes, there is a difference, it will be elaborated on later) may have any amount of `MappingInterceptor`s applied. Like `CommandInterceptor`s, they are bound to annotations and can be used for various purposes. They have one method to verify their application (e.g. to check whether the annotated type is supported by the interceptor) and two methods, one that is run before and another that is run after an argument was mapped. Those methods can be used to change input arguments (like `@Default` or `@Flag`), to ignore errors, missing arguments and/or directly set a value (like `@Maybe` or `@Context`) or to validate mapped arguments (like `@Range` or `@Match`, neither of which are used here though).

All of these bindings are bundled in one class: `CommandBindings`. You can create an instance of `CommandBindings` by using the builder or merging existing bindings. The standard library bindings can be acquired via `ProvidedBindings.get()`. 

For the moment, we'll only use the standard library bindings and add more as we progress in writing the commands.

## Group Compiling

We are still going to keep using the structures of the core framework. For that reason, we need to use a `CommandCompiler` that transforms or bind framework command objects to `CommandCallable`s.

The only compiler that is currently available for the bind framework is `MethodHandleCompiler`, which produces `CommandCallable`s that call our command methods using java [MethodHandles](https://www.baeldung.com/java-method-handles).

Again, we're going to start by only using the standard library bindings:

```java
CommandBindings standardLibrary = ProvidedBindings.get();
CommandCompiler compiler = MethodHandleCompiler.withBindings(standardLibrary);
```

After this, group building almost remains the same:

```java
CommandGroup root = ImmutableGroup.builder()
    .add(new ApplicationCommands())
    .add(new HelpCommand())
    .add(new ListCommand())
    .add(new CdCommand())
    .group("file", "f")
      .add(new FileCommands())
    .root()
    .compile(compiler);
```

The only different thing is that we don't use `build()` anymore, since it only works for direct core framework interaction. Instead, we compile the group now using the compiler we just created.


