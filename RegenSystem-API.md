This document explains how to use the RegenSystem API via JitPack.

## 📦 Getting Started

To use the RegenSystem API in your own plugin, you must declare it as a dependency using [JitPack](https://jitpack.io).

### Step 1 : Add the JitPack repository

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}
```

### Step 2 : Add the API dependency

```groovy
dependencies {
    compileOnly 'com.github.DarkLash1.RegenSystem:regensystem-api:<version>'
}
```

> ⚠️ **Important** :
> 
> Always use `compileOnly` and never `implementation` for plugin APIs like RegenSystem.
> 
> This ensures the classes are not bundled in your plugin jar, and Spigot uses the version provided by the `RegenSystem` plugin at runtime.
> 
> Using `implementation` can cause classloader conflicts and prevent custom events from working properly.

Replace `<version>` with the latest release tag (e.g `v0.1.8`).

## ❗ Notes

- The RegenSystem plugin must be installed and enabled on the server.
- You must declare a `depend` or `softdepend` on `RegenSystem` in your `plugin.yml` :

```yaml
depend: [RegenSystem]
```

## 📮 Need Help ?

Open an issue or discussion on the [GitHub repository](https://github.com/DarkLash1/RegenSystem) if you need help or want to suggest new API features.

## 🧩 Usage Example

### Listen to `ZonePreRegenEvent`

```java
package com.example.myplugin.listener;

import fr.darklash.regensystem.api.event.ZonePreRegenEvent;
import fr.darklash.regensystem.api.zone.RegenZone;
import fr.darklash.regensystem.api.zone.RegenZoneFlag;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public class MyListener implements Listener {

    @EventHandler
    public void onZonePreRegen(ZonePreRegenEvent event) {
        RegenZone zone = event.getZone();
        
        if (zone.getName().equals("zone1")) {
            event.setCancelled(true);
        }
        
        if (zone.hasFlag(RegenZoneFlag.PVP)) {
            zone.setFlag(RegenZoneFlag.PVP, false);
        }
    }
}
```

### 🎉 Event Methods

| Method                  | Description                           |
|-------------------------|---------------------------------------|
| `getHandlerList()`      | Gets the static handler list for Bukkit events |
| `getHandlers()`         | Gets the handlers list for Bukkit events |
| `isCancelled()`         | Returns whether the event is currently cancelled |
| `setCancelled(boolean)` | Cancels or uncancels the event        |
