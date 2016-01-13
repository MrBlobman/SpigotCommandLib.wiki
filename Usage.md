First you will need to [[obtain a copy|Grabbing-the-project]] of the software to build with.

Once you have the dependency setup we can start using the API. There are currently 3 supported
command types that you should become familiar with as they are all quite powerful when used
correctly.

It may be useful to have the [javadocs](http://mrblobman.github.io/SpigotCommandLib/build/reports/apiDocs/) open during this tutorial as well as for future reference.

1. [[A standard command|Create-a-simple-command]]. This command is a basic command with pre-handled
[[argument type parsing|Arguments]]. It supports all the goodies like argument descriptions, permissions, description
and full sub command path.
2. [[A sub command|Creating-a-sub-command]]. This command is like a standard command but allows for registering all
command methods in the class under the same sub command. For example if all of your sub command paths
start with "/myplugin create" you can put all the methods in one class and use either the method name
or the given command name as an extention. For example, declaring a method named "mine" in the class
will register the command "/myplugin create mine" pointing to that method.
3. [[A fragmented command|Creating-a-fragmented-command]]. This command an extension of the sub command but allows for polymorphic
commands based on the executors state. This powerful tool lets the executor complete the command in multiple
steps. In addition to the state information, a (optionally custom) context object is passed between commands 
so that any data you need saved (such as appending a location to a list that the player is building while executing /add location) is readily available.
