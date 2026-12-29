# MewgenicsNX 1.0.0 · Unified

[Русский](README.md) · [Download NSP on Archive.org](https://archive.org/details/mewgenics-1.0.0-unified-full)

I built **Unified** on top of [Ounce2NX](https://github.com/traumzip/Ounce2NX). A single NSP contains the game files, shaders, both artwork presets and the settings app. To switch between detailed and lightweight scenes, change one option and restart the game.

> [!NOTE]
> **Test status.** The external-data build launched from HOME and its graphics menu worked on a Switch. I unpacked and verified the all-in-one NSP on a PC. Installation and first launch of this package on a clean card still need hardware testing.

<a id="install"></a>
## Install with DBI

You need a first-generation Switch that meets the [Ounce2NX requirements](https://github.com/traumzip/Ounce2NX/blob/v0.1.7.1/README.md#what-you-need), [DBI](https://github.com/rashevskyv/dbi), and a USB data cable. Allow 6 GB each on your computer and microSD. The download drive must support files larger than 4 GiB. Ounce2NX settings is included.

**Upgrading from the external-data build?** Both builds share the same title ID. Back up the old installer and external data for rollback. Keep your saves.

1. On [Archive.org](https://archive.org/details/mewgenics-1.0.0-unified-full), open **Download Options → Show All** and download only `Mewgenics-1.0.0-Unified-Full.nsp` (5,170,976,472 bytes). No extraction is needed.
2. Connect your Switch to your computer via USB. In DBI, select **Run MTP responder**.
3. Open **Switch → 5: SD Card install** (or **5: SD install**) in your file manager and drag the NSP there. **1: SD Card** only copies files. No separate `switch` folder is needed.
4. Wait for DBI to confirm installation on the console. Exit MTP and DBI, then launch Mewgenics from **HOME**.

### Verify the download

Run the command in the download folder and compare the SHA-256 hash below. If it differs, download the file again before installing.

- Windows PowerShell — `Get-FileHash .\Mewgenics-1.0.0-Unified-Full.nsp -Algorithm SHA256`
- Linux — `sha256sum Mewgenics-1.0.0-Unified-Full.nsp`

```text
a83d5666675aee651ae032ee330a8ca0fa5e49df8593eef1ac5efe7699fc8964
```

<a id="graphics"></a>
## Pause → Graphics settings

I recommend starting at **1024×576, 50% sharpness, anti-aliasing off and a 30 FPS target**. If a busy scene slows down, try lightweight artwork and restart the game. Next, try 960×540.

| Setting | Options | When it takes effect |
|---|---|---|
| Resolution | 768×432, 960×540, **1024×576**, 1152×648, 1280×720 | Next frame |
| Upscaling | **Bilinear**, FSR 1 | Below 1280×720 |
| Sharpness | 0, 25, **50**, 75, 100% | During upscaling |
| Anti-aliasing | **Off**, FXAA, MSAA 2×, MSAA 4× | Next scene render |
| Artwork | **Detailed**, lightweight | After a full restart |

Defaults are **bold**. Wait a second after your last change before closing the game. To reset graphics, press the same arrow twice. The opposite arrow cancels. Reset also restores default vignette shake and noise while keeping text sizes, FPS targets and progress.

### Frame rate

Set the target in **Ultrahand → [FPSLocker](https://github.com/masagrator/FPSLocker)**. The runtime reads separate handheld and docked targets from 15 to 60 in steps of 5. It falls back to 30 FPS without an external target. Actual performance varies with the scene and system load.

<a id="help"></a>
## Troubleshooting


<details>
<summary><b>The file disappeared or the file manager showed an error</b></summary>

DBI processes files sent to its virtual install folder. Read the result on the console. If it is unclear, reconnect MTP and check installed titles before trying another transfer.

</details>

<details>
<summary><b>HOME shows a question mark</b></summary>

If the game launches, open **Ounce2NX settings → System → Refresh HOME menu icons → Refresh** in hbmenu. This refreshes the shared icon cache for all games. After **Icons refreshed**, reboot into the same environment.

</details>

<details>
<summary><b>The game crashes or graphics options are missing</b></summary>

Check that you installed the full NSP and look at the latest `switch/ounce2nx/games/mewgenics/logs/last.log`. The string `(a packed title)` indicates the runtime is reading embedded data. The five new options are stored in `switch/ounce2nx/games/mewgenics/video/graphics.bin`.

When [reporting an issue](https://github.com/MMGGAAS3-git/MewgenicsNX/issues), include the console model, system and Atmosphère versions, steps to reproduce and the error code. Remove personal data from log excerpts. Keep keys, dumps and saves private.

</details>
Independent project. Mewgenics was created by Edmund McMillen and Tyler Glaiel. The [MIT license](LICENSE) applies to the source patch. The game and its assets remain the property of their respective owners. [Third-party notices](https://github.com/traumzip/Ounce2NX/blob/v0.1.7.1/docs/licences.md).
