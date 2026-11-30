---
icon: book-open
---

# Examples

#### **Context Diagram / Level 0 DFD Example**

The following is a video game requiring a login and connects to an online service.

The player could send data such as “Login Details” or “Game Input” to the game system, while the game system could send data such as “Game Display” or “Game Results” back to the player.

An online service may send palyer data to the game system, and the game system will share game data with the online service.

<figure><img src="https://1678667815-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FfhjLkhyTe1IYhZcpt4nX%2Fuploads%2FrvL6Twc1Bfa0OFXqLE2I%2Fimage.png?alt=media&#x26;token=6ecf3b52-1f5b-4daf-83b9-d945d7a109c8" alt=""><figcaption></figcaption></figure>

A context diagram is useful as the starting point for developing a more detailed DFD. The **Level 1 DFD** expands the single process from the context diagram into the major processes within the system and can also show data stores. The external entities and major data flows shown in the context diagram should remain consistent when the system is expanded into the Level 1 DFD.



### Level 1 DFD Example

The following is a video game requiring a login and allows the player to save their game progress.

The player sends **Login Details** to the **Manage Player** process, which accesses **Player Data** stored in the **Player Data** data store. The player also sends **Game Input** to the **Manage Gameplay** process, which uses the player data to produce **Game Display** and **Game Results** for the player.

When the player makes progress, **Game Progress** is sent to **Save** **Game**, which stores the information in the **Saved Games** data store. Saved game data can also be retrieved and sent back to **Manage Gameplay** when the player loads a saved game.

<figure><img src="https://1678667815-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FfhjLkhyTe1IYhZcpt4nX%2Fuploads%2FHLZs1NAkPTgmtbihKK2c%2Fimage.png?alt=media&#x26;token=0b5f8c55-7f5e-4b1b-b6e2-139b4f207b1a" alt=""><figcaption></figcaption></figure>

### Interpreting a DFD

When interpreting a DFD, you should carefully consider what each element represents and whether the direction of each data flow makes sense.

{% hint style="warning" %}
### Common Mistake

A common mistake is to treat an action as though it were data. “Open Inventory” is an action, while “Inventory Request” or “Inventory Data” describes information that could appropriately be represented as a data flow.
{% endhint %}

You should also be able to distinguish between a process that handles information and a data store that retains information.
