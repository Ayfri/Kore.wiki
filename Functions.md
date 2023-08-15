# Functions

Functions represent reusable pieces of logic callable in a datapack.

Create a function with the `function` builder:

```kotlin
function("my_function") {
	say("Hello world!")
}
```

Then in game, call the function with `/function my_datapack:my_function`.

The `function` builder returns a `FunctionArgument` object that you can reuse to call the function from other functions:

```kotlin
val myFunction = function("my_function") {
	say("Hello world!")
}

function("my_second_function") {
	function(myFunction)
}
```

# Commands

Many common commands have convenience builders like `say`, `teleport`, etc.

For example:

```kotlin
function("commands") {
	say("Hello!") // say command
	teleport(player("Steve"), 100.0, 64.0, 100.0) // tp command
}
```

You can also build raw command strings and execute them:

```kotlin
addLine("say Hello from raw command!")
```

> Note: This is not recommended, but can be useful for commands not yet supported by the DSL, or if you use [Macros](./Macros).

## Available Commands

All commands from the version cited in the [README](https://github.com/Ayfri/Datapack-DSL/README.md) are available.

## Custom Commands

You can pretty easily add new commands by creating your own builders.
For example, imagine you created a mod that adds a new command `/my_command` that takes a player name and a message as arguments.

You can create a builder for this command like this:

```kotlin
import functions.Function

fun Function.myCommand(player: String, message: String) = addLine(command("my_command", literal(player), literal(message)))
```

Then you can use it like any other command:

```kotlin
function("my_function") {
	myCommand("Steve", "Hello!")
}
```

See the code of the repository for more examples.
[Link to `weather` command.](https://github.com/Ayfri/Datapack-DSL/blob/master/src/main/kotlin/commands/Weather.kt)

## Complex Commands

Some commands are more complex and require more than just a few arguments.
For example, the `execute` or `data` commands.

In that case, you can use complex builders that includes all the arguments of the command.
But the syntax may vary depending on the command and you should definitely check the tests to see how to use them.

An example of the `execute` command:

```kotlin
execute {
	asTarget(allEntities {
		limit = 3
		sort = Sort.RANDOM
	})

	ifCondition {
		score(self(), "test") lessThan 10
	}

	run { // be sure to import the run function, do not use the one from kotlin.
		teleport(entity)
	}
}
```

You may also have commands where you can create "contexts", you only call once a function with a lambda, then inside the lambda, the context
is
reused for each call.

An example of the `data` command:

```kotlin
data(self()) {
	modify("Health", 20)
	modify("Inventory[0]", Items.DIAMOND_SWORD)
}
```

# Macros

See [Macros](./Macros).