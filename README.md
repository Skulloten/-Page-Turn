# Page-Turn

*Page-turn is currently an open development application, please expect bugs and glitches as we work things out and progress to our final goal of reading for all*

PageTurn is a dedicated Android home screen launcher and e-reader application built in Kotlin and Java. It transforms Android tablets, foldables, phones, and E-Ink devices (such as Onyx Boox) into dedicated, distraction-free reading environments.

---

Core Philosophy
•
Distraction-Free Focus: Replaces the generic home launcher with a physical 3D bookshelf UI.
•
100% Offline & Privacy First: Zero network calls, no telemetry, no subscriptions, no ads, and no external AI services.
•
True Horizontal Pagination: Eliminates vertical scrolling across EPUB and TXT documents.
•
High-Performance Scanning: Multithreaded background scanning supporting broad directory paths, SD cards, and canonical path de-duplication.

---

 Minimum Operating System (OS)
•
Minimum OS Version: Android 6.0 / 6.0.1 Marshmallow (API Level 23)
•
Java Compatibility: Uses Java 8+ API desugaring (desugar_jdk_libs:2.1.4), enabling modern language features on older devices without breaking backwards compatibility.
•


## How to Sideload PageTurn (APK Installation)

Follow these steps to manually install PageTurn on any Android tablet, smartphone, or Amazon Fire tablet:

### Step 1: Enable Installation from Unknown Sources
* **Android 8.0 (Oreo) and Newer:**
  1. Open your device **Settings** > **Apps & Notifications** (or **Privacy & Security**).
  2. Tap **Special App Access** > **Install Unknown Apps**.
  3. Select the app you will use to open the file (e.g., *Chrome* or your *File Manager*).
  4. Toggle on **Allow from this source**.
* **Android 6.0 – 7.1 (Marshmallow / Nougat):**
  1. Open device **Settings** > **Security**.
  2. Turn on **Unknown Sources**.
* **Amazon Fire Tablets (Fire OS):**
  1. Open **Settings** > **Security & Privacy**.
  2. Tap **Apps from Unknown Sources** and enable your file browser.

### Step 2: Download and Install the APK
1. Download the latest `PageTurn.apk` from the download / files section onto your device (or transfer it from your PC from the /Downloads folder in file explorer via USB cable (drag-n-drop is the most convenient).
2. Open your device’s **File Manager** app and navigate to your `Download` folder.
3. Tap `PageTurn.apk` and select **Install**.

### Step 3: Set as Default Launcher (Optional)
To use PageTurn as your dedicated home screen:
1. Press the device **Home** button.
2. Select **PageTurn** from the popup menu and tap **Always**.
*(You can revert back to your default launcher at any time in system settings under `Settings > Apps > Default Apps > Home App`)*.

---

## Importing Books from the Kindle Desktop App

The Amazon Kindle Desktop app (Windows/Mac) saves downloaded books locally on your computer. You can transfer these books to PageTurn by following the steps below:

### Step 1: Locate Your Downloaded Kindle Files
Open your computer's file explorer and navigate to the Kindle content folder:
* **Windows PC:**  
  `C:\Users\<Your-Username>\Documents\My Kindle Content\`
* **Mac OS:**  
  `/Users/<Your-Username>/Library/Containers/com.amazon.Kindle/Data/Library/Application Support/Kindle/My Kindle Content/`

Inside these folders, you will find downloaded book sub-folders containing `.azw`, `.azw3`, `.mobi`, or `.kfx` files.

---

### Step 2: Convert Files to Supported Formats (`.epub` / `.pdf`)
*PageTurn natively supports DRM-free `.epub`, `.pdf`, `.cbz`, and `.txt` formats.*

1. Install [**Calibre**](https://calibre-ebook.com/) (a free, open-source e-book manager) on your PC or Mac.
2. Drag and drop the `.azw` / `.azw3` / `.mobi` files from your Kindle folder into Calibre.
3. Select your books in Calibre, click **Convert books**, and select **EPUB** or **PDF** as the output format.
4. Click **Save to disk** to export the DRM-free `.epub` files.

---

### Step 3: Transfer Converted Books to PageTurn
1. Connect your Android tablet or e-reader to your computer using a USB cable.
2. Set the USB connection mode on your device screen to **File Transfer (MTP)**.
3. On your computer, open your tablet's internal storage (or MicroSD card).
4. Copy your converted `.epub` or `.pdf` files into either the **`Documents`** or **`Books`** folder on your tablet.
5. Open **PageTurn** on your device and tap the **Refresh** button on the home screen. PageTurn will instantly index your files and build your tactile 3D library!


Supported OS Spectrum: Android 6.0 (API 23) all the way through Android 15 / 16+ (API 35/37).
Minimum Hardware Requirements
Hardware Component
Minimum Spec
Details / Notes
Processor (CPU)
1.0 GHz Single-Core or Dual-Core (ARMv7 / ARM64 / x86)
Works on standard budget 32-bit and 64-bit mobile SoCs.
System Memory (RAM)
1 GB RAM (512 MB available)
Uses android:largeHeap="true" in the manifest and dynamic LruCache allocation to prevent out-of-memory crashes on low-RAM legacy devices.
App Storage
~25 MB available internal storage
Base APK + internal Room database & cached thumbnail storage.
Display
Any resolution (QVGA 320x240 and up)
Explicitly configured for all density screens (small, normal, large, xlarge). Works on E-Ink e-readers (Onyx Boox, Meebook, Kobo Android mods), phones, and tablets.
Storage Access
Internal Storage or MicroSD Card slot
Requires local storage access (MANAGE_EXTERNAL_STORAGE / READ_EXTERNAL_STORAGE) to read .epub, .pdf, .cbz, and .txt files.🚀 Recommended Hardware (For Optimal 60 FPS Experience)

•
OS: Android 10 (API 29) or newer

•
Processor: Quad-core 1.5 GHz ARM64 or better (accelerates multi-threaded book scanning for large collections of 400+ books)

•
RAM: 2 GB RAM or higher (allows faster PDF page rendering and smoother Jetpack Compose library scrolling)

•
Display: 7.0"+ HD/FHD Tablet or E-Ink screen (1280x800 or 1920x1200 resolution)




*Piracy Warning* the creator  of this application accepts NO RESPONSIBILITY for anay litigations or legal processes resulting from the download of any media sourced in any way/shape/form for the use of this application.     in no way does the creator condone piracy of any type. please use this app responsibly.
