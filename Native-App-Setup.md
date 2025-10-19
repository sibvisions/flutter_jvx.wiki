# Native App Setup

## Add Push Notifications

We use [[Push|https://pub.dev/packages/push]] for the native push support. Please check the full readme and especially Installation chapter. It contains useful information which can help you to avoid problems.

### Setup Firebase Cloud Messaging (FCM) (= Push for Android Devices)

#### Short:

* Create Firebase Project and add app to it
* Download `google-services.json` and put into APK
* Add Gradle Plugin `com.google.gms.google-services`
* Retrieve private key to sign JWT (optional)

#### Create Firebase Project

_Note: Google Analytics are not required for Push Notifications!_

Go to [[Firebase|https://console.firebase.google.com/]] and create a new project, ideally with a similar
identifier as your app.
However, note that a single Firebase Project can contain more than one app!

Finally, add your app via its `applicationId` (e.g. `com.sibvisions.flutter_jvx`) to the project.

#### Local app setup

From here on you can go ahead and follow the wizard-like setup guide that is customized to your app
by Firebase itself and skip to [Authentication](#authentication-with-fcm).

_Hint: Flutter apps often still use the `buildscript` syntax._

Now you should be able to download the `google-services.json` from Firebase.
Place this file in your Flutter project under `android/app/google-services.json`.

Next add the `google-services` plugin to your `android/settings.gradle`

```groovy
id "dev.flutter.flutter-plugin-loader" version "1.0.0"
id "com.android.application" version "8.7.0" apply false
id "org.jetbrains.kotlin.android" version "2.1.0" apply false

id "com.google.gms.google-services" version "4.4.2" apply false.   //<- this line
```

and to `android/app/build.gradle`:

```groovy
id "com.android.application"
id "kotlin-android"
id "dev.flutter.flutter-gradle-plugin"

//not working without google-services.json
id "com.google.gms.google-services"    //<- this line
```

#### Authentication with FCM

_**Only required if you want to notify devices from your backend**_

There are multiple ways to authenticate your backend with the FCM, however, to achieve a single way
of authentication, regardless of the platform, the JVx.Mobile server uses the token-based
authentication which is similar to APNS.

##### Create a private key

Head over to the "Service Account" tab in your Firebase Project and click the "Generate new private
key" button, which should trigger the download of a json file named something
like `<firebase-project-name>-firebase-adminsdk-xxx.json` and contains your **private key**!

**Note: Save this file securely, as you can only download it once,
and it's the key to your account!**

Place this file in your backend server.

##### Collect required information

* `androidProjectName`: The Firebase Project Name.

The rest is already in the previously acquired json.

Sources:

* https://firebase.google.com/docs/android/setup
* https://firebase.google.com/docs/android/troubleshooting-faq#add-plugins-using-buildscript-syntax
* https://developers.google.com/identity/protocols/oauth2/service-account#jwt-auth

### Setup Apple Push Notification Service (APNS) (= Push for Apple/iOS Devices)

#### Short:

* Add code to `AppDelegate.swift`
* Add `Push Notifications` entitlement to your App ID
* Add `Push Notifications` capability to your profile
* Register key with **APNS** Service (optional)

#### Configure your app

To enable local notifications, open your `AppDelegate.swift` and insert the following code in
the `application` func:

```swift
if #available(iOS 10.0, *) {
  UNUserNotificationCenter.current().delegate = self as UNUserNotificationCenterDelegate
}
```

#### Configure your App ID

Go to your apple developer account and choose  your [[Identifiers|https://developer.apple.com/account/resources/identifiers/list]] and select. Then enable the `Push Notifications` Capability and click "Save" (Broadcast option is not required).

#### Configure your provisioning profile

Lastly, you need to configure your provisioning profile, this can be either done online in your
developer account or locally in Xcode, depending on your setup.

In Xcode select an appropriate **Target**, click **+ Capability** and select `Push Notifications`.

##### Background Modes

Enabling Background Modes is not required in our case, as we only send push notifications.
This could be used to send data-only notifications while your app is in the background.

#### Authentication with APNS

_**Only required if you want to notify devices from your backend**_

##### Create a private key

To be able to send notifications we need to authenticate our backend with the APNS.
First, log into your Apple Developer Account and go
to https://developer.apple.com/account/resources/authkeys/list.

Create a new key, ideally with a generic name as there can be only one key for the whole account (
not specific to your app), and select "Apple Push Notifications service (APNs)" under Services.

Click "Continue" then "Register" to download your private key and place it in your backend server.

**Note: Save this file securely, as you can only download it once,
and it's the key to your account!**

##### Collect required information

Additionally, to the private key file, you are required to supply the Key ID and your Team ID.
Both are viewable in the Account Portal at all times.

* `appleTeamId`: The **Team ID** can be seen on the top right where your logged in account is
  viewable, it's usually a 10-digit alphanumeric identifier.
* `appleKeyId`: The **Key ID** can be seen on the details page of the previously created key.

Sources:

* https://firebase.flutter.dev/docs/messaging/apple-integration

## Testing

Online tools are available for both Android and iOS. You don't need to write any code to test—just use the tools. However, in all cases, you’ll need your device token. You can find it in the log output of your application or in the debug view. The token is printed during debugging and also sent to your backend. If you don’t have access to the logs, you can retrieve it directly from your backend system.

### Android

Go to your project/app in Firebase: [[Firebase|https://console.firebase.google.com/]]

Go to Run >> Messaging. You can find the menu on the left. There are other options like: Develop, Analytics, AI
The Messaging tool looks like documentation only, but simply create a **campaign**. The campaign itself is not relevant but it has a blue Test button. So, simply enter a Campaign title and text. To configure optional push parameters, continue to the last step and enter your parameters. To send a push message, go back to the first step, press Test button, enter your `token` and press Test button. 

Save the campaign as draft for later use, but don't publish the campaign because it's only for push tests.

That's it.

Example parameters:

```
appName : demo
screen : LazyLoading
data_username : user_11
```

Will start the demo application, open Lazy Loading screen and select user_11 record.

### iOS

Go to push notifications in your [[Developer account|https://icloud.developer.apple.com/dashboard/notifications/]].

Be sure that the right team is selected (personal or company). If you don't see any applications, choose another team via user-menu in the top right.

Choose the right application id from the combobox top left and Go to **Send** tab. Create a new notification and just enter a name, use Development environment, send notification to device with your `token`. An alert is the right choice and add custom parameters to existing payload. Be sure that your parameters are top level, e.g.

```json
{
  "aps": {
    "alert": {
      "title": "title",
      "subtitle": "subtitle",
      "body": "body"
    }
  },
  "appName": "demo",
  "screen": "LazyLoading",
  "data_username": "user_11"
}
```