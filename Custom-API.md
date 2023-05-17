# AppManager

In this section, we will explore the App Manager, a powerful class that allows developers to
customize the behavior of our framework. By using the App Manager, you can override various internal
app behavior as needed.

## registerScreen

Registers a custom screen which either replaces an existing screen or adds a new one.

Although it is recommended to provide your own menu item via `menuItem`,
especially when creating a new screen or replacing a screen in offline mode,
there are ways to evade a missing menu item:

* In case of a replacing screen and the screen is only shown online,
  the menu item provided by the original screen is being used.
* Otherwise, a menu item is constructed using the values from `customScreen`.

A `menuItem` is always required when registering an offline-only screen (`CustomScreen.offline`).

```dart
static const String HELLO_ID = "Hello";
```

```dart
registerScreen(
  CustomScreen(
    key: HELLO_ID,
    sendOpenScreenRequests: false,
    screenTitle: "Hello",
    screenBuilder: (context, screen) => const HelloCustomWidget(),
  ),
  menuItem: CustomMenuItem(
    label: "Hello",
    group: "Example",
    // Shortcut for Font Awesome Icons
    faIcon: FontAwesomeIcons.star,
  ),
);
```

### Screen properties

| Property               | Description                                                                                 |
|------------------------|---------------------------------------------------------------------------------------------|
| key                    | Unique ID used to identify and possibly replace a screen.                                   |
| sendOpenScreenRequests | Whether this screen should send open screen requests when it has replaced an online screen. |
| screenTitle            | Title displayed in the AppBar when this screen is active.                                   |
| screenBuilder          | Used to wrap or replace the original screen (if applicable).                                |

### Menu item properties

| Property         | Description                                                          |
|------------------|----------------------------------------------------------------------|
| label            | The label text of the menu item.                                     |
| alternativeLabel | An alternative label text.                                           |
| group            | The group name under which this item should appear.                  |
| faIcon           | Shortcut to provide a FontAwesome Icon without using `imageBuilder`. |
| imageBuilder     | Builder for custom icons.                                            |

## getMenuMode

Allows to override the global menu mode.

```dart
@override
MenuMode? getMenuMode(MenuMode pCurrentMode) {
  if (pCurrentMode == MenuMode.LIST) {
    return MenuMode.TABS;
  }
  return super.getMenuMode(pCurrentMode);
}
```

## modifyMenuModel

Allows to manually add menu items or modify exiting items.

```dart
@override
void modifyMenuModel(MenuModel pMenuModel) {
  if (kDebugMode) {
    pMenuModel.menuGroups.add(const MenuGroupModel(
      name: "Debug Screens",
      items: [
        // ...
      ],
    ));
  }
}
```

## modifyHeaders

Can be used to modify the header list before each request, you can add new headers or remove exiting
ones.

```dart
@override
void modifyHeaders(Map<String, dynamic> headers) {
  headers["X-JVx"] = 1;
}
```

## modifyCookies

Same as `modifyHeaders`, allows to modify the cookies before each request.

```dart
@override
void modifyCookies(List<Cookie> cookies) {
  if (authCookie != null) {
    cookies.add(authCookie!);
  }
}
```

## modifyCommands

Allows to modify the parsed commands after each request.

## modifyResponses

A low-level variant of `modifyCommands`, can be used to modify the response of a request directly
after we received them from the server.

## handleResponse

Allows to fully handle a response returned by the server.
Useful for custom 2FA handling and can even trigger a resend of the original request.

Example usage for 2FA implementation:

```dart
@override
Future<Response?> handleResponse(ApiRequest request, Response originalResponse, Function resendRequest) async {
  String responseBody = utf8.decode(originalResponse.data, allowMalformed: true);
  if (responseBody.contains("login.microsoftonline.com")) {
    // handle2FA(responseBody);
    return resendRequest();
  }
  return null;
}
```

## onInitStartup

Is being called in the beginning on every startup of a new app.

## onSuccessfulStartup

Is being called on every successful startup of a new app.

## onMenuPage

Is being called when we route to the menu.
This happens either directly after the startup (in case of an auto-login) or usually after the
login.

## onScreenPage

Is being called when we route to a work screen.

## onSettingPage

Is being called when we route to the settings.
This can happen while an app is actively running or the user is on the app overview.

## onLoginPage

Is being called when we route to the login.

# Custom Screens

In this section, we will explore the seamless integration of custom JVx screens into our app. By
leveraging the power of Flutter, developers can extend the functionality of the application with
specialized screens that integrate natively. This documentation provides guidelines on integrating
custom JVx screens, allowing you to create tailored user interfaces that seamlessly blend with the
rest of the app.

## Data Subscriptions

```dart
static const String CONTACT_DATA_PROVIDER = "JVxMobileDemo/Con-CG/contacts#4";
static const String COLUMN_NAME_PHONE = "PHONE";
```

### registerDataSubscription

In your `State.initState()` method register your state to receive data updates.

#### onSelectedRecord

##### DataRecord

| Property          | Description                                                         |
|-------------------|---------------------------------------------------------------------|
| index             | Index of this record.                                               |
| selectedColumn    | The name of the selected column.                                    |
| columnDefinitions | Info about the column.                                              |
| values            | Values of this row, order corresponds to order of ColumnDefinitions |

You can then use `dataRecord?.values` to retrieve the data.

```dart
IUiService().registerDataSubscription(
  pDataSubscription: DataSubscription(
    subbedObj: this,
    dataProvider: CONTACT_DATA_PROVIDER,
    dataColumns: [COLUMN_NAME_PHONE],
    onSelectedRecord: (DataRecord? dataRecord) {
      // ...
      setState(() {});
    },
  ),
);
```

#### onDataChunk

##### DataChunk

| Property         | Description                                                                                         |
|------------------|-----------------------------------------------------------------------------------------------------|
| data             | Map that holds the requested data. `Key` is the index in the DataBook.                              |
| columnDefinition | List of all column definitions, order is the same as the columnNames requested in DataSubscription. |
| from             | Index of the first record                                                                           |
| to               | Index of the last fetched record                                                                    |

To fetch more than just the currently active row, you have to specify `from: 0` and
use `onDataChunk`.
You can then use `dataChunk.data` to retrieve the data.

```dart
IUiService().registerDataSubscription(
  pDataSubscription: DataSubscription(
    subbedObj: this,
    dataProvider: CONTACT_DATA_PROVIDER,
    from: 0,
    dataColumns: [COLUMN_NAME_EVENT, COLUMN_NAME_DAYS_FROM_TODAY],
    onDataChunk: (DataChunk dataChunk) {
       // ...
      setState(() {});
    },
  ),
);
```

### disposeDataSubscription

Dispose your subscription in your `State.dispose()` method.

```dart
IUiService().disposeDataSubscription(pSubscriber: this);
```

# Services

Services are classes that provide various "business logic" methods that are used internally by the
framework but also accessible for custom app developers.

Every service is accessible by using the constructor of their interface, this retrieves the
singleton instance of the particular service.

E.g.:

```dart
IUiService();
```

## ConfigController

Allows to read, update and listen to user settings and manages the file manager.

The config controller usually loads all properties of the currently running app, if
any, therefore, there is no need to request properties for specific apps.<br>
However, if you really want to access properties of a specific saved app use `App.getApp`.

### User settings

Every property getter will return a `ValueListenable`, this can be used to listen for updates,
however if you only need a one-time value, you can use `.value` on the Listenable.

And all property setters are async as the underlying persistence-platform is async.

### Global properties

E.g.: Current theme preference

```dart
// Getter
ConfigController().themePreference.value;
// Setter
ConfigController().updateThemePreference(ThemeMode.dark);
```

### App-specific properties

E.g.: Name of the current app

```dart
// Getter
ConfigController().appName.value;
// Setter
ConfigController().updateAppName("newName");
```

### getConfigService

Allows to access the low-level service which persists and loads the settings from a persistent
storage.
Currently only SharedPreferences/NSUserDefaults are supported.

### getFileManager

Allows to retrieve an instance of the FileManager to access saved files of the current app.

### getPlatformLocale

Retrieves the current platform locale, usually everything locale-depending is already handled by the
framework.

### getPlatformTimeZone

Similar to `getPlatformLocale`, retrieves the current platform timezone.

### getAppConfig

Allows to access the original loaded app config.

Instead of using this directly, try to use their respective getters in the controller directly, as
this can contain stale values!

To learn more about configuration loading, head over to [Configuration](Configuration).

### customStartupProperties (get/update)

A map of all custom properties that are sent in the StartupRequest and are then accessible from the
server-side.

## UiService

### i18n (Internationalization)

Gives access to the provided translations.

#### translate

Translates the provided string using the currently active translations.
If there is no matching translation, the original value is returned.

### sendCommand

Sends a command using the `CommandService` but handles the possible error by
using `IUiService().handleAsyncError()`.

Therefore, don't use `catchError` on this method, instead use the CommandService directly!

### handleAsyncError

Provides a multiple-purpose error handler for Futures which logs the exception and show a
user-friendly dialog.

### routeToMenu

Routes the user to the application menu.

### routeToWorkScreen

Routes the user to the specified work screen, which will either trigger an OpenScreenCommand or
displayed the already opened screen.

### routeToSettings

Routes the user to the settings page.

### routeToLogin

Routes the user to the login page.

### routeToCustomScreen

Routes the user to a custom screen, specified by the full path.

### routeToAppOverview

Routes the user to the app overview and stops the currently running app (if applicable).

## CommandService

### sendCommand

Processes the incoming command by executing its processor and all follow-up commands.

### sendCommands

Processes the incoming commands the same as `sendCommand` but returns only after the last command
finished executing.
