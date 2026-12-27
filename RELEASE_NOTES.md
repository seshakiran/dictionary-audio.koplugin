# Dictionary Audio 0.4.2

Current documentation for `main` at `d400a8b`. This update explains existing behavior; it does not change plugin code, release assets or version numbers.

Version 0.4.2 adds marketplace metadata and update tracking. It includes 0.4.1's Spanish playback fix: clips are decoded from bounded temporary files on Android rather than seeking within large audio packs.

Install the plugin, then configure the separate pronunciation packs and dictionary data described in the README. Open a dictionary lookup and use its audio controls. English and Spanish switches remain independent; Spanish playback speed is configurable. PageScribe can expose an optional Audio shortcut when both plugins are loaded.

The plugin ZIP does not contain pronunciation recordings, dictionaries or model files. Preserve installed pack paths when updating. Android playback is required; do not treat successful installation on another platform as a playback test.

See [README](README.md) for setup and the existing changelog, where available, for historical changes. Original author credits and licenses remain applicable.
