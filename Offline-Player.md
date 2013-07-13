More information: [Bukkit JavaDocs](http://jd.bukkit.org/dev/apidocs/org/bukkit/OfflinePlayer.html)

**Extends:** [Server Operator](Server-Operator)

Returns | Function | Description | Version
------- | -------- | ----------- | :-----:
**number** x, y, z | offlinePlayer:getBedSpawnLocation() | Gets the coordinates where the player will spawn at their bed, null if they have not slept in one or their current bed spawn is invalid. | +0.4.0
**number** datetime | offlinePlayer:getFirstPlayed() | Gets the first date and time that this player was witnessed on this server. | +0.4.0
**number** datetime | offlinePlayer:getLastPlayed() | Gets the last date and time that this player was witnessed on this server. | +0.4.0
**String** name | offlinePlayer:getName() | Returns the name of this player. | +0.4.0
[**Player**](Player) player | offlinePlayer:getPlayer() | Gets a [Player](Player) object that this represents, if there is one. | +0.4.0
**boolean** played | offlinePlayer:hasPlayedBefore() | Checks if this player has played on this server before. | +0.4.0
**boolean** banned | offlinePlayer:isBanned() | Checks if this player is banned or not. | +0.4.0
**boolean** online | offlinePlayer:isOnline() | Checks if this player is currently online. | +0.4.0
**boolean** whitelisted | offlinePlayer:isWhitelisted() | Checks if this player is whitelisted or not. | +0.4.0
**nil** | offlinePlayer:setBanned(<b>boolean</b> banned) | Bans or unbans the player. | +0.4.0
**nil** | offlinePlayer:setWhitelisted(<b>boolean</b> whitelisted) | Sets if this player is whitelisted or not. | +0.4.0