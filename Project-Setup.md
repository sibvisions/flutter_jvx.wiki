# Flutter JVx Setup

## Create a new project that uses Flutter JVx

### Init

Create a new Flutter project:

```sh
flutter create <project_name> --platforms android,ios,web
```

### Add Flutter JVx

Add a `flutter_jvx` as a dependency to your `pubspec.yaml` file:

```yaml
flutter_jvx:
  git:
    url: https://github.com/sibvisions/flutter_jvx.git
```

With `pub upgrade` you can retrieve the latest commit from the selected ref (main is the default
ref).

### Start the app

To start the app, simply replace the `runApp` call in the void main to `FlutterUI.start(FlutterUI(...))`

For more information regarding the configuration of the application, see [here.](https://github.com/sibvisions/flutter_jvx/wiki/Configuration)

[Example Project](https://github.com/sibvisions/flutter_jvx.example/blob/main/lib/main.dart)

Example:
```
void main() {
  FlutterUI.start(
    FlutterUI(
      splashBuilder: (context, snapshot) => JVxSplash(
        snapshot: snapshot,
        showAppName: false,
        logo: Image.asset("assets/example_logo.png", width: 212),
        branding: Image.asset("assets/example_branding.png", width: 200),
        background: SvgPicture.asset(
          "assets/Bg.svg",
          fit: BoxFit.fill,
        ),
      ),
      backgroundBuilder: (context) => SvgPicture.asset(
        "assets/Bg.svg",
        fit: BoxFit.fill,
      ),
    ),
  );
}
```

### Native splash

Generate/update native splash
using [`flutter_native_splash`](https://pub.dev/packages/flutter_native_splash#2-run-the-package):

```sh
flutter pub run flutter_native_splash:create
```

## Release a new version of Flutter JVx

### Branch management

The main branches serves as the current and newest state of flutter_jvx. If a version is deemed ready to be released, a branch will be created from the main branch, with the overarching version number as its name. 2.*, 3.*, 4.* versions all get their own branch. 2.7, 2.8, 2.9, 3.0,.. Every minor version will then be tagged with their corresponding commit in the branch. v3.0.1 is a tag on a commit in the 3.0 branch. 

Bugfixes that are relevant for the main branch and a version branch should be checked into the main and cherry picked into the version branch. Tags must be deleted and recreated onto the new commit in the version branch. See [Preparation](https://github.com/sibvisions/flutter_jvx/wiki/Project-Setup#preparation)

### Update all local tags to the github tags

   ```sh
   git fetch --tags --prune-tags --force
   ```

### Preparation

1. Delete remote tag<br>
   (Only necessary if replacing existing tag)
   ```sh
   git push -d origin v2.X.X
   ```
2. Delete local tag<br>
   (Only necessary if replacing existing tag)
   ```sh
   git tag -d v2.X.X
   ```
3. Create tag
   ```sh
   git tag v2.X.X
   ```
4. Push tag
   ```sh
   git push origin v2.X.X
   ```

## Build Flutter JVx

Build with our build script: https://doc.sibvisions.com/flutterui/build_release

Build directly via Flutter tools: https://docs.flutter.dev/testing/build-modes

## Generate docs

`dart doc .`