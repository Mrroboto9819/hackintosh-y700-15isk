# macOS Sequoia on a Lenovo IdeaPad Y700-15ISK

This is the complete, honest write-up of how I got macOS Sequoia 15.7.7 running on a
2016 Lenovo IdeaPad Y700 Touch-15ISK with full graphics acceleration, WiFi, audio,
camera and working iOS development tools. It took several sessions, a few dead ends,
and one genuinely obscure kernel bug hunt. Everything below was actually done and
verified on the machine; where something failed or is impossible, I say so plainly.

Written July 2026. The `EFI/` folder in this repository is the complete, working
OpenCore EFI from the machine, with one deliberate change: the SMBIOS identifiers
(SystemSerialNumber, MLB, SystemUUID, ROM) are placeholders. Before booting with it,
generate your own with GenSMBIOS or OCAT for model MacBookPro15,2 and fill them in.
Never reuse serials you found on the internet.

---

## 1. The machine and what you can expect

| Component | Detail | Status on macOS |
|---|---|---|
| CPU | Intel Core i7-6700HQ (Skylake, 4c/8t) | Works, native power management |
| iGPU | Intel HD Graphics 530 (device 0x191B) | Full Metal 2 acceleration via OCLP root patches plus one critical boot-arg (section 6) |
| dGPU | NVIDIA GTX 960M (Maxwell) | Dead forever. No macOS driver exists past High Sierra. Disabled with `-wegnoegpu` |
| Display | 15.6" 1920x1080 touch panel | Works, including touch (USB Atmel maXTouch) |
| HDMI out | Wired to the 960M on my unit | Impossible on macOS. Works in Windows/Linux. Workaround: DisplayLink USB adapter |
| WiFi | Intel Wireless-AC 3165 | Works via itlwm kext plus HeliPort app |
| Bluetooth | Same Intel 3165 module | Broken on Sequoia, upstream driver issue, no fix as of mid-2026. Real fix: swap card for a Broadcom BCM94360NG |
| Audio | Realtek ALC235 | Works with AppleALC, layout-id 11 (speakers, mic, jack) |
| Camera | Lenovo EasyCamera (USB) | Works once its USB port is mapped (section 8) |
| Internal NVMe | SK hynix BC501 (DRAM-less) | Risky with macOS. See section 9 before trusting it |
| SATA 2.5" bay | Standard AHCI | Natively supported if the bay cable is present |
| Keyboard/trackpad | PS/2 | Works with VoodooPS2Controller |

macOS version: Sequoia 15.7.7. SMBIOS: MacBookPro15,2. OpenCore: 1.0.7.

The end result is a genuinely usable development machine: Xcode, the iOS Simulator
and Flutter all work, video calls work (camera plus mic plus speakers), and the UI is
fully accelerated.

## 2. What you need

- OpenCore 1.0.7 (or current; match ocvalidate to the exact version)
- Kexts: Lilu, VirtualSMC (plus SMCBatteryManager, SMCProcessor), WhateverGreen,
  AppleALC, VoodooPS2Controller, USBToolBox plus UTBMap (custom port map), itlwm,
  BrightnessKeys, ECEnabler, RealtekRTL8111 (ethernet), NVMeFix (if using the
  internal drive route), BlueToolFixup, IntelBluetoothFirmware, IntelBTPatcher
  (Bluetooth kexts are staged but currently useless on Sequoia; see section 8)
- OpenCore Legacy Patcher 2.4.1 (the app, for post-install root patches)
- HeliPort app (WiFi UI for itlwm)
- A USB stick for the EFI and installer, and somewhere to install macOS
- The Dortania OpenCore guide for Skylake laptops as the base recipe

## 3. The config essentials that make this laptop boot

These are the decisions in `config.plist` that matter. The full file is at
`EFI/OC/config.plist` in this repository (serials are placeholders, see above).

Graphics (DeviceProperties for `PciRoot(0x0)/Pci(0x2,0x0)`):

- `AAPL,ig-platform-id` = `00001B19` (0x191B0000, the standard Skylake laptop frame
  buffer)
- `framebuffer-patch-enable` = 1
- `framebuffer-stolenmem` = `00003001` (19 MB) and `framebuffer-fbmem` = `00009000`
  (9 MB), because the BIOS locks DVMT at 32 MB and there is no way to raise it
- The BIOS has no DVMT setting at all; without the stolenmem patch the framebuffer
  can panic

Audio: `layout-id` = 11 on `PciRoot(0x0)/Pci(0x1F,0x3)`.

boot-args, each with its reason:

```
-v keepsyms=1 debug=0x100   verbose plus panic symbols while the machine is in flux
-wegnoegpu                  disables the GTX 960M completely
amfi=0x80                   disables AMFI; required by OCLP root patches (section 5)
-disablegfxfirmware         THE graphics fix for this machine (section 6)
-btlfxallowanyaddr          Bluetooth attempt, harmless to keep (section 8)
```

NVRAM: put `boot-args` and `csr-active-config` in the Delete list as well as Add,
so stale NVRAM never overrides the config.

Security settings that are mandatory once you root-patch: SIP `03080000` (0x803),
`SecureBootModel` = Disabled, and `amfi=0x80` stays forever.

SMBIOS: MacBookPro15,2 worked fine for me, including with OCLP, despite guides
recommending MacBookPro13,x for Skylake. If I were starting again I would still
pick 15,2 for Sequoia support.

One more thing you will see in my config: the internal Hynix BC501 NVMe is hidden
from macOS with a `class-code = FFFFFFFF` device property on
`PciRoot(0x0)/Pci(0x1D,0x0)/Pci(0x0,0x0)`. Read section 9 before removing it.

## 4. Install

Nothing exotic: build the EFI on a FAT32 USB stick, create the Sequoia installer,
install to your target disk. I installed to an external 1 TB NVMe in a USB enclosure
first, which was a good call: you can experiment freely and the internal drives stay
untouched. Expect the first boots to be slow and the UI to be laggy; that is normal,
because at this point there is no graphics acceleration (About This Mac will show
7 MB VRAM). Acceleration comes from OCLP root patches, next section.

Golden rules that saved me repeatedly: change one thing per boot, run ocvalidate
after every single config edit, keep a dated backup of every known-good EFI, and
photograph the last verbose lines whenever a boot hangs.

## 5. OCLP root patches (and the AMFI wall)

Skylake graphics drivers were removed from macOS long ago; OpenCore Legacy Patcher
puts them back. On this hackintosh:

1. Set SIP to 0x803 and SecureBootModel to Disabled in the config.
2. OCLP will refuse to patch with "AMFI is enabled". Add `amfi=0x80` to boot-args
   and reboot. (OCLP's own alternative is AMFIPass.kext; the boot-arg is simpler.)
3. Run OpenCore Legacy Patcher 2.4.1, Post-Install Root Patch only. Never use its
   "Build and Install OpenCore" on a hackintosh; it would destroy your custom EFI.
4. Reboot.

After every macOS update the patches must be re-applied. OCLP usually prompts.

Important: after patching, About This Mac showed 1536 MB VRAM and I declared victory.
That was wrong. Read the next section, because on this machine the patches alone are
not enough, and the failure is silent.

## 6. The graphics fix nobody documents: the GuC firmware loop

This was the hard one, and if you take a single thing from this guide, take this.

Symptoms after root patching: 1536 MB VRAM shown, desktop renders, but everything is
subtly wrong. The iOS Simulator renders pure black. Load average climbs into the
hundreds. `system_profiler SPDisplaysDataType` has no "Metal Support" line, and
`MTLCreateSystemDefaultDevice()` returns nil. The framebuffer driver is working but
the accelerator (IntelAccelerator) never attaches, with no visible error anywhere.

Debugging this on Sequoia is miserable: the unified log carries no kernel messages
on this machine and the dmesg ring buffer is 128 KB, which network chatter fills
within minutes of booting (the `msgbuf=` boot-arg is ignored on Sequoia, do not
bother). The trick that finally worked was a one-shot LaunchDaemon that dumps
`dmesg` five seconds after boot, before the buffer wraps. Template in the reference
notes.

What the capture showed, on repeat forever:

```
[IGPU] Selected Apple Firmware Scheduler
[IGPU] Begin Gfx firmware load process
[IGPU] Hash data from ME never returned, status = 1, doing retry #23
[IGPU] Will NOT fallback to host-side scheduling if graphics firmware fails to load
```

Translation: the driver chose the GuC firmware scheduler, which loads GPU firmware
through the Intel Management Engine. A real Mac's ME answers Apple's hash handshake;
a PC's ME never does. The driver retries forever and the accelerator never starts.

The fix is one boot-arg: `-disablegfxfirmware`. It is a WhateverGreen option meaning
"use host scheduler without GuC". One reboot later the accelerator attached, Metal 2
appeared, the Simulator rendered, and load average dropped from 200 to 4.

## 7. WiFi

The Intel 3165 works with itlwm 2.3.0 plus the HeliPort menu bar app. Two things
nobody tells you: the WiFi interface appears as "Ethernet" in System Settings and
never in the native WiFi menu (that is by design, not a failure), and without
HeliPort installed the whole thing looks broken because there is no UI to pick a
network. Enable the kext, reboot, install HeliPort, connect, add HeliPort to Login
Items. AirportItlwm (the variant with native WiFi UI) has no Sequoia build.

## 8. USB mapping, the camera, and the Bluetooth verdict

My USB port map was originally built with USBToolBox on Windows and it silently
missed two internal ports. The result: no camera anywhere in the system and a
Bluetooth controller that did not exist. If a built-in USB device is missing,
suspect the map before anything else.

The discovery method: temporarily add every high-speed port number to UTBMap's
Info.plist (up to the macOS limit of 15 ports per controller) as internal
(UsbConnector 255), reboot, list what appeared with `ioreg -p IOUSB -l`, then prune
the map back to the real ports. On this machine the final map is ports 1, 2, 3
(external USB), 5 (touchscreen), 6 (camera), 7 (spare internal), 11 (Bluetooth),
17 and 18 (the USB 3 pair). The camera worked the moment its port existed; it is a
standard UVC device needing no driver.

Bluetooth is the one honest defeat. The Intel 3165's Bluetooth half enumerates fine
once mapped, all three kexts load in the right order (IntelBluetoothFirmware,
IntelBTPatcher after Lilu, BlueToolFixup, plus the `-btlfxallowanyaddr` boot-arg),
and the controller still never initializes: firmware stays at v0 c0, address NULL,
bluetoothd fault-loops, the toggle turns on and dies. This is a known, unresolved
upstream problem with first-generation Intel cards (3165/7265/8265) on Sequoia, and
the driver project has not shipped a release since early 2024. Stop fighting it.
The real fix is hardware: a Broadcom BCM94360NG in the M.2 slot (~$25) gives native
WiFi with the real WiFi menu, native Bluetooth, AirDrop and Handoff, and lets you
delete four kexts. A BCM20702-based USB dongle is the cheap alternative.

## 9. Storage: the BC501 problem and the migration path

The laptop shipped with an SK hynix BC501, a DRAM-less NVMe that macOS's driver is
notorious for panicking on. My EFI originally hid it from macOS entirely with a
`class-code = FFFFFFFF` device property, which is the standard trick and the reason
"the internal disk does not work" (it was never broken, just masked).

What I actually did, in stages: ran macOS from an external NVMe in a USB enclosure
until everything else was solved, then removed the hide property, added NVMeFix.kext,
and let macOS see the BC501. It enumerated cleanly, SMART verified, at Gen3 x2. Two
cautions from that experiment. First, the BC501's reputation is instability over
days, not at boot, so soak-test before trusting it. Second, check what is on the
drive before touching it; mine still held a Linux install I wanted to keep.

The endgame is to move the known-good 1 TB NVMe out of the USB enclosure and into
the internal M.2 slot. If you do that, remove the class-code hide from the config
first: that property hides whatever occupies the slot, including your new boot
drive, and the machine will not find macOS with it still in place. Keep NVMeFix
enabled; a drive that behaved over USB is talking to Apple's native NVMe driver for
the first time once it goes internal.

The 2.5" SATA bay is the boring, fully supported option if you have the caddy and
cable for it; many Y700s shipped without them.

## 10. What is deliberately impossible, so you do not waste evenings

HDMI out: on my unit the port is wired to the GTX 960M. The external monitor shows
nothing even at BIOS stage, and the Intel GPU's connectors never see a link no
matter what WhateverGreen is told (connector-type overrides are silently ignored on
OCLP-patched Sequoia anyway; only WhateverGreen's function hooks work there, not its
table rewrites). macOS has no Maxwell driver and no Optimus-style output routing, so
the Linux reverse-PRIME trick has no equivalent. Accept it: DisplayLink USB adapter
for macOS, native HDMI when booting Windows or Linux. Note that some Y700 units
apparently wire HDMI to the Intel GPU; test yours by checking whether the BIOS
screen appears on the external monitor.

The GTX 960M in general: it can only ever be a power drain here. `-wegnoegpu` off.

## 11. Keeping it alive

- After every macOS update: re-run OCLP root patches, then verify with
  `system_profiler SPDisplaysDataType | grep Metal` and a Metal probe.
- After every config edit: `plutil -lint`, then the matching ocvalidate build, then
  update your backup and its hash list.
- Keep two EFIs in sync (mine live on the boot drive's EFI partition and on a USB
  stick that doubles as the rescue boot) and never experiment on both at once.
- macOS Tahoe (26): as of July 2026 official OCLP does not support it, only
  experimental forks patch Skylake graphics there, and Tahoe is the final Intel
  macOS. Stay on Sequoia until OCLP 3.0 ships, then attempt Tahoe on a spare disk.

## 12. Credits and tools

Acidanthera (OpenCore, Lilu, WhateverGreen, NVMeFix, AppleALC and ocvalidate),
Dortania (guides and OpenCore Legacy Patcher), OpenIntelWireless (itlwm, HeliPort,
IntelBluetoothFirmware), USBToolBox, and the 5T33Z0 OCLP-for-hackintosh notes.
# hackintosh-y700-15isk
