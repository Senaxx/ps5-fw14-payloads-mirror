# ps5-fw14-payloads-mirror

PS5 payloads for an elfloader payload list (`payloads_v2` format), for firmware 14.xx.

List URL for the elfloader:

```
https://senaxx.github.io/ps5-fw14-payloads-mirror/payloads.json
```

## Payloads

| Payload | What it does | Source |
|---|---|---|
| `nexHEN-PS5.elf` | nexHEN v1.50 (build 241): homebrew enabler. Adds a toolbox in Settings and the quick menu (payloads, plugins, cheats and patches, package installer, game overlay), folders on the home screen, and runs an FTP server (port 2121) and kernel log server (port 3232). Fake PKG support needs kstuff. GPL-3. | [ItsJokerZz/nexHEN](https://github.com/ItsJokerZz/nexHEN/releases) |
| `nexHEN-Eclipse.elf` | nexHEN-Eclipse v2.00 (ReSo72's fork of ItsJokerZz's nexHEN): the same homebrew enabler, with PS5 firmware 14.40/14.42 fixes (ptrace-free cheats, entry-stub patches, XOM guard) and a red logo. GPL-3 (nexHEN fork; no license file in the Eclipse repo). | [ReSo72/nexHEN-Eclipse](https://github.com/ReSo72/nexHEN-Eclipse) (upstream release pulled; file hosted here) |
| `AniketosHEN.elf` | AniketosHEN 2.1.3 (maintained by AlexZero and Andriushka.exe, a fork of OnionHEN/etaHEN): a homebrew enabler with a native Toolbox, a Kabuki-style shell menu, home and system customization, game folders, payloads, plugins, packages, cheats and overlays. Firmware 13.60 and 14.00-14.42 (with kstuff disabled). GPL-3. | [Andrew-dll/AniketosHEN_2.0](https://github.com/Andrew-dll/AniketosHEN_2.0/releases) |
| `kstuff.elf` | Kstuff-NG v1.06 (EchoStretch, 14.xx build): kernel patches that let the PS5 run fake-signed apps and packages (fself/fpkg), with faster alias-L2 fpkg installation. Load it once per boot, after the jailbreak. GPL-3. | [EchoStretch/kstuff-ng](https://github.com/EchoStretch/kstuff-ng/releases/tag/v1.06) |
| `ShadowMountPlus.elf` | ShadowMountPlus 1.7beta14a: a background auto-mounter that mounts game dumps and images and adds them to the home screen, with a web library. Has offsets up to firmware 14.42, plus testkit/devkit detection. Pre-release; upstream ships the ELF inside a `.zip`. GPL-3. | [drakmor/ShadowMountPlus](https://github.com/drakmor/ShadowMountPlus/releases/tag/1.7beta14a) |
| `elnino-autoloader.elf` | ElNino autoloader v1.0.8 (eymenhuda's fork): an offline WebKit + kernel exploit for firmware 14.00-14.42. Sent once to elfldr, it installs a homescreen app that runs the whole jailbreak from local cache (no PC or network), then hands off to an autoloader payload. No license stated upstream. | [eymenhuda/elnino-autoloader](https://github.com/eymenhuda/elnino-autoloader/releases/tag/elnino-v1.0.8) |
| `ps5debug-NG.elf` | ps5debug-NG v1.3.5: a debugger server inside SceShellCore that lists processes, reads and writes memory and sets breakpoints, for PC debugger clients. FW 14.00-14.42, software watchpoints, offline boot. GPL-3. | [Pharaoh2k/ps5debug-NG](https://github.com/Pharaoh2k/ps5debug-NG/releases) |
| `HearBridge.elf` | HearBridge 1.5.3 by X-F1REBALL-X: plays your PS5's game and system audio on regular Bluetooth headphones or earbuds, using the console's own Bluetooth or a USB dongle. After sending it, control it from `http://<ps5-ip>:6767`. Firmware up to 14.42. GPL-3. | [X-F1REBALL-X/HearBridge-PS5](https://github.com/X-F1REBALL-X/HearBridge-PS5/releases) |
| `map.elf` | map 1.0.5 (14.42 beta) by tzc: a mod menu for GTA VI **story mode** with a pet companion system. Send it to elfldr, then open/close the menu with R3 + D-pad Left. This beta build is for `PPSA38500` on firmware 14.42 only. No license stated upstream. Not affiliated with Rockstar Games or Sony. | [re4re43/map](https://github.com/re4re43/map/releases) |
| `AIO-Activator.elf` | AIO-Activator v2.3.0 by Epinorr: writes NP fake sign-in files (`auth.dat` and `config.dat`) to activate a PSN account on a jailbroken PS5, then reboot. Firmware 14.00-14.42. Based on earthonion's np-fake-signin. GPL-3. | [Epinorr/ps5-account-activator](https://github.com/Epinorr/ps5-account-activator/releases) |
| `ps5-app-dumper.elf` | PS5 App Dumper v2.10.7 by zefie: an on-console dumper for installed PS4/PS5 games. Send it to elfldr, then dump to USB, M.2 (`/mnt/ext1`) or an SMB share, optionally straight to fPKG, DLC included. Full PS4 dumps on 14.42; PS5 dumps are partial on 14.42 (eboot.bin not decrypted). Fully tested on 14.10. No license file upstream; author notes the bundled fPKG packer is GPL-3.0-or-later. | [zefie/ps5-app-dumper](https://github.com/zefie/ps5-app-dumper/releases) |
| `kstuff-p2k.elf` | Kstuff-ng-p2k v1.06.5 by Pharaoh2k (a fork of EchoStretch's kstuff-ng): a single unified kstuff payload for firmware 1.00-14.42, with hardened DLC/encrypted-FPKG support, ~2x faster FPKG boot and rest-mode wake on 11.60-13.60, and cleaner shutdown/rest-mode handling. Load once per boot, after the jailbreak. GPL-3. | [Pharaoh2k/kstuff-ng-p2k](https://github.com/Pharaoh2k/kstuff-ng-p2k/releases) |
| `flan-saves.elf` | Flan Saves 1.7.1 by 0xFlan: an on-console PS5 save manager and editor. Send it to elfldr, then back up, copy, import saves from USB and edit game saves per user. Firmware up to 14.42. GPL-3. | [0xFlan/flan-saves](https://github.com/0xFlan/flan-saves/releases) |
| `ProsperoMgr.elf` | Prospero Manager v1.2.2 by notmaj0r: a web-based PS5 manager. Send it to elfldr, then open `http://<ps5-ip>` in a browser to install PKGs, download/decrypt titles, browse files and more. Bundles ftpsrv and klogsrv. Firmware 14.00-14.42. GPL-3. | [notmaj0r/ProsperoMgr](https://github.com/notmaj0r/ProsperoMgr/releases) |

`payloads.json` gives each file's SHA-256 checksum.
