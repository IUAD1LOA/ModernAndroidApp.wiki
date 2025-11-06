1. Install Android Studio (currently I use Android Studio Narwhal 4 Feature Drop | 2025.1.4)
2. File > New Project > Navigation UI Activity
3. Update all dependencies in `libs.versions.toml`. Now I have this:
```toml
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

4. Visit [Google Icons](https://fonts.google.com/icons?query=home&selected=Material+Symbols+Outlined:favorite:FILL@0;wght@400;GRAD@0;opsz@24&icon.size=24&icon.color=%231f1f1f&icon.query=favorite&icon.platform=android) site and download icons that you need to replace. Here is the changes you need to make in `MainActivity`:

```kt
icon = {
    Image(
        painterResource(it.iconRes),
        it.label,
        colorFilter = ColorFilter.tint(MaterialTheme.colorScheme.primary)
    )
},
```
```kt
enum class AppDestinations(
    val label: String,
    @field:DrawableRes val iconRes: Int,
) {
    HOME("Home", iconRes = R.drawable.home_24px),
    FAVORITES("Favorites", iconRes = R.drawable.favorite_24px),
    PROFILE("Profile", iconRes = R.drawable.account_circle_24px),
}
```
and remove `tint` color tag from downloaded xml vector drawables.

5. Run the app - it should work.
6. Setup git:

```bash
cd ~/AndroidStudioProjects/Modern App
git init
git config user.name "IUAD1LOA"
git config user.email "your_email@example.com"
git config --list --show-origin | grep user.
git add .
git commit -m "Initial commit"
git branch -M main            # optional: rename to main
git remote add origin git@github.com:IUAD1LOA/ModernAndroidApp (or HTTPS URL)
git push -u origin main
```
where `.gitignore`
```.gitignore
# IntelliJ/Android Studio
*.iml
.idea/*
!.idea/codeStyles
!.idea/codeStyles/**
!.idea/inspectionProfiles
!.idea/inspectionProfiles/**
!.idea/runConfigurations.xml
!.idea/runConfigurations
!.idea/runConfigurations/**
!.idea/vcs.xml

# Android/Gradle
.gradle
/local.properties
.DS_Store
/build
/captures
.externalNativeBuild
.cxx
local.properties
```

