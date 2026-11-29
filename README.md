# Dead-Keyboard

Turn any spare USB keyboard into a programmable Stream Deck on Windows. Features Interception driver isolation, multi-layer tabs, Switch & Carousel key modes, Spotify & Soundpad actions, custom .exe icons, OSD alerts, and silent tray mode.

---

## Features

* **Hardware Device Isolation:** Detects and binds exclusively to your secondary keyboard via the **Interception** driver, blocking its regular keystrokes in Windows while leaving your main keyboard untouched.
* **Multiple Layouts & Key Remapping:** Built-in visual matrices for **60% (ANSI/ISO)**, **65%**, **75%**, **TKL 80% (ANSI/ISO)**, **100% Full**, and **Numpad**, plus custom physical key remapping.
* **3 Key Operating Modes:**
  * **Standard:** Executes an action sequence on every press.
  * **Switch (A/B):** Two-state toggle button (e.g., Mute/Unmute) with separate icons, labels, and actions per state.
  * **Carousel:** Multi-step cyclic switcher (`0 → 1 → 2 → 0`) for cycling through scenes, playlists, or presets with a single key.
* **Multi-Step Action Sequences:** Chain actions together with custom millisecond delays:
  * Keyboard shortcuts (`Ctrl+Shift+M`, `Alt+F4`, `F13–F24`) and instant text macros
  * Launching `.exe` applications or opening websites in your browser
  * **Spotify Integration:** Play playlists, albums, or Liked Songs (`liked`), plus background media controls (`NEXT`, `PREV`, `PLAYPAUSE`)
  * **Built-in Soundpad:** Play `.mp3` / `.wav` sound effects in the background and stop all audio on demand
  * Layer switching (`Switch Layer` and momentary `Hold Layer`)
* **Customization & Background Tray Mode:** Multi-layer tabs, global pinned keys, `.exe` icon extraction, On-Screen Display (OSD) toast notifications, **EN / PL** UI toggle, `.json` profile import/export, and silent Windows startup (`--minimized`).

---

## Setup & Installation

1. Download and extract **`DeadKeyboard.zip`** from the **Releases** page. **[Download DeadKeyboard (Latest Release)](https://github.com/BVNCH/Dead-Keyboard/releases/tag/1.1)**
2. Open the included **`Interception`** (`command line installer`) folder, launch **Command Prompt (CMD) as Administrator**, run:
   ```cmd
   install-interception.exe /install
   ```
3. **Reboot your PC** so the driver takes effect.
4. Run **`Dead Keyboard.exe`**, click **`DETECT KEYBOARD`** in the top bar, press any key on your spare keyboard, and start configuring your binds.

### Uninstalling the Driver
To remove the Interception driver later, open **CMD as Administrator** in the installer folder, run `install-interception.exe /uninstall`, and reboot.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details. Uses the [Interception](https://github.com) driver by Francisco Lopes.
