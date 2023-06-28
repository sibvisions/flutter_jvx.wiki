This section will explore the App Manager, a powerful class that allows developers to
customize the behavior of the application. Using the App Manager allows overriding various internal
app behaviors and hook onto certain actions the app is currently undertaking.

[Example AppManager](https://github.com/sibvisions/flutter_jvx.example/blob/main/lib/screen_manager.dart)


# How to register a custom screen
```dart
void registerScreen(CustomScreen customScreen, {CustomMenuItem? menuItem})
```

Registers a Custom Screen, which either replaces an existing screen or adds a new one. 
Should be put into the constructor of the App Manager.

Although it is recommended to provide your own menu item via `menuItem`,
especially when creating a new screen or replacing a screen in offline mode,
there are ways to evade a missing menu item:

* In case of a replacing screen and the screen is only shown online,
  the menu item provided by the original screen is being used.
* Otherwise, a menu item is constructed using the values from `customScreen`.

A `menuItem` is required when registering an offline screen (`CustomScreen.offline`).

```dart
static const String HELLO_ID = "Hello";
```

**[Example](https://github.com/sibvisions/flutter_jvx.example/blob/main/lib/screen_manager.dart#L40-L57)**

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

## CustomScreen properties

| Property               | Description                                                                                                                                         |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| key                    | Unique ID used to identify and possibly replace a screen.                                                                                           |
| sendOpenScreenRequests | (ShowOnline `true` must be true) Whether this screen should send open screen requests to the server. (Does not send request while in offline mode.) |
| screenTitle            | Title displayed in the AppBar when this screen is active.                                                                                           |
| screenBuilder          | If provided, the builder is used to wrap or replace the original screen.                                                                            |
| headerBuilder          | If provided, the builder is used to provide a custom header for this screen. The custom header is added between the AppBar and the screen. |
| footerBuilder          | If provided, the builder is used to provide a custom footer for this screen. The custom footer is added below the screen.|
| replaceComponents      | A list of custom components that replace already existing components inside the screen. |

## CustomMenuItem properties

| Property         | Description                                                                                                                         |
|------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| label            | The label text of the menu item.                                                                                                    |
| alternativeLabel | An alternative, mostly shorter, version of the label. Will be shown in the default side-menus. If not provided, uses label instead. |
| group            | The group name under which this item should appear.                                                                                 |
| faIcon           | Shortcut to provide a FontAwesome Icon without using `imageBuilder`.                                                                |
| imageBuilder     | Builder for custom icons.                                                                                                           |

## Replace components with custom components
Additionally to replacing entire screens, it is possible to replace individual components in a screen. When registering a screen, the property `replaceComponents` takes a list of `CustomComponent`. To identify which component to replace, the unique name of the component must be set. 

**CustomComponent properties**

| Property         | Description                                                                                                                         |
|------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| componentName    | The name of the replacing component. |
| componentBuilder | The builder returning the custom widget. This builder provides the `BuildContext` and the `FlComponentModel` of the replaced component.         |
| minSize          | The minimum size this component. If not set, uses the one provided by the model of the original component.                                                                                 |
| maxSize          | The maximum size this component. If not set, uses the one provided by the model of the original component.                                                                         |
| preferredSize    | The preferred size this component. If not set, uses the one provided by the model of the original component. If not set, neither by this property nor by the model of the original component, the widget will be asked for its intrinsic height. Therefore the uppermost widget in the custom component should either support having its intrinsic height asked, or set this property. For example, a LayoutBuilder can not be asked for its intrinsic height, therefore this property must be set. |

**[Example](https://github.com/sibvisions/flutter_jvx.example/blob/main/lib/screen_manager.dart#L106-L131)**

```dart
registerScreen(
  CustomScreen.online(
	key: CONTACTS_COMP_ID,
	screenTitle: "Custom Contacts",
	replaceComponents: [
	  CustomComponent(
		componentName: "Con-CG_NT_contacts",
		componentBuilder: (context, model) => const CoCustomComponentWidget(),
		preferredSize: const Size(300, 300),
		maxSize: const Size(100, 100),
		minSize: const Size(50, 50),
	  )
	],
	headerBuilder: (context) => const CustomHeaderAndFooterWidget(
	  text: "This is a custom header",
	),
	footerBuilder: (context) => const CustomHeaderAndFooterWidget(
	  text: "This is a custom footer",
	),
  ),
  menuItem: CustomMenuItem(
	label: "Contacts",
	group: "Example",
	faIcon: FontAwesomeIcons.userLarge,
  ),
);
```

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

Allows to manually add menu items or modify exiting items. Registered CustomScreens are already
contained in the provided MenuModel as MenuItemModels.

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

Can be used to modify a command which is to be executed. Default implementation returns
original [pSentCommand]. This method can be used to modify command properties, return a different
command or even return null to cancel the command.

**Be warned!** This method gets executed on every possible command.  
Significant performance issues can arise in the whole application the more this function takes to
compute.  
This method can be called multiple times within a second.

**Example**

How to intercept SetValuesCommands and block the ones which want to modify the databook called "
BLOCKED"

```dart
@override
BaseCommand? interceptCommand(BaseCommand pSentCommand) {
	if (pSentCommand is SetValuesCommand && pSentCommand.dataProvider == "BLOCKED") {  
	  return null;  
	}
}  
  
return pSentCommand;
```

# Intercept follow-up commands - Modify, Block, Change

```dart
void modifyFollowUpCommands(BaseCommand pParentCommand, List<BaseCommand> pFollowUpCommands)
```

Can be used to modify the commands which follow on a recently executed command.  
This method can be used to modify command properties, return different commands or remove commands
to cancel them.

**Be warned!** This method gets executed on every possible command.  
Significant performance issues can arise in the whole application the more this function takes to
compute.  
This method can be called multiple times within a second.

**Example**

How to block the execution of every follow-up command of the PressButtonCommand when the button "
btnLogout" had been pressed.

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

A low-level variant of `modifyFollowUpCommands`. Can be used to modify the responses of a request
directly after they have been parsed from the response. So called `ApiResponse` objects. To modify
the raw response, see [handleResponse](API#handleResponse)

# Raw response - Modify, Change [e.g. Handle 2FA]

```dart
Future<Response> handleResponse(  
  ApiRequest request,  
  Response originalResponse,  
  Future<Response> Function() resendRequest,  
)
```

Allows to fully handle a response returned by the server, before the response gets parsed by us into
their respective `ApiResponse` objects.
Useful for custom 2FA handling, and it's possible to trigger a resend of the original request.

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

# Application Parameters - Modify, Change
```dart
void updateApplicationParameters(ApplicationParameters pApplicationParameters)
```

Can be used to override some parameters the server sends on startup.

**Example**

```dart
  void modifyApplicationParameters(ApplicationParameters pApplicationParameters) {
    pApplicationParameters.applicationTitleName = "My App";
    pApplicationParameters.applicationTitleWeb = "My App";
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

Is being called after a successful startup of an app. Every follow-up command of the startup has
been executed as well. To intercept follow-up commands use [modifyFollowUpCommands]()

# Callback when routing to the menu

```dart
void onMenuPage(String pScreenName)
```

Is being called when we route to the menu.
This happens either directly after the startup (in case of an auto-login) or after the
login.

# Callback when routing to a work screen

```dart
void onScreenPage(String pScreenName)
```

Is being called with the name of the screen when we route to a work-screen.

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