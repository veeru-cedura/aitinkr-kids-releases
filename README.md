# AITINKR Kids releases

Installers for **AITINKR Kids**, the children's app: lessons that explain themselves, an AI tutor, and the
Cubrix, Arduino blocks, Python blocks and Machine learning playgrounds.

Download the latest from **[Releases](../../releases)**:

- **Windows** 10/11 (64-bit): `AITINKR Kids_<version>_x64-setup.exe`
- **macOS** (Apple silicon and Intel): `AITINKR Kids_<version>_universal.dmg`

This repository only builds and publishes the installers; the app's source is private. Arduino blocks uses the
built-in [arduino-cli](https://github.com/arduino/arduino-cli) (GPL-3.0); its licence ships with the app.

## Making a release (maintainers)

Actions → **Kids release** → Run workflow, with the private repo's branch or tag. It builds both installers into a
draft release named `kids-v<version>`; check them, then publish the draft.
