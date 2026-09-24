Android requires a persistent notification whenever the BackgroundGeolocation SDK runs its foreground service.  If the default notification doesn't suit your needs (for example, you want to add your own buttons), you can design your own notification layout:

![](https://raw.githubusercontent.com/transistorsoft/assets/master/images/android-foreground-notification-transistor.png)

The notification is configured with [`bg.Notification`](https://docs.transistorsoft.com/flutter/NotificationConfig/), which lives in `bg.AppConfig`:  `bg.Config(app: bg.AppConfig(notification: bg.Notification(...)))`.

### Step 1 &mdash; Add `appcompat` to your Gradle dependencies

The sample layout below uses the AppCompat button style `Widget.AppCompat.Button.Small`.  The SDK already depends on `androidx.appcompat`, but since your layout refers to it directly, declare it in your app too.  Your Flutter app contains **one** of the following files (if it has no `dependencies { }` block, add one at the end of the file):

📂 `android/app/build.gradle`:
```diff
dependencies {
+   implementation "androidx.appcompat:appcompat:1.6.1"   // or higher
}
```

📂 `android/app/build.gradle.kts`:
```diff
dependencies {
+   implementation("androidx.appcompat:appcompat:1.6.1")   // or higher
}
```

### Step 2 &mdash; Create a custom layout file

Open your app's `android` folder in Android Studio.  Select *File->New->XML->Layout XML File*:

![](https://raw.githubusercontent.com/transistorsoft/assets/master/images/android-create-custom-layout-step1.png)

Enter any *layout name* (this guide uses `my_notification_layout`).  Android Studio creates the file in the folder `android/app/src/main/res/layout`:

![](https://raw.githubusercontent.com/transistorsoft/assets/master/images/android-create-custom-layout-step2.png)

You can also create the file yourself:  `android/app/src/main/res/layout/my_notification_layout.xml`.

### Step 3 &mdash; Edit your layout

Even if you have no experience with Android Layouts, it doesn't take much to figure out the basics.  You'll mostly be adding `<TextView />`, `<ImageView />` and `<Button />` elements.  The key thing to be aware of is the `android:id` of these elements:  the SDK finds each element by its `android:id` name.  A few names are special (below).  Your own elements can use any `android:id`:  the `notification` prefix on this guide's button ids is only a naming convention.

#### Layout Special Elements

When BackgroundGeolocation renders your custom notification layout, it will be querying for the following elements addressed by their `android:id`.  When found, their content will be updated from the corresponding "Data-source":

| Layout element `android:id`   | Data-source                                          |
|-------------------------------|------------------------------------------------------|
| `applicationName`             | *Application name* from `AndroidManifest`            |
| `notificationTitle`           | `bg.Notification.title` (defaults to `"Background Geolocation"`; set `title: ''` to show the application name instead) |
| `notificationText`            | `bg.Notification.text`                               |
| `notificationSmallIcon`       | `bg.Notification.smallIcon` (defaults to the app icon) |
| `notificationLargeIcon`       | `bg.Notification.largeIcon`                          |

```dart
bg.BackgroundGeolocation.ready(bg.Config(
  app: bg.AppConfig(
    notification: bg.Notification(
      layout: 'my_notification_layout',  // <-- custom layout xml file
      title: 'The Notification Title',
      text: 'The Notification Text',
      smallIcon: 'mipmap/my_small_icon',  // <-- defaults to app icon
      largeIcon: 'mipmap/my_large_icon',
    ),
  ),
));
```

#### Custom `<TextView />` Elements

You can declare your own custom `<TextView />` elements and render data into them using the `strings` parameter.

```xml
<!-- android:id "myCustomElement" is the key you use in strings -->
<TextView
    android:id="@+id/myCustomElement"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:text="myCustomElement" />
```

Provide data to your custom elements with `strings`, whose keys are the `android:id` of each element:

```dart
bg.BackgroundGeolocation.ready(bg.Config(
  app: bg.AppConfig(
    notification: bg.Notification(
      layout: 'my_notification_layout',
      strings: {
        'myCustomElement': 'My Custom Element Text',
      },
    ),
  ),
));
```

#### Custom `<Button />` Elements:

You can declare your own custom `<Button />` elements and register click-listeners upon them using the `actions` parameter:
```xml
<!-- android:id "notificationButtonFoo" is the name you use in actions -->
<Button
    android:id="@+id/notificationButtonFoo"
    style="@style/Widget.AppCompat.Button.Small"
    android:layout_width="60dp"
    android:layout_height="40dp"
    android:text="Foo" />
```

Register listeners for your buttons with `actions`, and receive the clicks with [`onNotificationAction`](https://docs.transistorsoft.com/flutter/BackgroundGeolocation/#onnotificationaction):

```dart
bg.BackgroundGeolocation.ready(bg.Config(
  app: bg.AppConfig(
    notification: bg.Notification(
      layout: 'my_notification_layout',
      actions: [  // <-- register button listeners
        'notificationButtonFoo',
        'notificationButtonBar',
      ],
    ),
  ),
));

// Listen to custom button clicks:
bg.BackgroundGeolocation.onNotificationAction((String buttonId) {
  print('[onNotificationAction] - $buttonId');
  switch (buttonId) {
    case 'notificationButtonFoo':
      // Handle button click on [Foo]
      break;
    case 'notificationButtonBar':
      // Handle button click on [Bar]
      break;
  }
});
```

ℹ️ While your app is terminated, `onNotificationAction` isn't running.  With `stopOnTerminate: false` and `enableHeadless: true`, button clicks are then delivered to your headless task as `bg.Event.NOTIFICATIONACTION` (see [Android Headless Mode](https://github.com/transistorsoft/flutter_background_geolocation/wiki/Android-Headless-Mode)).  With the default `stopOnTerminate: true`, terminating your app stops the SDK and removes the notification.  With `enableHeadless: false`, the clicks are dropped.

#### Sample Layout

As a starting-point for your custom layout, copy the following content into your new file:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="135dp"
    android:gravity="start"
    android:adjustViewBounds="true"
    android:orientation="vertical"
    android:padding="15dp">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginBottom="15dp"
        android:gravity="center"
        android:orientation="horizontal">

        <ImageView
            android:id="@+id/notificationSmallIcon"
            android:layout_width="16dp"
            android:layout_height="16dp"
            android:tint="@android:color/background_dark"
            tools:srcCompat="@tools:sample/avatars" />

        <TextView
            android:id="@+id/applicationName"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:paddingLeft="10dp"
            android:text="applicationName"
            android:textAppearance="@style/TextAppearance.Compat.Notification.Title"
            android:textColor="#888888"
            android:textSize="12sp" />
    </LinearLayout>

    <TextView
        android:id="@+id/notificationTitle"
        style="@style/TextAppearance.Compat.Notification.Title"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="notificationTitle"
        android:textSize="14sp" />

    <TextView
        android:id="@+id/notificationText"
        style="@style/TextAppearance.Compat.Notification.Line2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="notificationText"
        android:textSize="14sp" />

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:gravity="right"
        android:orientation="horizontal">

        <Button
            android:id="@+id/notificationButtonFoo"
            style="@style/Widget.AppCompat.Button.Small"
            android:layout_width="60dp"
            android:layout_height="40dp"
            android:text="Foo" />

        <Button
            android:id="@+id/notificationButtonBar"
            style="@style/Widget.AppCompat.Button.Small"
            android:layout_width="60dp"
            android:layout_height="40dp"
            android:text="Bar" />
    </LinearLayout>
</LinearLayout>
```
![](https://raw.githubusercontent.com/transistorsoft/assets/master/images/android-custom-layout-elements.png)

### Step 4 &mdash; Using your custom layout:

```dart
bg.BackgroundGeolocation.ready(bg.Config(
  app: bg.AppConfig(
    notification: bg.Notification(
      title: 'The title',
      text: 'The text',
      layout: 'my_notification_layout',  // <-- the name of your layout file
      actions: [
        'notificationButtonFoo',  // <-- register button click-listeners
        'notificationButtonBar',
      ],
    ),
  ),
));

// Listen to custom notification button clicks (notification actions)
bg.BackgroundGeolocation.onNotificationAction((String buttonId) {
  print('[onNotificationAction] - $buttonId');
  switch (buttonId) {
    case 'notificationButtonFoo':
      // Handle button click on [Foo]
      break;
    case 'notificationButtonBar':
      // Handle button click on [Bar]
      break;
  }
});
```

⚠️ The SDK loads your layout by name at runtime.  If it can't find the layout, it shows the default notification instead.  With `logLevel: bg.LogLevel.error` or higher in `bg.LoggerConfig` (the default, `bg.LogLevel.off`, logs nothing), it also logs `Could not find custom notification layout '<name>' in app/src/main/res/layout` to `$ adb logcat -s TSLocationManager`.  Keep resource shrinking disabled (`shrinkResources false`), as the [Android setup guide](https://github.com/transistorsoft/flutter_background_geolocation/blob/master/help/INSTALL-ANDROID.md) requires.
