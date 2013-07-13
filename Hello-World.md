Making Bukkit plugins in Lua is easy with Lukkit. This tutorial will show you how to broadcast the message "Hello, world!" on the server.

### Step 0: Installing Lukkit
Please see [Getting Started](http://dev.bukkit.org/bukkit-plugins/lualukkit/pages/getting-started/) to learn how to install Lukkit (Hint: it's like every other Bukkit plugin)

### Step 1: Creating the file
You need to create a file with the extension `.lua` in the `plugins/Lukkit/` folder. This is where all Lua plugins will be loaded from and the file must have the extension `.lua`.

For this tutorial I'm going to name my file `hello.lua`.

### Step 2: Writing the code
We want to broadcast a message to everyone on the server. Lukkit provides a handy object [Server](Server) with the exact method we need. The method we will be using is `server.broadcast`. Type the following code into your Lua file:
```lua
server.broadcast("Hello, world!")
```

### Step 3: Running the code
If you haven't already, boot up the server and then login using your client. Make sure you are op and run the command `/lukkit reload`. This will reload the plugins. You should see the message in your client!

### Further reading
You can check out the [documentation](https://github.com/unwrittenfun/Lukkit/wiki) to find out what other methods are available.