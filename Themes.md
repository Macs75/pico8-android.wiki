##W.I.P.

# Theme Customization Guide

Version 1.5.0 introduces initial support for custom themes. This guide explains how to create, install, and use themes to personalize your PICO-8 Android experience.

## 📂 Theme Location & Installation

All themes should be placed in the following directory on your device:
`/Documents/pico8/themes/`

### Installation Formats
Themes can be provided in two ways:
1.  **As a Folder**: Simply create a folder with your theme name (e.g., `my_cool_theme/`) and place your assets inside.
2.  **As a ZIP File**: Pack your assets into a `.zip` file (e.g., `retro_style.zip`). The app will automatically extract the content into a folder of the same name when the theme is selected.

---

## 🎨 Customizable Assets

The theme system allows you to customize the background (bezels) and the on-screen controls (D-Pad and buttons).

### 🖼️ Bezels (Backgrounds)
Bezels are the images that surround the PICO-8 screen. To work correctly, they should have a **transparent area** where you want the game to be displayed. The app will automatically detect this "hole" and align the game screen to it.

| File Name | Description |
| :--- | :--- |
| `bezel_landscape.png` | Used when the device is in landscape orientation. |
| `bezel_portrait.png` | Used when the device is in portrait orientation. |
| `bezel.png` | Fallback if orientation-specific files are missing. |

### 🎮 On-Screen Controls
Controls support individual textures for their normal and pressed states, as well as orientation-specific variations.

#### Supported Control Names
- **`dpad`**: The directional pad.
- **`X`**: The X button (typically button keyboard X).
- **`O`**: The O button (typically button keyboard Z).
- **`menu`**: The Pause/Menu button.
- **`escape`**: The Escape/Start button.

#### Naming Convention
The app looks for files using the following pattern:
`[control_name]_[orientation]_[state].png`

1.  **Orientation Suffixes**: `_landscape` or `_portrait` (Optional).
2.  **State Suffix**: `_pressed` (Optional).

**Example Fallback Order (for button X in landscape):**
1.  `X_landscape_pressed.png` (if button is held)
2.  `X_landscape.png`
3.  `X_pressed.png` (if button is held)
4.  `X.png`

#### Special Case: D-Pad
The D-Pad uses two main textures:
- `dpad.png`: The base texture.
- `dpad_lit.png`: (Optional!)The texture used to show which direction is being pressed.
    - **Note**: `dpad_lit.png` must be a **3x3 grid** of the same size as `dpad.png`. When a direction is pressed, the app "lights up" the corresponding section (top-middle, bottom-left, etc.) from the lit texture.

---

## 💡 Best Practices

- **Formats**: Use `.png` for all assets to support transparency.
- **Transparency**: Ensure your bezels have a clear transparent area for the game video.
- **Pressed Effects**: If you don't provide a `_pressed` variant for a button, it will simply remain static when touched. If you provide one, it will swap textures to give visual feedback.
- **Scaling**: For the best look, it's recommended to create textures that are at least 2x the size they will appear on screen. The app uses linear filtering for custom textures to keep them looking smooth.

---

## 🛠️ Testing Your Theme
1.  Place your theme in the `themes` folder.
2.  Open the **Options Menu** in the app.
3.  Go to the **Theme Selector** (if available) or check your settings.
4.  Switch to your custom theme and see the results!

*Note: Theme support is a work in progress. More features and customization options will be added in future updates!*