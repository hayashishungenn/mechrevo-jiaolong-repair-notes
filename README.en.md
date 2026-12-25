# MECHREVO JIAOLONG 9955HX Bluetooth Loss and Audio Crackling Repair Log

English | [简体中文](README.md)

**Recorded** November 23, 2026 · **OS** Windows 11 24H2/25H2 · **Repair status** Fixed

The built-in speakers on this laptop began to crackle, sometimes followed by the disappearance of all audio output devices. Later, the Bluetooth toggle vanished while Wi-Fi continued to work.

The investigation found that the MediaTek MT7922 Bluetooth controller had dropped off the USB bus. The PCIe link serving the Realtek RTL8125 Ethernet adapter was also reporting a large volume of corrected hardware errors.

**A full power drain restored Bluetooth. After the Ethernet adapter was disabled, no new WHEA Event 17 entries were observed.** This log preserves the diagnostic evidence, repair sequence, driver versions and checks for recurrence.

## Quick Bluetooth recovery

If both the Bluetooth icon and the Settings toggle disappear and a normal restart fails, the following procedure worked on this laptop.

1. Shut down the laptop and unplug the AC adapter.
2. Hold the power button for **30 seconds**.
3. Wait **1–2 minutes**.
4. Reconnect the AC adapter, power on and check Bluetooth.

A normal restart failed to restore Bluetooth on this machine. With Windows Fast Startup enabled, a regular shutdown followed by power-on can restore the kernel from a hibernation image and carry over an abnormal device state. A cold boot after a full power drain cleared the problem in this case.

## Hardware

| Component | Configuration |
|---|---|
| Laptop | MECHREVO JIAOLONG series |
| CPU | AMD Ryzen 9 9955HX (Fire Range, 16 cores) |
| GPU | NVIDIA GeForce RTX 5070 Ti Laptop |
| Wireless adapter | MediaTek MT7922, Wi-Fi 6E, AzureWave module, `SUBSYS_59111A3B` |
| Wireless interfaces | Wi-Fi over PCIe, Bluetooth over USB |
| Ethernet | Realtek RTL8125 2.5GbE, connected to AMD GPP PCIe root port `0:1:6` |

## Symptoms

| Symptom | Observed behavior |
|---|---|
| Audio crackling | The earliest symptom. The built-in speakers suddenly produced pops or crackling sounds. |
| Audio output disappears | After repeated crackling episodes, all audio output devices vanished and the taskbar speaker icon showed a red X. |
| Bluetooth disappears | Both the taskbar icon and the Bluetooth toggle in Settings vanished. Device Manager listed `MediaTek Bluetooth Adapter` as a phantom device. Wi-Fi continued to work. |

## Diagnostic evidence

### PCIe errors concentrated on the Ethernet root port

The Windows System log contained a large number of WHEA-Logger Event 17 entries reporting corrected hardware errors.

| Measurement | Result |
|---|---:|
| Event 17 entries over 30 days | 11,133 |
| Entries from root port `0:1:6` | 11,116 |
| Share attributed to that port | 99.8% |
| Single-day peak on November 20 | 10,008 |
| New entries within 30 minutes during a burst | 1,000+ |

The Realtek RTL8125 Ethernet adapter sits behind root port `0:1:6`. The concentration of errors on this PCIe link and the absence of new entries after disabling the adapter point to the link as the main source of the error storm.

### MT7922 Bluetooth controller offline

| Check | Observation |
|---|---|
| Bluetooth adapter | `MediaTek Bluetooth Adapter`, `CM_PROB_PHANTOM`, `Present=False` |
| Bluetooth services | `bthserv` and other Bluetooth support services were running normally |
| BTHUSB Event 18 | Approximately every five minutes for several hours before the dropout, reporting a failure to store link keys |
| Normal restart | Bluetooth remained offline |
| Cold boot after a full power drain | Bluetooth came back online |

The MT7922 uses separate interfaces for Wi-Fi and Bluetooth. Wi-Fi can therefore continue working over PCIe when the Bluetooth controller disappears from USB. The behavior observed here is consistent with a Bluetooth controller firmware hang.

### Relationship between audio failures and the error storm

The earlier audio symptoms coincided with the November 20 error peak. Bluetooth also disappeared during a period of frequent PCIe errors.

The working hypothesis was that the link instability reflected in the PCIe Advanced Error Reporting (AER) events disrupted audio data delivery, causing crackling and potentially the loss of audio output devices during severe bursts. The installed audio, wireless and chipset drivers were also outdated.

The logs establish a timing correlation. The repair did not include controlled isolation tests to determine whether the PCIe errors directly caused the Bluetooth or audio controller failures.

## Repair procedure

The following steps are listed in the order performed on this machine.

### 1. Restore Bluetooth with a full power drain

Follow the [quick Bluetooth recovery](#quick-bluetooth-recovery) procedure above and confirm that the Bluetooth adapter is back online.

### 2. Disable PCIe Link State Power Management

Open the advanced settings for the active Windows power plan. Under **PCI Express → Link State Power Management**, set both options to **Off**.

- On battery
- Plugged in

This adjustment targets PCIe Active State Power Management (ASPM).

### 3. Disable the Realtek RTL8125 Ethernet adapter

This laptop normally uses Wi-Fi and does not require a wired connection, so the RTL8125 was disabled in Device Manager.

**Device Manager → Network adapters → Realtek Gaming 2.5GbE → Disable device**

Disabling the adapter removes wired connectivity. Arrange an alternative connection before taking this step on a machine that relies on Ethernet.

### 4. Update drivers

| Component | Previous version | Installed version | Source |
|---|---|---|---|
| MT7922 WLAN | `3.4.0.1115` (October 2024) | `3.6.0.1434` | Microsoft Update Catalog |
| AMD chipset | Older version, exact number unrecorded | `8.09.28.1124` | AMD official distribution |
| Audio APO | Unrecorded | `1.0.4.55794` | Windows Update |

The audio APO was updated. The main AMD HD Audio driver remained at its original version, and the BIOS was left unchanged.

## Post-repair verification

| Check | Result |
|---|---|
| WHEA-Logger Event 17 | **0 new entries** during observation after disabling Ethernet, compared with more than 1,000 in half an hour previously |
| MT7922 WLAN driver | `3.6.0.1434` active |
| Wi-Fi | Connected normally at a reported link speed of 2.4 Gbps |
| Bluetooth adapter | Back online with status `OK` |
| Bluetooth peripherals | All paired successfully |

The original record does not specify the duration of post-repair monitoring or document a separate audio stress test. These results describe the checks performed at the time of repair.

## Checking for recurrence and restoring Ethernet

### Check for another PCIe error storm

Open **Event Viewer → Windows Logs → System** and filter the current log using the following values.

| Filter | Value |
|---|---|
| Event source | `Microsoft-Windows-WHEA-Logger` |
| Event ID | `17` |

If the count rises rapidly, check whether the new entries still identify root port `0:1:6`. Verify that Link State Power Management has not been reset in the active power plan and that the RTL8125 has not been re-enabled.

If Bluetooth disappears again, repeat the full power-drain procedure. Continue monitoring for recurrence after updating the driver.

### Temporarily restore Ethernet

In **Device Manager → Network adapters**, right-click **Realtek Gaming 2.5GbE** and select **Enable device**.

The approach used on this machine was to disable the adapter again after use and check whether the WHEA event count stabilized.

## Outstanding items

- **AMD HD Audio driver** remains at `10.0.1.38` (April 2024). The update channel identified at the time required the full AMD Adrenalin installation package, including GPU software, so the update was deferred.
- **BIOS** remains at the factory version `N.1.12MRO13` (April 2025). A newer MECHREVO release has yet to be confirmed. Given the risks of flashing firmware, the original plan was to consider an update only if the preceding measures proved insufficient.
- **Hardware replacement** remains a longer-term option. Recurrent Bluetooth failures could warrant evaluating a replacement M.2 wireless card such as the Intel AX210. If the PCIe error storm returns and wired networking is essential, possible options include a separate PCIe Ethernet adapter or motherboard-level repair. These alternatives have not been implemented on this laptop, and compatibility remains unverified.

## Related reports

The original repair log collected the following Linux community and GitHub reports for comparison of symptoms, diagnostic messages and recovery methods.

### MediaTek Bluetooth devices disappearing

Reports involving the MT7922, MT7921 and MT7925 family.

- [omarchy-pkgs #2152 — MT7922 Bluetooth USB device disappears](https://github.com/omacom/omarchy-pkgs/issues/2152)
- [Arch Linux BBS #308169 — No Bluetooth adapters found, resolved by a full power drain](https://bbs.archlinux.org/viewtopic.php?id=308169)

### Realtek Ethernet adapters and PCIe error storms

Reports involving the RTL8125, the r8169 driver and related Realtek adapters.

- [Linux Kernel Bugzilla #215027 — Flood of corrected physical-layer errors, mitigated by disabling ASPM](https://bugzilla.kernel.org/show_bug.cgi?id=215027)
- [Linux Kernel Bugzilla #215644 — Corrected data-link-layer error storm](https://bugzilla.kernel.org/show_bug.cgi?id=215644)
- [Linux Kernel Bugzilla #221606 — r8169 AER errors and resume failure](https://bugzilla.kernel.org/show_bug.cgi?id=221606)
- [Launchpad #2015670 — RTL810xE PCIe Bus Error loop](https://bugs.launchpad.net/ubuntu/+source/linux/+bug/2015670)

Related discussions also mention disabling AER reporting and replacing the network adapter. Hardware error reporting remained enabled on this laptop so that event counts could be monitored. Suppressing reports makes troubleshooting harder, and an empty log alone does not establish that the underlying link has recovered.
