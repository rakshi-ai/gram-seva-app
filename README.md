# Gram Seva – Digital Complaint Portal (Flutter + Firebase)

# Step 1: Create Flutter Project & Install Dependencies
flutter create --org in.gov.gramseva gram_seva
cd gram_seva
# Copy pubspec.yaml, lib/, firestore.rules, storage.rules, and functions/ into this folder
flutter pub get

# Step 2: Connect Your Firebase Project
npm install -g firebase-tools
dart pub global activate flutterfire_cli
firebase login
flutterfire configure --platforms=android

# Step 3: Enable Firebase Services in Firebase Console
# 1. Authentication -> Sign-in method -> Enable "Phone" (for Citizens) & "Email/Password" (for Staff)
# 2. Add your Android SHA-1 & SHA-256 keys (run: cd android && ./gradlew signingReport)
# 3. Firestore Database -> Create database -> Seed staff accounts in users/{uid} with { "role": "staff" }
# 4. Storage -> Enable Cloud Storage
# 5. Cloud Messaging -> Enabled automatically with Firebase

# Step 4: Deploy Security Rules & Push Notification Cloud Function
firebase deploy --only firestore:rules,storage,functions

# Step 5: Add Android Permissions in android/app/src/main/AndroidManifest.xml
# <uses-permission android:name="android.permission.INTERNET" />
# <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
# <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

# Step 6: Run on Connected Android Device or Emulator
flutter run

# Step 7: Build Signed Release APK for Distribution
# Create upload keystore once:
keytool -genkey -v -keystore ~/gramseva-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias gramseva
# Reference keystore in android/key.properties, then build:
flutter build apk --release --split-per-abi
# Output APK path:
# build/app/outputs/flutter-apk/app-arm64-v8a-release.apk
