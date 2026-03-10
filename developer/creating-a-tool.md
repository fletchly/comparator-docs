---
description: Define and register your first tool
icon: clone-plus
metaLinks:
  alternates:
    - https://app.gitbook.com/s/R5a5vQthrOstajUMguZ2/developer/creating-a-tool
---

# Creating a Tool

## Defining a tool

Tools are defined by annotating a function with `@ToolFunction` and its parameters with `@ToolParameter`, then passing it to the `tool()` builder:

```kt
import io.fletchly.comparator.annotation.ToolFunction
import io.fletchly.comparator.annotation.ToolParameter
import io.fletchly.comparator.tool.tool

@ToolFunction(name = "add_numbers", description = "Adds two numbers")
fun addNumbers(
  @ToolParameter(description = "First number to add") int1: Int, 
  @ToolParameter(description = "Second number to add") int2: Int
): Int = int1 + int2

val addNumbersTool = tool(::addNumbers)
```

{% hint style="warning" %}
**Careful**

All tool handlers are executed from an asynchronous context (off the server's main thread). While this ensures that most tool operations are non-blocking, most of the Bukkit API is not thread-safe. This means that if you need to touch the Bukkit API, you will need to ensure you're on the main server thread.&#x20;

The easiest way to do this in Kotlin is to call the plugin scheduler's runTask method, where `plugin` is an instance of your plugin.&#x20;

```kt
plugin.server.scheduler.runTask(plugin, Runnable {
    // your Bukkit code
})
```

For more info, see the [Paper docs](https://docs.papermc.io/paper/dev/scheduler/#scheduling-tasks)
{% endhint %}

A few things to keep in mind:

* If the function is defined as a member of a class, it must be passed as a bound reference (`instance::method`) rather than an unbound one (`ClassName::method`)
* The function's return type must be non-nullable and serializable - annotate data classes with `@Serializable`&#x20;
* Supported parameter types are `String`, `Int`, `Long`, `Float`, `Double`, `Boolean`, and `List` of any of those

If you want to restrict a `String` parameter to a fixed set of values, use `@AllowedValues`:

```kt
@ToolFunction(name = "convert_temperature", description = "Converts a temperature to the given unit")
fun convertTemperature(
    @ToolParameter("The temperature value") value: Double,
    @ToolParameter("The unit to convert to") @AllowedValues("celsius", "fahrenheit") unit: String
): Double { ... }
```

## Accessing a tool's context

A special 'tool context' parameter is available for tool functions. To use it, add a parameter of type `ToolContext` to your function. Tool context allows you to access the player that sent the message that invoked the tool.

```kt
@ToolFunction(name = "give_dirt", description = "Gives dirt to the player")
fun giveDirt(
  val toolContext: ToolContext
): String {
  val player = toolContext.bukkitPlayer ?: return "can't give dirt to the console"
  
  plugin.server.scheduler.runTask(plugin, Runnable {
    player.inventory.addItem(ItemStack(Material.DIRT))
  })
  
  return "gave dirt to ${player.name}"
}
```

Here are some important things to note:

* The `ToolContext` parameter does not need the `@ToolParameter` annotation. This parameter is never serialized, meaning that the agent does not have the ability to choose _which player_ to execute the tool for. The tool always runs for the player that invoked it via a message.
* If the tool is not invoked by a player (i.e. via the Console scope), `ToolContext.bukkitPlayer` will be null. Make sure you handle this scenario appropriately.

## Building good tools

The Tool API is intentionally flexible, but that flexibility comes with responsibility. Keep the following in mind when writing tools:

* **Always access players through `ToolContext.`** Never accept a player name or UUID as a parameter. By default, the assistant has no way to look up player identifiers, so it would either behave unpredictably or hallucinate a value entirely. Use `ToolContext` to get the player who actually invoked the tool.
* **Enforce permissions inside tools that perform privileged actions.** If a player would normally need a permission to perform an action, your tool should check for that permission too. The assistant can invoke tools on behalf of any player who has the `comparator.ask` permission, so don't assume the invoking player has the rights to do what the tool does.

## Handling tool errors

Generally, a tool should handle its own errors silently, or at least not output them to sever logs.

If a tool does encounter an error it wants to report back to the model, throw a `ToolException`:

```kt
@ToolFunction(name = "something_risky", description = "Does something risky")
fun lookupPlayer(): SomeData {
    return riskyService.doSomething()
        ?: throw ToolException("Something went wrong", null)
}
```

## Registering a tool

Listen for `ToolRegistrationEvent` and call `registry.register()` with your tool:

```kts
import io.fletchly.comparator.event.ToolRegistrationEvent
import io.fletchly.comparator.tool.tool
import org.bukkit.event.EventHandler
import org.bukkit.event.Listener

class MyPluginListener : Listener {
    @EventHandler
    fun onToolRegistration(event: ToolRegistrationEvent) {
        val myTool = tool(::myToolHandler)
        event.registry.register(myTool)
    }
}
```

Remember to make sure this listener is registered in your plugin's `onEnable()` before Comparator enables and fires the event.

For full usage, be sure to read the [API docs](https://fletchly.github.io/comparator/)
