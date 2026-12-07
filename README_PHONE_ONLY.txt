MY LIFE WORLD — TRAVEL UPGRADE / PHONE-ONLY APK BUILD GUIDE

This upgrade keeps the existing MY LIFE app, screens, design and game features. It adds a separate “Travel with friends” tab with worldwide place search, map/directions links, travel groups, shareable invite codes and saved trip plans. Existing World travel remains unchanged.

TRAVEL FEATURE NOTES
- Destination search uses OpenStreetMap's public Nominatim service and needs an internet connection.
- Map and directions links open OpenStreetMap and Google Maps.
- Groups and saved trip plans are stored on this device. The invite can be shared with friends, but this starter version does not include a cloud server or live multi-device group synchronisation.

PHONE-ONLY APK BUILD
1. Extract MY_LIFE_Travel_Upgrade.zip using ZArchiver.
2. In your phone browser, sign in to GitHub or create an account.
3. Create a new repository (for example, my-life-world). Do not add a README or other files.
4. Upload the CONTENTS of the extracted project folder to the repository, including the hidden .github folder and .github/workflows/build-apk.yml at that exact path.
5. Open the repository's Actions tab.
6. Select “Build MY LIFE APK”, tap “Run workflow”, then confirm.
7. Wait for the workflow to finish successfully.
8. Open the completed workflow run, find Artifacts, and download “MY-LIFE-debug-APK”.
9. Extract that downloaded artifact ZIP with ZArchiver. It contains app-debug.apk.
10. Tap app-debug.apk and follow Android's install prompt. If Android asks, allow your file manager or browser to install apps from that source.

IMPORTANT
- ZArchiver extracts ZIP files; it does not compile Android source code into an APK. The included GitHub Actions workflow builds the APK for you in the cloud.
- This produces a debug APK for personal testing, not a Play Store release.
- Keep the repository private if you do not want the source code public.
