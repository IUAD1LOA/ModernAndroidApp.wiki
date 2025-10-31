1. Install Android Studio (currently I use Android Studio Narwhal 4 Feature Drop | 2025.1.4)
2. File > New Project > Navigation UI Activity
3. Update all dependencies in `libs.versions.toml`. Now I have this:
```
agp = "8.13.0"
kotlin = "2.2.21"
coreKtx = "1.17.0"
junit = "4.13.2"
junitVersion = "1.3.0"
espressoCore = "3.7.0"
lifecycleRuntimeKtx = "2.9.4"
activityCompose = "1.11.0"
composeBom = "2025.10.01"
```
This brings us to having compiled errors since `Icon` is not recognised. Here is why: 
> The `androidx.compose.material.icons` library is no longer recommended for displaying Material Icons in Compose, as Material Symbols are the new way forward. We have stopped publishing updates to this library and it has been removed from the latest Material 3 library release, you can still manually reference it if you cannot migrate yet. [Source](https://developer.android.com/jetpack/androidx/releases/compose-material3#compose_material3_version_14_2)