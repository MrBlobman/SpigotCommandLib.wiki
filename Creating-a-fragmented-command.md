### Creating a fragmented command method

This command type is an extension of a [[sub command|creating-a-sub-command]], so if you haven't read that page go back and check it out!

A fragmented command allows for the definition of a command who's execution consists of multiple executions. For example adding items to a bag. You may supply your own context and SpigotCommandLib will happily track and deliver it for you.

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
    public void onTimeout(UUID id, MyContext context) {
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
    @FragmentedCommandHandle(command = "create", state = ADDING_ITEMS_STATE, description = "Set the location")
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
}
```