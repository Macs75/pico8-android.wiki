# ES-DE Integration

`pico8-android` can be used as a backend for **EmulationStation Desktop Edition**.

Until official support is integrated (post-v3.4.0-56), use these steps for manual setup.

### 📂 Setup
1. **Config Files**: Download `es_systems.xml` and `es_find_rules.xml` from the [Releases](https://github.com/Macs75/pico8-android/releases).
2. **Custom Systems**: Place these files in your ES-DE configuration folder, or if they already exist add their content to them:
   * `Android/data/org.es_de.frontend/files/custom_systems/`
3. **ROMs**: Place your `.p8` or `.p8.png` carts in your PICO-8 ROM folder.
4. **Launch**: ES-DE will now detect the app as a "Standalone" emulator for the PICO-8 system, you can use it setting it as current alternative emulator.
(Other Settings > Alternative Emulators > pico8 )