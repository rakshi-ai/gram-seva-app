# Gram Seva — repaired Flutter source

This archive repairs the missing Dart screens and keeps the existing Firebase-backed model/services. The uploaded ZIP was a source-code bundle, not a complete Flutter-created Android project: it did not contain the `android/` Gradle wrapper/project or Firebase Android configuration. Those are generated/configured in the build setup step below.

## What was added
- `lib/screens/auth_screen.dart` — citizen phone OTP and staff email/password login
- `lib/screens/citizen/citizen_home_screen.dart`
- `lib/screens/citizen/file_complaint_screen.dart` — complaint form, location, optional camera photo
- `lib/screens/citizen/my_complaints_screen.dart`
- `lib/screens/citizen/track_complaint_screen.dart`
- `lib/screens/staff/staff_dashboard_screen.dart`
- `lib/screens/staff/staff_complaint_detail_screen.dart`
- `main.dart` now uses native Firebase configuration and waits for the auth stream before routing.

## Required before building
1. Create a Firebase project at https://console.firebase.google.com/.
2. Add an Android app with package ID `in.gov.gramseva.gram_seva` (or use the exact ID you choose in the Android project).
3. Download `google-services.json` and place it at `android/app/google-services.json`.
4. Enable Firebase Authentication Phone and Email/Password, Firestore, and Storage.
5. Deploy `firestore.rules` and `storage.rules` from this project. Create staff Auth accounts and matching `users/{uid}` documents with `role: staff` using a trusted admin process.

## Build on an Android phone
Use a browser-based cloud IDE/build service that supports Flutter and Android SDK (for example, a GitHub-connected Flutter build service). Upload this project, create the Android platform folder with `flutter create --platforms=android --org in.gov.gramseva .`, add the Firebase Android configuration and Google Services Gradle plugin as required by the generated Gradle files, then run:

```bash
flutter pub get
flutter analyze
flutter build apk --release
```

The APK is normally at `build/app/outputs/flutter-apk/app-release.apk`.

## Important notes
- Firebase project configuration is unique to your project; no valid `google-services.json` can be fabricated here.
- Phone OTP authentication requires a real Android app registration, permitted phone-auth setup, and appropriate Firebase billing/region settings. Test phone numbers can be configured in Firebase Authentication.
- The staff role must be assigned securely in Firestore. Do not let users grant themselves staff access.
- The current source uses a public tracking mirror. Ensure its Firestore rules expose only the fields in `public_tracking`, not private citizen details.
- Cloud Functions in `functions/` need a `package.json` and deployment setup if push notifications are enabled. The current Flutter screens do not depend on push notifications to operate.
- This is a repaired source bundle, not a verified APK. A real build and Firebase test are still required.
