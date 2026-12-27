# Gradle

If Android project sync is slow and dependencies fail to download, it is usually because `google()` and `mavenCentral()` are overseas. You only need to change two files in the project to point them at China mirrors.

## Switching mirrors

### settings.gradle.kts

In the `settings.gradle.kts` at the project root, repositories are split into two blocks; **add to both**:

| Block                            | Manages                                              |
| -------------------------------- | ---------------------------------------------------- |
| `pluginManagement`               | Gradle plugins (AGP, KSP, Hilt plugin)               |
| `dependencyResolutionManagement` | Project dependencies (AndroidX, OkHttp, Room)        |

If you only add to the second block, dependencies get faster but plugins are still slow, so sync still hangs.

**The three highlighted lines below are additions; keep the rest unchanged:**

```kotlin title="settings.gradle.kts"
pluginManagement {
    repositories {
        maven { url = uri("https://maven.aliyun.com/repository/gradle-plugin") } // [!code highlight]
        maven { url = uri("https://maven.aliyun.com/repository/google") }        // [!code highlight]
        maven { url = uri("https://maven.aliyun.com/repository/public") }        // [!code highlight]

        google()
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        maven { url = uri("https://maven.aliyun.com/repository/google") }        // [!code highlight]
        maven { url = uri("https://maven.aliyun.com/repository/public") }        // [!code highlight]

        google()
        mavenCentral()
    }
}
```

Two details:

- **Mirrors must come before `google()`**. Gradle tries repositories in order and stops at the first hit; putting them after means it still tries overseas sources first every time.
- Keep the official repositories as a fallback. Mirror sync has delay; libraries released today may only be on the official repositories.

### gradle-wrapper.properties

Dependencies go through the mirror, but **Gradle itself** is still downloaded from `services.gradle.org`, and the first project open can hang here.

In `gradle/wrapper/gradle-wrapper.properties`, replace `distributionUrl`:

```properties title="gradle-wrapper.properties"
distributionUrl=https\://mirrors.cloud.tencent.com/gradle/gradle-8.7-bin.zip
```

| Mirror   | Prefix                                      |
| -------- | ------------------------------------------- |
| Tencent  | `https://mirrors.cloud.tencent.com/gradle/` |
| Huawei   | `https://mirrors.huaweicloud.com/gradle/`   |

Note the colon must be written as `\:`, a properties file escaping rule; a plain colon fails to parse.

### Verify

Click **Sync Now** at the top right (or `File → Sync Project with Gradle Files`).

To check whether it worked: look at download URLs in the sync log; if `maven.aliyun.com` appears, it is working.

If it is still slow, troubleshoot in order:

| Symptom              | Cause                                                               |
| -------------------- | ------------------------------------------------------------------- |
| No speedup at all    | Mirrors placed after `google()`; or only changed `dependencyResolutionManagement` |
| Some dependency 404  | Mirror has not synced that version yet; wait a few hours or temporarily put official sources first |
| No effect after changing | Did not click Sync; run `./gradlew --refresh-dependencies` to refresh caches |
| Stuck downloading Gradle | `gradle-wrapper.properties` was not changed                      |

## libs.versions.toml

Gradle officially calls this the **Version Catalog**: it centralizes all dependency and plugin versions in one file, `gradle/libs.versions.toml`. Projects created by Android Studio include it by default; especially useful in multi-module projects — upgrade versions in one place.

### File structure

```toml title="gradle/libs.versions.toml"
[versions]
agp = "8.5.2"
kotlin = "2.0.20"
coreKtx = "1.13.1"
composeBom = "2024.09.00"

[libraries]
androidx-core-ktx = { group = "androidx.core", name = "core-ktx", version.ref = "coreKtx" }
compose-bom = { group = "androidx.compose", name = "compose-bom", version.ref = "composeBom" }
compose-material3 = { group = "androidx.compose.material3", name = "material3" }

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
```

Each of the three blocks has a role:

| Block         | Contents                                        |
| ------------- | ----------------------------------------------- |
| `[versions]`  | Version numbers, referenced via `version.ref` below |
| `[libraries]` | Dependencies (group/name/version)               |
| `[plugins]`   | Plugins (id/version)                            |

### Using it in build.gradle.kts

```kotlin title="build.gradle.kts"
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
}

dependencies {
    implementation(libs.androidx.core.ktx)
    implementation(platform(libs.compose.bom))
    implementation(libs.compose.material3)
}
```

- Plugins use `alias(libs.plugins.xxx)`; dependencies use `libs.xxx` directly.
- **Accessor naming rule**: `-`, `.` and `_` in toml all become dots. `androidx-core-ktx` → `libs.androidx.core.ktx`. Don't memorize it; typing `libs.` in Android Studio autocompletes.

### BOM usage

Entries like `compose-material3` **omit the version** — the BOM decides it, and dependencies pull in the BOM with `platform(libs.compose.bom)`. This is the same as `implementation(platform("androidx.compose:compose-bom:2024.09.00"))` without a catalog, just with the version moved into toml.

### Common pitfalls

| Symptom              | Cause / fix                                                                                       |
| -------------------- | ------------------------------------------------------------------------------------------------- |
| `libs.xxx` is red    | Changed toml without syncing; or typo in the accessor name; wait for autocomplete                 |
| Version unchanged    | Only changed toml without clicking Sync Now                                                       |
| Old project lacks the file | Create `gradle/libs.versions.toml` manually and move versions from build.gradle one by one; even migrating one module at a time works |
