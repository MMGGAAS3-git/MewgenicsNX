<p align="center">
  <a href="README.md">Русский</a>
</p>

<p align="center">
  <img src="assets/cat.svg" width="330" alt="A three-eyed calico absorbed in a handheld game">
</p>

<h1 align="center">MewgenicsNX</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Switch-1st_gen-E85648?style=flat-square" alt="Nintendo Switch, first generation">
  <img src="https://img.shields.io/badge/Mewgenics-1.0.0-C57737?style=flat-square" alt="Mewgenics 1.0.0">
  <a href="https://github.com/traumzip/Ounce2NX/tree/v0.1.7.1"><img src="https://img.shields.io/badge/Ounce2NX-0.1.7.1-22888B?style=flat-square" alt="Ounce2NX 0.1.7.1"></a>
</p>

<p align="center">
  Mewgenics for the original Nintendo Switch. Adjust graphics from the pause menu, switch between two artwork presets and set frame targets with FPSLocker.
</p>

<p align="center">
  <a href="https://github.com/MMGGAAS3-git/MewgenicsNX/releases"><b>Downloads</b></a> &nbsp;·&nbsp;
  <a href="#install">Install</a> &nbsp;·&nbsp;
  <a href="#graphics">Graphics</a> &nbsp;·&nbsp;
  <a href="#help">Troubleshooting</a> &nbsp;·&nbsp;
  <a href="patches/">Runtime patch</a>
</p>

I built **Unified** on top of [Ounce2NX](https://github.com/traumzip/Ounce2NX). A single NSP contains the game files, shaders, both artwork presets and the settings app. To switch between detailed and lightweight scenes, change one option and restart the game.

> [!NOTE]
> **Test status.** The external-data build launched from HOME and its graphics menu worked on a Switch. I unpacked and verified the all-in-one NSP on a PC. Installation and first launch of this package on a clean card still need hardware testing.

<a id="install"></a>
## Install with DBI

Look for all three volumes in [Releases](https://github.com/MMGGAAS3-git/MewgenicsNX/releases). Until a release with all three volumes appears there, the full package is unavailable. **Code → Download ZIP** only downloads the repository.

You need a first-generation Switch that meets the [Ounce2NX requirements](https://github.com/traumzip/Ounce2NX/blob/v0.1.7.1/README.md#what-you-need), [DBI](https://github.com/rashevskyv/dbi), a USB data cable and [7-Zip](https://www.7-zip.org/). The settings app is included. Allow **11 GB on your computer** for the archive and extracted file and **about 6 GB on microSD**. Your computer’s drive needs to support files larger than 4 GiB.

1. Open [Releases](https://github.com/MMGGAAS3-git/MewgenicsNX/releases) → **MewgenicsNX 1.0.0 · Unified → Assets**. Download all three volumes ending in **`.7z.001`**, **`.7z.002`** and **`.7z.003`** into the same folder. The *Source code* archives contain the runtime patch.
2. Open **only** `MewgenicsNX-1.0.0.7z.001` in 7-Zip and choose **Extract**. It reads the other volumes automatically. The result is one file named `Mewgenics-1.0.0-Unified-Full.nsp`.
3. Connect the console to your computer. In DBI choose **Run MTP responder**. On the computer, open **Switch → 5: SD Card install**. Some versions call it **5: SD install**.
4. Drag **only the extracted NSP** into that folder. **1: SD Card** is for ordinary file transfers. There is no need to copy a `switch` folder or the archive volumes to the card.
5. Wait for DBI to confirm installation. Exit MTP and DBI and open Mewgenics from **HOME**. The runtime sets up its working files on microSD at first launch.

<details>
<summary><b>Check the download and extracted file</b></summary>

The release includes `SHA256SUMS.txt` for the three volumes. On Linux run `sha256sum -c SHA256SUMS.txt` in your download folder. On Windows run `Get-FileHash .\MewgenicsNX-1.0.0.7z.* -Algorithm SHA256` in PowerShell and compare the results with the checksum file.

The extracted NSP is **5,170,976,472 bytes**. Its SHA-256 is

```text
a83d5666675aee651ae032ee330a8ca0fa5e49df8593eef1ac5efe7699fc8964
```

</details>

> [!IMPORTANT]
> **Upgrading from the external-data build?** Both packages have title ID `01001C6A0AB5E000` and share one HOME tile. Back up saves and settings before replacing the old version. Keep your previous installer and external files for rollback. See the [Ounce2NX reinstall notes](https://github.com/traumzip/Ounce2NX/blob/v0.1.7.1/docs/gui.md#the-nsp-file). Keep your save data.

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
<summary><b>7-Zip asks for the next volume</b></summary>

Keep all three files together. Check for extra suffixes such as `(1)` in the filenames. Verify the checksums, download any damaged volume again and open `.001`.

</details>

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

## Project notes

The [Unified patch](patches/) adds the graphics page, settings storage and FPSLocker integration. [Ounce2NX](https://github.com/traumzip/Ounce2NX) provides the runtime. Desktop checks covered three NSP components, the icon, 19 embedded files and 20,756 index entries. Combat performance, all cutscenes and save loading still need verification on the packaged build.

Independent project. Mewgenics was created by Edmund McMillen and Tyler Glaiel. The [MIT license](LICENSE) applies to the source patch. The game and its assets remain the property of their respective owners. [Third-party notices](https://github.com/traumzip/Ounce2NX/blob/v0.1.7.1/docs/licences.md).
