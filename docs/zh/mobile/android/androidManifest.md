# AndroidManifest

常见的配置

```xml
<?xml version="1.0" encoding="utf-8"?>

<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <!-- 网络权限 -->
    <uses-permission android:name="android.permission.INTERNET" />

    <!-- 应用配置 -->
    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/Theme.MyApplication"
        android:usesCleartextTraffic="true">

        <!-- 主页面 -->
        <activity
            android:name=".MainActivity"
            android:exported="true">

            <!-- 设置启动入口 -->
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>

        </activity>

    </application>

</manifest>
```

## manifest

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

</manifest>
```

配置都写在这个标签里面，其中`xmlns:android="http://schemas.android.com/apk/res/android"`

这是xml命名空间声明，以`android:`开头的属性属于Android的属性

## uses-permission

申请应用权限，例如

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

表示需要访问互联网

常见的权限还有

| 权限                 | 用途             |
| -------------------- | ---------------- |
| INTERNET             | 访问网络         |
| ACCESS_NETWORK_STATE | 获取网络连接状态 |
| CAMERA               | 使用摄像头       |
| ACCESS_FINE_LOCATION | 获取精确位置     |
| READ_CONTACTS        | 读取联系人       |
| POST_NOTIFICATIONS   | 发送通知         |

权限也分普通权限和危险权限

网络权限属于普通权限，只需要声明，不需要运行时向用户申请

但是摄像头

```xml
<uses-permission android:name="android.permission.CAMERA" />
```

属于危险权限，除了声明，还需要在运行时申请用户授权

## application

```xml
<application
    android:allowBackup="true"
    android:icon="@mipmap/ic_launcher"
    android:label="@string/app_name"
    android:theme="@style/Theme.MyApplication">

</application>
```

### android:label

```xml
android:label="@string/app_name"
```

应用名称，例如在`res/value/string.xml`中：

```xml
<resources>
    <string name="app_name">我的商城</string>
</resources>
```

那么应用的名称就是，我的商城

### android:icon

设置应用图标

### android:theme

设置应用默认主题

### android:allowBackup

控制应用是否允许参与Android的备份机制

### android:usesCleartextTraffic

控制应用是否允许使用明文网络流量，也就是HTTP

对于目标版本 Android 9 及以上的应用，默认不允许明文HTTP流量
