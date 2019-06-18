Software quality checklist: https://developer.android.com/docs/quality-guidelines/core-app-quality

Publishing preparation: https://developer.android.com/studio/publish#publishing-prepare

Publishing checklist: https://developer.android.com/distribute/best-practices/launch/launch-checklist.html

Implementing Strict Mode: https://developer.android.com/reference/android/os/StrictMode.html
>StrictMode is most commonly used to catch accidental disk or network access on the application's main thread, where UI operations are received and animations take place. Keeping disk and network operations off the main thread makes for much smoother, more responsive applications. By keeping your application's main thread responsive, you also prevent ANR dialogs from being shown to users.

Testing with Doze and Standby: https://developer.android.com/training/monitoring-device-state/doze-standby.html#testing_doze_and_app_standby
>Doze reduces battery consumption by deferring background CPU and network activity for apps when the device is unused for long periods of time. App Standby defers background network activity for apps with which the user has not recently interacted.

*Applications are not allowed to be submitted if their package name starts with `com.example`, as google play console will not accept them

Versioning information can be found in the apps build.gradle

Key Notes for Development in regards to Publishing:
>An MVP needs to be uploaded to the Google Play Console as soon as viably possible. This allows for the design team and developers to adhere to the requirements needed to publish the project on the App Store while still continuing development.

>Requirements range from Logs being removed from all files in the application to proper naming conventions of manifest files and imports. If the team can adhere to these requirements along the path of development, it will create a faster, more efficient and streamlined process for development and release. The design team will also be able to see the exact parameters for graphics, banners, and icons they need to create; aiding in the process of their creation.

>Developers should take note of the Google Play Console requirements on the left side of the page upon creating a project to publish. In order to publish an app to even the Alpha (Closed Testing Track) stage, certain requirements/questions must be answered or met. In the example of an Alpha release: Content Rating, Pricing Model, and Country Availability must all be filled out and answered.