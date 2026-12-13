RIDEPROFIT ANDROID APP - BUILD GUIDE

This is an Android Studio project for an offline-first Suzuki Access 125 ride income tracker.

WHAT IT DOES
- Save multiple ride entries per day (date, earnings, distance, optional note)
- Calculate petrol cost from mileage and petrol price
- Add a maintenance reserve per kilometre
- Calculate estimated net profit per ride, day and month
- Save a separate maintenance bill log (service, oil, tyres, brake work, repairs)
- Export ride history as CSV using Android share sheet
- Keep records locally on the phone; no account or internet required

PRELOADED SETTINGS
- Vehicle: Suzuki Access 125
- Mileage: 35 km/L
- Petrol: Rs 107/L
- Maintenance reserve: Rs 1.15/km

The Rs 1.15/km maintenance reserve is an estimate based on the user's reported 21,000 km history. Maintenance bills are logged separately and are NOT automatically deducted again from ride profits, to avoid double counting.

BUILD THE APK ON WINDOWS
1. Install Android Studio (latest stable) from https://developer.android.com/studio
2. Extract this ZIP to a folder such as C:\RideProfitAndroid
3. Open Android Studio -> Open -> select the extracted RideProfitAndroid folder.
4. Allow Android Studio to download the Gradle and Android SDK components it requests. This revised project tries Aliyun Maven mirrors before the direct Google Maven repository because the previous sync showed many failed Google repository requests. If Android Studio still reports failed downloads, the laptop network/proxy/firewall is blocking repository access; use a different network (for example, a mobile hotspot) or share the full 'Download info' error so the exact failed artifact can be identified.
5. Wait for Gradle Sync to finish.
6. Select Build -> Build Bundle(s) / APK(s) -> Build APK(s).
7. When it finishes, click 'locate' in the notification. The APK is normally at:
   app\build\outputs\apk\debug\app-debug.apk
8. Transfer app-debug.apk to your Android phone and open it. If Android asks, allow installing apps from that file manager/browser.

NOTES
- The project source is provided; an APK is not prebuilt in this package because this build environment does not have the Android SDK installed.
- Records live inside the app's local WebView storage. Export CSV regularly before uninstalling or clearing app data.
- The first build needs internet so Android Studio can download Gradle/SDK dependencies. The installed app works offline.


CLOUD APK BUILD
---------------
This project includes .github/workflows/build-apk.yml.
After pushing the project to a GitHub repository's main branch:
1. Open the repository on GitHub.
2. Select Actions.
3. Open "Build RideProfit APK".
4. Wait for the workflow to finish successfully.
5. Open the completed run and download the RideProfit-debug-apk artifact.
6. Extract the artifact ZIP to get app-debug.apk.
