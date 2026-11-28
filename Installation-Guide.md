FurSync is distributed exclusively via **GitHub Releases** as a compiled Android APK. Follow the steps below to install the app and pair your hardware.

## Step 1: Download the Latest Release

1. Go to the **[Releases](https://github.com/WOLF33B/Fursync/releases)** page of this repository.
2. Under **Assets** on the latest release, download `FurSync-X.X.X.apk`
3. *(Optional)* Verify the APK SHA-256 checksum listed in the release notes.

---

## Step 2: Install & Handle Android Side-loading Restrictions

1. Open the downloaded `.apk` file from your browser or file manager.
2. If prompted, tap **Settings** and enable **Allow from this source** for your browser or file manager.
3. Tap **Install**.

> [!WARNING]
> **Android Add New Restricted 24-Hour Delays:**
> Android enforces security restrictions on sideloaded APKs, which block sideloading until passed 24 Hour waiting.

### How to Bypass Google Restricted Sideloading
Method A (safest, might be patch on future):
1. Open Android **Settings**.
2. Tap the **Google**
3. Tap the **All services**
4. Tap the **System Services**
5. in installed/up to date list. search and tap **Android Developer Verifier** then ins play store click uninstall

Method B (alternative, non-root):
1. download and open app with uninstall capabilities
2. open the app and unisntall from there

Method C (alternative, root, (dangerous)):
1. download and open app with uninstall capabilities (ex:lucky patcher)
2. open the app and disable package(freeze) or delete system app


> [!NOTE]
> **Optional step (but recommended):**
> do the same for **Android System SafetyCore**, **Android System System Key Verifier** , **Android System SafetyCore** 

---

## Step 3: Initial App & Permission Setup

1. Launch **FurSync** and complete in app setup guide.
2. Grant the required runtime permissions when prompted
> [!NOTE]
> Permission are currently safe to be turn off after setup manually
> Whoever in future the app will **enforce** all permission, 
>
> permission you granted are not and will not be used unless necessary and no sensitive information stored on devices (example:GPS,Notification,Etc)
---

## Step 4: Pair Your FurSync

1. **Power On Hardware:** Turn on your FurSync device and wait a few seconds until it enters pairing mode (**LED indicator blinking**).
   > If the LED indicator was previously disabled in device settings, the device will still enter pairing mode without blinking.
2. Open the app and go to side bar and click **Register new devices** or click **add new Devices** directly from home,
   > If still not showing but LED already blinking, click re-scan.
3. click your device then press Start pairing
   > If there multiple devices nearby, check if your serial and device name match your
4. Enter the **Master Password** or your **User Password** if one has been configured on the device.
5. Waiting till pairing complete and you are redirect to your Devices Dashboard

> [!TIP]
> **Changing Passwords / Re-Pairing:** If the device password is changed from another phone, you must re-pair. **Do not remove or forget the device** inside FurSync before re-pairing if you want to keep your saved session history and device profile.
