# Changelog

<!-- plugin-release-1429b4c3d065417256b5 -->
## v0.4.2

Version 0.4.2 adds marketplace metadata and update tracking. It includes 0.4.1's Spanish playback fix: clips are decoded from bounded temporary files on Android rather than seeking within large audio packs.

Install the plugin, then configure the separate pronunciation packs and dictionary data described in the README. Open a dictionary lookup and use its audio controls. English and Spanish switches remain independent; Spanish playback speed is configurable. PageScribe can expose an optional Audio shortcut when both plugins are loaded.

The plugin ZIP does not contain pronunciation recordings, dictionaries or model files. Preserve installed pack paths when updating. Android playback is required; do not treat successful installation on another platform as a playback test.

## Original release record

Community marketplace support for dictionary-audio 0.4.2.

- Discover through KOReader App Store using the `koreader-plugin` GitHub topic, or install directly from `https://github.com/seshakiran/dictionary-audio.koplugin`.
- README includes catalogue refresh, installation, restart, and Match with URL/update instructions.
- Stable folder and plugin identity avoid duplicate installations. Metadata is checked in CI before packaging.

Includes the Android Spanish decoder compatibility fix from 0.4.1. Audio packs and definition dictionaries are separate downloads/builds; installing the plugin alone does not provide pronunciation recordings. Android playback is required.

Validation: plugin regression/syntax and package checks passed in CI. Fresh-install and previous-release/source-archive upgrade checks passed using App Store archive detection/extraction, directory resolution and version comparison from upstream commit `2a9577b414fc9da63606784c71a7f9b6098df73d` with filesystem/archive adapters. These are automated compatibility checks; this release has not been installed through the marketplace UI on physical hardware.


Documentation and usage clarification only; release assets are unchanged.

[Release details](https://github.com/seshakiran/dictionary-audio.koplugin/releases/tag/v0.4.2)
<!-- /plugin-release-1429b4c3d065417256b5 -->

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
