# JABMED AI — Android MVP

Smart Medical & Laboratory Assistant.

## Included in this starter release
- JABMED AI branded home screen and navigation
- Lab calculators UI and core MVP calculations
- Medical calculators UI
- Unit converter
- AI Assistant UI with daily free quota (demo backend response until a secure AI backend is connected)
- Lab report camera capture entry point
- Favorites/history placeholder
- Premium pricing screen
- Arabic/English-ready product structure
- Target SDK 36 for Google Play's 2026 requirement

## Important before Google Play launch
This is a functional MVP source project, not a finished regulated medical product. Before public release:
1. Validate every medical formula and reference range against authoritative/current sources.
2. Connect AI through a secure server/backend. Never put an AI provider secret key in the Android app.
3. Add OCR/ML Kit processing and secure handling/deletion of report images.
4. Add Google Play Billing for subscriptions/lifetime purchase.
5. Add a real, public, non-geofenced privacy policy URL and complete Data Safety + Health Apps declaration.
6. Add analytics/consent only if needed, with accurate disclosure.
7. Create a signed Android App Bundle (.aab) using your Play App Signing setup.
8. Complete Google Play testing requirements for a new personal developer account if applicable.

## Build
Open this folder in Android Studio with internet access, allow Gradle sync, then Build > Generate Signed Bundle / APK > Android App Bundle.

## Package
Application ID: com.jabmed.ai
Version: 1.0.0 (code 1)
Target SDK: 36
Minimum SDK: 26
