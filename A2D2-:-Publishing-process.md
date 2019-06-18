Software quality checklist: https://developer.android.com/docs/quality-guidelines/core-app-quality

Publishing preparation: https://developer.android.com/studio/publish#publishing-prepare

Publishing checklist: https://developer.android.com/distribute/best-practices/launch/launch-checklist.html

Implementing Strict Mode: https://developer.android.com/reference/android/os/StrictMode.html
>StrictMode is most commonly used to catch accidental disk or network access on the application's main thread, where UI operations are received and animations take place. Keeping disk and network operations off the main thread makes for much smoother, more responsive applications. By keeping your application's main thread responsive, you also prevent ANR dialogs from being shown to users.

Testing with Doze and Standby: https://developer.android.com/training/monitoring-device-state/doze-standby.html#testing_doze_and_app_standby
>Doze reduces battery consumption by deferring background CPU and network activity for apps when the device is unused for long periods of time. App Standby defers background network activity for apps with which the user has not recently interacted.

*Applications are not allowed to be submitted if their package name starts with `com.example`

Versioning information can be found in the apps build.gradle