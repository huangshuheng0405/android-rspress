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
