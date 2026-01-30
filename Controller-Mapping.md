# Controller Mapping

The app uses the **SDL2 GameController** standard. If your controller buttons are swapped or not working, follow these steps to create a custom mapping.

### 🛠️ Step-by-Step Configuration
1. Go to the **Connected Controller** option in the main menu.
2. Press the **Test** button to identify your hardware button IDs (e.g., `b0`, `b1`).
3. Take note of which physical button corresponds to the logical names (e.g., `a`, `b`, `x`, `y`).
4. Click **Export** to generate `Documents/pico8/pico8_sdl_controllers.txt`.
5. Open that file and add your custom mapping string.

**Example Mapping String**
```text
a:b0,b:b1,back:b4,dpdown:b12,dpleft:b13,dpright:b14,dpup:b11,leftshoulder:b9,leftstick:b7,lefttrigger:a4,leftx:a0,lefty:a1,rightshoulder:b10,rightstick:b8,righttrigger:a5,rightx:a2,righty:a3,start:b6,x:b2,y:b3
```
**Your final full entry should look like this:**
```text
38426974446f20556c74696d61746520,8BitDo Ultimate wireless,a:b0,b:b1,back:b4,dpdown:b12,dpleft:b13,dpright:b14,dpup:b11,leftshoulder:b9,leftstick:b7,lefttrigger:a4,leftx:a0,lefty:a1,rightshoulder:b10,rightstick:b8,righttrigger:a5,rightx:a2,righty:a3,start:b6,x:b2,y:b3,platform:Android,
```


### 🎮 Standard SDL2 Names
#### **Button Identifiers**
| Button Name | Description |
| :--- | :--- |
| **a** | Bottom face button (Xbox A, PS Cross) |
| **b** | Right face button (Xbox B, PS Circle) |
| **x** | Left face button (Xbox X, PS Square) |
| **y** | Top face button (Xbox Y, PS Triangle) |
| **back** | Back / Select / Share button |
| **guide** | Center Logo / Home button |
| **start** | Start / Options button |
| **leftstick** | Left analog stick click (L3) |
| **rightstick** | Right analog stick click (R3) |
| **leftshoulder** | Left bumper (L1) |
| **rightshoulder** | Right bumper (R1) |
| **dpup** | Directional Pad Up |
| **dpdown** | Directional Pad Down |
| **dpleft** | Directional Pad Left |
| **dpright** | Directional Pad Right |
| **misc1** | Additional button (Xbox Share / PS5 Mic) |
| **paddle1** | Upper right back paddle |
| **paddle2** | Upper left back paddle |
| **paddle3** | Lower right back paddle |
| **paddle4** | Lower left back paddle |
| **touchpad** | Touchpad click (PS4/PS5) |

---
#### **Axis Names**
While these handle analog input, they are defined using the same syntax in the mapping string:

| Axis Name | Description |
| :--- | :--- |
| **leftx** | Left stick horizontal axis |
| **lefty** | Left stick vertical axis |
| **rightx** | Right stick horizontal axis |
| **righty** | Right stick vertical axis |
| **lefttrigger** | Left analog trigger (L2) |
| **righttrigger** | Right analog trigger (R2) |
