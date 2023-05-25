Services are classes that provide various "business logic" methods that are used internally by the
framework but also accessible for custom app developers.

Every service is accessible by using the constructor of their interface, which in turn retrieves the
singleton instance of the service.

**Example**

How to send a command with the UiService
```dart
IUiService().sendCommand(BaseCommand());
```

# ConfigService

Allows to read, update and listen to user settings and manages the file manager.

The config controller loads all properties of the currently running app, if
any.

## Access config of any app
 Access to properties of an app, which is currently not running, is possible through the _App_ class.

```dart
App.getApp(String id, {bool forceIfMissing = false})
```

## User settings

Every property getter will return a `ValueListenable`, this can be used to listen for updates.
If listening to a value is not needed, it can simple be accessed by calling `.value` on the Listenable.

All property setters are async as the underlying persistence-platform is async.

## Global properties
Global properties affect the framework itself. They adjust values and properties that change the way any loaded app is represented. They can change, but they carry over to any app currently running, regardless of what app is running. An example is the current theme mode of either dark or light. 

**Example**
```dart
// Getter
ConfigController().themePreference.value;
// Setter
ConfigController().updateThemePreference(ThemeMode.dark);
```

## App properties
App properties are the opposite of global properties and are affected by the app that is currently running. An example is the app name. Depending on which app is currently running, these values change.

**Example**
```dart
// Getter
ConfigController().appName.value;
// Setter
ConfigController().updateAppName("newName");
```

## ConfigHandler
Allows to access the low-level service which persists and loads the settings from a persistent
storage. Currently only SharedPreferences/NSUserDefaults are supported.

## FileManager
```dart
IFileManager getFileManager()
```

Allows to retrieve an instance of the FileManager to access saved files of the current app.

## Locale
```dart
String getPlatformLocale()
```
Retrieves the current platform locale. The framwork usually already handles the locale .

## Time Zone

```dart
String? getPlatformTimeZone()
```
Similar to `getPlatformLocale`, retrieves the current platform timezone.

## Retrieve original app configuration
```dart
AppConfig? getAppConfig()
```

Retrieves the original config of the framework app. This contains stale values and do not represent the current active configuration.
*This is not the configuration of a running JVx app!*

To learn more about configuration loading, head over to [Configuration](Configuration).

## Add/Remove custom parameters to the startup

```dart
// Getter
Map<String, dynamic> getCustomStartupProperties()
// Setter
void updateCustomStartupProperties(String pKey, dynamic pValue)
```
A map of all custom properties that are sent in the StartupRequest and are then accessible for the
server.

# UiService

## i18n (Internationalization)

Gives access to the provided translations.

### translate

Translates the provided string using the currently active translations.
If there is no matching translation, the original value is returned.

## sendCommand

Sends a command using the `CommandService` but handles the possible error by
using `IUiService().handleAsyncError()`.

Therefore, don't use `catchError` on this method. If have a need to handle the errors, use the CommandService instead.

## handleAsyncError

Provides a multiple-purpose error handler for Futures which logs the exception and shows a
user-friendly dialog.

## routeToMenu

Routes the user to the application menu.

## routeToWorkScreen

Routes the user to the specified work screen, which will either trigger an OpenScreenCommand or
displayed the already opened screen.

## routeToSettings

Routes the user to the settings page.

## routeToLogin

Routes the user to the login page.

## routeToCustomScreen

Routes the user to a custom screen, specified by the full path.

## routeToAppOverview

Routes the user to the app overview and stops the currently running app (if applicable).

# CommandService

## sendCommand

Processes the incoming command by executing its processor and all follow-up commands.
