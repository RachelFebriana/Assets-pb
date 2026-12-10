# pbm — PB Mobile sealed payload

Runtime payload for the `app.pbmobile.nativo` launcher (package signed with
`pbm-native.jks`, cert SHA-1 `9654e78fbeb8d5cbb2c351094ec4bfee23d87b1b`).

- `menu.bin` — menu + bypass preboot + wallhack/no-recoil
- `esp.bin` — ESP module
- `login_guard.bin` — lobby guard
- `ver.txt` — payload stamp; the app only re-downloads when this changes

Each blob is `PBS2 | 12-byte IV | AES-256-GCM ciphertext + tag`, with the AES
master bound to the APK signing certificate. The APK ships the same blobs as an
offline fallback, so copying them or serving them to another signature is
useless: the GCM tags fail outside our certificate.

Rebuild flow: `sh build.sh` → upload the new `build/assets/*.bin` and bump
`ver.txt` with the new `sha256sum build/assets/menu.bin | cut -c1-16`.
