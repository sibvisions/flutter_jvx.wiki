
This section will explore the App Manager, a powerful class that allows developers to
customize the behavior of this framework. Using the App Manager allows overriding various internal app behaviors and hook onto certain actions the app is currently undertaking.

[Example AppManager](https://github.com/sibvisions/flutter_jvx.example/blob/main/lib/screen_manager.dart)

# Change the main menu style
```dart
MenuMode? getMenuMode(MenuMode pCurrentMode)
```

Allows to override the global menu mode, which changes the way the menu represents its items.
The following modes are permissible: GRID, LIST, DRAWER, TABS

**Example**

```dart
@override
MenuMode getMenuMode(MenuMode pCurrentMode) {
  if (pCurrentMode == MenuMode.LIST) {
    return MenuMode.TABS;
  }
  return super.getMenuMode(pCurrentMode);
}
```

# Add or remove menu items 
```dart
void modifyMenuModel(MenuModel pMenuModel)
```

Allows to manually add menu items or modify exiting items. Registered CustomScreens are already contained in the provided MenuModel as MenuItemModels. 

**Example**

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

# Add or remove headers for requests
```dart
void modifyHeaders(Map<String, dynamic> headers)
```
Can be used to add, modify or remove headers from the list for each request.

**Example**

```dart
@override
void modifyHeaders(Map<String, dynamic> headers) {
  headers["X-JVx"] = 1;
}
```

# Add or remove cookies for requests
```dart
void modifyCookies(List<Cookie> cookies)
```
Same as `modifyHeaders`. Allows to modify the cookies for each request.

**Example** 

```dart
@override
void modifyCookies(List<Cookie> cookies) {
  if (authCookie != null) {
    cookies.add(authCookie!);
  }
}
```

# Intercept command 
```dart
BaseCommand? interceptCommand(BaseCommand pSentCommand)
```
Can be used to modify a command which is to be executed. Default implementation returns original [pSentCommand]. This method can be used to modify command properties, return a different command or even return null to cancel the command.  

**Be warned!** This method gets executed on every possible command.  
Significant performance issues can arise in the whole application the more this function takes to compute.  
This method can be called multiple times within a second.

**Example**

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

#  Intercept follow up commands - Modify, Block, Change
```dart
void modifyFollowUpCommands(BaseCommand pParentCommand, List<BaseCommand> pFollowUpCommands)
```
Can be used to modify the commands which follow on a recently executed command.  
This method can be used to modify command properties, return different commands or remove commands to cancel them.  

**Be warned!** This method gets executed on every possible command.  
Significant performance issues can arise in the whole application the more this function takes to compute.  
This method can be called multiple times within a second.

**Example**

How to block the execution of every follow up command of the PressButtonCommand when the button "btnLogout" had been pressed.
```dart
@override
void modifyFollowUpCommands(BaseCommand pParentCommand, List<BaseCommand> pFollowUpCommands) {
	if (pParentCommand is PressButtonCommand && pParentCommand.componentName == "btnLogout") {  
	  pFollowUpCommands.clear();  
	}
}
```
# Intercept responses - Modify, Block, Change
```dart
void modifyResponses(ApiInteraction responses)
```

A low-level variant of `modifyFollowUpCommands`. Can be used to modify the responses of a request directly after they have been parsed from the response. So called `ApiResponse` objects. To modify the raw response, see [handleResponse](API#handleResponse)

# Raw response - Modify, Change [e.g. Handle 2FA]
```dart
Future<Response> handleResponse(  
  ApiRequest request,  
  Response originalResponse,  
  Future<Response> Function() resendRequest,  
)
```
Allows to fully handle a response returned by the server, before the response gets parsed by us into their respective `ApiResponse` objects.
Useful for custom 2FA handling and its possible to trigger a resend of the original request.

**Example**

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

# Callback immediately before startup
```dart
void onInitStartup()
```
Is being called before a startup of an app is executed.

# Callback for a successful startup
```dart
void onSuccessfulStartup()
```
Is being called after a successful startup of an app. Every follow up command of the startup has been executed as well. To intercept follow up commands use [modifyFollowUpCommands]()

# Callback when routing to the menu
```dart
void onMenuPage(String pScreenName)
```
Is being called when we route to the menu.
This happens either directly after the startup (in case of an auto-login) or after the
login.

# Callback when routing to a workscreen
```dart
void onScreenPage(String pScreenName)
```
Is being called with the name of the screen when we route to a work screen.

**Example**
The name can be used to, for example, get the menu item of this screen.

```dart
IUiService().getMenuItem(pScreenName);
```

# Callback when routing to the settings page
```dart
void onSettingPage()
```

Is being called when we route to the settings.
This can happen while an app is actively running or the user is on the app overview.

# Callback when routing to the login page
```dart
void onLoginPage()
```

Is being called when we route to the login.