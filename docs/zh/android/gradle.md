# Gradle

Android 项目 Sync 慢、依赖下不下来，基本是 `google()` 和 `mavenCentral()` 在境外。项目里只需要改两个文件，把源指到国内镜像。

## 切换镜像

### settings.gradle.kts

项目根目录的 `settings.gradle.kts`，仓库分成两块，**两块都要加**：

| 块                               | 管什么                             |
| -------------------------------- | ---------------------------------- |
| `pluginManagement`               | Gradle 插件（AGP、KSP、Hilt 插件） |
| `dependencyResolutionManagement` | 项目依赖（AndroidX、OkHttp、Room） |

只加第二块的话，依赖快了但插件还是慢，Sync 照样卡。

**下面带高亮的三行是新增内容，其余保持原样：**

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

两个细节：

- **镜像必须放在 `google()` 前面**。Gradle 按顺序逐个试，命中就停；放后面等于每次还是先走境外。
- 官方源要留着兜底。镜像同步有延迟，当天刚发布的库可能只在官方源里。

### gradle-wrapper.properties

依赖走镜像了，但 **Gradle 这个程序本身**还是从 `services.gradle.org` 下载，第一次打开项目会卡在这里。

`gradle/wrapper/gradle-wrapper.properties`，把 `distributionUrl` 换掉：

```properties title="gradle-wrapper.properties"
distributionUrl=https\://mirrors.cloud.tencent.com/gradle/gradle-8.7-bin.zip
```

| 镜像   | 前缀                                        |
| ------ | ------------------------------------------- |
| 腾讯云 | `https://mirrors.cloud.tencent.com/gradle/` |
| 华为云 | `https://mirrors.huaweicloud.com/gradle/`   |

注意冒号要写成 `\:`，这是 properties 文件的转义规则，改成普通冒号会解析失败。

### 验证

点右上角 **Sync Now**（或 `File → Sync Project with Gradle Files`）。

生效的判断方法：看 Sync 日志里的下载地址，出现 `maven.aliyun.com` 就对了。

如果还是慢，按顺序排查：

| 现象            | 原因                                                                  |
| --------------- | --------------------------------------------------------------------- |
| 完全没变快      | 镜像写在 `google()` 后面；或者只改了 `dependencyResolutionManagement` |
| 某个依赖报 404  | 镜像还没同步这个版本，等几小时，或临时把官方源换到前面                |
| 改完没反应      | 没点 Sync；执行 `./gradlew --refresh-dependencies` 刷缓存             |
| 卡在下载 Gradle | `gradle-wrapper.properties` 没改                                      |

## libs.versions.toml

Gradle 官方叫 **Version Catalog（版本目录）**，把项目里所有依赖、插件的版本号集中到 `gradle/libs.versions.toml` 一个文件里。Android Studio 新建的项目默认自带；多模块项目尤其有用——升版本只改这一处。

### 文件结构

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

三个块各管一摊：

| 块            | 放什么                                |
| ------------- | ------------------------------------- |
| `[versions]`  | 版本号，被下面两处 `version.ref` 引用 |
| `[libraries]` | 依赖（group/name/version）            |
| `[plugins]`   | 插件（id/version）                    |

### 在 build.gradle.kts 里使用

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

- 插件用 `alias(libs.plugins.xxx)`，依赖直接 `libs.xxx`。
- **accessor 命名规则**：toml 里的 `-`、`.`、`_` 全部变成点。`androidx-core-ktx` → `libs.androidx.core.ktx`。记不住没关系，AS 里输 `libs.` 会补全。

### BOM 的写法

`compose-material3` 这种条目**不写版本号**——版本由 BOM 统一决定，依赖里用 `platform(libs.compose.bom)` 引入。这和不用目录时 `implementation(platform("androidx.compose:compose-bom:2024.09.00"))` 是同一件事，只是版本号挪到了 toml 里。

### 常见坑

| 现象               | 原因/处理                                                                                          |
| ------------------ | -------------------------------------------------------------------------------------------------- |
| `libs.xxx` 报红    | 改了 toml 没 Sync；或 accessor 名手打错了，等补全                                                  |
| 版本没变           | 只改了 toml 没点 Sync Now                                                                          |
| 旧项目没有这个文件 | 手动建 `gradle/libs.versions.toml`，把 build.gradle 里的版本号逐个挪进来即可，一次挪一个模块也能跑 |
