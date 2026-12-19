<!-- Logo -->
<h1 align="center">
  <img src="logo.png" width="96" alt=""><br>
  WristLab Ollama
</h1>

<!-- Tagline -->
<h4 align="center">Monitor Ollama models and GPU activity from your Garmin watch.</h4>

<!-- Badges -->
<div align="center">
  <img alt="Issues" src="https://img.shields.io/github/issues/willtheorangeguy/garmin-ollama">
  <img alt="Pull requests" src="https://img.shields.io/github/issues-pr/willtheorangeguy/garmin-ollama">
  <img alt="License" src="https://img.shields.io/github/license/willtheorangeguy/garmin-ollama">
  <img alt="Release" src="https://img.shields.io/github/v/release/willtheorangeguy/garmin-ollama">
  <a href="https://github.com/willtheorangeguy/garmin-ollama/actions/workflows/ci.yml"><img alt="ci" src="https://github.com/willtheorangeguy/garmin-ollama/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://github.com/willtheorangeguy/garmin-ollama/actions/workflows/docs-lint.yml"><img alt="docs-lint" src="https://github.com/willtheorangeguy/garmin-ollama/actions/workflows/docs-lint.yml/badge.svg"></a>
  <a href="https://github.com/willtheorangeguy/garmin-ollama/actions/workflows/docs.yml"><img alt="docs" src="https://github.com/willtheorangeguy/garmin-ollama/actions/workflows/docs.yml/badge.svg"></a>
  <a href="https://github.com/willtheorangeguy/garmin-ollama/actions/workflows/release.yml"><img alt="release" src="https://github.com/willtheorangeguy/garmin-ollama/actions/workflows/release.yml/badge.svg"></a>
  <a href="https://williamvdg.me/garmin-ollama/"><img alt="Documentation" src="https://img.shields.io/badge/docs-online-c33207"></a>
</div>

<!-- Nav -->
<p align="center">
  <a href="#key-features">Key Features</a> •
  <a href="#installation">Installation</a> •
  <a href="#usage">Usage</a> •
  <a href="#documentation">Documentation</a> •
  <a href="#support">Support</a> •
  <a href="#contributing">Contributing</a> •
  <a href="#license">License</a>
</p>

WristLab Ollama is a Connect IQ app for Garmin watches. It connects to your self-hosted [WristLab Gateway](https://williamvdg.me/wristlab-gateway/) through Garmin Connect.

<p align="center"><img src="preview.png" width="300" alt="WristLab Ollama simulator preview"></p>

## Key Features

- Browse installed models and see which ones are loaded.
- Compare disk size, quantisation and GPU memory use for individual models.
- Track GPU temperature, tokens per second and model loads over the last hour.

## Installation

1. [Set up WristLab Gateway v2](https://williamvdg.me/wristlab-gateway/getting-started/) and issue a token for `ollama`.
2. Download **WLOllama-Setup.zip** from the [latest release](https://github.com/willtheorangeguy/garmin-ollama/releases/latest). Extract it and use `COMPATIBILITY.md` to find your watch model.
3. Copy `WLOllama.prg` to `GARMIN/APPS`. Keep the filename unchanged and disconnect the watch so it registers the app.
4. On Windows with Java and the Connect IQ SDK installed, run `Configure WLOllama.cmd` from the extracted kit. Enter the gateway HTTPS URL and token. The example SET file contains dummy credentials.
5. Reconnect the watch, copy the generated `WLOllama.SET` to `GARMIN/APPS/SETTINGS` and disconnect. Delete the local SET file.

For a Connect IQ Store installation, enter the same URL and token in the app settings.

## Usage

| Action | Touch | Buttons |
| --- | --- | --- |
| Scroll | Swipe up or down | UP or DOWN |
| Open a row | Tap the row | START |
| Go back | Swipe right | BACK |
| Refresh | Tap the list footer | Hold UP and choose Refresh |

Hold UP to manage favourites, open available graphs or check the connection. Check the timestamp before relying on cached readings. Background refresh timing depends on the watch.

## Documentation

[Full documentation](https://williamvdg.me/garmin-ollama/) · [Compatibility](https://williamvdg.me/garmin-ollama/compatibility/) · [Configuration](https://williamvdg.me/garmin-ollama/configuration/) · [Usage](https://williamvdg.me/garmin-ollama/usage/) · [Troubleshooting](https://williamvdg.me/garmin-ollama/troubleshooting/) · [Privacy](PRIVACY.md)

## Support

[Open an issue](https://github.com/willtheorangeguy/garmin-ollama/issues/new) with the watch model, firmware and app version. Remove tokens, private hostnames and generated settings before sharing logs.

## Contributing

See the [development guide](https://williamvdg.me/garmin-ollama/development/), [Contributing Guide](https://github.com/willtheorangeguy/.github/blob/main/CONTRIBUTING.md) and [Code of Conduct](https://github.com/willtheorangeguy/.github/blob/main/CODE_OF_CONDUCT.md).

<details>
<summary>Build and release instructions</summary>

Install Java, Python 3, Connect IQ SDK 9.2 and your device profile. Run `python scripts/ciq.py sideload --key path/to/key.der`. Copy `build/WLOllama-settings.json` beside the launcher in `scripts/sideload-settings` and use `build/WLOllama.prg` for the installation steps above.

Publish a tag matching the manifest version. The release workflow builds all profiles with a temporary development key, groups identical signed binaries and uploads the PRGs, setup kit, example settings, IQ package and SHA-256 checksums. Rerun **Build Connect IQ release** with the same tag to recover a failed build. Use a persistent private signing key for Store submissions.

To refresh encrypted device profiles, authenticate GitHub CLI and run `python scripts/profiles.py PATH_TO_CONNECTIQ willtheorangeguy/garmin-ollama` with the directory containing the SDK Manager's Devices folder. Keep `scripts/devices.json` aligned with the manifest.

</details>

## License

[MIT License](LICENSE)
