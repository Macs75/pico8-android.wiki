# Advanced Configuration

Various topic for the most courageous users  



## Shaders

Personalize your PICO-8 experience with custom visual effects. This guide explains how to use, modify, and create shaders for the PICO-8 Android app.

### 📂 Shader Location

Shaders are stored in the following directory:
`/Internal Storage/Documents/pico8/shaders/`

At startup, the app automatically populates this folder with several default shaders (e.g., `crt_aperture.gdshader`, `lcd3x.gdshader`).

---

### 🛠️ How to Customize a Shader

To prevent your changes from being overwritten when the app updates, follow these steps:

1.  **Copy** an existing shader file (e.g., `crt_hyllian.gdshader`).
2.  **Rename** the copy by adding a `.custom` suffix (e.g., `crt_hyllian.custom.gdshader`).
3.  **Edit** the `.custom` file using any text editor.
4.  **Select** the shader in the app's Options Menu. The app will prioritize your `.custom` file over the default one.

> [!TIP]
> If you make a mistake and the shader breaks, simply delete your `.custom` file to return to the default version. You can check `/Internal Storage/Documents/pico8/logs/shader_errors.log` for error messages.

---

### 📝 Shader Format & Technical Details

The app uses **Godot Shader Language (`.gdshader`)**, not the standard `.slang` or `.glsl` formats used in other emulators.

#### Required Uniforms
To ensure the app can correctly communicate with your shader, include the following:

| Uniform | Type | Description |
| :--- | :--- | :--- |
| `SATURATION` | `float` | Controlled by the "Saturation" slider in the Options Menu. |
| `TEXTURE` | `sampler2D` | The raw 128x128 PICO-8 video frame. |
| `UV` | `vec2` | Standard texture coordinates. |

#### Example Base Template
```glsl
shader_type canvas_item;

uniform float SATURATION : hint_range(0.0, 2.0) = 1.0;

void fragment() {
    vec4 col = texture(TEXTURE, UV);
    
    // Simple Saturation Adjustment
    float gray = dot(col.rgb, vec3(0.299, 0.587, 0.114));
    col.rgb = mix(vec3(gray), col.rgb, SATURATION);
    
    COLOR = col;
}
```

---

### 🚀 Native Performance
Shaders are applied to the upscaled game display. For the best performance on mobile devices:
- Minimize texture lookups.
- Avoid branching (`if`/`else`) where possible.
- Use `hint_range` for parameters to keep them within safe bounds.

---

### 📺 Available Default Shaders
- **CRT Styles**: `crt_aperture`, `crt_hyllian`, `crt_1tap`, `zfast_crt`.
- **LCD Styles**: `lcd3x`, `lcd_gbc`, `dot_matrix`.
- **Utility**: `hue_shift`, `retro_v2`, `retro_v3`.

*Note: Shader support is optimized for the PICO-8 128x128 resolution. High-complexity CRT shaders may impact performance on older Android devices.*
