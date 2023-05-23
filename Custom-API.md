# AppManager

In this section, we will explore the App Manager, a powerful class that allows developers to
customize the behavior of our framework. By using the App Manager, you can override various internal app behavior as needed and hook onto certain actions the app is currently undertaking.

## registerScreen

Registers a [Custom Screen](https://github.com/sibvisions/flutter_jvx/wiki/Custom-API#custom-screens) which either replaces an existing screen or adds a new one.

Although it is recommended to provide your own menu item via `menuItem`,
especially when creating a new screen or replacing a screen in offline mode,
there are ways to evade a missing menu item:

* In case of a replacing screen and the screen is only shown online,
  the menu item provided by the original screen is being used.
* Otherwise, a menu item is constructed using the values from `customScreen`.

A `menuItem` is always required when registering an offline screen (`CustomScreen.offline`).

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
| sendOpenScreenRequests | (ShowOnline `true` must be true) Whether this screen should send open screen requests to the server. (Does not send request while in offline mode.) |
| screenTitle            | Title displayed in the AppBar when this screen is active.                                   |
| screenBuilder          | If provided, the builder is used to wrap or replace the original screen.                    |

### Menu item properties

| Property         | Description                                                          |
|------------------|----------------------------------------------------------------------|
| label            | The label text of the menu item.                                     |
| alternativeLabel | An alternative, mostly shorter, version of the label. Will be shown in the default sidemenus. If not provided, uses label instead.|
| group            | The group name under which this item should appear.                  |
| faIcon           | Shortcut to provide a FontAwesome Icon without using `imageBuilder`. |
| imageBuilder     | Builder for custom icons.                                            |

## getMenuMode

Allows to override the global menu mode. 
The following modes are permissible: GRID, LIST, DRAWER, TABS
Returning null uses the current mode.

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

Allows to manually add menu items or modify exiting items. Your registered CustomScreens are contained in the provided MenuModel as MenuItemModels. There is no need to add them here.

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

Can be used to modify the list before each request, add new headers or remove exiting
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

Allows to modify the follow up commands after the execution of a command. Say, you wish to prevent the deletion of a screen once it has been closed, you could achieve this by excluding the DeleteScreenCommand of the list of commands. It would then not get executed. Be warned! This method gets executed on every possible command and their follow up commands. Significant performance issues can arise in the whole application the more this function takes to compute. This method can be called multiple times per second!

## modifyResponses

A low-level variant of `modifyCommands`, can be used to modify the response of a request directly after we received them from the server. These are already parsed `ApiResponse` objects. To modify the raw response, see [handleResponse](https://github.com/sibvisions/flutter_jvx/wiki/Custom-API#handleResponse)

## handleResponse

Allows to fully handle a response returned by the server, before the response gets parsed by us into their respective `ApiResponse` objects.
Useful for custom 2FA handling and its possible to trigger a resend of the original request.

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
This happens either directly after the startup (in case of an auto-login) or after the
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
Used to subscribe to data changes in [IUiService]. 

As an app is used, data undergoes changes. To stay informed about these changes, DataSubscriptions are utilized. When different sections of a data provider are updated, the components that have registered a callback will receive these changes.

Example for a dataprovider and a column:

```dart
static const String CONTACT_DATA_PROVIDER = "JVxMobileDemo/Con-CG/contacts#4";
static const String COLUMN_NAME_PHONE = "PHONE";
```

### registerDataSubscription

Every component/widget that should get notified about relevant changes to a data provider must be subscribed. The first requirement is that the widget is a StatefulWidget to hold the data. Futhermore Stateful widgets know when they are created and when they are disposed of. (initState & dispose) Functions you must use to subscribe/unsubscribe these subcriptions.

In your `State.initState()` method register your state to receive data updates.

```dart
IUiService().registerDataSubscription(
  pDataSubscription: DataSubscription(
    subbedObj: this,
    dataProvider: model.dataProvider,
    from: 0,
    to: FlTableWrapper.DEFAULT_ITEM_COUNT_PER_PAGE * pageCount,
    onSelectedRecord: _receiveSelectedRecord,
    onDataChunk: _receiveTableData,
    onMetaData: _receiveMetaData,
    onReload: _onDataProviderReload,
    onDataToDisplayMapChanged: _onDataToDisplayMapChanged,
    dataColumns: null,
  ),
);
```

### disposeDataSubscription

Dispose your subscription in your `State.dispose()` method.

```dart
IUiService().disposeDataSubscription(pSubscriber: this);
```


### DataSubscription

| Property          | Required | Description                                                         |
|-------------------|:--------:|-----------------------------------------------------------|
| subbedObj | X |Reference to creator of this subscription.                                               |
| dataProvider| X |Data provider from which data will be fetched.                                               |
| onSelectedRecord| O | Will be called when the selected row changes. If the selected row is not yet fetched, returns null. |
| onDataChunk| O |Will be called when the data in the subscribed range changes. |
| dataColumns| O |Which columns to subscribe to. If null, all will be retrieved. Works for both onDataChunk and onSelectedRecord. The order of this list is important, as it will be used to determine the order of the data. |
| from | O |Index from which data will be fetched. Must be >= 0 if onDataChunk is not null.                                              |
| to| O |Index to which data will be fetched. If null or -1 - will return all data from provider and fetches all if necessary. |
| onMetaData| O |Will be called if the meta data changes.                                              |
| onDataToDisplayMapChanged| O |Will be called if data maps of referenced data books are changed. |
| onReload| O |Called with the selected row index of the data provider when it has been reloaded by the server. The return value of this function then acts as the new `to` of this subscription.|
| onPage| O | Will be called when a data page is reloaded. |


#### onSelectedRecord
Will be called if the currently selected record of a data provider changes. 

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

##### DataRecord

Null if no record is selected or if the selected record is not fetched.

| Property          | Description                                                         |
|-------------------|---------------------------------------------------------------------|
| index             | Index of this record.                                               |
| selectedColumn    | The name of the selected column.                                    |
| columnDefinitions | Info about the columns.                                             |
| values            | Values of this row, order corresponds to order of ColumnDefinitions |

You can then use `dataRecord?.values` to retrieve the data.

#### onDataChunk

Will be called if the data in the subscribed range has been changed.

onDataChunk can only be used if from is >= 0. Will receive records up to `to`. If no `to` is set, will receive all the data of this dataprovider.

##### DataChunk

| Property         | Description                                                                                         |
|------------------|-----------------------------------------------------------------------------------------------------|
| data             | Map that holds the requested data. `Key` is the index in the DataBook.                              |
| columnDefinition | List of all column definitions, order is the same as the columnNames requested in DataSubscription. |
| from             | Index of the first record                                                                           |
| to               | Index of the last fetched record                                                                    |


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

Therefore, don't use `catchError` on this method. If have a need to handle the errors, use the CommandService instead.

### handleAsyncError

Provides a multiple-purpose error handler for Futures which logs the exception and shows a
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
