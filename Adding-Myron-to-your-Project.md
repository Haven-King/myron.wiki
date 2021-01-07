Myron is available on the `hephaestus.dev` Maven repository. You can use it by adding the following to your `build.gradle`:
```groovy
repositories {
    maven { url = "https://hephaestus.dev/release" }
}

dependencies {
    // ...
    modImplementation "dev.monarkhes:myron:1.5.0"
    include "dev.monarkhes:myron:1.5.0"
}
```

The latest version can be found on [this repository's releases page](https://github.com/Hephaestus-Dev/myron/releases).

Myron requires Fabric API version 0.29.0 or above!