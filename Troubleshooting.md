# Troubleshooting

### ❓ Common Issues

**The app won't start after selecting the ZIP**
Ensure you are using the **Raspberry Pi** version of PICO-8, not the Windows, Mac, or standard Linux version. Please open a bug in case of a different issue.

**Permissions Error**

> Android 11+ requires "All Files Access." Go to *Settings > Apps > pico8-android > Permissions* and ensure "Files and Media" is set to "Allow management of all files."
> GammaOs seems to have some differences on how handles the permission compare to standard android. Someone solved like this when the app did not ask for permissions [#24](https://github.com/Macs75/pico8-android/issues/24)

**Buttons are swapped**

> use the "Swap O/X on gamepads" option (save the configuration)

**X and O registered at the same time when pressing a button on Retroid devices**

> use the "Swap O/X on gamepads" option (save the configuration)

**Buttons are send both X and O or neither**

> Refer to the [Controller Mapping](Controller-Mapping) page to create a custom `pico8_sdl_controllers.txt`.

**Missing audio**

> Change in the audio option to *TCP Stream* and restart the app
