# EN2-46 E-Waste Circular — Android demo source

This is a mobile-first interactive demonstration of the requested e-waste collection workflow.

## Included
- Device photo selection and illustrative valuation
- Pickup request form and generated demo tracking ID
- Data-erasure certificate workflow screen
- Refurbishment vs authorized recycling route explanation
- Green wallet sample points and activity
- Local demo profile

## Build an Android APK
Requirements: Node.js 18+, Android Studio, Android SDK, and a JDK supported by your installed Android Gradle Plugin.

1. Extract this ZIP.
2. In the project folder run:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
3. In Android Studio choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. The debug APK is usually created under `android/app/build/outputs/apk/debug/app-debug.apk`.

## Important demo limitations
This is a front-end prototype. Login/profile data is not authenticated or stored in a secure server. Valuations are illustrative estimates. Pickup requests are not sent to a collection partner. QR IDs are locally generated and not connected to live custody events. No device data is erased by this app and no real erasure certificate is issued. Wallet points and payments are sample data. Production use requires a backend, identity and consent controls, secure storage, verified erasure partners, authorized recycler/smelter integrations, and auditable chain-of-custody records.

## Project identity
Android application ID: `com.en246.circular`
