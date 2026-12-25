# ps5-fw14-payloads-mirror

PS5 payloads for an elfloader payload list (`payloads_v2` format), tested against firmware 14.xx.

List URL for the elfloader:

```
https://senaxx.github.io/ps5-fw14-payloads-mirror/payloads.json
```

## Payloads

| Payload | What it does | Source |
|---|---|---|
| `kstuff.elf` | kstuff-ng: kernel patches that let the PS5 run fake-signed apps and packages (fself/fpkg). Load it once per boot, after the jailbreak. | [EchoStretch/kstuff-ng](https://github.com/EchoStretch/kstuff-ng) |
| `ps5debug-NG.elf` | ps5debug-NG ported to firmware 14.42, read-only build: a debugger server inside SceShellCore that lists processes, reads memory and maps, and sets software breakpoints. Every other write, execute and scan command is compiled out. GPL-3. | [Pharaoh2k/ps5debug-NG](https://github.com/Pharaoh2k/ps5debug-NG) (with 14.42 offsets added) |
| `zftpd-ps5-v1.7.2.elf` | zftpd 1.7.2: a zero-copy FTP server for moving files to and from the PS5 with any FTP client. | [seregonwar/zftpd](https://github.com/seregonwar/zftpd/releases/tag/1.7.2) |

`payloads.json` gives each file's SHA-256 checksum.
