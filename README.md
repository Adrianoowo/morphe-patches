# Creative App Patches

[Morphe](https://morphe.software/) patches for the **Creative** Android app (`com.creative.apps.creative`).

- **Tested target version:** `2.11.08` (`versionCode: 21108`, `minSdk: 29`)

## Add to Morphe

- **One-click add:** https://morphe.software/add-source?github=Adrianoowo/creative-morphe-patches
- **Manual repository URL (Morphe Manager / Morphe Desktop):**
  ```
  https://github.com/Adrianoowo/creative-morphe-patches
  ```

## Included Patches

| Patch | Description | Default |
| --- | --- | --- |
| **Force enable ANC controls** | Bypasses faulty in-ear/TWS checks blocking ANC controls (e.g. Aurvana Ace 3) and always sends ANC mode commands on slider release. | Yes |
| **Allow single-earbud controls** | Removes "Both Earbuds Required" restrictions on Equalizer, Super X-Fi, and Mimi so controls work with one earbud or out-of-sync TWS state. | Yes |
| **Disable sign-in prompt** | Prevents the Creative app from automatically launching the sign-in screen on startup while keeping manual sign-in available. | Yes |
| **Disable update dialogs** | Disables recurring app update and firmware update popup prompts while keeping manual firmware checks working. | Yes |
| **Disable telemetry and analytics** | Disables Creative event tracking, screen view logging, and background analytics network uploads. | Yes |
| **Enable app data backup** | Enables Android app data backup in `AndroidManifest.xml` so custom EQ presets and settings can be backed up. | Yes |

## Building from Source

```bash
./gradlew :patches:buildAndroid
```

On Windows:

```powershell
.\gradlew.bat :patches:buildAndroid
```

The compiled patch bundle is output to `patches/build/libs/`.

## License

This project is licensed under the [GPLv3](LICENSE).
