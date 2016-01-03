All plugins can benefit from a easy to use help command.

Here is some code you are free (and encouraged) to use.

```java
public class HelpCommand implements CommandHandler {
    private CommandLib lib;

    public HelpCommand(CommandLib lib) {
        this.lib = lib;
    }

    @CommandHandle(command = {"myplugin", "help"}, permission = "myplugin.help", description = "Get information about this plugins commands.")
    public void help(CommandSender sender, @ArgDescription(name = "searchQuery") String... searchQuery) {
        sender.sendMessage(ChatColor.GREEN + "Here is the help for my plugin.");
        sender.sendMessage(ChatColor.GREEN + "Click the commands to insert them into your chat box or hover for more info.");
        this.lib.sendHelpMessage(sender, searchQuery);
    }
}
```

And don't forget to register it in your onEnable()!
```java
public class SamplePlugin extends JavaPlugin {
    private CommandLib lib;

    @Override
    public void onEnable() {
        this.lib = new CommandLib(this);
        this.lib.registerCommandHandler(new HelpCommand(this.lib));
    }
}
```