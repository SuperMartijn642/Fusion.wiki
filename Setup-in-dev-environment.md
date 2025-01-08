# Setup
In order to load Fusion into your gradle project, we will use the [Modrinth maven](https://docs.modrinth.com/docs/tutorials/maven/). To add the maven repository, simply put the following snippet into your `build.gradle`:
```gradle
repositories {
    exclusiveContent {
        forRepository {
            maven {
                name = "Modrinth"
                url = "https://api.modrinth.com/maven"
            }
        }
        filter {
            includeGroup "maven.modrinth"
        }
    }
}
```
The next steps are specific to Fabric, Forge, or NeoForge, so please continue with the relevant section below.

### Fabric
To load Fusion into your Fabric project, add the following dependencies to the `dependencies` block in your `build.gradle`:
```gradle
dependencies {
    // Fusion
    modImplementation "maven.modrinth:fusion-connected-textures:<fusion-version>-fabric-mc<minecraft-version>"
}
```
Available versions of Fusion can be found on [Fusion's page on Modrinth](https://modrinth.com/mod/fusion-connected-textures/versions).  
Finally, we need to add a dependency on Fusion in the `fabric.mod.json` file. This can be accomplished by adding the following snippet to `depends`:
```yaml
{
    ...
    # Fusion as a required dependency
    "depends": {
        "fusion": ">=1.0.0"
    }
    # Fusion as an optional dependency
    "recommends": {
        "fusion": ">=1.0.0"
    }
}
```

### NeoForge
To load Fusion into your NeoForge project, add the following dependencies to the `dependencies` block in your `build.gradle`:
```gradle
dependencies {
    // Fusion
    implementation "maven.modrinth:fusion-connected-textures:<fusion-version>-neoforge-mc<minecraft-version>"
}
```
Available versions of Fusion can be found on [Fusion's page on Modrinth](https://modrinth.com/mod/fusion-connected-textures/versions).  
Finally, we need to add a dependency on Fusion in the `neoforge.mods.toml` file. This can be accomplished by adding the following snippet:
```toml
# Fusion as a required dependency
[[dependencies.<your-mod-id>]]
    modId="fusion"
    type="required"
    versionRange="[1.0.0,)"
    ordering="NONE"
    side="CLIENT"
# Fusion as an optional dependency
[[dependencies.<your-mod-id>]]
    modId="fusion"
    type="optional"
    versionRange="[1.0.0,)"
    ordering="NONE"
    side="CLIENT"
```

### Forge 1.20.5+
To load Fusion into your Forge 1.20.5+ project, add the following dependencies to the `dependencies` block in your `build.gradle`:
```gradle
dependencies {
    // Fusion
    implementation "maven.modrinth:fusion-connected-textures:<fusion-version>-forge-mc<minecraft-version>"
}
```
Available versions of Fusion can be found on [Fusion's page on Modrinth](https://modrinth.com/mod/fusion-connected-textures/versions).  
Finally, we need to add a dependency on Fusion in the `mods.toml` file. This can be accomplished by adding the following snippet:
```toml
# Fusion as a required dependency
[[dependencies.<your-mod-id>]]
    modId="fusion"
    mandatory=true
    versionRange="[1.0.0,)"
    ordering="NONE"
    side="CLIENT"
# Fusion as an optional dependency
[[dependencies.<your-mod-id>]]
    modId="fusion"
    mandatory=true
    versionRange="[1.0.0,)"
    ordering="NONE"
    side="CLIENT"
```

### Forge 1.13-1.20.4
To load Fusion into your Forge 1.13+ project, add the following dependencies to the `dependencies` block in your `build.gradle`:
```gradle
dependencies {
    // Fusion
    implementation fg.deobf("maven.modrinth:fusion-connected-textures:<fusion-version>-forge-mc<minecraft-version>")
}
```
Available versions of Fusion can be found on [Fusion's page on Modrinth](https://modrinth.com/mod/fusion-connected-textures/versions).  
Finally, we need to add a dependency on Fusion in the `mods.toml` file. This can be accomplished by adding the following snippet:
```toml
# Fusion as a required dependency
[[dependencies.<your-mod-id>]]
    modId="fusion"
    mandatory=true
    versionRange="[1.0.0,)"
    ordering="NONE"
    side="CLIENT"
# Fusion as an optional dependency
[[dependencies.<your-mod-id>]]
    modId="fusion"
    mandatory=true
    versionRange="[1.0.0,)"
    ordering="NONE"
    side="CLIENT"
```

### Forge 1.12
To load Fusion into your Forge 1.12 project, add the following dependencies to the `dependencies` block in your `build.gradle`:
```gradle
dependencies {
    // Fusion
    implementation fg.deobf("maven.modrinth:fusion-connected-textures:<fusion-version>-forge-mc<minecraft-version>")
}
```
Available versions of Fusion can be found on [Fusion's page on Modrinth](https://modrinth.com/mod/fusion-connected-textures/versions).  
Finally, we need to add a dependency on Fusion. For this, you'll need to go to your main class containing the `@Mod` annotation. Then simply add the following dependency:
```java
// Fusion as a required dependency
@Mod(..., dependencies = "required-after-client:fusion@1.0.0")
// Fusion as an optional dependency
@Mod(..., dependencies = "after-client:fusion@1.0.0")
```