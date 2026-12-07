<div align="center">

<h1>𝗖𝗵𝗮𝘁 𝗢𝘃𝗲𝗿𝗹𝗮𝘆 𝗳𝗼𝗿 𝗢𝗕𝗦</h1>

*Self-host Youtube/Twitch/Kick Chat overlay for OBS using Python.*
<br><br>
[![Twitch](https://img.shields.io/badge/Twitch-9146FF?style=for-the-badge&logo=twitch&logoColor=white)](https://twitch.tv)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com)
[![Kick](https://img.shields.io/badge/Kick-00E701?style=for-the-badge&logo=kick&logoColor=white)](https://kick.com/)
[![Last Commit](https://img.shields.io/github/last-commit/kongjjj2k3/Chat-Overlay-for-OBS?style=for-the-badge)](https://github.com/kongjjj2k3/Chat-Overlay-for-OBS/commits)
[![Release](https://img.shields.io/github/release/kongjjj2k3/Chat-Overlay-for-OBS?color=0000FF&label=Release&style=for-the-badge&logo=android&logoColor=white)](https://github.com/kongjjj2k3/Chat-Overlay-for-OBS/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/kongjjj2k3/Chat-Overlay-for-OBS/total?label=Downloads&style=for-the-badge&color=lightgreen)](https://github.com/kongjjj2k3/Chat-Overlay-for-OBS/releases)


</div>

---

## Installation Method
### 1. Install Python 3.11 and Configure OBS
- Built-in Python scripting support in OBS Studio generally requires a matching 64-bit Python build (Python 3.11.x x64 is recommended).

- Install Python 3.11 (64-bit): Download the Python 3.11.x (64-bit) Windows installer from the official Python website and run it. Be sure to check Add python.exe to PATH during setup. Afterward, restarting your PC or OBS is recommended so environment variables and dynamic link libraries take effect.

- Set the Python path in OBS: Open OBS Studio and click Tools → Scripts in the top menu bar. Switch to the Python Settings tab at the top, and under Python Install Path, select your newly installed Python 3.11 folder (for example, C:\Users\YourUserName\AppData\Local\Programs\Python\Python311 or your custom installation directory).

- Verification: The path field displays a valid Python 3.11 path with no version-incompatibility warnings.

![Chat-Overlay-for-OBS](pics/1.JPG) 

### 2. Extract Chat_Overlay_for_OBS.zip and Load obs_chat_overlay_host.py
- Return to the Scripts tab, click the + button in the bottom-left corner, and select obs_chat_overlay_host.py.

- In the right-hand properties panel under Select chat.html, click Browse and choose chat.html inside the extracted folder.

- If you edit obs_chat_overlay_host.py, click Restart Server or the reload icon below the scripts list.

![Chat-Overlay-for-OBS](pics/2.JPG) 

### 3. Generate local-config.js Using the Config Editor
- To avoid manual syntax mistakes, manage settings through local-config-editor.html:

- Open the editor: Launch local-config-editor.html in a browser.

- Load and fill in settings: If you already have a local-config.js, click Open local-config.js to load existing values (Chrome and Edge support overwriting the original file directly). Enter your channel details (leave blank to disable a platform), and adjust message display duration (seconds), max message count, font size / font family / font weight, text shadow, per-platform colors, badge/icon visibility toggles, and blocklists as needed.

- Save the config file: Click Save Directly / Overwrite (or Download local-config.js and place it in the same directory as chat.html). The Live Preview of Generated local-config.js below shows your latest updated values.

![Chat-Overlay-for-OBS](pics/4.JPG) 

### 4. Add the Overlay as an OBS Browser Source
- Add a Browser source: In OBS's Sources dock, click + → Browser.

- Enter the URL: Set URL to [http://127.0.0.1:8027/chat.html](http://127.0.0.1:8027/chat.html) $\color{blue}\textsf{(𝗜𝗳 \space 𝘆𝗼𝘂 \space 𝗷𝘂𝘀𝘁 \space 𝘂𝗽𝗱𝗮𝘁𝗲𝗱 \space local-𝗰𝗼𝗻𝗳𝗶𝗴.𝗷𝘀, \space 𝗰𝗵𝗲𝗰𝗸 \space 𝗼𝗿 \space 𝗰𝗹𝗶𝗰𝗸 \space 𝗥𝗲𝗳𝗿𝗲𝘀𝗵 \space 𝗰𝗮𝗰𝗵𝗲 \space 𝗼𝗳 \space 𝗰𝘂𝗿𝗿𝗲𝗻𝘁 \space 𝗽𝗮𝗴𝗲 \space 𝗼𝗿 \space 𝗿𝗲𝘀𝘁𝗮𝗿𝘁 \space 𝗢𝗕𝗦)}$.

- Set dimensions: Configure Width and Height to match your layout (for example, 1920 × 1080 or adjusted to your scene), and leave the remaining options at their defaults.
  
![Chat-Overlay-for-OBS](pics/3.JPG) 

![Chat-Overlay-for-OBS](pics/5.png) 

![Chat-Overlay-for-OBS](pics/6.JPG) 
