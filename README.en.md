# MewgenicsNX 1.0.0 · Unified

**[Download NSP on Archive.org](https://archive.org/details/mewgenics-1.0.0-unified-full)** · [Install](#install) · [Graphics](#graphics) · [Frame rate](#fps) · [Help](#help) · [Русский](README.md)

**Mewgenics for the original Nintendo Switch**, built on [Ounce2NX](https://github.com/traumzip/Ounce2NX). A single NSP includes the game, shaders, both artwork presets and the Ounce2NX settings app. You can adjust graphics directly from the pause menu.

## Performance without overclocking

I installed the full **Unified** build on a first-generation Nintendo Switch and tested it at stock clock speeds.

| Graphics settings | In-game performance |
| --- | --- |
| Default settings (1024×576) | **30 FPS** with no stutters |
| Slightly lower resolution | **Up to 60 FPS** |

The default settings are ready for 30 FPS. To try 60 FPS, [change the frame rate target in FPSLocker](#fps) and lower the in-game resolution slightly.

<a id="install"></a>

## Install with DBI

Check that your Switch meets the [Ounce2NX requirements](https://github.com/traumzip/Ounce2NX/blob/v0.1.7.1/README.md#what-you-need). You’ll need [DBI](https://github.com/rashevskyv/dbi) on the console, a USB data cable and **6 GB of free space each** on your computer and microSD card.

<details>
<summary><b>Upgrading from the build with a separate data folder?</b></summary>

Both builds share the same title ID. Keep the old installer and data folder in case you want to switch back. You can leave your saves in place.

</details>

### 1. Download one file

On the [download page](https://archive.org/details/mewgenics-1.0.0-unified-full), open **Download Options → Show All** and select `Mewgenics-1.0.0-Unified-Full.nsp` (5.17 GB).

You can skip extraction, the GitHub **Source code** archives and any separate transfer of the `switch` folder.

<details>
<summary><b>How to verify the file size and checksum</b></summary>

The exact size is **5,170,976,472 bytes**. Download the NSP to a drive that supports files larger than 4 GiB. The file is too large for FAT32.

Open a terminal in the download folder and run the command for your system.

**Windows · PowerShell**

```powershell
Get-FileHash .\Mewgenics-1.0.0-Unified-Full.nsp -Algorithm SHA256
```

**Linux**

```bash
sha256sum Mewgenics-1.0.0-Unified-Full.nsp
```

**Expected SHA-256**

```text
a83d5666675aee651ae032ee330a8ca0fa5e49df8593eef1ac5efe7699fc8964
```

Ignore differences in capitalization. If any character differs, download the NSP again and repeat the check before installing.

</details>

### 2. Install the game

1. Connect the Switch to your computer via USB.
2. On the console, open **DBI → Run MTP responder**.
3. On your computer, open the **Switch** device and drag the NSP into **5: SD Card install**. Some DBI versions call this folder **5: SD install**.
4. Wait for confirmation that the installation succeeded **on the console screen**.

> [!TIP]
> **5: SD Card install** installs the game. **1: SD Card** only copies the file to the card.

### 3. Launch Mewgenics

End the MTP session, exit DBI and open **Mewgenics** from the **HOME** menu. You can start playing right away. If a question mark appears in place of the icon, see [Troubleshooting](#help).

<a id="graphics"></a>

## Graphics settings

Open **Pause → Graphics settings**. Resolution changes take effect on the next frame, so you can compare them in the same scene. After changing the artwork preset, close the game completely and launch it again.

<details>
<summary><b>All graphics options, defaults and when changes take effect</b></summary>

Default values appear in **bold**.

| Setting | Options | When it takes effect |
| --- | --- | --- |
| Resolution | 768×432, 960×540, **1024×576**, 1152×648, 1280×720 | Next frame |
| Upscaling | **Bilinear**, FSR 1 | Below 1280×720 |
| Sharpness | 0%, 25%, **50%**, 75%, 100% | During upscaling |
| Anti-aliasing | **Off**, FXAA, MSAA 2×, MSAA 4× | Next scene render |
| Artwork | **Detailed**, lightweight | After a full restart |

If the frame rate drops in busy scenes, try lightweight artwork. Return to the same scene after restarting to compare performance.

</details>

<details>
<summary><b>How to save changes or restore defaults</b></summary>

The game saves your settings automatically. Wait a second after your last change before closing the game.

To restore defaults, select the graphics reset option and press the same arrow twice. Press the opposite arrow after the first press to cancel.

Resetting also restores the default vignette shake and noise settings. Text sizes, FPS targets and game progress stay intact.

</details>

<a id="fps"></a>

## Frame rate

The game defaults to **30 FPS**. To try **60 FPS**, follow these two steps.

1. In **Ultrahand → [FPSLocker](https://github.com/masagrator/FPSLocker)**, set a **60 FPS** target for the way you’re playing, handheld or docked.
2. Open **Pause → Graphics settings → Resolution** and try lowering the resolution one step from **1024×576 to 960×540**.

<details>
<summary><b>Why does the frame rate differ from the FPSLocker target?</b></summary>

FPSLocker sets a target. Actual performance depends on the scene and system load. The game supports targets from 15 to 60 FPS in steps of 5.

Handheld and docked play have separate targets. If the frame rate changes when you connect to a TV, check the docked target. Without an external target the game falls back to 30 FPS.

</details>

<a id="help"></a>

## Troubleshooting

<details>
<summary><b>The NSP disappeared from the install folder or the file manager showed an error</b></summary>

DBI uses a virtual install folder. Files may disappear after processing. Check the result on your Switch first. If it’s unclear, reconnect MTP and check the installed titles before transferring the NSP again.

</details>

<details>
<summary><b>HOME shows a question mark instead of the game icon</b></summary>

If the game launches, refresh the icon cache. This affects the icons for all games.

1. Open **Ounce2NX settings** in hbmenu.
2. Select **System → Refresh HOME menu icons → Refresh**.
3. Wait for **Icons refreshed** and reboot into the same environment.

</details>

<details>
<summary><b>The game crashes on launch or graphics settings are missing</b></summary>

Confirm you installed `Mewgenics-1.0.0-Unified-Full.nsp`. After launching the game, check these files on the microSD card.

- `switch/ounce2nx/games/mewgenics/logs/last.log` records the most recent launch. The line `(a packed title)` means the game is reading embedded data.
- `switch/ounce2nx/games/mewgenics/video/graphics.bin` stores the five graphics settings.

</details>

If the problem persists, [open an issue](https://github.com/MMGGAAS3-git/MewgenicsNX/issues). Include your console model, system and Atmosphère versions, steps to reproduce the problem and the error code. Remove personal data from log excerpts. Keep keys, dumps and saves private.

---

MewgenicsNX is an independent project. Mewgenics was created by Edmund McMillen and Tyler Glaiel. The [MIT license](LICENSE) applies to the source patch. The game and its assets remain the property of their respective owners. [Third-party notices](https://github.com/traumzip/Ounce2NX/blob/v0.1.7.1/docs/licences.md).
