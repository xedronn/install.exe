# Windows PC to iPad: installation instructions for your agent

Updated: 18 December 2026, Asia/Dubai. Shareable edition.

Use this guide on an Al Ain PC or any friend's Windows PC. It contains no personal license key, account, IP address, pairing state or hardware identity from the original setup. This is an execution specification, not proof that another PC is already configured.

## Message to give your agent

> Act as a senior Windows systems engineer and remote streaming specialist. Configure THIS Windows PC for secure, responsive remote control from my iPad using Sunshine, Moonlight and Tailscale. Follow this entire document. Execute safe work using PowerShell and available system tools; do not merely give instructions. Discover my actual hardware and existing settings, back up changes, install official stable compatible software, configure security and hardware encoding, and verify a real iPad stream. Evaluate optional Virtual HID and wake features as described below. Continue independently until authorized work is finished. Involve me for private authentication, required approvals, physical tests and inaccessible iPad settings. Report actual results and remaining limitations. Never bypass or modify a game's anti-cheat. Create the two Windows desktop Enable/Disable Remote Access shortcuts described below, with protected scripts, preserved recovery state and verified results.

The recipient owner must approve changes on their own PC. Another person's installation, driver, payment or restart approvals do not transfer with this file.

## Desired result

- Clear desktop text and responsive mouse/keyboard input for programming, productivity, editing and gaming.
- Full Windows desktop streaming, hardware encoding and automatic startup.
- Secure offsite access through Tailscale without public Sunshine port forwarding.
- Suitable 60/120 FPS and 1080p/1440p/4K profiles based on actual capabilities.
- Optional licensed Virtual HID input when normal injected input is incompatible.
- Optional tested wake from sleep using Ethernet Wake-on-LAN and an always-on home sender.
- Preserve normal local gaming performance and record the local monitor arrangement for recovery.
- Local Enable/Disable Remote Access desktop shortcuts to control this setup and automatic startup.

## Rules and approval boundaries

1. Use official stable releases and trusted documentation. Recheck versions, compatibility, prices and trial terms at execution time; reference versions below are not permanent pins.
2. Back up configurations and preferences before modifying them. Keep original values, logs and targeted rollback scripts. Protect backups containing pairing/authentication material with local Administrator/System access.
3. Do not request passwords or print secret-file contents into chat. Let the owner authenticate and activate licenses privately through supported local interfaces. Do not embed keys in scripts, command lines or reports.
4. Never disable antivirus, Windows Firewall, Secure Boot or driver-signature enforcement. Never import test certificates or enable test mode to force driver installation.
5. Ask before installing drivers, including Tailscale's networking driver, first-stream audio drivers, Virtual HID, controller or virtual display drivers. Name the component and purpose; approval of one driver does not authorize another.
6. Ask before a PC reboot, sleep test, BIOS change, network-adapter restart or disruptive action. Obtain approval for a Sunshine service restart if it interrupts streaming. Suppress automatic installer reboots.
7. Never purchase a license, enroll in a trial/subscription or change billing without explicit owner approval. A free trial may renew into a charge.
8. Never expose Sunshine directly to the public internet. Disable Sunshine UPnP. Do not configure router forwarding, Tailscale Funnel or public administration access.
9. Preserve existing Sunshine applications, credentials/pairings, Tailscale identity, unrelated firewall policy and required VPN/DNS/routing preferences. Do not reset authenticated software or copy another PC's identity.
10. Preserve the local display layout during installation. Explain and obtain approval for the shortcut display changes below. Stream the primary monitor by default. Do not install a screen-switching helper, floating monitor panel, remapper or combined-monitor workaround.
11. An iPad Magic Keyboard lacks F1-F12 keys. Do not make function-key shortcuts the only operating method.
12. No macros, wheel hooks, device-spoofing helpers, game injection tools or anti-cheat workarounds. Do not patch game files, change anti-cheat services or evade an explicit restriction.
13. Continue useful independent work while waiting for answers. Ask concise questions where missing information or approval actually blocks the next action. A successful installer or enabled setting is not a tested feature.

## Phase 1 - discover this PC and iPad

Record administrator status, Windows edition/build/architecture, pending reboot, CPU, RAM, all GPUs and driver versions. Identify which GPU drives the active display. Inspect network adapters, Ethernet link speed, IP profiles, existing VPNs and current remote-management sessions.

Inspect all displays and available resolution/refresh modes. Check existing Sunshine/Tailscale versions, services, startup/recovery, virtual input/audio/display drivers, firewall profiles, antivirus, power plan, sleep states and wake settings.

Discover the iPad model/iPadOS, refresh support, Moonlight version, input devices and Tailscale identity where possible. Ask only for information tools cannot obtain. Do not assume every iPad supports 120 Hz or AV1 hardware decoding.

Useful read-only PowerShell commands:

```powershell
$identity = [Security.Principal.WindowsIdentity]::GetCurrent()
$principal = New-Object Security.Principal.WindowsPrincipal($identity)
$principal.IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)

Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption, Version, BuildNumber, OSArchitecture
Get-CimInstance Win32_Processor |
    Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
Get-CimInstance Win32_ComputerSystem |
    Select-Object Manufacturer, Model, TotalPhysicalMemory
Get-CimInstance Win32_VideoController |
    Select-Object Name, DriverVersion, CurrentHorizontalResolution,
                  CurrentVerticalResolution, CurrentRefreshRate
Get-NetAdapter
Get-NetIPConfiguration
Get-NetConnectionProfile
Get-NetFirewallProfile
Get-Service SunshineService, Tailscale, libvirtualhid_broker -ErrorAction SilentlyContinue
powercfg /getactivescheme
powercfg /a
powercfg /query SCHEME_CURRENT SUB_SLEEP
powercfg /devicequery wake_armed
```

Use current Sunshine display/audio discovery tools after installation. Video-controller WMI data can be incomplete for multiple displays; verify actual capture routing and modes. A GPU advertising 4K encoding does not establish an active 4K desktop.

## Phase 2 - backup and install

Create a local work folder with `downloads`, `backup`, `logs`, installation scripts and rollback scripts. Export firewall policy as a recovery artifact; record original power plan and AC sleep/hibernate values. Securely back up existing Sunshine configuration, applications, pairings and credential material without displaying it. Preserve Tailscale authentication in place; do not export its private keys into the work folder.

Before driver installation, create and verify a Windows restore point and record its sequence number. If protection is disabled, creation fails or a restart is required, explain the blocker before continuing with the driver. A backup folder is not a verified restore point. If Windows skips creation due to its daily frequency limit, a documented temporary frequency adjustment may be used; record and restore the original value immediately afterward. Do not disable protection or signing enforcement.

Official sources:

- Sunshine: https://github.com/LizardByte/Sunshine/releases/latest
- Tailscale Windows: https://tailscale.com/download/windows
- Tailscale stable metadata: https://pkgs.tailscale.com/stable/?mode=json
- Optional Virtual HID: https://github.com/LizardByte/libvirtualhid/releases/latest

For each package record release URL, version, architecture, SHA-256, published hash match where available, Authenticode publisher/status, installation exit code and reboot requirement. Use supported quiet installation where appropriate with automatic reboot suppressed.

Sunshine may create broad inbound exceptions and start immediately during installation. Protect its verified executable with an appropriate temporary inbound block while staging restricted rules. Disable broad vendor Sunshine inbound exceptions; remove the temporary block only after verifying final restrictions. Preserve unrelated rules.

Review first-stream behavior BEFORE streaming: some Sunshine versions automatically install Steam Streaming Speakers. Obtain driver approval first, then verify provider and catalog/signature. Do not add unrelated drivers to clear warnings for unused features.

## Phase 3 - Tailscale and secure firewall policy

1. Sign this PC and iPad into the same intended tailnet privately. Discover THIS host's address and authenticated iPad peer; never copy identifiers from another setup.
2. Use a recognizable host label. Avoid renaming Windows if that requires an unapproved reboot.
3. Enable supported Tailscale unattended access and verify its service is Automatic/Running.
4. For a fresh deployment use normal internet routing, without an exit node or advertised subnet/exit services. For an existing deployment, inspect and preserve required routing/DNS preferences; obtain agreement before changing them.
5. Do not enable Funnel or broaden tailnet access policy. Review unattended key expiry with the owner rather than silently disabling expiry.

Use current CLI help. Typical checks:

```powershell
$tailscaleExe = Join-Path $env:ProgramFiles 'Tailscale\tailscale.exe'
& $tailscaleExe status
& $tailscaleExe ip -4
& $tailscaleExe netcheck
# After identifying the actual peer:
# & $tailscaleExe ping <ACTUAL_IPAD_TAILSCALE_ADDRESS>
```

Use `tailscale set --unattended=true` where supported. Do not print unfiltered debug preferences that could contain sensitive state. Verify whether the actual peer connection is direct or relayed; relay latency alone is not streaming latency.

Restrict Sunshine inbound rules to its verified executable, actual Tailscale interface, this host's Tailscale local address and approved client peer address(es). Derive ports from the installed release/configuration. Default starting references are TCP 47984, 47989 and 48010, and UDP 47998-48000; add optional ports such as microphone UDP 48002 only when the release/feature requires them. Do not open extra ports merely because another PC used them.

Keep administration at `https://localhost:47990` on the Windows PC. Exclude TCP 47990 from remote streaming allow rules. Verify effective policy, not just new-rule existence. Leave all firewall profiles and antivirus enabled. This design requires Tailscale on the iPad even at home; broad LAN access is a separate owner choice.

### DNS warnings and slow Tailscale connections

If the tablet reports **DNS Unavailable / dns-forward-failing**, diagnose DNS separately from the streaming path. Record the tablet's actual network (home Wi-Fi, remote Wi-Fi, cellular or phone hotspot), client DNS preference and warning before changes. An online peer is not proof of working end-to-end traffic.

On Windows, run `tailscale status`, `tailscale status --json`, `tailscale netcheck`, `tailscale dns status`, normal Windows DNS lookups and repeated `tailscale ping` to the actual tablet peer. Check CLI help; supported repeated-probe options include `--c`, `--timeout` and `--until-direct=false`. Do not dump unfiltered preferences, authentication state or network maps into chat.

Inspect Windows DNS, the tailnet-provided resolver configuration, exit-node/subnet preferences, UDP reachability, NAT behavior, effective firewall rules and other active tunnel software. A failure from the internal Tailscale DNS query while Tailscale DNS is disabled does not by itself establish that normal Windows DNS is broken. Changing the PC's DNS preference cannot change the tablet's preference.

For a personal setup using the PC's numeric Tailscale address, an appropriate reversible client-only test is to turn off **Use Tailscale DNS Settings** on the affected tablet while keeping the VPN connected. Record the old value and consider any required private/MagicDNS names or managed DNS policy first. Have the owner make the change if the agent cannot control the tablet. Do not change tailnet-wide resolvers, remove filtering policy, reset authentication or change public DNS globally merely to hide a warning. If the workaround clears the warning, report that result; do not claim to have identified its exact failed upstream without evidence. Investigate upstream reachability before restoring required Tailscale DNS use.

Generate traffic before classifying the connection:

- `direct`: peer-to-peer path; record the actual endpoint.
- `relay` with a region: DERP path; record the region and end-to-end measurements.
- `peer-relay`: a peer relay; identify it separately from DERP.
- A peer's home `Relay` region in JSON is not proof that active traffic is relayed.
- A direct private-LAN endpoint with both devices at home is not a verified cellular/offsite result.

Measure before and after: gateway and internet RTT, actual peer RTT, loss over a stated sample count, median/mean/maximum and a clearly labeled RTT-variation metric. Mean successive RTT changes are a jitter proxy, not one-way media jitter. Record warm-up and idle-device stalls; do not discard them silently. A short zero-loss ping test does not prove video stability or link capacity. Avoid changing DNS and network simultaneously in a controlled comparison; if both change, disclose that confounder.

For true offsite validation, use actual mobile data or a different remote network and actively launch **Desktop** in Moonlight, not just the host/application list. Record the original profile; start around **1080p60, HEVC, 10 Mbps, HDR off**, leave it streaming for at least 30 seconds and inspect available Moonlight statistics. Compare path, network latency/loss and real encoder load under streaming. On NVIDIA, use supported `nvidia-smi` encoder session/FPS/latency counters where available, consulting local help for units. Zero active encoder sessions means live video performance was not measured; do not interpret zero idle latency as an encoding pass.

Inspect Ethernet errors/drops and competing traffic. Do not disable another VPN/game-networking tool or change NIC/MTU/driver settings without evidence and the required approval. If the PC already has working UDP and easy NAT, avoid arbitrary router changes. Carrier UDP filtering or hard NAT may prevent direct access; report the limitation or evaluate an approved relay instead of exposing public ports. Keep Sunshine UPnP off, pairing intact and security protections enabled.

Reference outcome: the original tablet's warning cleared after its Tailscale DNS preference was disabled, and a direct home-Wi-Fi connection was observed. Home-network recovery included a switch from the initially reported cellular network, so cellular performance was NOT validated. Idle probes still had occasional stalls up to roughly 1.4 seconds. No active Desktop stream reached the PC during those measurements. Do not describe that incident as fully resolved or a proven bandwidth/encoder improvement.

## Phase 4 - desktop streaming and hardware encoding

Configure Desktop streaming of the existing interactive Windows desktop. Preserve existing applications and primary-display selection. Leave a display ID/output name unset unless a particular verified display is requested.

Select and test hardware encoding: NVIDIA NVENC, Intel Quick Sync or AMD AMF as appropriate. Do not force another PC's adapter name. Verify initialization on the display-driving GPU, not just advertised codecs. Use a supported Windows service capture path.

Baseline Sunshine settings, after confirming current release semantics:

```ini
sunshine_name = <OWNER_CHOSEN_HOST_LABEL>
upnp = disabled
address_family = ipv4
origin_web_ui_allowed = pc
lan_encryption_mode = 1
wan_encryption_mode = 1
keyboard = enabled
mouse = enabled
high_resolution_scrolling = enabled
dd_configuration_option = disabled
```

Merge settings into the existing file; do not overwrite it wholesale. Current releases may rename options. Verify configured encryption values enable the intended policy.

Use a supported low-latency hardware preset. The reference NVIDIA setup used P1, quarter-resolution two-pass and latency-over-power, as starting options rather than mandatory values. Do not apply NVENC settings to AMD/Intel or force global maximum GPU/CPU clocks.

Prefer HEVC when both sides support it, retaining H.264 fallback. Enable AV1 only after confirming host hardware encoding and compatible iPad decoding. Start SDR/HDR off; validate HDR separately. Do not force packet-size/MTU changes without checking the path. A 1200-byte cap was a tested Tailscale-path choice, not a universal optimum.

Keep Sunshine/Tailscale Automatic with suitable supported service recovery. Do not enable automatic Windows login or store a Windows password.

## Phase 5 - Moonlight pairing and performance

The owner must install Moonlight and Tailscale on the iPad if absent. Keep Tailscale connected, add this PC's discovered address in Moonlight and select it to display a PIN. On Windows, privately create/sign in to Sunshine at `https://localhost:47990`, accept its expected local self-signed certificate warning, and enter the PIN on Sunshine's PIN page. Do not ask for the admin password.

Starting profiles, adjusted to display, decoder and network capabilities:

| Purpose | Starting profile |
| --- | --- |
| Initial validation | 1920x1080, 60 FPS, HEVC, 15-25 Mbps, stereo, HDR off |
| Clear 1440p desktop | 2560x1440, 60 FPS, HEVC, about 30 Mbps |
| Responsive 1440p | 2560x1440, 120 FPS, HEVC, about 40 Mbps, only with compatible display/client |
| Limited offsite link | 1080p60, HEVC, about 10-20 Mbps; tune to upload/jitter/loss |
| 4K | Only after valid active 4K desktop, encoder, client and network support are confirmed |

Use custom resolution where needed. Do not resize/rearrange Windows displays or change refresh rates without agreement. An encoder requesting 120 FPS does not prove 120 distinct captured/displayed frames. Measure real sustained content, encoding latency, packet loss and client rendering where available.

Use Ethernet for the PC and strong 5/6 GHz Wi-Fi for the iPad where possible. Preserve an appropriate normal CPU power plan. End unused Moonlight streams during local gaming; active capture/encoding/network use consumes resources. Tailscale alone does not necessarily route unrelated game traffic through a VPN exit; verify routing and do not promise zero overhead or a particular ping.

Prevent unwanted AC sleep only under the owner's agreed availability policy, preserving original timeouts. Do not silently disable hibernation or change NIC offloads, interrupt moderation, jumbo frames, HAGS, BIOS or GPU drivers as generic optimizations.

Test keyboard, normal/relative mouse, buttons, scrolling and real audio playback. Do not promise seamless bidirectional clipboard synchronization in standard Moonlight for iPad. If client controls are inaccessible, request the minimal iPad-side adjustment; never claim to have changed them from Windows.

### Use a physical keyboard key as Escape in Moonlight

On the reference iPad Magic Keyboard, the **§ / ± key immediately left of 1** arrived in Windows as virtual key `0xE2`. After the Sunshine restart, the owner pressed it in Moonlight and confirmed that it dismissed the Windows desktop context menu. This verifies Escape on the streamed desktop. The mapping applies to Sunshine keyboard input across apps and games.

1. In a Moonlight Desktop session, focus a temporary Windows key-test window that reports the virtual-key code only while focused. Press the intended key once without Shift. If no code arrives, check client focus and keyboard handling before editing the host.
2. Back up the active Sunshine configuration. In `sunshine.conf`, merge the observed source code and Escape destination (`0x1B`) into the existing `keybindings` list. Preserve other pairs and replace any previous destination for that source. With the standard modifier pairs and a **measured** source of `0xE2`, the complete example is `keybindings = [ 0x10, 0xA0, 0x11, 0xA2, 0x12, 0xA4, 0xE2, 0x1B ]`. This host setting also affects other Sunshine clients sending that source code.
3. Ask before restarting Sunshine because the stream disconnects. After approval, restart only Sunshine, check its startup log for the loaded mapping, and reconnect. Right-click the Windows desktop and press the chosen key. Record whether the context menu closes.
4. To undo, restore the previous mapping (or remove the added setting if it was originally absent), then restart Sunshine with approval. [Sunshine keyboard mapping reference](https://docs.lizardbyte.dev/projects/sunshine/latest/md_docs_2configuration.html#keybindings)

### Swap left Command and left Option in Moonlight

The owner confirmed this layout works on the Magic Keyboard. Left Command beside the space bar acts as left Alt (0x5B to 0xA4). Left Option acts as the Windows key (0xA4 to 0x5B). The previously configured Escape key still works.

Back up sunshine.conf. Merge the two left-key pairs into the existing keybindings setting, replacing any prior pair for the same source. Keep the Escape pair and other custom bindings. With the reference codes and default modifier pairs, the complete example is:

```ini
keybindings = [ 0x10, 0xA0, 0x11, 0xA2, 0x12, 0xA4, 0xE2, 0x1B, 0x5B, 0xA4, 0xA4, 0x5B ]
```

The swap applies to every client sending these key codes to this Sunshine host. The physical PC keyboard keeps its layout. With approval, restart Sunshine once and verify the loaded mapping in its startup log. Reconnect and tap the key mapped to Windows to open Start, then dismiss it with the mapped Escape key. In Windows Notepad, test the key mapped to Alt with F to open File on an English installation.

To undo just the swap, restore the previous mappings for 0x5B and 0xA4, removing their pairs if previously absent. Keep the Escape pair. Restart Sunshine with approval.

## Phase 6 - optional Virtual HID and AION 2 input

### Diagnose first

If desktop controls work but a game ignores clicks/keys, inspect Sunshine input settings, service/interactive-process tokens, game elevation and logs. System-integrity Sunshine above a High-integrity game is not an ordinary lower-integrity UIPI mismatch; do not repeatedly prescribe elevation without evidence.

A Bluetooth mouse on the iPad still sends through Moonlight/Sunshine; it does not become a physical USB host mouse. Inspect actual host mouse devices rather than assuming none exist.

Use a harmless foreground-only Windows input/Raw Input test if useful. Do not hook into a game, capture passwords/typed text, automate gameplay or attribute mixed aggregate events to the iPad without evidence. Separate user-reported success from measured events. Remove temporary windows/tasks afterward.

### Permission and licensing

Check official game policy before proposing a game-specific method. Sunshine support for a driver is not publisher approval. An absent prohibition is not explicit approval, and a signature does not guarantee game acceptance. If permission is unconfirmed, report it and obtain agreement to a desktop-only test rather than claiming game clearance. Do not bypass publisher restrictions.

The original PC used a documented compatible pair: Sunshine 2026.914.233613 and libvirtualhid driver 2026.914.1218.10. Verify current stable release pairing before installing elsewhere; do not mix incompatible pre-releases.

For that pair, version-specific documentation requires an active machine license for driver-backed Raw Input keyboard/mouse as well as controllers. Without driver/broker/license, input falls back to Windows SendInput. Relative movement, buttons and wheel can use HID; absolute positioning and Unicode text may still use injection. Marketing focused on gamepads can omit this distinction: consult the exact version's documentation.

Official store: https://app.lizardbyte.dev/store/

Price reference checked 30 November 2026: USD 14.99/year with a one-week trial on the yearly option, or USD 49.99 lifetime, up to five machines, plus applicable taxes. Recheck official checkout for current price, trial eligibility, payment requirements and renewal/cancellation terms. Do not enroll/purchase without explicit approval or promise the trial remains available.

### Approved installation and validation

1. Explain the driver and fees; obtain driver approval. For desktop-only testing, ask the owner to close the game normally; do not force-close it or silently test the game.
2. Securely back up Sunshine, prepare targeted rollback and create/verify a restore point. Preserve Tailscale identity in place.
3. Download the official stable signed package. Verify published MSI hash and Authenticode, plus catalog/signatures and INF/UMDF payload membership using appropriate tools. Catalog-signed DLLs can lack embedded signatures. Investigate conflicting metadata; do not hide it or disable enforcement.
4. Install without automatic reboot. Verify root PnP device/problem code, version, provider/catalog and `libvirtualhid_broker`. Discover the actual `oem*.inf`; never copy another PC's number.
5. Open `https://localhost:47990/troubleshooting#virtualhid` locally. Let the owner activate privately. Verify compatible driver and active license without putting keys/customer details in logs.
6. Select the supported input backend. `gamepad_driver = all` was the working setting; the reference release selected it automatically after activation. Preserve other settings.
7. A license with zero active devices does not prove HID delivery. Verify actual virtual mouse/keyboard children and a live stream. License refresh may switch live; newly installing into an already-running Sunshine process may require a Sunshine-only restart. Obtain interruption approval; do not reboot the PC automatically.
8. Reconnect Moonlight and test mouse, wheel and physical keyboard in a harmless app. A present keyboard does not prove reports arrive. Note on-screen Unicode fallback. Test the game only within agreed scope/policy; a desktop pass is not a game fix.

The original owner reported the setup worked after installation, activation and the Sunshine-only restart. That is a reference result, not a guarantee on another PC/client/game. NC approval for AION 2 with this method was not obtained.

### Scrolling follow-up

Start with `high_resolution_scrolling = enabled`. Sunshine documents disabling it as a compatibility option for apps scrolling too fast. Back up and test one change with an approved reload; do not assume it fixes every wheel issue.

In the reference setup, disabling high-resolution scrolling did NOT fix slow Bluetooth scrolling; it was restored to enabled. Do not distribute the failed disabled setting as the default.

For slow iPad Bluetooth scrolling, check **Settings > Accessibility > Pointer Control > Scrolling Speed** on the iPad. Around 75% is a tuning starting point, not an official preset or guaranteed fix. Compare Safari and Moonlight to distinguish general iPad speed from stream-specific behavior. The original setup did not confirm the outcome of this iPad adjustment. Preserve normal Windows scrolling unless the owner explicitly wants a global change.

### Reversed iPad wheel direction

If scrolling up moves down and scrolling down moves up, test **iPad Settings > General > Trackpad & Mouse > Natural Scrolling**. For familiar Windows mouse-wheel direction, try turning Natural Scrolling off; record the original preference and compare Safari with Moonlight. This is separate from scroll speed and camera zoom distance. The owner must change it on the iPad when the agent has no tablet-control tool. Do not flip Windows scrolling globally as a substitute. This was the recommended direction fix; its outcome was not confirmed in the original session.

### AION 2 camera distance

Verify the live UI. A player-tested path is **Settings > Graphics > Camera/Direction > Maximum View Distance > Far**, then scroll backward to zoom to the maximum. This is a distance limit, not a verified permanent zoom lock. Do not confuse it with scenery draw distance, rotation speed or wheel sensitivity. Use supported game UI only; no config edits, hooks or zoom macros.

## Phase 7 - optional wake and monitor-off use

Evaluate these features; do not install extra software/drivers merely to complete a checklist.

A sleeping PC cannot receive Tailscale commands itself. Offsite wake needs an always-on device on the PC's home LAN: suitable router, compatible Echo, NAS or approved helper. A phone's Alexa app or an Echo at another house does not by itself broadcast a wake packet on this PC's LAN.

Use the real connected Ethernet MAC, not a VPN/virtual adapter. Inspect sleep states, Wake on Magic Packet, wake-armed status and NIC power management. Back up changes. Do not restart an adapter during the only remote session without approval. BIOS changes require separate approval.

If Alexa is wanted, verify current RemoteRelay workflow, region/Echo compatibility and computer-slot limits before installing its desktop app. Basic wake may not require the app. Preserve other registrations. Do not buy a plan, depend on an expiring trial or delete an existing PC to make room without approval. Amazon/RemoteRelay sign-in must be private.

Connected status, discovery or Alexa replying OK does not prove wake. For an explicitly approved sleep test, save work, have someone physically present and optionally prepare a verified temporary backup wake timer. Test sleep/wake, inspect wake events and `powercfg /lastwake`, then verify Tailscale/Sunshine reconnect. Do not credit Alexa if a button/timer woke the PC. Remove temporary tasks. Test shutdown wake and offsite access separately, labeling untested cases.

For monitor-off/headless use, verify Windows retains a capturable display without rearranging monitors. Test monitor-off only with approval/recovery access. Explain a signed virtual display driver or EDID adapter if needed; obtain driver approval and never promise headless operation without testing it.

## Required Windows desktop Enable/Disable shortcuts

Create two shortcuts on the recipient owner's actual Desktop (discover it, including OneDrive redirection). Discover the installed component paths and service names on THIS PC; do not copy another computer's manifest, account SID or paths. Scope actions to this remote-access setup only.

| Shortcut | Intended behavior |
| --- | --- |
| **Disable Remote Access** | Request Extend for local use, suspend login items and stop remote services with startup disabled. |
| **Enable Remote Access** | Request PC screen only, restore login items, refresh services and optional Virtual HID input, then start streaming services. |

**Use either shortcut locally.** Enable can briefly drop an existing Moonlight or Tailscale connection even when everything is already running. Disable disconnects remote access until someone enables it on the PC. Before leaving home, run Enable, wait for the refresh to finish and test a new Moonlight connection.

### Display and service sequence

- On the reference dual-monitor PC both shortcuts first call Windows SetDisplayConfig with SDC_APPLY. Enable requests SDC_TOPOLOGY_INTERNAL (PC screen only). Disable requests SDC_TOPOLOGY_EXTEND (Extend). Apply this display behavior on another PC with the owner's approval after recording the original layout. Skip switching on a single-monitor setup. Windows chooses the available display and mode. Verify the actual monitor, resolution and refresh after each action. Extend may differ from the original arrangement.
- Disable saves and suspends approved startup items, disables service startup, closes matching companion apps and stops services in this order: SunshineService, RemoteRelayService, libvirtualhid_broker, Tailscale. Include only components installed for this setup.
- Enable restores saved login items, then stops the same services in that order even when already enabled. With Sunshine and the broker stopped, if the installed broker is in scope, require exactly one present System device matching `ROOT\LIBVIRTUALHID\*`. Use `pnputil /restart-device` with its exact instance ID and verify status OK. Record a partial failure if the target is ambiguous or the restart fails. Continue restoring connectivity. Never install a driver as part of this refresh.
- Set each included service to Automatic and start in order: Tailscale, libvirtualhid_broker, RemoteRelayService, SunshineService. Wait up to 20 seconds for each service transition. Verify final states and report failed steps, including display failures. A successful Enable can finish silently. Disable shows a confirmation and partial failures show a warning.

### Shortcut targets, preview and local recovery

Use the protected reference paths below or document their local equivalents. Both elevated desktop links launch Windows PowerShell with the same protected script and their respective `-Mode`. Use a single-instance lock to prevent overlapping clicks. Keep the owner and approved executable paths in `Manifest.json` beside the script. Under `%ProgramData%\RemoteAccessToggle`, preserve `Original-services.json`, the startup recovery data in `State.json`, and the latest actions, service states and errors in `Last-result.json`. The reference tool suspends matching Startup links by adding `.remote-access-off` and saves Run values with their original types.

Run these previews after installation. They show planned display and service changes. Check startup entries and live input separately.

```powershell
$toggle = Join-Path $env:ProgramFiles 'RemoteAccessToggle\RemoteAccessToggle.ps1'
& $toggle -Mode Enable -WhatIf
& $toggle -Mode Disable -WhatIf
```

If the Enable link is missing, use local administrator PowerShell to run `& "$env:ProgramFiles\RemoteAccessToggle\RemoteAccessToggle.ps1" -Mode Enable` after verifying the protected script. Check the latest result timestamp and Errors, then test reconnection, keyboard and mouse. If the layout is wrong, use Windows Display settings locally to restore the recorded arrangement. Preserve recovery files until startup entries and services are verified.

Requirements for the agent's implementation:

- Use normal Windows administrator approval. Do not save an administrator password, bypass UAC or weaken script/driver/security enforcement. An explicit per-launch PowerShell execution-policy option is not permission to change the machine-wide policy.
- Put scripts/manifests used with elevation in a protected location such as Program Files. Keep recovery state and logs under a protected ProgramData directory, writable only by Administrators/System; permit the owner read access where useful. Do not run privileged code from an ordinary user-writable workspace.
- Record original service states/start modes and the exact startup entries before changing them. Inspect actual registry Run entries and Startup-folder shortcuts; otherwise a tray app may reopen after login despite a stopped service. Do not suspend unrelated applications or updater/security tasks.
- Back up startup values/shortcuts before suspending them, and restore only those suspended by this tool. Repeated Disable must not overwrite the only recovery copy with the already-disabled state. Preserve independent owner updates instead of overwriting them silently. Make partial failures retryable and report them accurately.
- Stop services in a safe order, with Sunshine before the input broker/network. Close only companion executables matched against their discovered, verified paths. Do not kill arbitrary processes using broad name patterns or stop unrelated dependent services.
- Enable must restore service startup and actually start/verify the services; do not merely change startup type. Leave unrelated app settings, pairings, license activation, Tailscale identity, firewall, NIC, driver packages, power policy and games intact. This is a workload toggle, not an uninstall or a game/anti-cheat workaround.
- Disabled startup should persist across a normal Windows reboot; do not guarantee that a later software upgrade cannot alter startup entries. Explain that the owner needs to Enable locally before relying on remote access again.
- Warn that Disable disconnects Moonlight/Tailscale and stops any included PC-side RemoteRelay controls. Wake-on-LAN NIC/BIOS/router settings stay intact; an independent Echo/router wake command may still wake the PC, but waking alone does not re-enable services disabled by this toggle.
- Do not add a background polling loop, permanent monitoring task or unrelated startup helper. The shortcuts should run only when clicked, log the result and exit. Verify final service states and write a concise result log; report partial success instead of a misleading OFF/ON message.
- Validate script syntax, shortcut targets, administrator prompts, allow-listed components and preview/no-change behavior. Confirm creation itself leaves service/startup state unchanged. Do not test either live action during an active remote session without approval and a local recovery path. Label preview-only validation honestly.
- Test real Disable/Enable with the owner's approval if feasible: check services, companion processes, startup entries, reconnectability and optional HID recreation. Reboot persistence is a separate approved test. Do not promise a measured FPS/ping gain or zero overhead without measuring it.

Deliver both working shortcuts, the protected script/state locations and recovery instructions. Before removing this toggle later, Enable or restore the saved original state; deleting shortcut files alone does not restore disabled services. These machine-specific scripts are not the artifacts to copy to a friend's PC: give the friend this guide so their agent generates appropriate local shortcuts.

## Phase 8 - verification and handover

Record actual evidence and label untested features. Automatic startup is not a proven reboot/reconnection test.

- Versions, official URLs, hashes/signatures, exit codes and reboot requirements.
- Sunshine/Tailscale services, startup/recovery and unattended access.
- THIS host's Tailscale IP/DNS, authenticated peer and direct/relay connectivity.
- Effective firewall restrictions, UPnP off, antivirus/firewall enabled, no public forwarding introduced.
- Hardware encoder initialization, live codec/resolution/FPS request and measured limits.
- Actual iPad mouse/keyboard/scroll/audio results, clipboard limits and client-only actions.
- Enable/Disable shortcuts, actual toggle or preview-only results, startup recovery and local re-enable instructions.
- Optional HID license/backend/PnP results without secrets; game-policy uncertainty.
- Document the original layout, approved shortcut display modes and actual results. Remove temporary test tools.
- Power settings, actual wake source, monitor-off and offsite results where tested.
- A PC reboot test requires explicit approval.

Provide actual host address, pairing/local admin steps, recommended Moonlight profiles, completed checklist, evidence/backup/log locations, remaining manual actions and troubleshooting for connectivity, relay, black screen, audio, input and sleep/wake.

## Targeted rollback

Prepare rollback before changes. Target only THIS setup's modifications and never reboot automatically.

- Restore power/NIC/service/startup preferences from original values.
- Remove only new firewall rules; restore changed prior rule states. Do not routinely import an old full policy over unrelated later changes.
- Restore Sunshine selectively from the protected backup, preserving current pairings and unrelated applications where possible.
- Make software/driver removal an explicitly approved option. Identify the exact product/provider/package; never hardcode someone else's product identity or `oem*.inf`.
- For Virtual HID, privately deactivate if desired, uninstall the exact product through its supported uninstaller, verify broker/device removal, restore prior driver selection and obtain any needed Sunshine-restart approval. Preserve Tailscale.
- Uninstallation or machine deactivation does not necessarily cancel a subscription. Billing cancellation is a separate private owner action through the official portal.
- Use System Restore if needed after targeted recovery fails, with approval for its wider impact/restart.
- Preserve logs/backups; remove temporary tests/tasks and report any restart needed to finish removal.

## Official and firsthand references

Recheck release-matching documentation at execution time.

- Tailscale DNS troubleshooting: https://tailscale.com/docs/reference/troubleshooting/resolve-domain-names-failure
- Tailscale client preferences: https://tailscale.com/docs/features/client/manage-preferences
- Direct/DERP/peer relay: https://tailscale.com/docs/reference/connection-types
- Moonlight performance/statistics: https://github.com/moonlight-stream/moonlight-docs/wiki/Frequently-Asked-Questions
- Sunshine: https://docs.lizardbyte.dev/projects/sunshine/latest/
- Tested input troubleshooting: https://docs.lizardbyte.dev/projects/sunshine/v2026.914.233613/md_docs_2troubleshooting.html
- Virtual HID releases: https://github.com/LizardByte/libvirtualhid/releases
- Tested driver/licensing docs: https://docs.lizardbyte.dev/projects/libvirtualhid/v2026.914.1218.10/md_docs_2windows-driver.html
- Store/pricing: https://app.lizardbyte.dev/store/
- Tailscale unattended: https://tailscale.com/docs/how-to/run-unattended
- Moonlight input/setup: https://github.com/moonlight-stream/moonlight-docs/wiki/Setup-Guide
- Apple scroll-speed controls: https://support.apple.com/en-gb/guide/ipad/ipad80138591/26/ipados/26
- Apple mouse/direction controls: https://support.apple.com/en-asia/guide/ipad/ipad9f4bc45e/ipados
- Restore point frequency: https://learn.microsoft.com/en-us/windows/win32/sr/calling-srsetrestorepoint
- SendInput/UIPI: https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendinput
- NC policy: https://www.plaync.com/policy/operation/aion2global/en
- NC support: https://help.plaync.com/
- Camera settings, firsthand player reference (not NC certification): https://solashur.com/aion2-best-settings-guide.html
- RemoteRelay Alexa wake: https://getremoterelay.com/en/alexa/wake-pc/
- Windows wake behavior: https://learn.microsoft.com/en-us/troubleshoot/windows-client/deployment/wake-on-lan-feature

## Completion rule

Execute all safe, authorized, available steps on the recipient PC. Do not substitute generic instructions for execution. Never count missing approvals, private authentication or inaccessible client settings as completed. Give an honest handover with a concrete next action for anything remaining.
