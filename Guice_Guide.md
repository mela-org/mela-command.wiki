In this guide, we're going to take a quick look at how to use *mela-command* in combination with Google Guice.

## Prerequisites

To understand this guide, you need to have an overview of *mela-command* and you need to know the basics of Guice.

## Registering Commands and Groups

In a normal *mela-command* application, the root group is built using `ImmutableGroupBuilder`, like so:

```java
CommandGroup root = ImmutableGroup.builder()
    .add(new FooCommand())
    .group("bar")
        .add(new BarCommand())
    .parent()
    .build(); // or compile(...) if you use anything other than the core framework
```

With Guice, you can do this in a `Module` using a `CommandBinder`. 

```java
public class CommandModule implements Module {
  @Override
  public void configure(Binder binder) {
    CommandBinder commands = CommandBinder.create(binder);
    commands.root()
        .add(FooCommand.class)
        .group("bar")
            .add(BarCommand.class)
        .parent();
  }
}
```

The `CommandBinder` makes use of a [`Multibinder`](https://github.com/google/guice/wiki/Multibindings) that contributes to a `Set<UncompiledGroup>`. This means that any amount of modules can create their own `CommandBinder` and contribute to that set of uncompiled root groups.

Those uncompiled groups on their own aren't very useful yet. But as soon as you try to inject or obtain an instance of `CommandGroup` from Guice, those uncompiled groups will be compiled using the bound `CommandCompiler`  and merged. It is recommended to keep that default implementation.

The `CommandBinder` also makes a multibinding for the command objects of the type `@Commands Set<Object>`.

## Compiler and Dispatcher

To change the `CommandCompiler` (by default `IdentityCompiler`) or `CommandDispatcher` (by default `DefaultDispatcher`) implementations, you just need to bind them to something else:

```java
binder.bind(CommandCompiler.class).to(MethodHandleCompiler.class); // if you're using the bind framework
binder.bind(CommandDispatcher.class).to(CustomDispatcher.class);
```

## Available Bindings

This means that the following things are bound and can be injected by users:

- `@Commands Set<Object>` - the registered command objects

- `Set<UncompiledGroup>` - the set of all bound root groups in an uncompiled state

- `CommandGroup` - the root group

- `CommandCompiler` - the command compiler

- `CommandDispatcher` - the bound dispatcher

## Bind Framework

The bind framework provides an own kind of Guice module for `CommandBindings` - `CommandBindingsModule`.






