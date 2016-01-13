Currently there are 8 supported argument types:

Type | Example | Pattern
---- | ------- | -------
String | MrBlobman | `^.*$`
boolean or Boolean | true, yes, false, no | `^true|false|yes|no$`
int or Integer | 100, -203 | `^\-?\d+$`
long or Long | 100, -203 | `^\-?\d+$`
short or Short | 100, -203 | `^\-?\d+$`
double or Double | 10.3. -9.20232 | `^\-?\d+(\.(\d)+)?$`
float or Float | 10.3. -9.20232 | `^\-?\d+(\.(\d)+)?$`
org.bukkit.Color | 255,255,255 | `^(0*)((1?[0-9]?[0-9])|([2][0-4][0-9])|(25[0-5])),(0*)((1?[0-9]?[0-9])|([2][0-4][0-9])|(25[0-5])),(0*)((1?[0-9]?[0-9])|([2][0-4][0-9])|(25[0-5]))$`

**Special note about String**  
A string argument parsed with SpigotCommandLib can contain spaces! The execution of `/test "Argument 1" Argument 2` will result in 3 String arguments ["Argument 1", "Argument", "2"].

See Contributing on the [[home|Home]] page if you would like to support some more!

The above types can be a single or vararg in your `@CommandHandle`s method.

For example:
```java
    @CommandHandle(command = "testbool", permission = "sample", description = "A sample command")
    public void testbool(CommandSender sender, boolean bool1, Boolean bool2, boolean... moreBools) {
        sender.sendMessage("bool1 = " + bool1);
        sender.sendMessage("bool2 = " + bool2);
        sender.sendMessage("bool1 && bool2 = " + (bool1 && bool2));
        sender.sendMessage("bool1 || bool2 = " + (bool1 || bool2));
        for (boolean extraBool : moreBools) sender.sendMessage("more booleans == more fun (" + extraBool + ")");
    }
```

####The ArgDescription annotation
You have access to overwrite any default argument descriptions that you want. This includes the:
* description: A String[] that may contain `&` prefixed color codes describing the argument
* name: A String that will replace the default <arg0> name.
* optional: A boolean stating if the argument is required or not. See below for `optional` behavior and it's impact on your handle.

####Optional Arguments
All optional arguments **must** appear after all required arguments. No required arguments may be to the right of an optional argument. Varargs are by definition optional and will therefore be treated as optional arguments.  
Why? SpigotCommandLib is parsing strings, there is no type information impeded in them and this makes the call ambigious.

Consider the declaration:
```java
@CommandHandle(command = "test", permission = "", description = "Ambiguity test")
private void badCommandDesc(CommandSender sender, @ArgDescription(optional = true) boolean b, String s) {
    ...
}
```
If the user executed `/test yes`. Should "yes" be treated as a String and successfully execute the command or a boolean and alert the user that they incorrectly executed the command. Hence the above signature is invalid.

#####Default values for Optional Arguments
When an optional argument is not given all primitives will be given their default value, for `int` this value is 0. Types like `String` or other classes extending `Object` will be given the value `null`. This includes wrapper classes such as `Integer`. So if you wish to determine if the executor gave a value for your optional Integer argument you should use the wrapper and check if null rather than checking if an int is 0.

