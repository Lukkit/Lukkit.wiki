Lukkit allows you to hook into the events of Bukkit such as when a block is broken or a player sends a chat message. To register a event you must use the [plugin.registerEvent(event: string, callback: function)](Globals#pluginregistereventevent-string-callback-function) method. The event parameter can be one of the events listed in the [event list](#event-list) or a classpath such as `org.bukkit.player.PlayerJoinEvent`

| Section | Description
| --- | ---
| [Examples](#examples) | Example usage
| [Event list](#event-list) | List of events

# Examples

This method hooks to the BlockBreakEvent event and messages the player that they just broke a block.
```lua
plugin.registerEvent("BlockBreakEvent", function(e)
    e:getPlayer():sendMessage("You broke a break")
end)
```

This next code block is a full plugin example that when the player does the command `/inspect` it puts them into a table then when they break a block it cancels the event and tells the player what block they broke. They can then run the same command again to no longer receive what block they broke.
```lua
-- Imports
material = import("$.Material")
color = newInstance("#.wrappers.ChatColorWrapper", {plugin.getPlugin()})

-- An inspect command with an event to tell what a block is
inspecters = {}

-- Add the command
local inspectCommand = plugin.addCommand({name="inspect"}, function(cmd)
    local sender = cmd.getSender()
    -- Make sure it's a player sending the command
    if not cmd.isPlayerSender() then
        sender:sendMessage(color.DARK_RED:toString() .. "Only players can run this command!")
        return
    end
    -- Go through every inspector and check if any equals this players uuid
    for k,v in pairs(inspecters) do
      if v == sender:getUniqueId() then
            -- Remove them from inspectors and tell them
            table.remove(inspecters, k)
            sender:sendMessage(color.YELLOW .. "You are no longer an inspector")
            return
        end
    end
    -- Else, add them and tell them
    table.insert(inspecters, sender:getUniqueId())
    sender:sendMessage(color.YELLOW .. "You are now an inspector")
end)

-- Add the event
plugin.registerEvent("BlockBreakEvent", function(e)
    -- Go through every inspector and check if any equals this players uuid
    for _,v in pairs(inspecters) do
      if v == e:getPlayer():getUniqueId() then
            -- Tell them the block
            e:getPlayer():sendMessage(color.AQUA .. "That is " .. color.GOLD .. e:getBlock():getType():name())
            e:setCancelled(true)
            break
      end
    end
end)
```

# Event List
This is a list of every event in the current version of Bukkit (1.12.2)

| Section | Description |
| --- | --- |
| [Block](#block)            | Events relating to when a block is changed or interacts with the world. |
| [Enchantment](#enchantment) | Events triggered from an enchantment table. |
| [Entity](#entity)          | Events relating to entities, excluding some directly referencing some more specific entity types. |
| [Hanging](#hanging)        | Events relating to entities that hang. |
| [Inventory](#inventory)    | Events relating to inventory manipulation. |
| [Player](#player)          | Events relating to players. |
| [Server](#server)          | Events relating to programmatic state changes on the server. |
| [Vehicle](#vehicle)        | Events relating to vehicular entities. |
| [Weather](#weather)        | Events relating to weather. |
| [World](#world)            | Events triggered by various world states or changes. |

## Block
Events relating to when a block is changed or interacts with the world.

| Event| Description
| --- | --- |
| BlockBreakEvent | Called when a block is broken by a player. |
| BlockBurnEvent | Called when a block is destroyed as a result of being burnt by fire. |
| BlockCanBuildEvent | Called when we try to place a block, to see if we can build it here or not. |
| BlockDamageEvent | Called when a block is damaged by a player. |
| BlockDispenseEvent | Called when an item is dispensed from a block. |
| BlockEvent | Represents a block related event. |
| BlockExpEvent | An event that's called when a block yields experience. |
| BlockExplodeEvent | Called when a block explodes |
| BlockFadeEvent | Called when a block fades, melts or disappears based on world conditions |
| BlockFormEvent | Called when a block is formed or spreads based on world conditions. |
| BlockFromToEvent | Represents events with a source block and a destination block, currently only applies to liquid (lava and water) and teleporting dragon eggs. |
| BlockGrowEvent | Called when a block grows naturally in the world. |
| BlockIgniteEvent | Called when a block is ignited. |
| BlockMultiPlaceEvent | Fired when a single block placement action of a player triggers the creation of multiple blocks(e.g. |
| BlockPhysicsEvent | Thrown when a block physics check is called |
| BlockPistonEvent | Called when a piston block is triggered |
| BlockPistonExtendEvent | Called when a piston extends |
| BlockPistonRetractEvent | Called when a piston retracts |
| BlockPlaceEvent | Called when a block is placed by a player. |
| BlockRedstoneEvent | Called when a redstone current changes |
| BlockSpreadEvent | Called when a block spreads based on world conditions. |
| CauldronLevelChangeEvent | Called when the water level in a cauldron changes |
| EntityBlockFormEvent | Called when a block is formed by entities. |
| LeavesDecayEvent | Called when leaves are decaying naturally. |
| NotePlayEvent | Called when a note block is being played through player interaction or a redstone current. |
| SignChangeEvent | Called when a sign is changed by a player. |

## Enchantment
Events triggered from an enchantment table.

| Event| Description |
| --- | --- |
| EnchantItemEvent | Called when an ItemStack is successfully enchanted (currently at enchantment table) |
| PrepareItemEnchantEvent | Called when an ItemStack is inserted in an enchantment table - can be called multiple times |

## Entity
Events relating to entities, excluding some directly referencing some more specific entity types.

| Event| Description |
| --- | --- |
| AreaEffectCloudApplyEvent | Called when a lingering potion applies it's effects. |
| CreatureSpawnEvent | Called when a creature is spawned into a world. |
| CreeperPowerEvent | Called when a Creeper is struck by lightning. |
| EnderDragonChangePhaseEvent | Called when an EnderDragon switches controller phase. |
| EntityAirChangeEvent | Called when the amount of air an entity has remaining changes. |
| EntityBreakDoorEvent | Called when an Entity breaks a door |
| EntityBreedEvent | Called when one Entity breeds with another Entity. |
| EntityChangeBlockEvent | Called when any Entity, excluding players, changes a block. |
| EntityCombustByBlockEvent | Called when a block causes an entity to combust. |
| EntityCombustByEntityEvent | Called when an entity causes another entity to combust. |
| EntityCombustEvent | Called when an entity combusts. |
| EntityCreatePortalEvent | Thrown when a Living Entity creates a portal in a world. |
| EntityDamageByBlockEvent | Called when an entity is damaged by a block |
| EntityDamageByEntityEvent | Called when an entity is damaged by an entity |
| EntityDamageEvent | Stores data for damage events |
| EntityDeathEvent | Thrown whenever a LivingEntity dies |
| EntityEvent | Represents an Entity-related event |
| EntityExplodeEvent | Called when an entity explodes |
| EntityInteractEvent | Called when an entity interacts with an object |
| EntityPickupItemEvent | Thrown when a entity picks an item up from the ground |
| EntityPortalEnterEvent | Called when an entity comes into contact with a portal |
| EntityPortalEvent | Called when a non-player entity is about to teleport because it is in contact with a portal. |
| EntityPortalExitEvent | Called before an entity exits a portal. |
| EntityRegainHealthEvent | Stores data for health-regain events |
| EntityResurrectEvent | Called when an entity dies and may have the opportunity to be resurrected. |
| EntityShootBowEvent | Called when a LivingEntity shoots a bow firing an arrow |
| EntityTameEvent | Thrown when a LivingEntity is tamed |
| EntityTargetEvent | Called when a creature targets or untargets another entity |
| EntityTargetLivingEntityEvent | Called when an Entity targets a LivingEntity and can only target LivingEntity's. |
| EntityTeleportEvent | Thrown when a non-player entity (such as an Enderman) tries to teleport from one location to another. |
| EntityToggleGlideEvent | Sent when an entity's gliding status is toggled with an Elytra. |
| EntityUnleashEvent | Called immediately prior to an entity being unleashed. |
| ExpBottleEvent | Called when a ThrownExpBottle hits and releases experience. |
| ExplosionPrimeEvent | Called when an entity has made a decision to explode. |
| FireworkExplodeEvent | Called when a firework explodes. |
| FoodLevelChangeEvent | Called when a human entity's food level changes |
| HorseJumpEvent | Called when a horse jumps. |
| ItemDespawnEvent | This event is called when a Item is removed from the world because it has existed for 5 minutes. |
| ItemMergeEvent	 |  |
| ItemSpawnEvent | Called when an item is spawned into a world |
| LingeringPotionSplashEvent | Called when a splash potion hits an area |
| PigZapEvent | Stores data for pigs being zapped |
| PlayerDeathEvent | Thrown whenever a Player dies |
| PlayerLeashEntityEvent | Called immediately prior to a creature being leashed by a player. |
| PotionSplashEvent | Called when a splash potion hits an area |
| ProjectileHitEvent | Called when a projectile hits an object |
| ProjectileLaunchEvent | Called when a projectile is launched. |
| SheepDyeWoolEvent | Called when a sheep's wool is dyed |
| SheepRegrowWoolEvent | Called when a sheep regrows its wool |
| SlimeSplitEvent | Called when a Slime splits into smaller Slimes upon death |
| VillagerAcquireTradeEvent | Called whenever a villager acquires a new trade. |
| VillagerReplenishTradeEvent | Called when a villager's trade's maximum uses is increased, due to a player's trade. |

## Hanging
Events relating to entities that hang.

| Event| Description |
| --- | --- |
| HangingBreakByEntityEvent | Triggered when a hanging entity is removed by an entity |
| HangingBreakEvent | Triggered when a hanging entity is removed |
| HangingEvent | Represents a hanging entity-related event. |
| HangingPlaceEvent | Triggered when a hanging entity is created in the world |

## Inventory
Events relating to inventory manipulation.

| Event| Description |
| --- | --- |
| BrewEvent | Called when the brewing of the contents inside the Brewing Stand is complete. |
| BrewingStandFuelEvent | Called when an ItemStack is about to increase the fuel level of a brewing stand. |
| CraftItemEvent | Called when the recipe of an Item is completed inside a crafting matrix. |
| FurnaceBurnEvent | Called when an ItemStack is successfully burned as fuel in a furnace. |
| FurnaceExtractEvent | This event is called when a player takes items out of the furnace |
| FurnaceSmeltEvent | Called when an ItemStack is successfully smelted in a furnace. |
| InventoryClickEvent | This event is called when a player clicks a slot in an inventory. |
| InventoryCloseEvent | Represents a player related inventory event |
| InventoryCreativeEvent | This event is called when a player in creative mode puts down or picks up an item in their inventory / hotbar and when they drop items from their Inventory while in creative mode. |
| InventoryDragEvent | This event is called when the player drags an item in their cursor across the inventory. |
| InventoryEvent | Represents a player related inventory event |
| InventoryInteractEvent | An abstract base class for events that describe an interaction between a HumanEntity and the contents of an Inventory. |
| InventoryMoveItemEvent | Called when some entity or block (e.g. |
| InventoryOpenEvent | Represents a player related inventory event |
| InventoryPickupItemEvent | Called when a hopper or hopper minecart picks up a dropped item. |
| PrepareAnvilEvent | Called when an item is put in a slot for repair by an anvil. |
| PrepareItemCraftEvent	 |  |

## Player
Events relating to players.

| Event| Description |
| --- | --- |
| AsyncPlayerChatEvent | This event will sometimes fire synchronously, depending on how it was triggered. |
| AsyncPlayerPreLoginEvent | Stores details for players attempting to log in. |
| PlayerAchievementAwardedEvent	Deprecated | future versions of Minecraft do not have achievements |
| PlayerAdvancementDoneEvent | Called when a player has completed all criteria in an advancement. |
| PlayerAnimationEvent | Represents a player animation event |
| PlayerArmorStandManipulateEvent | Called when a player interacts with an armor stand and will either swap, retrieve or place an item. |
| PlayerBedEnterEvent | This event is fired when the player is almost about to enter the bed. |
| PlayerBedLeaveEvent | This event is fired when the player is leaving a bed. |
| PlayerBucketEmptyEvent | Called when a player empties a bucket |
| PlayerBucketEvent | Called when a player interacts with a Bucket |
| PlayerBucketFillEvent | Called when a player fills a bucket |
| PlayerChangedMainHandEvent | Called when a player changes their main hand in the client settings. |
| PlayerChangedWorldEvent | Called when a player switches to another world. |
| PlayerChannelEvent | This event is called after a player registers or unregisters a new plugin channel. |
| PlayerChatEvent | Deprecated. This event will fire from the main thread and allows the use of all of the Bukkit API, unlike the AsyncPlayerChatEvent. |
| PlayerChatTabCompleteEvent | Called when a player attempts to tab-complete a chat message. |
| PlayerCommandPreprocessEvent | This event is called whenever a player runs a command (by placing a slash at the start of their message). |
| PlayerDropItemEvent | Thrown when a player drops an item from their inventory |
| PlayerEditBookEvent | Called when a player edits or signs a book and quill item. |
| PlayerEggThrowEvent | Called when a player throws an egg and it might hatch |
| PlayerEvent | Represents a player related event |
| PlayerExpChangeEvent | Called when a players experience changes naturally |
| PlayerFishEvent | Thrown when a player is fishing |
| PlayerGameModeChangeEvent | Called when the GameMode of the player is changed. |
| PlayerInteractAtEntityEvent | Represents an event that is called when a player right clicks an entity that also contains the location where the entity was clicked. |
| PlayerInteractEntityEvent | Represents an event that is called when a player right clicks an entity. |
| PlayerInteractEvent | Represents an event that is called when a player interacts with an object or air, potentially fired once for each hand. |
| PlayerItemBreakEvent | Fired when a player's item breaks (such as a shovel or flint and steel). |
| PlayerItemConsumeEvent | This event will fire when a player is finishing consuming an item (food, potion, milk bucket). |
| PlayerItemHeldEvent | Fired when a player changes their currently held item |
| PlayerItemMendEvent | Represents when a player has an item repaired via the Mending enchantment. |
| PlayerJoinEvent | Called when a player joins a server |
| PlayerKickEvent | Called when a player gets kicked from the server |
| PlayerLevelChangeEvent | Called when a players level changes |
| PlayerLocaleChangeEvent | Called when a player changes their locale in the client settings. |
| PlayerLoginEvent | Stores details for players attempting to log in |
| PlayerMoveEvent | Holds information for player movement events |
| PlayerPickupArrowEvent | Thrown when a player picks up an arrow from the ground. |
| PlayerPickupItemEvent | Deprecated. Use EntityPickupItemEvent |
| PlayerPortalEvent | Called when a player is about to teleport because it is in contact with a portal. |
| PlayerPreLoginEvent | Deprecated. This event causes synchronization from the login thread; AsyncPlayerPreLoginEvent is preferred to keep the secondary threads asynchronous. |
| PlayerQuitEvent | Called when a player leaves a server |
| PlayerRegisterChannelEvent | This is called immediately after a player registers for a plugin channel. |
| PlayerResourcePackStatusEvent | Called when a player takes action on a resource pack request sent via Player.setResourcePack(java.lang.String). |
| PlayerRespawnEvent | Called when a player respawns. |
| PlayerShearEntityEvent | Called when a player shears an entity |
| PlayerStatisticIncrementEvent | Called when a player statistic is incremented. |
| PlayerSwapHandItemsEvent | Called when a player swap items between main hand and off hand using the hotkey. |
| PlayerTeleportEvent | Holds information for player teleport events |
| PlayerToggleFlightEvent | Called when a player toggles their flying state |
| PlayerToggleSneakEvent | Called when a player toggles their sneaking state |
| PlayerToggleSprintEvent | Called when a player toggles their sprinting state |
| PlayerUnleashEntityEvent | Called prior to an entity being unleashed due to a player's action. |
| PlayerUnregisterChannelEvent | This is called immediately after a player unregisters for a plugin channel. |
| PlayerVelocityEvent | Called when the velocity of a player changes. |

## Server
Events relating to programmatic state changes on the server.

| Event| Description |
| --- | --- |
| BroadcastMessageEvent | Event triggered for server broadcast messages such as from plugin.getServer():broadcast(String, String). |
| MapInitializeEvent | Called when a map is initialized. |
| PluginDisableEvent | Called when a plugin is disabled. |
| PluginEnableEvent | Called when a plugin is enabled. |
| PluginEvent | Used for plugin enable and disable events |
| RemoteServerCommandEvent | This event is called when a command is received over RCON. |
| ServerCommandEvent | This event is called when a command is run by a non-player. |
| ServerEvent | Miscellaneous server events |
| ServerListPingEvent | Called when a server list ping is coming in. |
| ServiceEvent | An event relating to a registered service. |
| ServiceRegisterEvent | This event is called when a service is registered. |
| ServiceUnregisterEvent | This event is called when a service is unregistered. |
| TabCompleteEvent | Called when a CommandSender of any description (ie: player or console) attempts to tab complete. |

## Vehicle
Events relating to vehicular entities.

| Event| Description |
| --- | --- |
| VehicleBlockCollisionEvent | Raised when a vehicle collides with a block. |
| VehicleCollisionEvent | Raised when a vehicle collides. |
| VehicleCreateEvent | Raised when a vehicle is created. |
| VehicleDamageEvent | Raised when a vehicle receives damage. |
| VehicleDestroyEvent | Raised when a vehicle is destroyed, which could be caused by either a player or the environment. |
| VehicleEnterEvent | Raised when an entity enters a vehicle. |
| VehicleEntityCollisionEvent | Raised when a vehicle collides with an entity. |
| VehicleEvent | Represents a vehicle-related event. |
| VehicleExitEvent | Raised when a living entity exits a vehicle. |
| VehicleMoveEvent | Raised when a vehicle moves. |
| VehicleUpdateEvent | Called when a vehicle updates |

## Weather
Events relating to weather.

| Event| Description |
| --- | --- |
| LightningStrikeEvent | Stores data for lightning striking |
| ThunderChangeEvent | Stores data for thunder state changing in a world |
| WeatherChangeEvent | Stores data for weather changing in a world |
| WeatherEvent | Represents a Weather-related event |

## World
Events triggered by various world states or changes.

| Event| Description |
| --- | --- |
| ChunkEvent | Represents a Chunk related event |
| ChunkLoadEvent | Called when a chunk is loaded |
| ChunkPopulateEvent | Thrown when a new chunk has finished being populated. |
| ChunkUnloadEvent | Called when a chunk is unloaded |
| PortalCreateEvent | Called when a portal is created |
| SpawnChangeEvent | An event that is called when a world's spawn changes. |
| StructureGrowEvent | Event that is called when an organic structure attempts to grow (Sapling -> Tree), (Mushroom -> Huge Mushroom), naturally or using bonemeal. |
| WorldEvent | Represents events within a world |
| WorldInitEvent | Called when a World is initializing |
| WorldLoadEvent | Called when a World is loaded |
| WorldSaveEvent | Called when a World is saved. |
| WorldUnloadEvent | Called when a World is unloaded |