# Frontends Integration

you can use your preferred frontend to launch pico-android carts. 

> [!TIP]
> If you name a file **Splore.p8** or **Splore.p8.png** it will launch the app in splore mode.

## ES-DE
`pico8-android` can be used as a backend for **EmulationStation Desktop Edition**.

Until official support is integrated (post-v3.4.0-56), use these steps for manual setup.

### 📂 Setup
1. **Config Files**: Download `es_systems.xml` and `es_find_rules.xml` from the [Releases](https://github.com/Macs75/pico8-android/releases).
2. **Custom Systems**: Place these files in your ES-DE configuration folder, or if they already exist add their content to them:
   * `Android/data/org.es_de.frontend/files/custom_systems/`
3. **ROMs**: Place your `.p8` or `.p8.png` carts in your PICO-8 ROM folder.
4. **Launch**: ES-DE will now detect the app as a "Standalone" emulator for the PICO-8 system, you can use it setting it as current alternative emulator.
(Other Settings > Alternative Emulators > pico8 )

## Beacon Launcher
Beacon launcher can be configured to use pico8-andtroid adding the correct parameters for the platform. 

### 📂 Setup
1. **Add platform**: Go in setting and add a new platform for pico8 if you don't have already.
2. **Configuration**:

   * Platform type: Custom
   * Name: Pico-8
   * Short name: pico8
   * Player app: [choose PICO-8 from the list]
   * Rom folder: [add you specific preferred foldeders]

   * **In Advanced**
   * File handling: Default 
   * Use custom launch: ✅ 
   * am custom launch:
````
am start -n io.wip.pico8/com.godot.game.GodotAppLauncher -a android.intent.action.VIEW -d {file_uri}
````

## Daijishō
Daijishō supports the application natively, they have already integrated it in their launch parameters.