# ED Attendance — Full-Fledged Native Android App (Kotlin + Jetpack Compose + SQLite)

This is a **100% native Android app** — **no WebView, no HTML, no JavaScript, no Capacitor, no internet/CDN required**.

## Features Included
- **Exact Yashoda Hospitals Emergency Doctors Roster (14 Doctors):** `Dr Harsha` (3711, III) through `Dr Balaji` (YH07875, I) pre-seeded inside a real **SQLite** database (`ed_attendance.db`).
- **3D-Shaded Medical UI & Custom App Icon:** Cobalt-to-cyan banner, glossy 3D medical shield, stethoscope, ECG heart, emergency ambulance, alternating mint rows, teal Caduceus + orange 5-petal lotus Yashoda Hospitals emblem, and generated launcher icons across all densities (`mdpi`–`xxxhdpi` + adaptive icon).
- **Automated Signature Engine & Native Signature Studio:**
  - 4 deterministic calligraphic signature styles (*Cursive Flow*, *Consultant Sharp*, *Initial + Flourish*, *Classic Script*) + 4 pen ink colors + underline flourish toggle + **Auto-Sign All Present**.
  - **Draw Freehand** finger/stylus touch pad with Undo/Clear.
  - **Upload Image** from Gallery (`PNG`/`JPG`).
- **Multi-Class Retention & 5-Way Segregation:**
  - Segregate **By Class / Date**, **By Topic**, **By Trainer / Presenter**, **By Year (I–III)**, and **By Individual Doctor** (with expandable timelines & signature thumbnails).
  - Native trend bar chart, search bar, auto-saved active draft, and 4 built-in sample classes.
- **100% Offline All-Formats Export Suite** (saved to `Downloads/ED_Attendance/` + one-tap **Share** via WhatsApp / Gmail / Drive):
  - **PDF Sheet (`.pdf`)** — colorful A4 layout with embedded signatures
  - **PDF All Classes Report (`.pdf`)** — multi-page summary + resident turnout table
  - **Excel Workbook (`.xlsx`)** — 6 styled tabs (`Classes_Summary`, `Detailed_Attendance`, `By_Doctor`, `By_Topic`, `By_Trainer`, `By_Year`)
  - **Word Document (`.docx`)** — formatted tables with **real embedded PNG signature images**
  - **High-Res Image (`.png`)** — `1240 x 1754` printable A4 sheet
  - **CSV (`.csv`)** & **JSON Backup/Restore (`.json`)**
  - **Direct Android Print A4**

---

## How to Build the Installable `.apk`

### Option A: Cloud Build with GitHub Actions (No Android Studio Needed)
1. Unzip `EDAttendance-Native-Android.zip`.
2. Create a free repository on [GitHub](https://github.com/new) (e.g., `ed-attendance-native`).
3. Upload **all** files and folders inside `EDAttendanceAndroid/`, including the hidden `.github/workflows/build-apk.yml` folder (use Git / GitHub Desktop, or turn on **View -> Show -> Hidden items** in Windows File Explorer when uploading).
4. Open the **Actions** tab -> select **Build Native Android APK** -> click **Run workflow**.
5. Wait ~3-5 minutes for the green checkmark.
6. Under **Artifacts**, download **`ED-Attendance-Native-APK`**, unzip it, transfer **`app-debug.apk`** to your Android phone, and install it.

### Option B: Build Locally in Android Studio
1. Open **Android Studio** -> **Open** -> select the unzipped `EDAttendanceAndroid` folder.
2. Wait for Gradle Sync (`Gradle 8.11.1`, `AGP 8.9.1`, `Kotlin 2.1.0`, `compileSdk 35`).
3. Click **Build -> Build Bundle(s) / APK(s) -> Build APK(s)** (or **Generate Signed Bundle / APK** for a release build).
4. Your APK will be generated at:
   `app/build/outputs/apk/debug/app-debug.apk`
