Command handles are pretty lenient when it comes to their structure however there are some rules to follow.

All command arguments can have the types described in the [[Arguments|Arguments]] wiki section. In addition all of these types are supported in the varargs (`String... strings`) format.

The return type and visibility can be anything so in most cases it may be beneficial to make your methods `private` with
the return type `void`.

####CommandHandle
Command handles must have at least 1 parameter that is accessible from _CommandSender_. This may for example be _CommandSender_, _Player_ , _ColoredConsoleCommandSender_ etc. See all subinterfaces listed on the javadocs for [CommandSender](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/command/CommandSender.html).

The remaining parameters may be [[arguments|Arguments]].

####SubCommandHandle
Sub command handles have the same signature as `CommandHandle` as their only differences are in registration and annotation parameters.

####FragmentedCommandHandle
Fragmented command handles have a slightly different signature. These require the first parameter to have the same type as the generic type of the FragmentCommandHandler that this handler implements. It therefore will be the context based between fragments.

Following the context is a [**Player**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Player.html) and [[arguments|Arguments]]. Please note this difference! The sender must be a player in `FragmentCommandHandle`s because context is tracked by uuid. This was justified by the implication that the majority of uses for this command structure is using player access methods.