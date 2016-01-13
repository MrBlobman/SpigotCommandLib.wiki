### Creating a fragmented command method

This command type is an extension of a [[sub command|creating-a-sub-command]], so if you haven't read that page go back and check it out!

A fragmented command allows for the definition of a command who's execution consists of multiple executions. For example adding items to a bag. You may supply your own context and SpigotCommandLib will happily track and deliver it for you.

####Example
```java
public class FragmentTest implements FragmentedCommandHandler<FragmentTest.MyContext> {
    public static class MyContext extends FragmentExecutionContext {
        protected String name;
        protected Set<ItemStack> items;
    }

    //It is recommended to declare your states as constants to clean up your code.
    private static final int DEFAULT_STATE = 0;
    private static final int ADDING_ITEMS_STATE = 1;

    @Override
    public void onCleanup(UUID id, MyContext context) {
        //There is no cleanup to do other than the internal cleaning
    }

    @FragmentedCommandHandle(state = DEFAULT_STATE, description = "Create a goodie bag.")
    private void create(MyContext context, Player sender, @ArgDescription(optional = true) String name) {
        if (name != null) {
            context.name = name;
        } else {
            context.name = "GoodieBag - "+sender.getName();
        }
        context.items= new HashSet<>();
        context.setState(ADDING_ITEMS_STATE);
        sender.sendMessage("Creating goodie bag!");
    }

    //We can't have 2 methods with the same name but we want this polymorphic command
    @FragmentedCommandHandle(command = "create", state = ADDING_ITEMS_STATE, description = "Create a goodie bag!")
    private void create2(MyContext context, Player sender, @ArgDescription(optional = true) String name) {
        String oldName = context.name;
        if (name != null) {
            context.name = name;
        } else {
            context.name = "GoodieBag - "+sender.getName();
        }
        context.items= new HashSet<>();
        context.setState(ADDING_ITEMS_STATE);
        sender.sendMessage("Destroyed goodie bag: "+oldName+". Creating goodie bag "+context.name+"!");
    }

    @FragmentedCommandHandle(state = ADDING_ITEMS_STATE, description = "Add an item to the goodie bag")
    private void addItem(MyContext context, Player sender, @ArgDescription(optional = true, name = "amount") int amount) {
        ItemStack item = sender.getItemInHand();
        if (item == null) {
            sender.sendMessage("You must be holding an item");
            return;
        }
        if (amount > 0) item.setAmount(amount);
        context.items.add(item);
    }

    @FragmentedCommandHandle(state = ADDING_ITEMS_STATE, description = "Give away the items in the bag you are working on")
    private void giveAway(MyContext context, Player sender, String... giveTo) {
        ItemStack[] toAdd = context.items.toArray(new ItemStack[context.items.size()]);
        for (String to : giveTo) {
            Player p = Bukkit.getPlayer(to);
            if (p == null) {
                sender.sendMessage("Unknown player "+to);
                continue;
            }
            p.getInventory().addItem(toAdd);
            sender.sendMessage("Gave goodies to "+to);
        }
        sender.sendMessage("Sent all goodies.");
    }
}
```

Notice how we have 2 different implementations of the sub command "create". We can do this because the two subs do not share the same state. The state is stored with the context and therefore it is necessary to invoke setState(int) on your context to advance from the default state. If you aren't advancing the state then all you have is a bloated SubCommandHandler so just use an SubCommandHandler.

All fragmented command handlers __should__ have a command with a default state as the context creation algorithm is heavily dependent on the existence of a command form available in the default state.

If the sender is not in the state given for a handle then the sender cannot execute that handle.

####Registering our fragmented commands
Just as expected, it is nice a easy to register all of these commands.
```java
public class SamplePlugin extends JavaPlugin {
    private CommandLib lib;

    @Override
    public void onEnable() {
        this.lib = new CommandLib(this);
        this.lib.registerFragmentedCommandHandler(new FragmentTest(),
                "fragmentcommand.test",
                10000L, new FragmentedCommandContextSupplier<FragmentTest.MyContext>() {
                    @Override
                    public FragmentTest.MyContext get() {
                        return new FragmentTest.MyContext();
                    }
                }, "fragtest|ft");
        //Or in java 8
        this.lib.registerFragmentedCommandHandler(new FragmentTest(), "fragmentcommand.test",
                10000L, FragmentTest.MyContext::new, "fragtest|ft");
    }
}
```

The _timeout_ is not a time for eviction but an expiry date. The context is no longer used after expiration. In all cases context is cleared when the owner logs out.

And that's it! You can do some really interesting things with this command structure, especially for inputting things like a location (where the player is/looking at), block (player is looking at), items (what the player is holding) etc.