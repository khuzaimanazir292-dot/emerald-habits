# Emerald Habits (offline habit tracker with alarms)

## Get the APK - easiest (no Android Studio)
1. Create a free GitHub repo and upload this whole folder (keep .github).
2. Open the Actions tab -> "Build APK" -> run it.
3. Download `EmeraldHabits-APK` -> `app-debug.apk` and install it on your phone.

## Build locally (Node 18+, JDK 17, Android SDK)
    npm install
    npx cap add android
    npm run apk
APK: android/app/build/outputs/apk/debug/app-debug.apk

## Notes
- Edit the app in www/index.html, then run `npx cap sync android`.
- Alarms are scheduled with Android system alarms (daily, exact, allowed while idle),
  so they fire with the screen off or the app closed. Allow notifications and
  "Alarms & reminders" when asked. Tapping the alarm opens the full-screen alarm view.
- Some phones (Xiaomi, Oppo, Samsung) need battery optimization turned off for the app.
