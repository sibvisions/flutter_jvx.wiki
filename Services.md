Services are classes that provide various "business logic" methods that are used internally by the
framework but also accessible for custom app developers.

Every service is accessible by using the constructor of their interface, which in turn retrieves the
singleton instance of the service.

**Example**

How to send a command with the CommandService

```dart
ICommandService().sendCommand(BaseCommand());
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

Every property getter will return a _ValueListenable_, this can be used to listen for updates.
If listening to a value is not needed, it can simply be accessed by calling `.value` on the
Listenable.

All property setters are async as the underlying persistence-platform is async.

## Global properties

Global properties affect the framework itself. They adjust values and properties that change the way
any loaded app is represented. They can change, but they carry over to any app currently running,
regardless of what app is running. An example is the current theme mode of either dark or light.

**Example**

```dart
// Getter
IConfigService().themePreference.value;
// Setter
IConfigService().updateThemePreference(ThemeMode.dark);
```

## App properties

App properties are the opposite of global properties and are changed depending on the app that is
currently running. An example is the app name.

**Example**

```dart
// Getter
IConfigService().appName.value;
// Setter
IConfigService().updateAppName("newName");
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

Retrieves the current platform locale. The framework usually already handles the locale .

## Time Zone

```dart
String? getPlatformTimeZone()
```

Similar to `getPlatformLocale`, retrieves the current platform timezone.

## Retrieve original app configuration

```dart
AppConfig? getAppConfig()
```

Retrieves the original config of the framework app. This can contain stale values and does not
represent the current active configuration.
*This is not the configuration of a running JVx app! For this,
see [here!](#access-config-of-any-app)*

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

## Internationalization & Translations

```dart
I18n i18n();
```

Gives access to the provided translations. To translate a text, simply
invoke `.translate("Text to translate")`. Translates the provided string using the currently active
translations. If there is no matching translation, the original value is returned.

There are 2 methods.

```dart
// Translates text with app translation, falls back onto [translateLocal]
String translate(String text)
// Translates text with local translation included in flutter_jvx. Falls back onto the string itself.
String translateLocal(String text)
```

For convenience’s sake, these two functions are exposed in the FlutterUI class as static methods.

```dart
FlutterUI.translate("TEXT");
FlutterUI.translateLocal("TEXT");
```

## Routing to the menu

```dart
void routeToMenu({bool pReplaceRoute = false})
```

Routes the user to the application menu. If `pReplaceRoute` is `true`, then the route will not add
to the history, but replaces it, preventing

## Routing to a work-screen

```dart
void routeToWorkScreen({required String pScreenName, bool pReplaceRoute = false})
```

Routes the user to the specified work-screen. All necessary server communication will be handles by
the work-screen instance once routed there.

## Routing to the settings

```dart
void routeToSettings({bool pReplaceRoute = false})
```

Routes the user to the settings page.

This will work even in the web-frame, which usually has the settings as a drawer on the right hand
side of the menu. So only if you explicitly want to route to the settings page, should you do so
with this function in the web.

## Routing to the app overview

```dart
Future<void> routeToAppOverview()
```

Routes the user to the app overview and stops the currently running app (if applicable). Clears the
routing history!

# CommandService

## Execute a command

[showDialogOnError] If false, an error message dialog will be shown if an error occurs.

[delayUILocking] If true, will delay the ui lock until the loading bar is shown. Overrides command specific settings if set.

[showLoading] If true, will show the loading bar. Overrides command specific settings if set.

```dart
  Future<bool> sendCommand(
    BaseCommand command, {
    bool showDialogOnError = true,
    bool? delayUILocking,
    bool? showLoading,
  });
```

Sends a command and handles possible errors. The returned boolean of this future will indicate whether or not the command has been successfully executed.

The Future returned by this method will not fire errors, so `.catchError` will not work. `.then`s will always be
executed.


## Execute multiple chained commands

[showDialogOnError] If false, an error message dialog will be shown if an error occurs.

[abortOnFirstError] If true, will abort processing on the first error, otherwise the other commands will still be executed, even if an error has occurred.

[delayUILocking] If true, will delay the ui lock until the loading bar is shown. Overrides command specific settings if set. But only for the first command.

[showLoading] If true, will show the loading bar. Overrides command specific settings if set. But only for the first command.
  
```dart
  Future<bool> sendCommands(
    List<BaseCommand> commands, {
    bool showDialogOnError = true,
    bool abortOnFirstError = true,
    bool? delayUILocking,
    bool? showLoading,
  });
```