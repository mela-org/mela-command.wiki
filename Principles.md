# Principles and Idioms

Mela has a few core principles that guide its code structure and implementation. Of course, an entire framework can't ever be really perfect; feedback, criticism and suggestions are therefore always welcome.

## Immutability

Every class provided by *mela-command* is immutable and users are encouraged to adapt to this principle as well. It ensures multiple things:

- **Thread safety**. Immutable classes are inherently thread safe and can thus be shared and used among threads without synchronisation.

- **Predictability**. Unpredictable behaviour due to state mutating user interaction is eliminated. E.g. issues that used to  originate in accidentally or unknowingly modifying a returned collection no longer occur.

- **Small APIs**. Yes, technically, immutable classes can have big and bloated APIs as well, but removing all mutators certainly shrinks their size. This goes hand in hand with the third principle.

Actually, the first sentence is not entirely true: there are three classes in mela that are not immutable, `CommandArguments`, `MappingProcess`, `CommandContext`. 

The reason for their mutability is that they are all *defined by* this property. 

The purpose of a `CommandContext` is to be expanded over the course of the command execution chain to make additional information available.

`CommandArguments` on the other hand is a class that only works through consumption. Each mapper consumes arguments - when none are left, everything went right. Implementing this as an immutable class that only ever captures one state of the arguments would be possible but would also make everything more complicated than it needs to be. `MappingProcess` falls in the same category.

## Simplicity and Concision

*mela-command*'s code base is much, much smaller than many of the frameworks it took inspiration from. The average number of lines of code in a core module file is less than 70. That is mainly because its APIs are simple and it does not lose itself in details. And still, it is extremely powerful and can accomplish most, if not all of the tasks similar frameworks can.

The reason for this is that the project has been revised and restructured several times in an entire year of early work, planning and experimenting. This resulted in its unique structure and implementation.

Simplicity and concision also involves sticking to object-oriented programming principles in general. Design patterns of any kind should be used if they contribute to this principle and don't lead to Java enterprise-like code with absurdly large and confusing APIs. Code does not need to be self-explanatory, but it should not be hard to understand after having familiarised oneself with its core ideas and structures.

In short:

- **Keep things simple**. If you feel that something "gets out of hand", take a break, reconsider or even rewrite the feature, if appropriate.

- **Use flat hierarchies**. Even though this is a Java project, complicated and big type hierarchies should be avoided. The focus should be on a more modern and simplistic code design.

- **Don't be lazy**. Making implementations without thinking about the bigger picture is likely to have a negative impact on the entire code.

## Extensibility and Openness

Traditional command frameworks are typically very extensible, not because they explicitely support extensions, but rather because they don't do all that much to begin with. *mela-command* follows a different idea of extensibility: APIs for all possible kinds of extensions should be provided. This means of course that *some* restrictions need to be enforced, but generally speaking, almost anything should be possible.

In detail, that means you need to consider each step where a user might expect or want different behaviour - and should seek to make this behaviour available or open for implementation. Furthermore, this also means that decoupled systems should be the ultimate goal. Things that do not inherently belong together should not directly depend on each other so that switching implementations becomes easy. 

The smaller the decoupled systems, the better, because it implies that more code can be reused across different implementations. An example in the core module would be the `GroupAssembler` interface, which is applicable to any group implementation.

In short:

- **Find the middle between a restrictive framework and a lack of guidance**. Allow as much freedom in features as possible, but don't leave users alone with their implementation either.

- **Follow the Dependency Inversion Principle**. Use open interfaces rather than implementations to depend your code on. This allows for decoupling.

- **Consider possible variations or different directions of your implementations**. Always try to design your code in a way that any user can fulfill their requirements if they are not met by the standard implementations.

## Common Idioms

There are some common patterns that the entirety of *mela-command* sticks to for consistency:

- **Factory methods**. Objects from the core and bind module are created using static factory methods rather than constructors. Still, some have a package-private constructor to support Guice constructor injection.

- **Exceptions instead of return values**. *mela-command* generally never uses return values to indicate whether something has gone right or wrong. It embraces the usage of exceptions instead




