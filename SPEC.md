# Project Specification

## Status

Requirements interview substantially complete. The first JellyTitan-based baseline was replaced by corrected VIA-based LH/RH firmware, and the approved VIA keymap reset has succeeded on both halves. LH and RH b0.5 include the blank-frame startup fix and JellyTitan timed splash/status layout. The user confirmed the LH display/keymap looks correct and that the RH rotation correction is fixed; RH cold-boot splash/startup behavior and the full smoke test remain pending.

## Known Context

- The project is the Sofle Pico split mechanical keyboard, based on an RP2040 Raspberry Pi Pico and QMK.
- The connected physical keyboard is the non-Choc build and is connected over USB.
- The intended OLEDs are the circle variant (initially described as "round hole"). The exact module/footprint remains unconfirmed.
- The user has forked this Sofle Pico repository and has a local clone of the `via-keyboards` repository.
- The user confirmed the circle OLED variant.
- Work in this repository is on branch `sec1`, created from the clean local `main` branch.
- The Sofle Pico repo already contains QMK keyboard metadata, a VIA keymap and definition, and built left/right VIA UF2 files.
- The local VIA clone is on `master`, with an existing `v3/sofle_pico/sofle_pico.json` definition. The clone's origin is `JellyTitan/via-keyboards`.
- The user reports forking `via-keyboards`; the inspected local clone's origin is `JellyTitan/via-keyboards`. Keep it unchanged unless integration requires a change, and confirm the target remote first.
- Existing Sofle Pico keymaps include `default`, `jellytitan`, and `via`. The initial baseline used `jellytitan`; the user's supplied layout PNG matches `via`, now selected for the corrected baseline.
- The QMK fork `https://github.com/JThrom/qmk_firmware` has been created directly from `qmk/qmk_firmware`.
- The local QMK clone is `/home/sawedup/Documents/projects/qmk_firmware`; `origin` is `JThrom/qmk_firmware` and `upstream` is `qmk/qmk_firmware`.
- The QMK `sec1` branch is pushed to `origin/sec1`, tracking that remote branch. It starts at QMK `0.35.2`, commit `8c04f471f6ddb0aefb06230c090d297ef00cfdda`.
- Live USB enumeration reports the Sofle as VID:PID `4A54:5350`, product `Ryan Neff Sofle Pico`, and `bcdDevice 3.54`; this matches the current QMK keyboard metadata version 3.5.4.
- The live runtime descriptor has three HID-class interfaces and no USB serial number. It exposes no mass-storage interface while keyboard firmware is running.
- Relevant other Raspberry Pi USB identities: RP2040 ROM BOOTSEL is `2E8A:0003` (`RPI-RP2`, mass storage); the separate Raspberry Pi Debug Probe is `2E8A:000C`.
- Intended deployment includes a highly controlled Windows work computer where any USB mass-storage connection is forbidden and triggers monitoring; only approved runtime keyboard HID use is intended there.
- User selected a separate approved machine for all firmware updates; the work computer will only be used with normal application HID firmware and never while in BOOTSEL.
- User approved a separate locked work profile with VIA Raw HID/dynamic remapping and software bootloader entry disabled; a separate service/update profile will be used only on the approved update machine.
- GitHub CLI is authenticated as `JThrom`; the QMK `sec1` branch is currently unprotected and has no required checks configured.
- The logo design will be supplied later.
- The reported RP2040 package marking is `RP2-B2`, with other visible markings `22/11` and `PFR348.00`. The board revision is not visible because the MCU module is soldered to the keyboard PCB.
- The agreed threat boundary excludes physical attackers who can access BOOTSEL/USB/SWD/external flash; prioritize source-to-release security and documenting hardware limitations.
- The OLED should show a digest of flash as a diagnostic, in addition to firmware identity. This is not accepted as cryptographic attestation.
- Public firmware releases should include SHA-256 checksums, cryptographic signatures, and build provenance.
- Use JellyTitan's Sofle-compatible QMK branch as a reference/source for Sofle Pico support and the selected keymap; the fork parent is official `qmk/qmk_firmware`.
- Make `jthrom/qmk_firmware` the single source of truth for keyboard firmware, keymaps, OLED code, CI, and firmware releases; use Sofle-Pico for hardware/docs and QMK release references.
- Prefer frequent automated QMK/dependency updates and auto-merge all update classes after the full required CI matrix passes.
- For OLED, show a short prefix of a defined live-flash SHA-256 digest; compare the full digest with a signed release on a trusted host. Treat the OLED value as diagnostic, not attestation.
- Hash executable image bytes only, excluding mutable VIA/keymap storage and unused flash; CI publishes a canonical raw `.bin` and its SHA-256 alongside UF2 and its SHA-256.
- Workstation deployment requires IT approval for the runtime HID device and endpoint policy to deny BOOTSEL mass storage and any unapproved debug probe; do not change IDs to evade controls.
- Provide a locked work firmware profile with VIA Raw HID/dynamic remapping disabled and all software bootloader entry paths disabled; reserve the service/update firmware and physical BOOTSEL for the separate approved machine.
- Work profile must disable `VIA_ENABLE`/Raw HID, `QK_BOOT`, Bootmagic's bootloader-on-startup behavior, and RP2040 double-tap-to-ROM options. Service/update firmware may retain programming features but is only used on the separate approved machine.
- Retain VIA with persistent user keymaps and user-authored macro strings, `EE_HANDS`, and persistent default-layer selection as approved configuration storage; never persist automatically captured key events.
- Keep WPM as an approved volatile RAM-only aggregate for the OLED; do not persist or transmit raw keycodes, key history, or WPM samples.
- Update the VIA keyboards repository only if firmware/definition integration requires it.
- Verify every release on the physical keyboard using a checklist for both halves, USB, keys, split link, encoders, OLEDs/digest, VIA persistence, and bootloader recovery.
- Use GitHub Actions OIDC-backed artifact attestations and online `gh` verification with SHA-256 manifests; offline signature verification is not required.
- Use the existing `sec1` branches in Sofle-Pico and the QMK fork; publish firmware releases only from SemVer tags.
- Replace `Sofle-Pico/qmk/sofle_pico/` with a canonical reference to the QMK fork after migration to avoid maintaining two editable copies.

## Goals

- Redesign the keyboard firmware to be auditable, testable, updatable, and security-focused.
- Fork QMK into the user's GitHub account and maintain it for the same goals.
- Use the Sofle Pico `via` keymap as the baseline matching the user's supplied layout; retain the JellyTitan keymap as a reference/alternate profile.
- Customize the OLED logo with the user's own design.
- Build and test versioned software/firmware using GitHub Actions.
- Produce firmware releases with SHA-256 hashes and provide a firmware identity/hash on the OLED.
- Explore RP2040 security capabilities and clearly document what protections are and are not achievable.
- Ensure the released firmware has no BLE, Wi-Fi, or network capability and contains no keylogger/keystroke recorder or unauthorized data-persistence path.
- Coordinate changes across Sofle-Pico and the QMK fork; modify VIA only if compatibility requires it.
- Success means a tested, versioned firmware release can be flashed to the keyboard and its hash/identity checked using the OLED.

## Requirements

### Functional Requirements

- Build firmware for the non-Choc Sofle Pico using its RP2040 MCU and circle OLED modules.
- Retain the selected existing Sofle Pico QMK keymap behavior unless explicitly changed in later requirements.
- Permit only the explicitly approved wired interfaces: USB HID/VIA configuration and wired split communication; no wireless/network drivers or radio hardware.
- Never connect the keyboard to the work computer in RP2040 BOOTSEL/MSC mode. Workstation use must remain in approved application HID mode.
- Do not retain or persist raw/ordered keycodes, matrix events, or per-event timestamps as history. Transmit only normal USB HID reports and the current matrix state required over the wired split link; no other event/data egress is permitted. The approved WPM aggregate must remain volatile/local.
- Inventory all nonvolatile storage and restrict writes to explicitly approved device/keymap configuration; no typed input or event history may be written.
- Render a custom user-provided logo on the OLED.
- Show version/short commit and a short prefix of SHA-256 computed over executable flash bytes; document it as diagnostic, not attestation.
- Publish versioned raw `.bin` and LH/RH UF2 artifacts with SHA-256 digests for each representation.
- Publish signed GitHub Actions OIDC-backed build attestations and document online verification with `gh`.
- Define a reliable update/flash procedure and verify the resulting keyboard operation.

### Non-Functional Requirements

- Keep the source, build process, tests, releases, and provenance auditable.
- Automate appropriate builds and checks in GitHub Actions.
- Document security limitations and avoid presenting an untrusted on-device message as cryptographic proof.
- Do not provision OTP or make irreversible hardware changes without a reviewed, explicit requirement and recovery analysis.
- Add automated firmware audit checks for wireless features, VIA matrix-state exposure, key-event logging patterns, and nonvolatile writes; pair these with manual source review because static tests cannot prove the absence of all malicious behavior.

### Out of Scope

- Hardware-enforced resistance to physical firmware replacement on the existing RP2040 board.
- Changes to the VIA keyboards repository unless firmware/definition compatibility requires them.

## Technical Decisions

### Confirmed

- Use the existing `sec1` branch in the Sofle Pico repository for the work.
- Use the pushed `sec1` branch in the QMK fork for firmware work; publish firmware releases only from SemVer tags.
- Keep this specification as the project record and update it as requirements and decisions are agreed.
- Treat the non-Choc, USB-connected keyboard as the target hardware unless the user says otherwise.
- Use the circle OLED variant.
- Coordinate work across the Sofle Pico repo and the QMK fork; update VIA only if compatibility requires it.
- Make the QMK fork the canonical firmware/keymap/OLED/CI/release source; keep Sofle-Pico focused on hardware/docs and QMK release references.
- After migration, replace the editable `Sofle-Pico/qmk/sofle_pico/` copy with a canonical link/reference to avoid source drift.
- Gate auto-merges of all QMK/dependency update classes on QMK lint/config validation, relevant unit tests, clean pinned LH/RH builds, and dependency/security checks.
- Hash executable flash bytes only and publish a canonical raw `.bin` plus LH/RH UF2 artifacts and SHA-256 for each. Display a short digest prefix on the OLED; compare the full raw-image digest with a signed/provenanced release on a trusted host.
- Use GitHub Actions OIDC-backed artifact attestations with online `gh` verification; offline signing is not required.
- Require manual physical verification of both halves, USB/key matrix, split link, encoders, OLEDs/digest, VIA persistence, and bootloader recovery for each release.
- Ban BLE/Wi-Fi/network features and key-event logging or persistent key history; permit only reviewed wired USB and wired split transport.
- Maintain an allowlist of nonvolatile write purposes and test that ordinary keypress sequences do not change persistent storage.
- Require `VIA_INSECURE` to remain undefined and test that released VIA firmware cannot read live matrix state.
- Allow persistent VIA keymaps, user-authored VIA macro strings, handedness, and default-layer settings; inventory other QMK configuration fields (such as RGB/layout options) and explicitly allow or disable each. Prohibit automatic key-event history.
- Retain WPM only as an ephemeral RAM aggregate displayed locally; it must not be persisted or transmitted.
- Security research finding: RP2040 does not provide hardware secure boot/signature enforcement or external flash encryption. Its ROM BOOTSEL/UF2 flow allows firmware replacement by someone with physical access. OTP is irreversible storage and does not establish authenticated boot or protect external flash.
- Security research finding: an OLED digest is not independent device attestation. Replaceable firmware can lie about a digest or display a forged success state. A displayed digest can identify a build or serve as a diagnostic, but cannot prove that running code is authentic on RP2040.
- Security research finding: RP2040 SHA-256 must be software-computed; Pico SDK hardware SHA support is RP2350-specific.
- Security review finding: official QMK `0.35.2` contains a VIA matrix-state mitigation. `VIA_INSECURE` bypasses it; with that flag absent and secure unlock not enabled, VIA reports zero matrix state. The inspected Sofle keymap rules enable VIA but do not declare `VIA_INSECURE`.
- Security review finding: the RP2040-based board has no Wi-Fi/BLE radio. Current declared wired paths include USB, UART split transport, and I2C peripherals; verify the exact PCB/Pico module before release.
- Security review finding: no key-history recorder was found in the selected keymap, but `info.json` enables WPM and the JellyTitan OLED displays it. QMK WPM keeps a rolling count/timing aggregate in RAM, not raw keycodes or persistent history.
- Security review finding: VIA enables dynamic keymap storage and raw-HID configuration. QMK defaults `DYNAMIC_KEYMAP_MACRO_COUNT` to 16, so VIA can persist user keymap and macro strings. `EE_HANDS` and persistent default-layer selection also store configuration. These are not automatic key logs; inventory other QMK settings and keep only intentional configuration writes.
- Security review finding: upstream QMK contains keylog-demo code for other keyboard targets. It is not part of the selected Sofle keymap/build; audit the actual compiled source/link map rather than rejecting unrelated files anywhere in the QMK repository.
- Security research sources: [RP2040 datasheet](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf), [RP2040 documentation](https://www.raspberrypi.com/documentation/microcontrollers/microcontroller-chips.html#rp2040), [Pico SDK bootrom docs](https://www.raspberrypi.com/documentation/pico-sdk/runtime.html#group_pico_bootrom), and [Pico SDK hardware API](https://www.raspberrypi.com/documentation/pico-sdk/hardware.html).

### Open

- Exact PCB/hardware revision, RP2040 module/flash variant, and OLED module/footprint.
- Confirm the installed flash module capacity against the current QMK 2 MiB Pico build assumption.
- Compare QMK `0.35.2` with JellyTitan's Sofle-compatible branch; determine and record the import/update delta.
- Exact QMK/toolchain/dependency versions and import procedure.
- Remaining CI coverage for dependency/security audits, work/service profiles, auto-merge, and release builds; the initial Sofle build workflow pins its container image digest and action revisions.
- Extend storage instrumentation from the generic native EEPROM mock to baseline-specific persistence hooks and verify approved configuration writes versus event-history writes. The initial ordinary-keypress test does not load `baseline_via` or exercise RP2040 flash wear-leveling.
- Decide whether service/update firmware may persist QMK Magic `keymap_config` through `CG_TOGG`, VIA layout options, and RGB Matrix settings; otherwise remove/disable these paths. The current firmware map permits them, while the locked work profile remains unbuilt.
- Whether the VIA configurator definition needs adjustment for the migrated keyboard.
- Confirm work/service profile VID:PID values with IT and define the exact build targets/configuration split.
- Custom logo asset, design, orientation, and attribution/license requirements.
- Branch protection and required status checks for `sec1` after CI workflows exist.
- Workstation IT policy for allowing the runtime HID device while denying RP2040 BOOTSEL mass storage and any debug probe.

## Security Assessment and Proposed Baseline

The RP2040 cannot enforce a secure boot chain. Consequently, no firmware-only design on this board can prove to a user that a maliciously replaced image is not running. Physical access to USB/BOOTSEL, SWD, or external flash is outside cryptographic protection provided by this MCU.

Agreed threat boundary and proposed implementation baseline:

- Protect the source/build/release pipeline against accidental changes and make unauthorized release changes more detectable.
- Pin build toolchains and third-party GitHub Actions/dependencies; grant workflows least privilege; require review for release workflow changes.
- Run automated build, static checks, and tests for every change; publish versioned LH/RH UF2 artifacts, source revision, toolchain details, SHA-256 manifest, and GitHub build provenance.
- Publish SHA-256 manifests and signed GitHub build attestations, then document online host-side verification. A checksum without a trusted signature/provenance source does not authenticate who produced it.
- Show version/short commit plus a live-flash digest on the OLED as identification/diagnostic data, not as hardware security attestation. Replaced firmware can forge the digest or success display.
- Define the exact hashed memory region and image representation. A UF2 container hash and a raw flash-image hash are not interchangeable; matching an OLED digest to a release requires an explicit canonicalization/read-back process.
- Do not claim defense against physical firmware replacement on RP2040; this threat is explicitly outside the agreed scope.
- The QMK fork starts from official QMK `0.35.2` (`8c04f471f6ddb0aefb06230c090d297ef00cfdda`); port Sofle Pico support/keymap from JellyTitan's compatible branch as a reviewed patch and test against pinned upstream revisions.
- Automate frequent QMK/dependency updates and auto-merge all update classes only after the complete required CI matrix passes.
- GitHub Actions should use least privilege and pinned build dependencies/actions; release workflows need review and auditable provenance.
- Audit firmware feature/configuration outputs against a denylist of wireless/network features and an allowlist of wired USB/split/peripheral interfaces; verify no radio hardware exists on the target BOM.
- Assert the release compile configuration never defines `VIA_INSECURE`; regression-test VIA's switch-matrix query to ensure it cannot disclose live key state.
- Review custom key-event hooks and all persistent-storage/raw-HID call sites; test representative keypress sequences for zero nonvolatile writes and no event-history output beyond normal USB HID reports.
- Maintain a documented allowlist for persistent configuration and test only those approved write paths. Audit tests reduce risk but cannot prove universal absence of malicious behavior.

## Workstation USB Deployment

- Live enumeration identifies the running Sofle as VID:PID `4A54:5350`, manufacturer `Ryan Neff`, product `Sofle Pico`, and `bcdDevice 3.54`. The live descriptor has three HID-class interfaces, no serial number, and no mass-storage interface. This is consistent with the current QMK `keyboard.json` version `3.5.4`; the older copied `info.json` in Sofle-Pico says `3.5.2`.
- On Windows, the runtime keyboard uses inbox USB HID drivers: the composite parent/HID transport (`usbccgp.sys`, `hidusb.sys`) and HID class (`hidclass.sys`); the keyboard collection is handled by `kbdhid.sys`/`kbdclass.sys`. No vendor driver or USB storage driver is required. VIA Raw HID is another HID-class interface and may be separately restricted by browser or endpoint policy.
- RP2040 ROM BOOTSEL is a distinct device mode, VID:PID `2E8A:0003`, volume label `RPI-RP2`, and presents USB mass storage for UF2 flashing (Windows' USB mass-storage stack, commonly `USBSTOR.sys`). This identity is fixed in ROM; changing the QMK keyboard VID/PID does not change it.
- Chosen update policy: flash UF2s only from a separate approved update machine using BOOTSEL; the work computer is never used for firmware updates and must never be connected while the board is in BOOTSEL.
- The selected JellyTitan keymap exposes `QK_BOOT` on a layer. QMK's RP2040 `bootloader_jump()` calls `reset_usb_boot(..., 0U)`, requesting the default ROM interfaces. The existing Sofle config also enables Bootmagic; holding its designated key at power-up invokes `bootloader_jump()` too. The work profile must remove `QK_BOOT`, disable/override Bootmagic's bootloader reset, and not enable RP2040 double-tap bootloader entry.
- RP2040 has no supported documented application or OTP control to permanently remove physical BOOTSEL-at-power-up. The BOOTSEL button must never be pressed/held while connecting to the work computer; physically guard access during work use and rely on IT device control as defense in depth.
- The Pico BOOTSEL button is a ROM boot-selection control, not a normal application GPIO; the RESET/RUN button resets the MCU and cannot be read by normal QMK code while pressed. Use physical BOOTSEL only on the separate approved update machine; no button-driven programming mode is selected for the work computer.
- PICOBOOT without MSC and a custom HID updater are alternative designs, not the selected update path. Either would still require IT approval and careful endpoint-policy testing.
- Because VIA writes arbitrary keycodes into dynamic keymaps, removing `QK_BOOT` from the default map alone does not prevent it being assigned later. The approved locked work profile disables VIA/Raw HID and dynamic remapping, so those bootloader keycodes cannot be restored through the host.
- The Raspberry Pi Debug Probe is a separate accessory, VID:PID `2E8A:000C`; it is not built into the Sofle and is not present in the observed enumeration. Its CMSIS-DAP interface and CDC UART are distinct from the keyboard HID device.
- For a managed work PC, ask IT to allow the approved runtime HID identity and deny USB mass-storage access or specifically deny `2E8A:0003`; deny `2E8A:000C` if no debug probe is authorized. Device-installation restrictions and endpoint device-control policies are administrator-managed. Blocking driver installation alone may not block an already-installed device from operating.
- VID/PID is not cryptographic identity. The current device has no USB serial descriptor, so a VID/PID rule authorizes any device presenting those descriptors, not one unique physical board; descriptors can be spoofed.
- Do not change IDs or use alternate interfaces to evade corporate controls. Confirm with IT that HID keyboard input, VIA Raw HID, and recovery-mode behavior are permitted before connecting.
- References: [Raspberry Pi USB identifiers](https://www.raspberrypi.com/documentation/microcontrollers/microcontroller-chips.html#usb-identifiers), [Pico software utilities](https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html#software-utilities), [Pico SDK bootrom API](https://www.raspberrypi.com/documentation/pico-sdk/runtime.html#group_pico_bootrom), [Raspberry Pi Debug Probe](https://www.raspberrypi.com/documentation/microcontrollers/debug-probe.html), [Windows HID architecture](https://learn.microsoft.com/en-us/windows-hardware/drivers/hid/hid-architecture), and [Windows device-installation policies](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-deviceinstallation).

## Baseline Build and Flash

- The original entries below describe the first, JellyTitan-based baseline; the corrected VIA-based baseline is recorded afterward.
- Canonical baseline source is [`JellyTitan/Sofle-Pico`](https://github.com/JellyTitan/Sofle-Pico), `main` at `ffdb34f079e1cf8959b8aaeabda9741af713cefa`. The local `JThrom/Sofle-Pico` clone is at the same commit. The selected `qmk/sofle_pico/keymaps/jellytitan` source and its configs/rules were ported into the QMK fork; the build did not use a different JellyTitan keymap.
- Build source: official QMK `0.35.2`, commit `8c04f471f6ddb0aefb06230c090d297ef00cfdda`, on `jthrom/qmk_firmware:sec1` with the selected `jellytitan` keymap.
- The packaged VIA UF2 pair in `Sofle_Pico/Firmware/` was last updated in commit `0b8d869` (2026-03-22); the packaged JellyTitan UF2 pair was last updated in `a079146` (2024-03-24). Neither packaged pair was used for the current baseline flash: the flashed images were freshly built from the JellyTitan keymap on QMK `0.35.2`.
- `Sofle_Pico/Firmware/sofle_pico.json` is the VIA keyboard definition, not firmware. Its rotary encoder mapping fix was added in commit `161ed20` (2024-01-06), marking the encoder positions with `e0` and `e1`; retain this JSON when using the VIA configurator.
- QMK `0.35.2` uses `keyboards/sofle_pico/keyboard.json` rather than the source repo's older `info.json`; the matrix/layout metadata and equivalents for vendor serial, split layer-state synchronization, and RGB sleep are present in that QMK keyboard definition.
- The keymap was copied from the existing Sofle-Pico source. Compatibility updates map legacy RGB/mouse keycode names to equivalent QMK `0.35.2` names without changing their intended actions. The original WPM, encoder-map, dynamic-tapping-term, VIA, and tap-dance features are enabled.
- Board-level settings from the existing Sofle-Pico configuration are carried forward: `EE_HANDS`, split watchdog/USB timeouts, 5 VIA layers, tapping term 210, mouse tuning, and RGB heatmap timing. The selected JellyTitan keymap itself defines three compiled layers (`_QWERTY`, `_LOWER`, `_RAISE`). QMK `keyboard.json` already provides the serial/I2C/OLED settings and RGB sleep behavior; the deprecated `RGB_DISABLE_WHEN_USB_SUSPENDED` macro was omitted.
- The right OLED rotation now follows physical handedness (`is_keyboard_left()`), rather than USB-master role; the right half is rotated 270 degrees and the left 90 degrees.
- Display-only marker: `SEC1-B0.1`; the boot splash also prints `QMK 0.35.2`. The marker appears in the OLED startup screen and persistent master-side status. It is an identification string, not a cryptographic measurement.
- Configuration-parity rebuild left UF2: 150,016 bytes, SHA-256 `f66a387f2b487d327abef5b98c73c452981d1f4a10d0e90df56c3a64b1942c81`.
- Configuration-parity rebuild right UF2: 150,016 bytes, SHA-256 `afc88093ea059c132a86b164d19b3363c36f16fc6b61747cb0a786a598d4ab62`.
- Local artifact copies are saved in `qmk_firmware/.build/baseline-sec1-b0.1/` (ignored build outputs, not committed).
- Both UF2 headers identify the RP2040 family (`0xE48BFF56`) and target address `0x10000000`; marker strings were confirmed embedded in the built firmware.
- `qmk flash` wrote 147,968 bytes to each half for the first baseline, then 150,016-byte configuration-parity UF2s to each half from the separate approved Linux update machine. After each flash, the keyboard returned to normal application HID enumeration (`4A54:5350`).
- The user previously confirmed the marker appeared after the first flash and reported the right OLED upside down and keymaps incorrect on both halves. The corrected physical-side rotation and configuration-parity changes were included in the latest rebuild and flashed; visual confirmation and a fresh key/split/encoder/trackball/VIA smoke test remain pending, so those earlier symptoms are not yet confirmed fixed.
- The user also observed transient garbage on both OLEDs during boot before the splash appears. Record this for follow-up investigation after the keymap and orientation issues are resolved.
- Before the corrected flash, read-only VIA Raw HID inspection showed the persisted map matched the three-layer JellyTitan map. The old map was replaced by the approved VIA reset recorded below.
- The flashed baseline is the service/update firmware and still includes VIA and bootloader-entry paths. Do not connect it to the work computer until the locked HID-only work profile is built and flashed.

### Corrected VIA-Based Baseline

- The supplied `Sofle_Pico/Layout/soflekeyboard.png` matches the repository's `qmk/sofle_pico/keymaps/via/keymap.c`: QWERTY base, editor/navigation Raise, and function/symbol Lower. The VIA map also includes Colemak and Adjust layers not shown in the PNG.
- QMK `sofle/rev1` and `sofle_pico` have identical `LAYOUT` matrix-coordinate sequences, including the encoder push-button positions `[4,5]` and `[9,5]`. Use `sofle/rev1` as a layout reference only: its hardware definition is for a Pro Micro with different pins. Firmware remains targeted at the RP2040 `sofle_pico` keyboard.
- Candidate keymap is copied from the authoritative Sofle-Pico `via` keymap to `qmk_firmware/keyboards/sofle_pico/keymaps/baseline_via/`, with the original VIA/encoder-map/dynamic-tapping-term/WPM features, OLED rotation, and `SEC1-B0.1` marker.
- QMK `0.35.2` left/right split UF2s built successfully at 141,312 bytes each. LH SHA-256: `adade2a1008cd48a0f8b0e9c068f50e69b2a05e2e28e888a82813d644983c636`. RH SHA-256: `25c85c5328c08f32ba01d86feec5d621e6ce97191c767f767a4aed1941e616f1`. Local artifact copies are in `qmk_firmware/.build/baseline-sec1-b0.2/`; both identify RP2040 family `0xE48BFF56`, target `0x10000000`, and contain the marker.
- Both candidate UF2s were flashed from the approved Linux updater, writing 141,312 bytes each; the keyboard returned to runtime HID (`4A54:5350`).
- The LH half was reflashed from the same recorded latest UF2 on 2026-12-18; 141,312 bytes were written and runtime HID (`4A54:5350`) was confirmed again. The RH half was not reflashed in this pass.
- The RH half was reflashed from its recorded latest UF2 on 2026-12-18; 141,312 bytes were written and runtime HID (`4A54:5350`) was confirmed. The user reports the LH layout now looks correct.
- OLED rotation: the user reports both OLED headers sit on the same side of the MCU board. RH was upside down at 270 degrees, so `baseline_via` now returns `OLED_ROTATION_90` for both sides, correcting RH by 180 degrees. The b0.3 RH-only image was flashed but did not resolve the startup junk investigation.
- OLED startup finding: QMK's driver sent `DISPLAY_ON` before clearing and flushing its framebuffer. The OLED's controller RAM can therefore briefly show stale contents before the first user render. `drivers/oled/oled_driver.c` now keeps the display off while it clears and flushes a blank frame, then enables the display. Both sides compile with this change.
- The initial VIA keymap had no timed boot splash. The user requested the JellyTitan screen layout; `baseline_via` now has a 10-second Sofle Pico logo splash with build identity, then JellyTitan-style WPM/Caps/layer status on the master and logo on the other half. The VIA keymap itself is unchanged.
- Startup-clear LH UF2: 141,824 bytes, SHA-256 `3aba337d399e87f80f7790d57e115716b0139219c73ae8c059a00ea2a6b13b71`.
- Startup-clear RH UF2: 141,824 bytes, SHA-256 `e9e6f5ea6c4b1a63a4a10a4f88d3cf85bf3d02b6d3aa8ee672fa917f6b13b839`.
- Startup-clear LH/RH artifacts are saved in `qmk_firmware/.build/baseline-sec1-b0.4/`; both identify RP2040 family `0xE48BFF56`, target `0x10000000`, and contain `SEC1-B0.1`. The LH b0.4 UF2 has been flashed; it wrote 141,824 bytes and returned to runtime HID (`4A54:5350`). RH b0.4 flashing is pending.
- Timed-splash b0.5 LH UF2: 143,872 bytes, SHA-256 `1626ec560115b9239e55afb54036efb740d23334ce65647d648aa4e5ba4380e5`.
- Timed-splash b0.5 RH UF2: 143,872 bytes, SHA-256 `78df8bce6f04019b95b83fda550ddc338fa976505617bf12514bbe92f1c80846`.
- Separate clean LH/RH builds confirm the executable flash range is `[0x10000000, 0x100118f8)` (71,928 bytes) for both halves. The canonical raw `.bin` SHA-256 values are LH `bac0ec159f0da6644fcbf44c04191bb4b9174d072257b8521352aa36a995ddb6` and RH `dfc0069c7feecf4e25c829a4819d7bdaf9da3b03dd5dc88b19c462a3b673bd98`.
- The QMK Pico build defaults to 2 MiB flash, and the RP2040 wear-leveling configuration reserves the final 8,192 bytes for mutable EEPROM, starting at `0x101fe000`. Both linker-bounded images end well before this region. The physical flash module capacity remains unconfirmed, so this boundary is tied to the current build configuration, not yet verified against the installed hardware.
- The manifest helper at `qmk_firmware/util/ci/firmware_image_manifest.py` extracts the exclusive linker bounds, checks the raw `.bin` length, and emits raw `.bin` and UF2 SHA-256 values. Its 8 unit tests pass; manifests from both isolated builds report the bounds and hashes above.
- The `baseline_via` keymap now fails compilation if `VIA_INSECURE` is defined. A focused QMK unit test exercises the same matrix-response helper called by VIA's Raw HID handler and verifies that a held mock key is not encoded in the returned matrix payload; the Sofle CI workflow runs this test and both guarded builds. A physical Raw HID integration check remains part of release verification.
- The native test EEPROM mock now counts write API calls. A `TestFixture` regression test simulates ordinary `KC_A`/`KC_B` taps and confirms zero writes. It uses the generic QMK test keymap, not `baseline_via`, and does not instrument RP2040 flash wear-leveling; baseline-specific persistence coverage remains open.
- Baseline storage inventory: approved paths currently identified are `EE_HANDS`, persistent default-layer selection via `KC_QWERTY`/`KC_COLEMAK`, and VIA dynamic keymaps, encoder mappings, and user-authored macros. The keymap contains no direct EEPROM/NVM write calls; a CI audit guards that fact and the two allowlisted default-layer calls. Dynamic tapping term and WPM are RAM-only. `CG_TOGG` persists the packed QMK `keymap_config`; VIA layout options and RGB Matrix saves are also persistent. Their service-profile policy is pending. Bootmagic can erase/reinitialize configuration at startup and must be disabled in the locked work profile.
- Timed-splash artifacts are saved in `qmk_firmware/.build/baseline-sec1-b0.5/`; both UF2s contain `SEC1-B0.1`. The saved RH UF2 was found to be an accidental LH duplicate and has been replaced with the independently rebuilt RH artifact, which matches the RH hash recorded above. LH and RH b0.5 UF2s were flashed from the approved updater, each writing 143,872 bytes and returning to runtime HID (`4A54:5350`).
- The user approved VIA dynamic-keymap reset command `0x06`. Raw HID confirmed protocol `0x000D`, five layers, and successful reset acknowledgements on both halves. On LH, the top-left key changed from stale `KC_EQL` (`0x002E`) to the expected `KC_GRV` (`0x0035`); QWERTY Escape, Tab, and Backspace, Lower F1, and Raise Insert also read back correctly. VIA keymap storage is local to each half's EEPROM, so both halves needed the reset.
- The reset updates dynamic keycodes and encoder mappings from the compiled VIA map. It does not reset the full EEPROM or touch the VIA macro buffer. No macro strings were reset.
- The user confirmed LH looks correct with the timed splash and previously confirmed the RH rotation correction is fixed. RH b0.5 has now been flashed; physical RH splash/startup-clear, key/layer, encoder, split, marker, and cold-boot checks remain pending.

## Layout Reference

- User-provided `Sofle_Pico/Layout/soflekeyboard.json` is a Keyboard Layout Editor keycap/legend drawing from Josef Adamcik's `SofleKeyboard` gist, not a QMK keymap or VIA definition. The accompanying PNG is the visual reference; the Sofle-Pico `via` keymap supplies the actual keycodes and layer behavior.
- The KLE base legends differ from the first JellyTitan build at the top-left key (`KC_GRV` versus `KC_EQL`), left QWERTY-row outer key (Esc versus Tab), left home-row outer key (Tab versus Delete/layer-tap), and right QWERTY-row outer key (Backspace versus backslash). These positions match the `via` keymap instead.

## Initial Project Review

No directly exploitable vulnerability was identified in the initial review of the selected keymap/configuration. The current baseline has gaps that must be addressed before it can meet the requested assurance goals:

- `.github/workflows/pages.yml` builds the Jekyll documentation only; there is no firmware CI, automated firmware test suite, or firmware release workflow.
- The LH/RH UF2 files in `Sofle_Pico/Firmware/` have no accompanying checksum manifest, signature, build provenance, source revision, or toolchain record.
- `qmk/sofle_pico/` contains the keyboard files but not a pinned QMK core/toolchain revision, limiting reproducibility.
- `qmk/sofle_pico/keymaps/jellytitan/keymap.c` contains stateful encoder/held-modifier behavior but no automated tests for press/release ordering or timeout behavior were found.
- The JellyTitan keymap OLED code has hardcoded version/date strings that disagree with one another and the metadata version in `qmk/sofle_pico/info.json`; they cannot reliably identify a build.
- VIA-enabled firmware permits runtime keymap changes, so the checked-in keymap is not necessarily the current active keymap on the device.
- `.github/workflows/pages.yml` uses action version tags and grants permissions at workflow scope; review its permissions and pinning as part of the repository security work.
- Current QMK `0.35.2` has a security-relevant `VIA_INSECURE` compile flag that must remain undefined; add a build assertion and regression test for matrix-state reporting.
- WPM is enabled by `qmk/sofle_pico/info.json` and rendered in `keymaps/jellytitan/keymap.c`; user approved retaining its RAM-only aggregate, with no persistence or transmission.
- QMK defaults VIA macro storage to 16 user-configurable strings; user approved retaining user-authored macros as configuration, not as captured key history.
- The selected keymap calls `set_single_persistent_default_layer()`, and `config.h` enables `EE_HANDS`; these persist the approved default-layer and handedness configuration.

## Planned Steps

1. Complete; `jthrom/qmk_firmware` is forked from official QMK and its `sec1` branch is pushed. Record and protect this branch once CI checks are configured.
2. Compare pinned QMK `0.35.2` with JellyTitan's Sofle-compatible branch and port the required keyboard definition/keymap behavior.
3. Confirm the PCB/OLED variant and define the executable hash bounds and canonical raw `.bin` comparison procedure. Linker bounds and raw-image manifests are now measured for separate LH/RH builds; installed flash capacity remains open.
4. Make the QMK fork canonical for firmware/keymaps/OLED; replace the editable Sofle-Pico source copy with a canonical reference after migration.
5. Add least-privilege CI for lint/config validation, relevant unit tests, pinned LH/RH builds, dependency/security checks, wireless/keylogger/storage audit tests, locked work and service/update firmware profiles, all-green auto-merge, and SemVer release builds. The initial Sofle-specific workflow now runs manifest, VIA matrix-state, generic ordinary-keypress EEPROM-write, and baseline storage-inventory checks; builds isolated LH/RH artifacts without deploying; generates linker-bounded manifests; and uploads the artifacts.
6. Publish `.bin`/UF2 checksums and OIDC-backed attestations; implement the OLED version/commit and short live-digest prefix; add the custom logo when supplied.
7. Verify attestations/checksums online, flash both halves, complete the physical test checklist, and document recovery steps and RP2040 limitations.

## Interview Notes

### Confirmed Answers

- Main goal: security-focused, auditable, testable, updatable keyboard firmware and QMK fork.
- Repository scope: Sofle-Pico for hardware/docs and the new QMK fork as canonical firmware source; VIA only if compatibility requires it.
- Hardware variant: circle OLED modules; non-Choc build connected over USB.
- Desired release: tested and versioned firmware, flashed to the MCU, with hash/identity visible/checkable via OLED.
- Additional goal: use a custom user logo on the OLED.
- Selected starting keymap: `qmk/sofle_pico/keymaps/jellytitan`.
- QMK fork created at `github.com/JThrom/qmk_firmware`, directly from `qmk/qmk_firmware`.
- QMK `sec1` branch pushed and tracking `origin/sec1`; local clone has official QMK configured as `upstream`.
- QMK starting revision is `0.35.2` at `8c04f471f6ddb0aefb06230c090d297ef00cfdda`.
- MCU package marking reported as `RP2-B2`; board revision cannot currently be read.
- Logo asset/design will be provided later.
- Accepted threat boundary: harden source/build/releases; physical firmware replacement is out of scope on RP2040.
- OLED should show a live-flash digest as a diagnostic, not as proof of firmware authenticity.
- Release direction: SHA-256 checksums plus cryptographic signatures and build provenance.
- QMK source direction: fork official `qmk/qmk_firmware`; import Sofle Pico support from JellyTitan's branch as a patch and verify against upstream.
- OLED digest direction: hash executable image bytes only, excluding mutable VIA/keymap storage and unused flash; display a short prefix and compare the full digest against CI's canonical raw `.bin` on a trusted host.
- Release verification direction: GitHub Actions OIDC-backed artifact attestations and online `gh` verification, with SHA-256 manifests and no offline signing key.
- CI update direction: frequent automated QMK/dependency updates; all update classes may auto-merge only after lint/config checks, relevant unit tests, pinned LH/RH builds, and dependency/security checks pass.
- VIA repo direction: change it only if required for firmware/definition integration.
- Repository ownership: QMK fork is the canonical firmware/CI/release source; Sofle-Pico owns hardware/docs and records QMK release references.
- Hardware release acceptance: manually test both halves, USB, key matrix, split link, encoders, OLED/digest, VIA persistence, and bootloader recovery.
- Workstation policy: user explicitly wants to comply with and exceed corporate controls; any USB MSC connection is forbidden and would trigger monitoring. Use only approved runtime HID on that machine.
- Programming policy: firmware updates happen on a separate approved machine; never enter physical BOOTSEL on the work computer.
- Work firmware profile: user approved disabling VIA Raw HID/dynamic remapping and all software bootloader entry, while retaining normal keyboard HID; use a separate service/update profile on the approved updater machine.
- Connectivity/data policy: no BLE/Wi-Fi/network code; no recorded or persisted key events. VIA keymaps/user-authored macros and device config are approved persistent data; WPM may remain only as a local RAM aggregate.
- User confirmed VIA macros may remain as user-authored persistent configuration and WPM may remain as a volatile local aggregate; neither may be populated with or transmit a history of typed input.
- Branch/release direction: use `sec1` in both repositories and publish firmware releases only from SemVer tags.
- After migration, replace duplicate editable `Sofle-Pico/qmk/sofle_pico/` source with a canonical QMK reference.
- Initial review found no demonstrated exploitable keymap vulnerability, but no firmware CI/tests/release provenance currently exist; OLED build strings are inconsistent.
- QMK `sec1` is not yet protected; configure branch protection after required CI checks exist.
- New user requirement: test that the firmware has no Wi-Fi/BLE/network connectivity and no keylogger/recorder or unauthorized persistent-data path.
- User approved VIA keymaps/macros and WPM's local RAM-only aggregate; a full QMK configuration-storage inventory is still required.

### Follow-Up Questions

- Confirm exact QMK revision/import delta, linker hash bounds, hardware variant, and pinned CI/toolchain versions during implementation.
- Obtain the custom logo asset/design; adjust VIA only if the migrated firmware requires it.
- Inventory all QMK nonvolatile configuration fields and finalize the allowlist.
- Inventory the work-profile build to verify VIA, `QK_BOOT`, Bootmagic bootloader reset, and RP2040 double-tap boot entry are disabled; use the separate service/update profile only on an approved machine.
- Confirm any distinct work-profile VID/PID with IT before assigning it; do not change IDs to avoid device controls.

## Acceptance Criteria

1. `jthrom/qmk_firmware` is forked from official QMK, has a `sec1` work branch, includes the selected JellyTitan keymap and compatible Sofle Pico support, and records its exact upstream base.
2. CI validates metadata/configuration, runs relevant unit tests, builds LH/RH UF2 and canonical raw `.bin` artifacts in a pinned environment, and runs dependency/security checks. Update auto-merge is blocked unless all gates pass.
3. SemVer releases publish `.bin` and LH/RH UF2 artifacts, SHA-256 manifests, and verifiable OIDC-backed build attestations; documented online verification succeeds.
4. The OLED displays version/commit identity and a short SHA-256 prefix over the defined executable flash range; the full digest matches the canonical release `.bin` using the documented mapping. The display is not represented as secure attestation.
5. The user-provided logo is rendered on the OLED when supplied.
6. Each release passes the physical checklist for both halves, USB, key matrix, split communication, encoders, OLED/digest, VIA persistence, and bootloader recovery.
7. Sofle-Pico no longer contains an independently editable firmware copy after migration and links to the canonical QMK source/releases.
8. Security documentation states physical firmware replacement is out of scope because RP2040 cannot enforce authenticated boot.
9. The hardware and final build contain no Wi-Fi/BLE radio or wireless/network firmware; automated configuration checks reject wireless/network features, and only the reviewed wired interface allowlist remains.
10. The build never defines `VIA_INSECURE`; `baseline_via` has a compile-time guard and its CI regression test verifies the production matrix-response helper does not encode a held key. Run a physical Raw HID integration check before release.
11. No code stores an ordered history of keycodes, matrix events, or individual event timestamps. Tests exercise key sequences and verify no event-history writes or outputs occur beyond normal USB HID reports and required wired split-matrix transport; the approved WPM aggregate remains volatile/local only.
12. All nonvolatile writes are inventoried and limited to explicitly approved configuration, including VIA keymaps/user-authored macros, handedness, default layer, and only reviewed RGB/layout settings. Tests verify ordinary typing does not change persistent storage; WPM remains RAM-only and is not transmitted.
13. The work computer only sees the approved application HID profile and is never connected while the board is in RP2040 BOOTSEL mass-storage mode. All firmware updates/UF2 flashing use a separate approved machine.
14. The locked work build disables VIA/Raw HID, dynamic remapping, `QK_BOOT`, Bootmagic's bootloader reset, and RP2040 double-tap boot entry. Its descriptor remains an approved HID-only profile; service/update firmware and physical BOOTSEL are used only on a separate approved machine.
