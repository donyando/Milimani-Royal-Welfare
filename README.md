# Milimani Royal Welfare Chama Register (Android project)

A simple offline-first Android app for recording chama contributions in Kenya Shillings.
Records are stored on the device using browser local storage inside the Android WebView.

## Features
- Group name and month/year
- Member name and member number
- Contribution due, amount paid, penalty and date
- Total paid = amount paid + penalty
- Balance = contribution due - amount paid (penalties kept separate)
- Search, edit and delete records
- Summary totals and CSV export

## Build an APK
This is the complete Android Studio source project, not a compiled APK.
1. Install Android Studio on a computer.
2. Open this folder (`ChamaContributionRegister`) in Android Studio.
3. Allow Gradle sync and install the Android SDK Platform 35 if prompted.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Find the APK under `app/build/outputs/apk/debug/app-debug.apk`.
6. Copy it to your Android phone and install it. You may need to allow installs from that file manager.

The build environment used to prepare this project did not include Android SDK/Gradle, so an APK could not be compiled or tested here.

## Data and backup
Records are stored locally on the phone. Export CSV regularly and keep a backup. Clearing app data or uninstalling the app may remove locally stored records.
