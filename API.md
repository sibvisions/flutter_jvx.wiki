
# AppManager

This section will explore the App Manager, a powerful class that allows developers to
customize the behavior of this framework. Using the App Manager allows overriding various internal app behaviors and hook onto certain actions the app is currently undertaking.

[Example AppManager](https://github.com/sibvisions/flutter_jvx.example/blob/main/lib/screen_manager.dart)

## Change the main menu style
```dart
MenuMode? getMenuMode(MenuMode pCurrentMode)
```

Allows to override the global menu mode, which changes the way the menu represents its items.
The following modes are permissible: GRID, LIST, DRAWER, TABS

### Example 
```dart
@override
MenuMode getMenuMode(MenuMode pCurrentMode) {
  if (pCurrentMode == MenuMode.LIST) {
    return MenuMode.TABS;
  }
  return super.getMenuMode(pCurrentMode);
}
```

## Add or remove menu items 
```dart
void modifyMenuModel(MenuModel pMenuModel)
```

Allows to manually add menu items or modify exiting items. Registered CustomScreens are already contained in the provided MenuModel as MenuItemModels. 

### Example 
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

## Add or remove headers for requests
```dart
void modifyHeaders(Map<String, dynamic> headers)
```
Can be used to add, modify or remove headers from the list for each request.

### Example 
```dart
@override
void modifyHeaders(Map<String, dynamic> headers) {
  headers["X-JVx"] = 1;
}
```

## Add or remove cookies for requests
```dart
void modifyCookies(List<Cookie> cookies)
```
Same as `modifyHeaders`. Allows to modify the cookies for each request.

### Example 
```dart
@override
void modifyCookies(List<Cookie> cookies) {
  if (authCookie != null) {
    cookies.add(authCookie!);
  }
}
```

## Intercept command 
```dart
BaseCommand? interceptCommand(BaseCommand pSentCommand)
```
Can be used to modify a command which is to be executed. Default implementation returns original [pSentCommand]. This method can be used to modify command properties, return a different command or even return null to cancel the command.  

**Be warned!** This method gets executed on every possible command.  
Significant performance issues can arise in the whole application the more this function takes to compute.  
This method can be called multiple times within a second.

### Example 
How to intercept SetValuesCommands and block the ones which want to modify the databook called "BLOCKED"
```dart
@override
BaseCommand? interceptCommand(BaseCommand pSentCommand) {
	if (pSentCommand is SetValuesCommand && pSentCommand.dataProvider == "BLOCKED") {  
	  return null;  
	}
}  
  
return pSentCommand;
```

##  Intercept follow up commands - Modify, Block, Change
```dart
void modifyFollowUpCommands(BaseCommand pParentCommand, List<BaseCommand> pFollowUpCommands)
```
Can be used to modify the commands which follow on a recently executed command.  
This method can be used to modify command properties, return different commands or remove commands to cancel them.  

**Be warned!** This method gets executed on every possible command.  
Significant performance issues can arise in the whole application the more this function takes to compute.  
This method can be called multiple times within a second.

### Example 
How to block the execution of every follow up command of the PressButtonCommand when the button "btnLogout" had been pressed.
```dart
@override
void modifyFollowUpCommands(BaseCommand pParentCommand, List<BaseCommand> pFollowUpCommands) {
	if (pParentCommand is PressButtonCommand && pParentCommand.componentName == "btnLogout") {  
	  pFollowUpCommands.clear();  
	}
}
```
## Intercept responses - Modify, Block, Change
```dart
void modifyResponses(ApiInteraction responses)
```

A low-level variant of `modifyFollowUpCommands`. Can be used to modify the responses of a request directly after they have been parsed from the response. So called `ApiResponse` objects. To modify the raw response, see [handleResponse](API#handleResponse)

## Raw response - Modify, Change [e.g. Handle 2FA]
```dart
Future<Response> handleResponse(  
  ApiRequest request,  
  Response originalResponse,  
  Future<Response> Function() resendRequest,  
)
```
Allows to fully handle a response returned by the server, before the response gets parsed by us into their respective `ApiResponse` objects.
Useful for custom 2FA handling and its possible to trigger a resend of the original request.

### Example 
2FA implementation:

```dart
@override
Future<Response> handleResponse(ApiRequest request, Response originalResponse, Function resendRequest) async {
  String responseBody = utf8.decode(originalResponse.data, allowMalformed: true);
  if (responseBody.contains("login.microsoftonline.com")) {
    bool success = await handle2FA(responseBody);
    if (success) {
	    return resendRequest();
	  } else {
		  return originalResponse;
		}
  }
  return originalResponse;
}
```

## Callback immediately before startup
```dart
void onInitStartup()
```
Is being called before a startup of an app is executed.

## Callback for a successful startup
```dart
void onSuccessfulStartup()
```
Is being called after a successful startup of an app. Every follow up command of the startup has been executed as well. To intercept follow up commands use [modifyFollowUpCommands]()

## Callback when routing to the menu
```dart
void onMenuPage(String pScreenName)
```
Is being called when we route to the menu.
This happens either directly after the startup (in case of an auto-login) or after the
login.

## Callback when routing to a workscreen
```dart
void onScreenPage(String pScreenName)
```
Is being called with the name of the screen when we route to a work screen.

### Get the menu item of this screen

```dart
IUiService().getMenuItem(pScreenName);
```

## Callback when routing to the settings page
```dart
void onSettingPage()
```

Is being called when we route to the settings.
This can happen while an app is actively running or the user is on the app overview.

## Callback when routing to the login page
```dart
void onLoginPage()
```

Is being called when we route to the login.

# Services

Services are classes that provide various "business logic" methods that are used internally by the
framework but also accessible for custom app developers.

Every service is accessible by using the constructor of their interface, which in turn retrieves the
singleton instance of the service.

### Example
How to send a command with the UiService
```dart
IUiService().sendCommand(BaseCommand());
```

## ConfigService

Allows to read, update and listen to user settings and manages the file manager.

The config controller loads all properties of the currently running app, if
any.

### Access config of any app
 Access to properties of an app, which is currently not running, is possible through the _App_ class.

```dart
App.getApp(String id, {bool forceIfMissing = false})
```

### User settings

Every property getter will return a `ValueListenable`, this can be used to listen for updates.
If listening to a value is not needed, it can simple be accessed by calling `.value` on the Listenable.

All property setters are async as the underlying persistence-platform is async.

### Global properties
Global properties affect the framework itself. They adjust values and properties that change the way any loaded app is represented. They can change, but they carry over to any app currently running, regardless of what app is running. An example is the current theme mode of either dark or light. 

#### Example
```dart
// Getter
ConfigController().themePreference.value;
// Setter
ConfigController().updateThemePreference(ThemeMode.dark);
```

### App properties
App properties are the opposite of global properties and are affected by the app that is currently running. An example is the app name. Depending on which app is currently running, these values change.

#### Example
```dart
// Getter
ConfigController().appName.value;
// Setter
ConfigController().updateAppName("newName");
```

### ConfigHandler
Allows to access the low-level service which persists and loads the settings from a persistent
storage. Currently only SharedPreferences/NSUserDefaults are supported.

### FileManager
```dart
IFileManager getFileManager()
```

Allows to retrieve an instance of the FileManager to access saved files of the current app.

### Locale
```dart
String getPlatformLocale()
```
Retrieves the current platform locale. The framwork usually already handles the locale .

### Time Zone

```dart
String? getPlatformTimeZone()
```
Similar to `getPlatformLocale`, retrieves the current platform timezone.

### Retrieve original app configuration
```dart
AppConfig? getAppConfig()
```

Retrieves the original config of the framework app. This contains stale values and do not represent the current active configuration.
*This is not the configuration of a running JVx app!*

To learn more about configuration loading, head over to [Configuration](Configuration).

### Add/Remove custom parameters to the startup

```dart
// Getter
Map<String, dynamic> getCustomStartupProperties()
// Setter
void updateCustomStartupProperties(String pKey, dynamic pValue)
```
A map of all custom properties that are sent in the StartupRequest and are then accessible for the
server.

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
