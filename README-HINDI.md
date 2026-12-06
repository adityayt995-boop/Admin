# TZR GUILD GLORY Firebase Admin Panel

## Setup
1. ZIP extract करके सभी फाइलें GitHub repository के root में upload करें।
2. Firebase Console → Authentication → Get started → Email/Password enable करें।
3. वेबसाइट खोलें और Create admin account दबाएँ।
4. Firebase Console → Authentication → Users में अपना UID copy करें।
5. `database.rules.json` और `storage.rules` में `PASTE_ADMIN_UID_HERE` को अपने UID से बदलें।
6. Realtime Database → Rules में database rules publish करें।
7. Storage → Rules में storage rules publish करें।
8. वेबसाइट Firebase Hosting या GitHub Pages पर deploy करें।

## Features
- Email/password admin login
- ZIP release upload to Firebase Storage
- Release metadata/history in Realtime Database
- Latest release pointer at `app/latestRelease`
- App status/notice at `app/status`

## Important
Firebase web apiKey client config में दिखाई देती है; यह सामान्य है। असली सुरक्षा Firebase Authentication और Rules से आती है। Rules को public read/write पर न छोड़ें। Service-account private key कभी GitHub में न डालें।

यह panel ZIP को store/distribute करता है, Python `main.py` को Firebase पर execute नहीं करता। Firebase Hosting Python runtime नहीं है। Arbitrary uploaded ZIP को auto-execute न करें; केवल reviewed, signed, compatible app releases ही app में install/update करें।