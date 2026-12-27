# AndroidManifest

Common configuration:

```xml
<?xml version="1.0" encoding="utf-8"?>

<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <!-- Network permission -->
    <uses-permission android:name="android.permission.INTERNET" />

    <!-- Application configuration -->
    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/Theme.MyApplication"
        android:usesCleartextTraffic="true">

        <!-- Main screen -->
        <activity
            android:name=".MainActivity"
            android:exported="true">

            <!-- Declare the launcher entry -->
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

All configuration goes inside this tag. `xmlns:android="http://schemas.android.com/apk/res/android"` is the XML namespace declaration: attributes starting with `android:` belong to Android.

## uses-permission

Declares app permissions, for example:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

means the app needs internet access.

Other common permissions:

| Permission           | Purpose                        |
| -------------------- | ------------------------------ |
| INTERNET             | Access the network             |
| ACCESS_NETWORK_STATE | Read network connection state  |
| CAMERA               | Use the camera                 |
| ACCESS_FINE_LOCATION | Get precise location           |
| READ_CONTACTS        | Read contacts                  |
| POST_NOTIFICATIONS   | Post notifications             |

Permissions are divided into normal and dangerous permissions.

The network permission is a normal permission: it only needs to be declared, no runtime request to the user.

But the camera permission

```xml
<uses-permission android:name="android.permission.CAMERA" />
```

is a dangerous permission: besides declaring it, you must request the user's grant at runtime.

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

The app name. For example, in `res/values/strings.xml`:

```xml
<resources>
    <string name="app_name">My Mall</string>
</resources>
```

then the app name is "My Mall".

### android:icon

Sets the app icon.

### android:theme

Sets the app's default theme.

### android:allowBackup

Controls whether the app participates in Android's backup mechanism.

### android:usesCleartextTraffic

Controls whether the app allows cleartext network traffic, i.e. HTTP.

For apps targeting Android 9 and above, cleartext HTTP traffic is disallowed by default.
