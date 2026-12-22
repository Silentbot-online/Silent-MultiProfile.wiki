[User guide](https://github.com/Silentbot-online/Silent-MultiProfile/wiki) · [Downloads](https://multiprofile.silentbot.online/downloads) · [Profiles and settings](https://github.com/Silentbot-online/Silent-MultiProfile/wiki/Profiles-and-settings)

## Choose where to open a profile

| Where you are | What opens | Where data stays |
| --- | --- | --- |
| Web portal | The profile homepage in the current browser | The browser's current storage area |
| Windows · This app | An embedded Edge WebView2 view | A local area for that account and profile |
| Windows · Selected browser | A separate Chrome, Edge, Firefox, Brave or Opera window | A local folder for the account, profile and browser |
| Android preview | System WebView | The portal has its own storage. External previews share a separate area. |

## Install the Windows preview

1. Download the **Windows EXE** for version 1.1.0. This x64 preview is **unsigned**. Leave Windows security protections enabled. If your organization requires signed software, use the web portal.
2. In [Settings](https://multiprofile.silentbot.online/dashboard/settings#ws-verify), open **Check download** and choose the file. Stop if the file differs from the release manifest. A matching checksum identifies the file and does not certify the publisher.
3. Run setup and choose the default per-user location or a custom writable folder. Open Silent MultiProfile and sign in. The embedded workspace requires the WebView2 runtime.
4. Under **Profiles → Open profiles in**, choose **This app** or **Selected browser**. Check your choice after signing in again. Choose **Play** on a profile. Close external browser windows separately.

## Install or update a browser on Windows

Open browser setup in the Windows app and choose **Rescan PC**. Select a supported package. Choose **Download** or **Download update**. Keep the app running while it checks the installer. When verification succeeds, choose **Install downloaded file** and review the publisher prompts. Run **Rescan PC** again to confirm the installed version.

If setup cannot find WinGet, check Windows App Installer. If the publisher check fails, stop and retry through the official package source. An installed browser uses its own window and engine. The embedded view always uses WebView2.

## Test a layout or start Android

- **Responsive preview** changes the embedded viewport. Choose **Preview** and select a compact phone (320 × 640), phone (390 × 844), large phone (430 × 932), tablet (768 × 1024) or desktop (1366 × 768). Use **Rotate** to switch orientation. **Reset** restores the workspace view. A layout preview keeps the current browser engine and operating system.
- **Android devices** starts an existing Android Virtual Device in the emulator's own window. An Android SDK, emulator, system image and configured virtual device are prerequisites. Choose **Refresh devices**, select the device, then **Start selected device**. Confirm that Android actually reaches its home screen. See the [Windows Android setup guide](https://github.com/Silentbot-online/Silent-MultiProfile/blob/release/portal-devices-1.1.0/portal/windows/ANDROID.md).
- **Android APK** is a signed preview for Android 9 and later. Check the download and install only if the device policy permits it. Use an up-to-date Android System WebView and sign in to your account. Keep separate Android environments for independent browsing storage.

## Verify the connection

Leave **Homepage** empty and open the profile. [Connection & device](https://multiprofile.silentbot.online/start) shows the address observed by the portal and the browser's reported device details. **Hide IP** masks the address on this page. Reopening the page displays it again.

Under **Devices**, select up to 20 of your saved profiles and enter an expected address for comparison. Use **Check my IP** to check the current connection. The saved value does not route traffic. If it differs, confirm the active network and any company gateway with your administrator.