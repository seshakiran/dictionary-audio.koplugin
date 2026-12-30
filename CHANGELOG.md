# Changelog

<!-- plugin-release-f67c77d57d1a7aca1c18 -->
## Dictionary Audio 0.4.2

The App Store can identify this plugin and track updates. This version includes the Android fix for Spanish pronunciation playback.

[Release details](RELEASE_NOTES.md)
<!-- /plugin-release-f67c77d57d1a7aca1c18 -->

## 0.4.2 — community marketplace support

- Document App Store installation, repository matching and updates.
- Keep a stable plugin identifier and explicit metadata version for update detection.
- Include the Android Spanish decoder compatibility fix from 0.4.1; audio packs remain separate data.

## 0.4.1 — Spanish playback compatibility

- Play Spanish FLAC clips from a bounded temporary file to avoid Android decoder issues seeking inside large audio packs.
- Keep English playback unchanged and remove the temporary clip when playback is replaced or stopped.

## 0.4.0 — independent Dictionary Audio

- Publish Dictionary Audio in its own repository with a dedicated plugin ZIP, CI and release workflow.
- Add a built-in updater targeting this repository.
- Preserve English/Spanish switches, Spanish speed preferences, installed pack paths and dictionary popup buttons.
- Retain the optional PageScribe Audio shortcut through the existing `ui.dictionary_audio:showSettings()` integration.
- Keep pack generators and source attribution; dictionaries, recordings and models remain separate user data.

## Earlier releases

The plugin previously shipped as an optional package in [seshakiran/fingerink.koplugin](https://github.com/seshakiran/fingerink.koplugin). Its development history is preserved here. Version 0.3.1 added the audio settings dialog; earlier versions introduced offline English and neural Spanish playback, independent language switches and pitch-preserving Spanish speed settings.
