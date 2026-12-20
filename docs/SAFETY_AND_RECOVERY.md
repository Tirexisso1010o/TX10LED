# Safety and Recovery

## Scope

This project performs **read-only inspection** of USB devices on macOS, **passive LDN capture** on a Linux host or a Linux VM running on macOS, and **local read-only analysis** of the owner's own firmware dump and keys. The active wireless and network actions in scope are explicitly approved LDN host tests and adapter diagnostics described in [`docs/LDN-TEST-PLAN.md`](LDN-TEST-PLAN.md), the gated general Wi-Fi and network-stack tests described in [`docs/WIFI-NETWORK-TEST-PLAN.md`](WIFI-NETWORK-TEST-PLAN.md), and the local captive-portal WebKit probe described in [`docs/WEBKIT-NDAY-PLAN.md`](WEBKIT-NDAY-PLAN.md). The plaintext host test, the 60-second TX check, and three prod-mode host runs were executed. The plaintext host is recorded as inconclusive and the 60-second check as invalid because a wildcard Wi-Fi scan cannot see the null-SSID LDN beacon. The prod-mode hosts emitted valid AES-CTR advertisements but produced no join; the second run's pcap capture failed on a wrapper permission error, and the third run's independent scan did not see the host BSSID. An AP-mode control proved the adapter can transmit at -32 dBm, and a follow-up AP-mode `NL80211_CMD_FRAME` control put a 20-frame test beacon on the air at -28 dBm in all 12 scans. A monitor-mode control showed that monitor-mode injection does not transmit; the current host path is blocked by the driver's monitor-mode TX, not by a console rejection. A unicast control with a temporary station entry and a non-LDN test OUI was accepted by the kernel without a netlink error (`E-095`). A real LDN unicast run then sent 568 valid advertisements and 568 null-SSID beacons with the AP BSSID; all requests were accepted, but the console was off/away, so reception was not observed (`E-096`). The driver rejects a broadcast-BSSID action frame with `EINVAL`, so the AP path can only send the AP-BSSID variant (`E-097`). A supervised rerun made the room `TX10LED` appear on the console, but selecting it produced `2203-0065` immediately; the search screen closed, the console returned to the game normally, and hostapd logged no authentication, association, or station event (`E-098`). The room appearance confirms the advertisement reached the scan path; that join failure is consistent with the hostapd WLAN SSID/security not matching the room's 32-character hexadecimal SSID and LDN RSN IE. A second supervised run used the corrected WLAN parameters: the console authenticated, associated with AID 1, and was marked authorized, then disassociated with `reason_code=8` about one second later and sent no observed `0x88B7` request (`E-099`). The owner saw `2203-0066` after a few seconds and a game popup `unable to join the room`; the console returned to the game normally. A local control showed that the AP control port rejects `0x88B7` with `EINVAL`, while the raw authorized-station path transmits it protected with KeyID 0 (`E-100`). A third supervised run omitted the association-response RSN IE and used that raw path, but the console again authenticated, associated, and was authorized, then disassociated with `reason_code=8` before any `0x88B7` request; the pcap contained no console data payload frame (`E-101`). The current hostapd/AP path is negative for `D9`; the parser hypothesis remains untested. The post-run firmware download failure required a USB deauthorize/reauthorize cycle; after that, monitor mode and RX worked again. Location Services restored real BSSIDs for the independent scan. Another active run requires new approval and the console present. The project does not modify the console, its storage, its boot configuration, or its firmware.

The WebKit plan's W1 reachability probe was executed once on 2026-10-31 with the owner's approval: the console's primary DNS was temporarily set to the Mac, the local probe page loaded, the `postMessage` `Map`/`Date` round-trip succeeded, and the owner reverted DNS to Automatic immediately afterwards. The console behaved normally. W1 did **not** serve the public PoC or attempt exploitation. The W2 public-PoC check was then executed on 2026-10-31 with a separate approval for the unmodified PoC. The owner used the PoC's three buttons after the initial auto-run load, producing four page loads in crash, probe=1, and probe=2 modes over 227 s. The module graph loaded each time, but the page logged only `Attempt` lines and produced no Stage 1 trigger, alert, crash, reboot, or hang; the console returned to normal and DNS was reverted to Automatic. The run deviated from the approved single-load protocol, so it is recorded as exploratory and not a clean negative. Do not repeat it without a new hypothesis and approval.

The general Wi-Fi/network plan (`D10`) has completed **Phase 0, Phase 1, Phase 2 Batch 1/2, and Phase 3**. Phase 0 brought up the open and WPA2 test APs and verified the host tooling. Phase 1 added the two dedicated test SSIDs and ran the console's built-in **Test Connection**: the console associated to both APs, completed the WPA2 pairwise handshake, obtained DHCP lease `192.168.77.94`, and queried `ctest.cdn.nintendo.net`; the internet step failed with `2110-3128` because the AP had no NAT. Phase 2 Batch 1 sent the control and `W-01`–`W-08`; Phase 2 Batch 2 sent the control and `W-09`–`W-14`. Neither batch produced a crash, reboot, hang, or new error. `W-06` (DS Parameter IE length 3) and `W-09` (Vendor IE length 0) showed shorter association lifetimes (7.3/15.4 s and 14.7 s) than their 35.4–35.6 s controls and re-associated; those are behavioral leads, not memory-safety findings. Phase 3 control E-C completed the WPA2 handshake and three group rekeys; Batch 1 sent `E-01`–`E-08` and Batch 2 sent `E-09`–`E-14`, each one frame per association, all accepted, with the station associated at 10 s and lifetimes 35.0–35.5 s. No crash or new error occurred; the hand-built frames carried a zero or invalid MIC, so these are clean negatives for the tested EAPOL fields. Phase 4 control C passed the DHCP/DNS stages and failed at the internet step with `2110-3129`; D-01 (DHCPOFFER option 1 length 0) caused `2110-2963` with no crash and a normal 30.1 s lifetime. The remaining Phase 4 DHCP/DNS cases are blocked by the adapter's intermittent AP data path. Phases 5–6 need separate explicit approval, and Phase 6 needs the sinkhole decision. The two test networks remain on the console until the owner removes them; no other console setting was changed.

The research conclusion is that an unmodified Switch OLED has no publicly documented, reproducible software-only path to Atmosphère. The safe response is not to try increasingly invasive workarounds. It is to stop, document the state, and use a documented route only if you deliberately choose to accept its risks.

The CivSwitch repository was inspected **read-only** on 2026-11-03. No cartridge was purchased, no Pico was flashed, and no payload was run on the console. A purchase or a loader test requires explicit approval and is covered by the risk table below.

The November-December 2026 state changes the boundary. Firmware **23.5.0** fixed the fs `PathNormalizer::Normalize` overflow on Switch 1 and Switch 2 and burned the anti-downgrade fuse; **23.6.0** (2026-12-10) adds NUL-terminator and one-time `SetCurrentProcess` checks and is required by dauth. The target must remain on **23.0.1**. The target's web applets are blocked by a persistent **supernag** (system save `0x8000000000000049` plus the `ns:vm` vulnerability flag); maintenance mode and system initialization do not clear it, and the only documented clearances are CFW patches, a NAND restore, or updating to the cached version, which would remove the fs bug. The public fs chains released in November-December 2026 (KaiHEN, Seedsow FS, CivSwitchFS, civ7-fs-kaihen, BedROP/bedropFS) are **Switch 2-only** and several carry brick warnings. The BigInt WebKit candidate is Switch 2 `20.4.0`-only, about 5% reliable, and can kernel-panic on failure. None is authorized on the OLED. See `E-129`-`E-150`.

## Prohibited actions

Do not use this repository to:

- inject or execute a payload;
- update or downgrade firmware;
- flash, erase, or rewrite NAND or eMMC;
- change partitions or boot configuration;
- install or configure a modchip;
- bypass macOS security controls;
- run privileged drivers or commands outside the narrow captive-portal bind described below;
- kill `ptpcamerad` or another system daemon automatically;
- transmit LDN frames or other active Wi-Fi/network frames without explicit approval for the specific run or batch;
- use the LDN host to play or share a game, bypass the ticket challenge, or impersonate a GameShare or Virtual Game Card host;
- use a DNS sinkhole or TLS listener to proxy account, eShop, GameShare, or other Nintendo service traffic, or to capture credentials, tokens, or cookies;
- commit, publish, share, or paste keys, certificates, decrypted system modules, NAND dumps, or proprietary firmware;
- download firmware or keys from a third party;
- use the owner's keys against any console other than the owner's own;
- collect or publish full serial numbers or tokens;
- run the Switch 2 `ns2jb` package, `mac2jb`, or a fork against the OLED, or disable SIP / load an unsigned kernel extension to do so;
- update the OLED to `23.5.0`, `23.6.0`, or any other version, or accept an update prompt; `23.5.0` fixed the fs bug and burned the anti-downgrade fuse, and `23.6.0` adds further fs hardening;
- attempt to clear or patch the supernag save/setting on stock firmware, use maintenance mode or console initialization as a denag step, or follow a Switch 2 supernag workaround;
- run KaiHEN, Seedsow FS, CivSwitchFS, civ7-fs-kaihen, BedROP, bedropFS, or any other Switch 2 fs package on the OLED;
- serve the BigInt WebKit exploit or any kernel-panic-capable page to the OLED without a Switch 1-specific port, a bounded protocol, and explicit approval;
- use `luci-app-switch2-block` or a similar spoof to try to "enable" the captive portal; it suppresses the update check and does not clear an existing supernag.

If a procedure requires any of these, it is outside the project's authorization boundary.

### Narrow `sudo` exception for the local captive portal

The only privileged command authorized by the WebKit plan is:

```sh
sudo python3 scripts/webkit_portal.py --duration 300
```

It binds the Mac's LAN address on UDP 53 and TCP 80 so the console's **Test Connection** can resolve `ctest.cdn.nintendo.net` and load one local page. The runner does not install a service, change firewall rules, kill a daemon, proxy Nintendo traffic, or capture credentials. It binds the LAN address rather than `0.0.0.0` because Cloudflare WARP holds `127.0.2.2:53` and `127.0.2.3:53` on this Mac. The console's DNS change is temporary and must be reverted immediately after the page load. Do not use `sudo` for the PoC download, the test suite, or any other step.

## Risk table

| Action | Risk | Authorization |
|---|---|---|
| Enumerate USB devices | Low; reads host device metadata | Allowed |
| Classify a VID:PID offline | None | Allowed |
| Read PTP `GetDeviceInfo` | Low; opens the PTP interface and reads identity data | Requires `--confirm` and a confirmed device identity |
| Enter RCM | Low on its own, but pointless for CFW on patched/Mariko hardware | Not needed for this project |
| Send an RCM payload | High; fails on patched hardware and is outside scope | Prohibited |
| Update firmware | Irreversible eFuse changes; can break CFW compatibility | Prohibited |
| Modchip installation | High; microsoldering, warranty, and bricking risk | Out of scope |
| NAND/eMMC operations | High; data loss and bricking risk | Prohibited |
| Passive LDN capture (monitor mode) | Low; captures frames on the host adapter, transmits nothing | Allowed; keep the pcap and unredacted output local |
| Read-only analysis of the owner's firmware dump and keys | Low; local file parsing, no console interaction | Allowed; artifacts stay local and out of git |
| Transmit LDN frames / host a plaintext or prod-mode LDN network | Medium; can hang or crash the `ldn` sysmodule or Wi-Fi firmware; active frame injection | Explicit approval for the specific run; follow `docs/LDN-TEST-PLAN.md` |
| Install a pairwise CCMP key and answer the LDN `0x88B7` authentication challenge | Medium; the console may reject, hang, or crash the `ldn` sysmodule; the host may transmit malformed authentication data | Separate explicit approval; use the room's real parameters and a bounded challenge response; no application data |
| Run a dedicated open/WPA2 test AP and connect the console | Low–medium; adds test network entries and changes the console's active network; no malformed input | Owner approval for Phase 1; use only the project's test SSIDs |
| Transmit malformed 802.11 management or EAPOL frames | Medium; can hang or crash the `wlan` sysmodule or the Wi-Fi firmware | Separate explicit approval for the exact batch; follow `docs/WIFI-NETWORK-TEST-PLAN.md` |
| Send crafted DHCP/DNS/IPv6 responses | Medium; can hang or crash a network sysmodule and disrupt the test network | Separate explicit approval for the exact batch; no credential, account, or eShop traffic |
| Serve crafted TLS records or certificates through a local sinkhole | Medium; can hang or crash the `ssl` sysmodule and risks capturing unintended traffic | Separate explicit approval plus a sinkhole-scope decision; local connectivity-test hostname only; never proxy account/eShop traffic |
| Run the local captive-portal DNS/HTTP responder on UDP 53 / TCP 80 | Low–medium; binds the Mac LAN address and serves one local page; requires `sudo`; the console's DNS entry is temporary | Explicit approval for the console page load; use the narrow exception above; revert DNS immediately |
| Serve the public `CVE-2023-28205` PoC to the console | Medium–high; may crash the browser applet or hang/reboot the console; writes a bounded log to applet `localStorage` unless shimmed; this is exploit testing | Executed once on 2026-10-31 as an exploratory four-load run; no crash; DNS reverted; no repeat without a new hypothesis and approval; no payload execution |
| Write a crafted FAT32 card and open the album (`H-013`) | Medium; the album or `fs` may hang or crash on the crafted path; no malformed `fs` commands; the card is sacrificial | Separate explicit approval for the card write and console run; follow [`H-013-SD-TRIGGER-PLAN.md`](H-013-SD-TRIGGER-PLAN.md) |
| Serve the browser download capability probe (`H-013`) | Low; one page load; feature detection only; no download click or crafted filename | Explicit approval for the page load; use the narrow portal exception; revert DNS immediately; follow [`H-013-BROWSER-PROBE-PLAN.md`](H-013-BROWSER-PROBE-PLAN.md) |
| Serve the file-picker capability probe (`H-013`) | Low; one page load; the owner selects a benign SD-card file; the page reads only name/size/type; no contents sent or written | Executed once on 2026-10-31; the applet returned “The file selection is not supported”; no file selected, no contents read; no repeat |
| Install the free Seedsow Lullaby demo on the OLED | Low; eShop software install; no exploit; reversible through Data Management | User action; no modified save or transfer; check region/availability |
| Buy a used Civilization VII 1.0.0 physical cartridge and a Pico RP2040/RP2350 | Low–medium; a purchase and external USB HID hardware; the cartridge version must be exactly 1.0.0; no console modification | Not authorized; the owner declined the purchase on 2026-11-03 and kept the free-only rule |
| Run the CivSwitch Pico loader on the OLED (session-only) | Medium; types an exploit payload into a game, may crash the game or console, and opens a TCP JavaScript loader; non-destructive to saves only if `installer-creator` is not used | Not authorized; the owner declined the loader test on 2026-11-03; loader only, no installer, stop on a crash or hang |
| Run CivSwitch `installer-creator` | High; wipes every file in `save:/saves/Single/` and writes a boot-persistent `XSTRIG.Civ7Save` trigger | Not authorized; separate explicit approval after a verified save backup; not needed for a session-only loader test |
| Use JKSV on the modded 22.0.0 seed and Nintendo's official save transfer | Medium; touches the modded console, account/network, and save state | Not authorized; separate explicit approval; Nintendo requires the latest system version, so the 22.0.0 seed is blocked as-is (`E-124`) |
| Update the modded 22.0.0 seed console to 23.0.1 | High; irreversible firmware change; may affect the modchip/CFW and the owner's prior no-update decision | Not authorized; separate explicit approval; currently prohibited |
| Run the Switch 2 `ns2jb` package, `mac2jb`, or a fork on the OLED | High; the package is hardcoded for Switch 2 and would fail or crash, and `mac2jb` additionally requires disabling SIP and loading an unsigned kernel extension | Prohibited; the package is not a Switch 1 port. Read-only inspection is allowed (`E-114`, `E-115`) |
| Update the OLED to `23.5.0`/`23.6.0` (or accept a system update) | High; fixes/hardens the fs bug, burns the 25-fuse anti-downgrade state, and is irreversible | Prohibited; `23.0.1` is the preservation target (`E-129`, `E-145`, `E-146`) |
| Attempt a stock supernag clearance (maintenance mode, initialization, DNS changes, failed update) | Medium-high; no known stock method, may trigger an update or destroy data, and does not clear the system save flag | Prohibited; the documented clearances are CFW, a NAND restore, or updating to the cached version (`E-136`, `E-138`) |
| Run a Switch 2 fs chain (KaiHEN, Seedsow FS, CivSwitchFS, civ7-fs-kaihen, BedROP, bedropFS) on the OLED | High; wrong platform, full-NAND/brick warnings, and no Switch 1 build | Prohibited; read-only review only (`E-131`, `E-147`) |
| Serve the BigInt WebKit exploit to the OLED | Medium-high; Switch 2 `20.4.0`-only, about 5% success, and a failed attempt can kernel-panic with `2168-0002` | Not authorized; needs a Switch 1 port, a bounded page, and explicit approval (`E-133`, `E-134`) |
| Write and run the `H-013` day-directory benign image | Medium; the Album or fs may hang or crash on the crafted path; the card is sacrificial | Prepared; benign image first; separate explicit approval (`E-141`) |

## Before any device interaction

1. Confirm the model under the stand. The OLED model is `HEG-001`.
2. Confirm the firmware in **System Settings → System → System Update**. Do not press Update.
3. Confirm whether the console has ever been opened or modchipped.
4. Use a data-capable USB-C cable in the **bottom** port, not the dock.
5. For PTP, open **Settings → Data Management → Manage Screenshots and Videos → Copy to PC via USB** and leave the screen open.
6. Run `ptp-info --dry-run` first. Read the selected device and the planned operations.
7. Use `--confirm` only after the device identity is confirmed.

The tool never requires RCM for identity inspection.

## Recovery scenarios

### The console is in RCM unexpectedly

- Do not send a payload.
- Disconnect the USB cable.
- Hold the power button until the console powers off, then boot normally.
- On patched/Mariko hardware, RCM cannot accept a payload. Attempting one is not a recovery step.

### The PTP screen is stuck or the console is unresponsive

- Disconnect the USB cable.
- Exit the **Copy to PC via USB** screen with the home button.
- If the console is still unresponsive, hold the power button until it powers off, then boot normally.
- Do not perform a factory reset or initialize the console as a first response. That can destroy data and does not address a host-side USB problem.

### The console is unresponsive after an LDN frame test

- Stop the LDN host and the channel-hop loop first.
- Restore the Linux adapter to managed mode and restart NetworkManager if it is installed.
- Hold the console's power button until it powers off, then boot normally.
- Do not factory-reset or initialize the console as a first response. A wireless hang is not a storage problem.
- Record the exact frame parameters, the host output, and the console's behavior. If the console produced a crash report or error code, preserve it and do not repeat the frame until the report is copied.
- If the console shows `2203-0065` or `2203-0066` and returns to the game normally, do not power-cycle it. Record the error, the room name, whether the search screen closed, and whether hostapd logged authentication or association. That combination is a join failure, not evidence of a parser fault (`E-098`, `E-099`). For `2203-0066`, also record whether the console associated and how long it stayed connected before disassociating; the second and third runs associated with AID 1 and left with reason 8 about one to 1.4 seconds later, without an observed `0x88B7` request (`E-099`, `E-101`).

### The console is unresponsive after a general Wi-Fi/network test

- Stop hostapd, dnsmasq, radvd, and tcpdump first.
- Restore the adapter to managed mode and restart NetworkManager if it is installed.
- Hold the console's power button until it powers off, then boot normally.
- Do not factory-reset or initialize the console. A wireless or network-stack hang is not a storage problem.
- If the console shows an error code and remains responsive, record it and do not power-cycle.
- If a crash report appears, copy it before rebooting and do not repeat the input.

### The console is unresponsive after a WebKit page load

- Stop the portal first (Ctrl-C or let the 300-second timer expire) and revert the console's DNS to **Automatic**.
- If the applet is still responsive, close it with the home button; do not reload the page.
- If the console is unresponsive, hold the power button until it powers off, then boot normally.
- Do not factory-reset or initialize the console. A browser crash is not a storage problem.
- If a crash report or error code appears, copy it before rebooting and do not repeat the page load.
- Record the page hash, the last portal log event, and whether the console rebooted. A crash is a signal to triage offline, not a jailbreak.

### The console shows a supernag or an update prompt

- Do **not** accept the update. Do not enter maintenance mode or initialize the console to try to clear it.
- Keep the console offline. Changing DNS or using a spoofed LAN test does not clear an existing flag.
- Record the exact prompt, the time, the applet or title involved, and whether the console had been online recently.
- A supernag is a persistent local state in system save `0x8000000000000049` plus the `ns:vm` vulnerability setting. The documented clearances are CFW patches, a NAND restore, or updating to the cached version; all are outside this project (`E-136`, `E-138`).
- Updating to `23.5.0`/`23.6.0` would clear the nag but also fix/harden the fs bug and consume the 25-fuse anti-downgrade state. Do not trade the vulnerability for the nag.

### A Switch 2 fs tool or the BigInt WebKit page was run on the OLED

- This should not happen; treat it as an incident. Stop the host, disconnect the console, and do not repeat the input.
- If the console is unresponsive, hold the power button until it powers off, wait ten seconds, and boot normally.
- Do not run `installer-creator`, a kaiHEN bootstrap, a Seedsow FS run, or a CivSwitchFS persistence step as a recovery action.
- If a crash report or `2168-0002` appears, copy it before rebooting. A kernel panic is a failure signal, not progress.
- Record the exact package, commit, page hash, and console behavior.

### The console is unresponsive after a CivSwitch loader test

The CivSwitch loader is a game-process exploit. If the game crashes or the console hangs after the Pico types the payload, do not retry blindly. Hold the power button until the console powers off, wait ten seconds, and power it on normally. The game may have unsaved progress; do not run `installer-creator` as a recovery step. If the console boots but the game save is damaged, restore it only from a backup the owner made before the test. Record the observed screen, error code, and whether the console rebooted. Do not attempt fs escalation from a crashed state.

### The console is unresponsive after the H-013 card test

- Power off, remove the sacrificial card, wait 10 seconds, and boot normally.
- Do not initialize the console or reformat the card on the console.
- If a crash report or error code appears, copy it before rebooting and do not repeat the image.
- Record the image SHA-256, whether the control image appeared, and whether the console rebooted or hung.

### A test SSID is stuck or the console's network settings misbehave

- Delete only `TX10LED-NET` and `TX10LED-WPA2` in **Internet Settings**.
- Do not delete the owner's existing networks.
- Do not initialize the console.

### The Wi-Fi adapter fails to probe after a wireless host run

- Stop `hostapd`, `dnsmasq`, `radvd`, and any `tcpdump` process first.
- Check `dmesg` for `error beacon valid`, `failed to download rsvd page`, `failed to download firmware`, or `probe with driver rtw88_8822bu failed with error -16`.
- If those appear, the driver is wedged; a module reload alone may not recover it.
- Detach and reattach the adapter with OrbStack, then deauthorize/reauthorize the USB device (`echo 0 > /sys/bus/usb/devices/<bus-port>/authorized`, then `echo 1 > ...`) and reload `rtw88_8822bu`.
- Verify with a passive 5-second `tcpdump` on a channel known to have ambient traffic (for example channel 6 or 11). Zero packets on every channel means the radio is not receiving.
- Do not run another wireless test until the adapter receives again.

### The Mac reports the device as busy

- Close applications that may be using the camera/PTP device.
- Disconnect and reconnect the cable.
- Run `doctor` and check whether `ptpcamerad` is running.
- Do not kill the daemon, disable SIP, or install a privileged driver as a first response.
- If the interface remains busy, stop and record the error. A host-side claim conflict is not a reason to escalate privileges.

### A USB operation times out

- Disconnect the cable, reconnect it, and retry the read-only command once.
- If it times out again, stop. Repeated retries can leave a session or interface in a bad state.
- Record the command, exit code, and sanitized log.

### The console was updated unintentionally

- Do not attempt a downgrade. Firmware downgrades can burn or mismatch eFuses and can leave the console unable to boot.
- Record the new firmware version.
- Re-check Atmosphère and hekate compatibility.
- Re-check whether the entry-point conclusion changes. A firmware update does not create an entry point on Mariko.
- If the console reached `23.5.0` or `23.6.0`, the fs `PathNormalizer::Normalize` bug is fixed and the anti-downgrade fuse state expects 25 (`E-129`, `E-146`). `23.6.0` adds further fs hardening (`E-145`). `23.0.1` is the preservation target; do not attempt to restore the vulnerability by downgrading.
- Treat a `23.5.0`/`23.6.0` update as the end of this software-only path for that console unless a new, independently verified entry point appears.

### A modchip was installed

- This project does not provide modchip recovery or installation guidance.
- Use the installer's or maintained guide's recovery procedure.
- Do not mix instructions from unrelated tools.
- Record the modification in the hardware observation, because it changes the meaning of "unmodified console".

## Local keys and firmware

- The owner's `Firmware/prod.keys.txt` and `Firmware/Firmware.23.0.1` are local-only artifacts from the owner's own modded Switch.
- `.gitignore` excludes `Firmware/`, `Firmware.*/`, and `prod.keys*`. Run `git check-ignore -v Firmware/prod.keys.txt Firmware/Firmware.23.0.1` before any commit that touches the tree.
- Do not copy them into `research/`, `docs/`, `scripts/`, or any path that is not ignored.
- Do not paste key names with values, key material, decrypted NCAs, or decrypted KIPs into chat, issues, commits, or logs. Record only derived, non-secret fields such as the security mode, channel, and participant limits.
- Extracted firmware artifacts inherit the same rule: local only, never committed.

## Privacy

- Report only a serial **prefix** (three characters) when discussing model families.
- Do not paste a full serial into an issue, chat, or commit.
- Review JSONL logs before sharing. The tool redacts serials, but logs may contain device names and paths.
- Do not commit local observation files. Use `*.local.json`; the repository ignores those names.
- Do not upload NAND dumps, keys, certificates, or proprietary firmware.

## Incident response

If something unexpected happens:

1. Stop the operation.
2. Disconnect the console.
3. Do not run additional state-changing commands.
4. Record what happened, the exact command, the exit code, and the sanitized output.
5. Preserve the console state; do not initialize or reformat it.
6. Open a private security report if the issue involves a tool safety boundary.

## Legal and warranty note

Console modification can affect warranty coverage and may violate Nintendo's service terms or local law. This document is not legal advice. Decide deliberately whether to accept those risks; do not treat a research conclusion as authorization. In particular, this project does not authorize bypassing Nintendo's license checks or using LDN research to share games without a valid license.
