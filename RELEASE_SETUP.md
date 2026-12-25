# Standalone Android Release Setup

This project builds installable Android packages without publishing to Google Play.

## AI features

- Gemini: enter a personal Gemini API key in the app's AI settings.
- OpenAI: enter a personal OpenAI API key in the app's AI settings.
- Custom provider: provide an HTTPS endpoint and optional bearer key.
- Local project editing, video trimming, overlays, export, and library features work without a network connection.

## Future Play signing

Create one 2048-bit RSA signing key and keep it private:

```bash
keytool -genkeypair -v -keystore pixo-release.jks -alias pixo-release -keyalg RSA -keysize 2048 -validity 10000
```

Configure these GitHub Actions secrets only in the repository's protected production environment:

- `ANDROID_KEYSTORE_BASE64`
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`

Optional Firebase/Veo repository variables:

- `PIXOGI_VEO_BACKEND_URL`
- `PIXOGI_FIREBASE_APP_ID`
- `PIXOGI_FIREBASE_API_KEY`
- `PIXOGI_FIREBASE_PROJECT_ID`

The signing key must not be committed to Git or shared in chat. Reuse the same key for later Play or APK releases so Android accepts updates.

## Build commands

```bash
./gradlew clean testDebugUnitTest lint assembleRelease
./gradlew clean bundleRelease
```
