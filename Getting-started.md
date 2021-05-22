<div align="center">&#8594; <a href="https://github.com/Mmaarten23/MmCommands/wiki/Configuring-the-options">Configuring the options</a></div>

## 1 Including dependency
To use this API, you will need to add it as a dependency to your project. 
### Maven
```xml
<repositories>
    <repository>
        <id>MmPlugins</id>
        <url>https://github.com/Mmaarten23/Maven/raw/master</url>
    </repository>
    ...
</repositories>
<dependencies>
    <dependency>
        <groupId>com.mmaarten</groupId>
        <artifactId>MmCommands</artifactId>
        <!--insert version here-->
        <version>1.0.0</version> 
    </dependency>
</dependencies>
```

### Gradle
```groovy
repositories {
    maven { url 'https://github.com/Mmaarten23/Maven/raw/master' }
}
dependencies {
    compileOnly "com.mmaarten:MmCommands:1.0.0"
}
```

### External jar
If you wish to use the dependency as an external jar, you can clone this repository and build the project yourself (Maven). Please note that this is not recommended and support will not be provided if the dependency is not being handeld by either maven/gradle.

## 2 Plugin.yml
This API is a handler for a registered [plugincommand](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/command/PluginCommand.html). If you do not yet have a command registered, please do so now by following this pattern inside of the `plugin.yml`:
```yaml
commands:
  # the name for your command. Used as /base
  base: 
    description: Base command
```
More info about which attributes you can specify can be found [here](https://www.spigotmc.org/wiki/plugin-yml/#commands).

## 3 Registering handler
Inside your main plugin class (the class in your plugin that extends JavaPlugin), you now want to register an instance of the MmCommandHandler as executor for the plugincommand. In most cases, this registering will happen inside of the onEnable() method. Your main class should look something like this:
```java
package com.mmaarten.myplugin;

import com.mmaarten.mmcommands.MmCommandHandler;

public class MyPlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        Bukkit.getPluginCommand().setExecutor(new MmCommandHandler());
    }
}
```
This will attach a default MmCommandHandler to the plugincommand. This in itself will not add too much functionality but it is the first step to working with this API.

<div align="center">&#8594; <a href="https://github.com/Mmaarten23/MmCommands/wiki/Configuring-the-options">Configuring the options</a></div>