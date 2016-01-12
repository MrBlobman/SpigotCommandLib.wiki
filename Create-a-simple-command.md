### Creating a command method
Lets take a look a a simple broadcast command. This method will be called with the appropriate parameters if:
* The sender of the command is an instance of the first parameter (CommandSender in this case).
* The command "/broadcast" or "/bc" is executed with any number of String arguments following.
* The sender has the permission "test.permission"
```java
public class BroadcastCommand implements CommandHandler {

    @CommandHandle(command = "broadcast|bc", 
                   permission = "test.permission", 
                   description = "Send a message to the entire server.")
    public void bc(CommandSender sender, @ArgDescription(name = "message") String... message) {
        StringBuilder msg = new StringBuilder();
        for (String part : message) msg.append(part).append(" ");
        Bukkit.broadcastMessage(ChatColor.translateAlternateColorCodes('&', msg.toString()));
    }
}
```
Take note of a few things:
* The class must implement _CommandHandler_ which has the same function as the interface you are already familiar with, Listener. It simply marks the class as a class that may contain CommandHandles.
* You can have as many CommandHandles in the class as you wish.
* The name, visibility and return type of the method do not matter.
* The first parameter **must** be a _CommandSender_ or a class that extends CommandSender such as _Player_.
* The _CommandHandle_ annotation is required, any _ArgDescription_ are **not** required.

###The CommandHandle annotation
Has 3 parameters, none of which have a default value.

**command:**  
   The full sub command that must be executed to call the annotated method.  
   It is a String[] where each element is a command with its aliases described like "cmd|alias1|alias2|etc."  
   Ex: command = {"burn|b", "all|a"} will be executed if /burn all, /burn a, /b all, /b a are executed.  
**permission:**  
  The permission that the sender must have to execute the full sub command.  
**description:**  
  A brief description sent to the user when they request help.

###The ArgDescription annotation
Has 2 parameters, both of which has default values that describe the type of the argument. You can overwrite their values.

**description:**  
   A description of this argument. It is a String[] so you can give a line by line description that will show
   up when a usage is sent to the player and they hover over the argument.  
**name:**  
   The name of the argument. This will show up instead of "<arg*>" in the usage/help messages.

###Registering your command
This step is extremely simple and one of the reason this API is so helpful. There is no need to modify your plugin.yml.

```java
public class SamplePlugin extends JavaPlugin {
    private CommandLib lib;

    @Override
    public void onEnable() {
        this.lib = new CommandLib(this);
        this.lib.registerCommandHandler(new BroadcastCommand());
    }
}
```
That's it! Your broadcast command will now work fantastically!