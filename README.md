# Assets-pb

Sealed JavaScript assets for PB-Liam (LIAM CHEATS VIP).

## pb-liam/

- `m0.bin` - menu + bypass guard
- `e0.bin` - ESP
- `g0.bin` - login guard
- `s0.bin` - AS toggle

Each blob is `PBS2 | 12-byte IV | AES-256-GCM ciphertext + tag`.
The AES key is derived from a random password, a salt and the
SHA-256 of the APK signing certificate, so a blob only decrypts
inside an APK signed with `pbm-release.jks` and carrying the
matching `LiamKey` fragments. Copying a blob does not reveal the
JavaScript.
