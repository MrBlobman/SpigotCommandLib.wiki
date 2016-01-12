### Creating a sub command method
These methods support all of the extras provided by the [[standard command handler|Create a simple command]].

Below is a sample command implementation.
```java
public class CommandTest implements CommandHandler {

    @CommandHandle(command = {"myplugin|mp", "testing", "subOne"}, permission = "subcommand.test", description = "Testing subcommand handler 1.")
    private void subOne(CommandSender sender, String arg1) {
        sender.sendMessage("Sub1: "+arg1);
    }

    @CommandHandle(command = {"myplugin|mp", "testing", "subTwo"}, permission = "subcommand.test", description = "Testing subcommand handler 2.")
    private void subTwo(CommandSender sender, String arg1) {
        sender.sendMessage("Sub2: "+arg1);
    }
}
```

Now that still isn't too bad to write, but what if we can simplify it even more! Using a _SubCommandHandler_
with _@SubCommandHandle_ annotations:
```java
public class SubCommandTest implements SubCommandHandler {

    @SubCommandHandle(description = "Testing subcommand handler 1.")
    private void subOne(CommandSender sender, String arg1) {
        sender.sendMessage("Sub1: "+arg1);
    }

    @SubCommandHandle(description = "Testing subcommand handler 2.")
    private void subTwo(CommandSender sender, String arg1) {
        sender.sendMessage("Sub2: "+arg1);
    }
}
```

Then upon registration you would give the missing information:
```java
public class SamplePlugin extends JavaPlugin {
    private CommandLib lib;

    @Override
    public void onEnable() {
        this.lib = new CommandLib(this);
        this.lib.registerCommandHandler(new CommandTest());
        this.lib.registerSubCommandHandler(new SubCommandTest(), "subcommand.test", new String[]{{"myplugin|mp", "testing"});
    }
}
```

There is some behavior you should be aware of:
* If the _command_ parameter in the annotation is given the method name will be ignored and the given command will be used (still prefixed by the entire classes sub command prefix).
* If a _permission_ is given in the annotation initialization it will be used instead of the one given at registration time.

That's it! You can now create simple sub commands cleaning your code up quite a bit!