# ps5-fw14-payloads-mirror

PS5 payloads for an elfloader payload list (`payloads_v2` format), for firmware 14.xx.

List URL for the elfloader:

```
https://senaxx.github.io/ps5-fw14-payloads-mirror/payloads.json
```

## Payloads

| Payload | What it does | Source |
|---|---|---|
| `nexHEN-PS5.elf` | nexHEN v1.50: homebrew enabler. Adds a toolbox in Settings and the quick menu (payloads, plugins, cheats and patches, package installer, game overlay), folders on the home screen, and runs an FTP server (port 2121) and kernel log server (port 3232). Fake PKG support needs kstuff. GPL-3. | [ItsJokerZz/nexHEN](https://github.com/ItsJokerZz/nexHEN/releases/tag/v1.50) |
| `kstuff.elf` | kstuff-ng v0.1.3 for firmware 14.00-14.42 (no-TF build by Fenix46): kernel patches that let the PS5 run fake-signed apps and packages (fself/fpkg). Load it once per boot, after the jailbreak. GPL-3. | [Fenix46/kstuff-ng-14.23](https://github.com/Fenix46/kstuff-ng-14.23/releases/tag/v0.1.3), based on [EchoStretch/kstuff-ng](https://github.com/EchoStretch/kstuff-ng) |
| `shadowmountplus-14.42.elf` | ShadowMountPlus for firmware 14.42: a background auto-mounter that mounts game dumps and adds them to the home screen, with a web library. Community build from Discord of version 1.7beta11-14.23; its source is not published. GPL-3. | based on [Fenix46/ShadowMountPlus-14.23](https://github.com/Fenix46/ShadowMountPlus-14.23) and [drakmor/ShadowMountPlus](https://github.com/drakmor/ShadowMountPlus) |
| `ps5debug-NG.elf` | ps5debug-NG ported to firmware 14.42, read-only build: a debugger server inside SceShellCore that lists processes, reads memory and maps, and sets software breakpoints. Every other write, execute and scan command is compiled out. GPL-3. | [Pharaoh2k/ps5debug-NG](https://github.com/Pharaoh2k/ps5debug-NG) (with 14.42 offsets added) |

zftpd 1.7.2 is not included: it crashes with SIGILL at start on firmware 14.42. nexHEN already runs an FTP server (`ftpsrv.elf`) on port 2121.

`payloads.json` gives each file's SHA-256 checksum.
