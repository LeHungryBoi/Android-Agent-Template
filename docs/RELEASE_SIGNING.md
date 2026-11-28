# Release signing

Android updates must be signed with the same certificate as the installed version. Changing the key breaks in-place updates, including updates delivered through Obtainium.

## Required GitHub Actions secrets

Create a release keystore locally and add these repository secrets:

- `ANDROID_KEYSTORE_BASE64`: Base64-encoded keystore bytes.
- `ANDROID_KEYSTORE_PASSWORD`: Keystore password.
- `ANDROID_KEY_ALIAS`: Key alias.
- `ANDROID_KEY_PASSWORD`: Key password.

Keep the original keystore and its passwords in a secure backup outside the repository. Do not commit the keystore, a base64 copy, or passwords.

Example local generation command (choose a unique alias and strong passwords):

```bash
keytool -genkeypair -v -keystore release-key.jks -alias release -keyalg RSA -keysize 4096 -validity 10000
base64 -w 0 release-key.jks
```

Copy the base64 output directly into the `ANDROID_KEYSTORE_BASE64` secret. Do not paste it into issues, chat, source files, or build logs.

The example workflow deliberately does not publish a release when signing secrets are absent. Debug APKs can still be built as CI artifacts, but they are not a substitute for a stable release signing identity.
