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