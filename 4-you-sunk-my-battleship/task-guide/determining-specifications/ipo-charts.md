---
icon: book-open
---

# IPO Charts

{% hint style="info" %}
### Learning Intention

Analyse the logic and structure of written algorithms, including:

* determining inputs and outputs

Explore fundamental software development steps used by programmers when designing software, including:

* Determing Specifications
{% endhint %}

{% hint style="success" %}
### Success Criteria


{% endhint %}

An IPO chart describes a process using three stages: **Input**, **Process** and **Output**. It is useful for identifying what information a particular part of a program receives, what the program does with that information, and what result it produces. IPO charts are commonly used during system design because they provide a simple way of planning a process before writing code.

### Input

An input is information provided to the process. In a game, an input could be a player's button press, a selected option, a value retrieved from a data store, or information about an object in the game world.

The important point is that the input is information being provided to the process, rather than simply the physical device that produced it. For example, when a player presses a controller button, the relevant input to the software is the button press or command.

### Process

The process describes what the system does with the input. This might involve calculations, comparisons, searches, updates or decisions.

For example, a game could receive a player's selected character and then check that character's available abilities. The processing is the work the software performs to turn the input into a result.

### Output

The output is the information or result produced by the process. An output could be an updated score, a message, a new position, a changed game state or information displayed to the player.

An output does not have to be something displayed on the screen. It could also be information sent to another part of the program or saved for later use.

### Example: Purchasing an Item in a Game

Consider a game that allows a player to purchase an item:

| Input                            | Process                                                                | Output                                                      |
| -------------------------------- | ---------------------------------------------------------------------- | ----------------------------------------------------------- |
| Item selected                    | Check the item's price against the player's available coins            | Updated inventory                                           |
| Player's current number of coins | If the purchase is valid, update the player's inventory and coin total | <p>New coin total</p><p>Message confirming the purchase</p> |



###
