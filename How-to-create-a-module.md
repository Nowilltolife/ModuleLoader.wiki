To create a module you need to create a class which extend `me.darknet.moduleloader.Module` and then implement `onEnable` `onDisable` and `tick` method. In the constructor you need to specify `name, version, author`. A base implementation would look like this:
```java
public class SomeModule extends Module {
    public SomeModule() {
        super("SomeModule", "1.0", "DarkNet");
    }

    @Override
    public void onEnable() {
        
    }

    @Override
    public void onDisable() {

    }

    @Override
    public void tick() {

    }
}
```
Module also implements `org.bukkit.event.Listener` so you can directly use `@EventHandler` methods.
to register commands you create a sub-class which extends `org.bukkit.command.Command` and then register it via
`registerCommand(Command)` in the constructor, and make sure to upload the `ClassName$CommandClass.class` file as well as `ClassName.class` file to the modules folder
