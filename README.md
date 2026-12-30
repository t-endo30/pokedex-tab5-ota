# PokeDex Tab5 OTA

Fixed distribution point for PokeDex (M5Stack Tab5) firmware updates.

- `ota-manifest.json` — version, download URL, SHA-256, size
- `firmware.bin.b64` — firmware image, base64 text (decoded on device)
- `assets-manifest.txt` — asset pack list (pack URLs may be updated here)

The device checks this manifest over Wi-Fi and only installs an image
whose SHA-256 and size match. No personal data, Wi-Fi credentials, or
API keys are included.
