# Moes ZHT-S03 Thermostat Driver & Communication Investigation Summary

**Date:** December 30, 2026  
**Device:** Fireplace Thermostat  
**Model:** Moes ZHT-S03 Zigbee Wall Thermostat  
**Fingerprint:** `TS0601 _TZE204_zxkwaztm`  
**Hub Platform:** Hubitat Elevation (C-7 2.5.3.161)  
**Driver:** `Tuya Zigbee Thermostat.groovy` / `Tuya_Zigbee_Thermostat_lib_included.groovy` (Version 3.7.0 `2026/12/21 8:07 AM`)  
**Final Status:** **RESOLVED** — Full live communication, temperature reporting, and setpoint control restored.

---

## 1. Context & Driver Lineage

* **Initial State:** Driver code `Tuya_from_CDC.groovy` was retrieved from the Hubitat Elevation Code Development Console (CDC).
* **Lineage:** `Tuya_from_CDC.groovy` was line-for-line identical to repository commit `085ea073` (Version 3.6.1, Feb 4, 2026), with exactly one custom debug statement added manually (`log.warn "INBOUND Tuya CLUSTER: $descMap"` inside `standardParseTuyaCluster`).
* **Repository Version:** The repository was updated to **Version 3.7.0** (Dec 21, 2026, commit `33f328e8`), which refactored device profiles (`deviceProfilesV3`) to fix Groovy bytecode initializer limits and added updated Tuya device profiles.

---

## 2. Reported Symptoms

1. **Physical Device State vs Hubitat UI Mismatch:**
   * Changing setpoints from Hubitat (e.g., `setHeatingSetpoint(18.5)`) **physically changed the wall unit display to 18.5 °C immediately**.
   * Turning the device ON or `setThermostatMode('heat')` from Hubitat **physically turned the wall unit ON**.
   * However, Hubitat's internal attributes did **not** update:
     * `heatingSetpoint` remained stuck at the previous value on Hubitat (`19.5 °C` or `21.0 °C`).
     * `temperature` remained stuck at `13.3 °C` (while room temperature measured on the wall was `19.7 °C` / `20.1 °C`).
     * `systemMode` remained stuck at `off` on Hubitat.
2. **Hubitat Error Logs:**
   * `warn Fireplace Thermostat command "setHeatingSetpoint(18.5)" failed after 5 retries.`
   * `warn Fireplace Thermostat command "on()" failed after 5 retries.`

---

## 3. Empirical Diagnostic Findings

### A. Repeating 2.2-Second Packet Inbound Stream
Hubitat was receiving a raw Tuya packet on cluster `0xEF00` every 2.18–2.20 seconds continuously:

```text
dev:212 2026-12-30 6:44:07.502 pm debug Fireplace Thermostat parse: descMap = [raw:catchall: 0104 EF00 01 01 0040 00 9047 01 00 0000 02 01 F18D01010001006C02000400000001690300055638425A006F030006312E322E3200 ... data:[F1, 8D, 01, 01, 00, 01, 00, 6C, 02, 00, 04, 00, 00, 00, 01, 69, 03, 00, 05, 56, 38, 42, 5A, 00, 6F, 03, 00, 06, 31, 2E, 32, 2E, 32, 00]]
```

### B. Payload Decoding (`data:[F1, 8D, ...]`)
* **TransID / Sequence Number:** `F1 8D` (Identical in every repeating packet).
* **DP 1 (`0x01`):** `01 01 00 01 00` -> `systemMode is off (raw:0)`.
* **DP 108 (`0x6C`):** `6C 02 00 04 00 00 00 01` -> Level/value = 1.
* **DP 105 (`0x69`):** `69 03 00 05 56 38 42 5A 00` -> ASCII `"V8BZ\0"` (MCU Hardware ID string).
* **DP 111 (`0x6F`):** `6F 03 00 06 31 2E 32 2E 32 00` -> ASCII `"1.2.2\0"` (MCU Firmware version `"1.2.2"`).

### C. Driver Guard Condition Impact
In `deviceProfileLib` / `customProcessDeviceProfileEvent` (Line 1043 of driver):
```groovy
if (device.currentValue('systemMode') == 'off') {
    logWarn "customProcessDeviceProfileEvent: ignoring the thermostatMode event, because the systemMode is off"
}
```
Because packet `F1 8D` repeatedly reported `DP 1 = 0` (`systemMode: off`) every 2 seconds:
1. Hubitat's internal attribute for `systemMode` was forced to `off`.
2. When a command like `setHeatingSetpoint(18.5)` or `setThermostatMode('heat')` was sent, Hubitat transmitted the outbound Zigbee frame to the device.
3. When any inbound response packet arrived, line 1043 dropped/ignored the incoming event because `systemMode` was `off`.
4. The driver's retry timer (`setpointReceiveCheck` / `modeReceiveCheck`) timed out after 5 attempts and logged `command failed after 5 retries`.

---

## 4. Root Cause & Resolution

### Root Cause
The internal microcontroller (MCU) of the **physical wall thermostat** had frozen in a hardware transmission loop, repeatedly broadcasting `F1 8D` (`systemMode: off`) every 2.18 seconds.

### Decisive Test & Isolation
* Removing the batteries from the fireplace thermostat caused the `F1 8D` log stream to **stop immediately**. This proved conclusively that the hardware MCU of the thermostat was the source of the loop (rather than a Zigbee mesh repeater).

### Resolution
* **Power-Cycling the Thermostat:** Re-inserting the batteries performed a hard power-on reset of the thermostat's internal MCU, clearing the corrupted hardware state loop.

---

## 5. Verified Post-Resolution Behavior

1. **Clean Packet Sequence:**
   The fixed transaction ID `F1 8D` is gone; Zigbee frame sequence numbers are incrementing normally (`001A` -> `001B` -> `001C` -> `001D` -> `001E` -> `001F` -> `0020` -> `0021`).
2. **Attributes Aligned:**
   * **`systemMode`:** `on (raw:1)`
   * **`thermostatMode`:** `heat (raw:1)`
   * **`temperature`:** Real-time updates flowing (`24.7 °C` -> `24.2 °C` -> `23.4 °C`).
3. **Control Commands:**
   `setHeatingSetpoint` and `setThermostatMode` execute and report without timeouts.

---

## 6. Repository Git State

* Codebase is aligned with clean upstream release `3.7.0` (commit `96ffff05`).
* Added `"syncTuyaDateTime":"syncTuyaDateTime"` to `deviceProfilesV3defaults.defaultCommands` so `syncTuyaDateTime` can be called via `sendCommand`.
