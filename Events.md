## Contents

* [Usage](#usage)
* [Examples](#examples)
  * [Block Break Example](#blockbreak)
  * [Entity Explode Example](#entityexplode)
  * [Async Player Chat Example](#asyncplayerchat)

## Usage
Event snippets are portions of code that execute when a player performs an action, or an automatic process is triggered. An example of this could include Player Chat, Lava Flow, and Server Join.

### List of Event Types

A list of all events can be found on the [Official Spigot Documentation](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/Event.html), below are some different types of event that can be triggered:

* [Block](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/BlockEvent.html)
* [Entity](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityEvent.html)
* [Inventory](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/InventoryEvent.html)
* [Player](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerEvent.html)
* [Server](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/server/ServerEvent.html)
* [World](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/world/WorldEvent.html)

## Examples

### BlockBreak

This code prevents blocks from being broken unless the player has the correct permission.

```lua

events.add("blockBreak", 
  function(event)
    local player = event:getPlayer() -- Gets a player object of the user who broke the block
    if player:hasPermission("block.break") == false then
      player:sendMessage("§cYou do not have permission to break blocks")
      event:setCancelled(true) -- This cancels the event
    end
  end
)
```

### EntityExplode

This code prevents all entities, including creepers, from dealing block damage when exploding. This does not cancel damage dealt to entities - you should use an Entity Damage event for that.

```lua

events.add("entityExplode",
  function(event)
    event:setCancelled(true)
  end
)
```

### AsyncPlayerChat

This should be preferred to the depreciated PlayerChatEvent as it runs asynchronously to the main thread, allowing players to chat even if the server is processing a large WorldEdit, for example.

```lua

events.add("asyncPlayerChat",
  function(event)
    if sender:hasPermission("player.chat") == false then
      sender:sendMessage("§cYou do not have permission to chat.")
      server:broadcast("§f"..event:getPlayer():getName().." failed to send message: §7"..event:getMessage()
    end
  end
)
```