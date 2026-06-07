# Toyota OBD1 Receiver Flag Mimic Test Report

Date: 2026-06-08

## Scope

Fix the stripped Toyota OBD1 Arduino receiver so its flag decoding fully mimics the reference `hyperion11/toyota-obd-1` `getOBDdata()` flag cases. The target runtime workspace is `mcp2515:~/arduino_workspace`.

## Files Changed

- Local working copy: `/home/andy/tmp/arduino_workspace/ToyotaOBD1Receiver/ToyotaOBD1Receiver.ino`
- Remote Arduino workspace: `mcp2515:~/arduino_workspace/arduino_code/ToyotaOBD1Receiver/ToyotaOBD1Receiver.ino`

## Code Change Summary

Added the missing reference flag selector cases `11..21`:

- `OBD_AFTER_START_ENRICH`: `bitRead(ToyotaData[11], 0)`
- `OBD_COLD_ENGINE`: `bitRead(ToyotaData[11], 1)`
- `OBD_KNOCK`: `bitRead(ToyotaData[11], 4)`
- `OBD_LAMBDA_FEEDBACK`: `bitRead(ToyotaData[11], 5)`
- `OBD_EXTRA_ENRICH`: `bitRead(ToyotaData[11], 6)`
- `OBD_STARTER`: `bitRead(ToyotaData[12], 0)`
- `OBD_IDLE_SWITCH`: `bitRead(ToyotaData[12], 1)`
- `OBD_A_C`: `bitRead(ToyotaData[12], 2)`
- `OBD_NEUTRAL`: `bitRead(ToyotaData[13], 3)`
- `OBD_MIX1_RICH`: `bitRead(ToyotaData[14], 4)`
- `OBD_MIX2_RICH`: `bitRead(ToyotaData[14], 5)`

Extended serial packet output to print those flags when a decoded packet has at least 15 bytes.

## Test Environment

- Host: `mcp2515`
- Workspace: `/home/rpi3b/arduino_workspace`
- Board port: `/dev/ttyUSB0`
- FQBN: `arduino:avr:uno`
- Serial baud: `115200`
- Loopback source: Raspberry Pi BCM GPIO21 to Arduino D2

## Commands Run

```bash
~/.local/bin/arduino-cli compile --fqbn arduino:avr:uno ~/arduino_workspace/arduino_code/ToyotaOBD1Receiver
~/.local/bin/arduino-cli upload -p /dev/ttyUSB0 --fqbn arduino:avr:uno ~/arduino_workspace/arduino_code/ToyotaOBD1Receiver
python3 python_code_aka_obd1_simulator/hardware_loopback_test.py --port /dev/ttyUSB0 --baud 115200 --profile cruise --count 3 --read-after 4.0
```

## Results

Compile passed:

```text
Sketch uses 6370 bytes (19%) of program storage space. Maximum is 32256 bytes.
Global variables use 265 bytes (12%) of dynamic memory, leaving 1783 bytes for local variables. Maximum is 2048 bytes.
```

Upload passed:

```text
New upload port: /dev/ttyUSB0 (serial)
```

Startup serial check passed:

```text
READY toyota_obd1_receiver input=D2 serial=115200 bit_cell_ms=8
```

Hardware loopback passed. The receiver decoded all three injected 15-byte packets and printed all reference flags:

```text
PASS packets_seen=3 expected_raw=00 12 67 5F 2C 01 E4 00 3C 80 00 20 82 08 30
```

Representative decoded serial output:

```text
PACKET id=0x0 bytes=15 raw=00 12 67 5F 2C 01 E4 00 3C 80 00 20 82 08 30 | INJ=2.25ms IGN=18.4deg IAC=37.3% RPM=1100 MAP=2 ECT=80.0C TPS=0.0% SPD=60kmh O2=2.50V | AFTER_START_ENRICH=0 COLD_ENGINE=0 KNOCK=0 LAMBDA_FB=1 EXTRA_ENRICH=0 STARTER=0 IDLE_SWITCH=1 A_C=0 NEUTRAL=1 MIX1_RICH=1 MIX2_RICH=1
```

Generated waveform artifacts:

- `/home/rpi3b/arduino_workspace/waveforms/hardware_loopback_gpio21.vcd`
- `/home/rpi3b/arduino_workspace/waveforms/hardware_loopback_gpio21.gtkw`

## Conclusion

The Arduino receiver now decodes and prints the same flag set as the reference repo for cases `11..21`. Compile, upload, startup serial, and physical GPIO21-to-D2 loopback tests all passed on `mcp2515`.
