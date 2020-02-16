# Step 1: Open Glide
- Locate your Path of Diablo directory, normally "C:\Program Files (x86)\Diablo II\Path of Diablo"
- Right click "Glide-init" and run as admin.

**Note:** If you have Onboard and External graphics cards make sure to select the same card that D2 is using

![](https://github.com/KarmaNation256/pod-loot-filter/blob/master/images/gfxcardselect.png)

# Step 2: Open-GL Info
- Click "Query-Open-GL Infos" and it will run a test.
- Take note of the parameters for "Texture Memory", "Texture Size", and any unsupported extensions.

**Note:** The images below show the queries for each graphics card.

**GTX 1060**

![GTX 1060](https://github.com/KarmaNation256/pod-loot-filter/blob/master/images/openglinfo.png)

**Intel UHD 630**

![Intel UHD 630](https://github.com/KarmaNation256/pod-loot-filter/blob/master/images/onboardglide.png)

# Step 3: Settings
- Required Parameters: "window-mode" "captured mouse" "keep aspect ratio" "windows extras"
- Optional: VSYNC, centered, remember position

**Note:** If you do NOT want black bars on the sides of the screen, leave "keep aspect ratio" unchecked

![](https://github.com/KarmaNation256/pod-loot-filter/blob/master/images/glidesettings.png)

# Step 4: Renderer
- Set the values for "texture-memory" and "buffer-texture-size" within the thresholds from the query in [Step 2](https://github.com/KarmaNation256/pod-loot-filter/wiki/Fullscreen-Borderless-Window-Mode#step-2-open-gl-info).
- Required Parameters: "Texture for Videos"
- Optional Parameters: "32-Bit Rendering", "Bilinear filtering", "shader-gamma", "keep desktop composition"

**Note:** If you are still unsure about what values to enter, just use the values from the image below.

![](https://github.com/KarmaNation256/pod-loot-filter/blob/master/images/gliderenderer.png)

# Step 5: Extensions
- Check every extension that is supported by your drivers.

**GTX 1060**

![GTX 1060](https://github.com/KarmaNation256/pod-loot-filter/blob/master/images/glidextensions.png)

**Intel UHD 630**

![Intel UHD 630](https://github.com/KarmaNation256/pod-loot-filter/blob/master/images/onboardextensions.png)

# Step 6: Path of Diablo Launcher
- Now that we are finished setting up Glide, you can open the Path of Diablo launcher.
- Under "Launch Flags" you need to check mark "-w" and "-3dfx" and "widescreen"
- Launch the game, and after glide initializes press **"ALT+ENTER"** to take the window full screen.
- Enjoy being able to go back and forth between full screen and windowed mode, and alt-tab easily to use the trade site!

![](https://github.com/KarmaNation256/pod-loot-filter/blob/master/images/Path_of_Diablo_Launcher_qOtYTnSFCj.png)
![](https://github.com/KarmaNation256/pod-loot-filter/blob/master/images/d2windowed.png)
![](https://github.com/KarmaNation256/pod-loot-filter/blob/master/images/fullscreend2.png)
![](https://raw.githubusercontent.com/KarmaNation256/pod-loot-filter/master/images/widescreen.png)
![](https://github.com/KarmaNation256/pod-loot-filter/blob/master/images/Game_u2IRw1vSmS.jpg)


