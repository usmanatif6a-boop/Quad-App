# Qurbo

Qurbo is a chat app with sign-in by phone number or email, contacts, voice and video calls, and messages between contacts.

## Files
- www/ is the app. calls.js handles sign-in, contacts, calls, and messages.
- server/server.js serves the app, sends sign-in codes, and relays calls and messages between contacts.
- data/db.json is created on first run. It holds accounts and phone numbers, so keep it private.
- capacitor.config.json wraps www/ as an Android and iOS app.

## 1. Accounts
People choose a username and enter a birthday (13 or older). No email or phone service is needed. Each gets a recovery code for signing in again. data/db.json holds accounts and birthdays, so keep it private.

## 2. Run it on your computer
1. Install Node.js 18 or newer.
2. Run `npm install`, then `npm start`.
3. Open http://localhost:8080, create an account.
4. Sign in on a second browser window with a different username, then add each other from the Contacts button.

## 3. Host it (needed for phones)
Deploy this folder to a host that runs Node.js with WebSockets, such as Render, Railway, or Fly.io. The start command is `npm start`. Phones need HTTPS for the microphone and camera. In the native app, enter the HTTPS address on the sign-in screen.

## 4. Android APK
1. Run `npm install`, then `npx cap add android` (first time only) and `npx cap sync android`.
2. In android/app/src/main/AndroidManifest.xml, add these lines inside `<manifest>`, above `<application>`:
   <uses-permission android:name="android.permission.RECORD_AUDIO" />
   <uses-permission android:name="android.permission.CAMERA" />
   <uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
3. Run `npx cap open android`. In Android Studio, choose Build, then Build APK(s).
4. The file is android/app/build/outputs/apk/debug/app-debug.apk. Copy it to a phone to install. For a signed release, choose Build, then Generate Signed App Bundle / APK.

## 5. iPhone app (needs a Mac with Xcode)
1. Run `npm install`, then `npx cap add ios` (first time only) and `npx cap sync ios`, then `npx cap open ios`.
2. In ios/App/App/Info.plist, add NSMicrophoneUsageDescription ("Qurbo uses the microphone for calls.") and NSCameraUsageDescription ("Qurbo uses the camera for video calls.").
3. Select the App target, open Signing & Capabilities, and choose your Apple ID team. Press Run on your iPhone. A free Apple ID works on your own phone, but the app stops opening after 7 days.
4. For TestFlight or the App Store, choose Product, then Archive, then Distribute App. This needs the paid Apple Developer Program ($99 a year).

## Limits
- Messages to someone who is offline are not stored yet, so they are lost. Calls need both people online.
- Chats are stored on each device, so a new phone starts with an empty chat history.
- Signing in on a new device signs out the old one.
- Phone numbers and emails are stored in data/db.json without encryption.
