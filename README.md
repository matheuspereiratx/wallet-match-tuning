# wallet-match-tuning

Helps you pick a match threshold for the users from your own photos instead of guessing.

Early and small. The flow works end to end in the sample, but expect rough edges.

## Recipes

### 1. Run it

- [ ] Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`.
- [ ] Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`).
- [ ] Sync Gradle in Android Studio (JDK 17).
- [ ] Run it on a real arm64 phone. The emulator camera is not good enough for liveness.
- [ ] Select a folder's worth of photos named `person_1.jpg`, `person_2.jpg`... and read the table.

### 2. Change the threshold

Edit `Policy.kt`. The match limit is 0.85 and liveness is 0.65. Move them in small steps and re-test with the same photos each time.

### 3. Adapt it to your own user flow

Signs a user into a mobile wallet with a live face check and asks for a second check on bigger transfers. Change the strings and the decision callback; the engine calls stay the same. A login that fails twice in a row should fall back to the PIN. People will uninstall rather than fight a camera.

### 4. Hook it up to something

The decision comes back as plain Kotlin, so wiring it to a door, a server or another screen is a few lines. For a complete verification service with documents, see https://github.com/faceonlive/idv-agent.

## Credit

The biometric part is the FaceOnLive on-device SDK (https://github.com/FaceOnLive/Face-Recognition-SDK-Android); this repo is the app around it.
