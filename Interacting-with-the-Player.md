This tutorial will show you various things you can to to/with a player.

### Step 1: Creating the file
You need to create a file with the extension `.lua` in the `plugins/Lukkit/` folder. This is where all Lua plugins will be loaded from and the file must have the extension `.lua`.

For this tutorial I'm going to name my file `playerFun.lua`.

### Step 2: Writing the code
#### Step 2a: Getting the player
There are a few ways that we can retrieve player data. One of these ways is by username, for example:
```lua
-- Get the player by username, using the method 'getPlayer' on the server object
player = server:getPlayer("unwrittenfun")
```
Another way is with `server:matchPlayer`. This allows you to find a player without having typed their full username, useful for auto-completing user input. It returns a list of matched players.
```lua
-- We'll assume the first matched player is the one we want
player = server:matchPlayer("unwritten")[1]
```

#### Step 2b: Sending the player a message
Once you have a player object then sending them a message is trivial.
```lua
-- Remember the ':' between player and the method name, otherwise you'll get an error
player:sendMessage("Hello "..player:getName())
```

#### Step 2c: Running a command as the player
You can run a command such as `/help` as the player by doing the following.
```lua
player:performCommand("help")
```

#### Step 2d: More stuff..
You can find more commands on the player at the [Lukkit documentation](Player), or the [Bukkit documentation](http://jd.bukkit.org/dev/apidocs/org/bukkit/entity/Player.html) for Player

### Step 3: Running the code
If you haven't already, boot up the server and then login using your client. Make sure you are op and run the command `/lukkit reload`. This will reload the plugins. You should see the message in your client!