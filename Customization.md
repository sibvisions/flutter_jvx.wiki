# Customize app experience

In this section, we will cover customizing the app experience by implementing custom widgets. Through these customizations, developers can create visually appealing and personalized experiences for their users.

## Splash

You can either use the per-default provided splash screen or provide your own customized version.
This is a simple as providing a builder to the `FlutterUI` constructor:

```dart
FlutterUI(
    // ...
    splashBuilder: (context, snapshot) => const ExampleSplash(snapshot),
)
```

The `snapshot` parameter is
an [AsyncSnapshot](https://api.flutter.dev/flutter/widgets/AsyncSnapshot-class.html) which provides
the status of the StartupCommand.

Here's an example implementation using the Flutter logo:

```dart
class ExampleSplash extends StatelessWidget {
  final AsyncSnapshot? snapshot;

  const ExampleSplash(this.snapshot, {super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Column(
        mainAxisAlignment: MainAxisAlignment.spaceEvenly,
        crossAxisAlignment: CrossAxisAlignment.center,
        children: [
          const Padding(
            padding: EdgeInsets.all(32.0),
            child: FlutterLogo(size: 300),
          ),
          Center(
            child: Text(
              IConfigService().title.value ?? "Title",
              style: const TextStyle(fontSize: 40, fontWeight: FontWeight.bold),
            ),
          ),
          Center(
            child: SizedBox.square(
              dimension: 100,
              child: snapshot?.connectionState == ConnectionState.waiting ? const CircularProgressIndicator() : null,
            ),
          ),
        ],
      ),
    );
  }
}
```

https://github.com/sibvisions/flutter_jvx.example/blob/main/lib/customization/splash.dart

### Native splash

To incorporate a native splash (this is the one shown at the startup of the Android/iOS App), you
can configure it manually or use a package like this (recommended):
https://pub.dev/packages/flutter_native_splash.

## Login

You can also customize the login screen by providing a builder in the `FlutterUI` constructor:

```dart
FlutterUI(
    // ...
    loginBuilder: (context, mode) => ExampleLogin(mode: mode),
)
```

The `mode` parameter tells your widget which mode it should display.

Extend one of our Login classes (DefaultLogin/ModernLogin)
and override the `buildCard` method.

```dart
class ExampleLogin extends ModernLogin {
  const ExampleLogin({super.key, required super.mode});

  @override
  Widget buildCard(BuildContext context, LoginMode? mode) {
    if (mode == LoginMode.LostPassword) {
      return Column(
        children: [
          Text(
            "Please contact your support desk for further instructions.",
            style: Theme.of(context).textTheme.titleLarge,
            textAlign: TextAlign.center,
          ),
          const Padding(padding: EdgeInsets.symmetric(vertical: 5)),
          TextButton(
            onPressed: () => LoginPage.changeMode(mode: LoginMode.Manual),
            child: Text(FlutterUI.translate("Back")),
          )
        ],
      );
    }
    return super.buildCard(context, mode);
  }
}
```

https://github.com/sibvisions/flutter_jvx.example/blob/main/lib/customization/login.dart

### Custom API

To use common login functions, call their respective methods in [`LoginPage`](https://github.com/sibvisions/flutter_jvx/blob/main/lib/src/mask/login/login_page.dart).

#### changeMode

Changes the current login mode, useful to return to the `Manual` card.

##### LoginModes

* Manual (default)
* ChangePassword
* ChangeOneTimePassword
* LostPassword
* Automatic
* MFTextInput
* MFWait
* MFURL

#### doLogin

Handles the default login.

#### doMFALogin

Handles an MFA login.

#### openMFAURL

Opens a web view to display the MFA url.

#### cancelLogin

Cancels the login and sends the server a CancelLoginCommand.

#### doResetPassword

Handles a password reset.

#### doChangePassword

Handles a password change, displays a message view when the user is logged in or changes the login card in case the login page is displayed.

#### doChangePasswordOTP

Similar to `doChangePassword` but with a one-time-password.

## Menu

You can also customize the menu visible in the home page by providing a builder in
the `FlutterUI` constructor:

```dart
FlutterUI(
    // ...
    menuBuilder: (context, key, mode, menuModel, onClick, grouped, sticky, groupOnlyOnMultiple) =>
        ExampleMenu(key: key, menuModel, onClick),
)
```

When `null` is returned in the `menuBuilder`, it automatically falls back to the default menu.

| Parameter             | Description                                                                   |
|-----------------------|-------------------------------------------------------------------------------|
| `key`                 | In most cases, a `PageStorageKey` to save the scroll position of your menu.   |
| `mode`                | The mode that was sent by the server.                                         |
| `menuModel`           | Contains the final menu items which should be displayed.                      |
| `onClick`             | Callback to be executed when a menu item is pressed.                          |
| `grouped`             | Controls whether the items should be grouped by their respective groups.      |
| `sticky`              | Controls whether the group headers should be sticky during scrolling.         |
| `groupOnlyOnMultiple` | Controls whether groups should only be shown if there is more than one group. |

You can either provide your own custom widget or use one of our existing menu implementations and
customize it to your needs.

```dart
class ExampleMenu extends StatelessWidget {
  const ExampleMenu(this.menuModel, this.onClick, {super.key});

  @override
  Widget build(BuildContext context) {
    return GridMenu(
      menuModel: menuModel,
      onClick: onClick,
      grouped: true,
      sticky: true,
      groupOnlyOnMultiple: false,
      mainAxisSpacing: 10,
      crossAxisSpacing: 10,
    );
  }
}
```

https://github.com/sibvisions/flutter_jvx.example/blob/main/lib/customization/menu.dart

## App Overview Background

The `backgroundBuilder` allows providing a custom background for the AppOverview:

```dart
FlutterUI(
    // ...
    backgroundBuilder: (context) => const Center(
      child: FlutterLogo(size: 350),
    ),
)
```

## WorkScreen

### setParameter

Allows you to set launcher parameter on the server at anytime.

```dart
WorkScreen.setParameter({
  "weather.enabled": true,
  "thunder.enabled": false,
});
```

### setScreenParameter

Allows you to set screen parameter for any screen.

```dart
WorkScreen.setScreenParameter(
  screenLongName: screenLongName,
    parameter: {
      "weather.enabled": true,
      "thunder.enabled": false,
    },
);
```
