# AppManager

In this section, we will explore the App Manager, a powerful class that allows developers to
customize the behavior of our framework. By using the App Manager, you can override various internal app behavior as needed and hook onto certain actions the app is currently undertaking.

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
