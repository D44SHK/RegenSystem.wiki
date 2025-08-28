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

Replace `<version>` with the latest release tag (e.g `v0.1.6`).