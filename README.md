
# QuickGrade OMR

This repo builds a **Debug APK** automatically with GitHub Actions, and can also build a **signed Release APK** when you add signing secrets.

## Build Status
Use **Actions** tab → run **Android CI (Debug APK)** or **Android Release (Signed APK)**.

## Workflows
- `.github/workflows/android-ci.yml` — assembles `app-debug.apk` and uploads it as an artifact.
- `.github/workflows/android-release.yml` — assembles `app-release.apk` signed with your keystore.

## Prereqs
- Java 17 (Temurin) set up by the workflow
- Android SDK platform **android-35** + **build-tools 35.0.0** installed by the workflow
- Gradle **8.7** provisioned by the workflow action

## Running the Debug build
1. Push to `main` or trigger **Android CI (Debug APK)**.
2. When it finishes, open the workflow run → **Artifacts** → download `QuickGradeOMR-debug-apk` → inside is `app-debug.apk`.
3. Copy `app-debug.apk` to your phone and install.

## Running the Release build (signed)
1. Create a keystore locally:
   ```bash
   keytool -genkeypair -v -storetype JKS -keystore quickgradeomr.jks -alias release -keyalg RSA -keysize 2048 -validity 3650
   ```
2. Base64-encode it:
   ```bash
   base64 quickgradeomr.jks > quickgradeomr.jks.base64
   ```
3. Add GitHub **Secrets** (Settings → Secrets and variables → Actions):
   - `KEYSTORE_BASE64` — contents of `quickgradeomr.jks.base64`
   - `KEYSTORE_PASSWORD` — keystore password
   - `KEY_ALIAS` — usually `release`
   - `KEY_PASSWORD` — key password
4. Trigger **Android Release (Signed APK)**. Download the artifact `QuickGradeOMR-release-apk` → `app-release.apk`.

## Notes
- All builds happen in GitHub’s Ubuntu runner using the Android SDK and JDK 17.
- No need to check in Gradle wrapper; the build action provisions **Gradle 8.7**.
