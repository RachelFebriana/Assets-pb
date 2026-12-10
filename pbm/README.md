# pbm — PB Mobile sealed payload

Runtime payload for the `app.pbmobile.nativo` launcher (signed with
`pbm-native.jks`, cert SHA-1 `9654e78fbeb8d5cbb2c351094ec4bfee23d87b1b`).

- `menu.bin` — preboot (HD kentang, 244 fps, stable ping) + wallhack/no-recoil
  + bypass; the visibility aimbot (body lock) is applied by the bundle patch
- `esp.bin` — ESP module
- `login_guard.bin` — lobby guard
- `ver.txt` — payload stamp; the app only re-downloads when this changes

Each blob is `PBS2 | 12-byte IV | AES-256-GCM ciphertext + tag`, with the AES
master bound to the APK signing certificate. **The APK contains no cheat
asset**: a fresh install downloads these three blobs on first launch into
`filesDir/vault/`, validates the GCM tag, and only then evaluates them.
Copying a blob is useless — it cannot decrypt outside our certificate.

The sealing password/salt live in `keys/seal-secret.txt` and are reused across
builds, so a payload uploaded later still decrypts in an already-installed
APK (and a rebuilt APK keeps its cache).

Update flow: `sh build.sh` → upload `build/payload/*.bin` and bump `ver.txt`
with `sha256sum build/payload/menu.bin | cut -c1-16`.

Current stamp: `ca3f4fd37e67f452r2` (bundle `v=202612092100`).
