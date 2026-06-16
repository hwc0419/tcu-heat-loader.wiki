# MEWTOCOL Communication — Debugging History

This page documents the debugging process for RPi ↔ FP0 PLC communication over MEWTOCOL-COM, including the root cause and the fixes that got it working reliably.

## Summary

MEWTOCOL communication between the RPi and the Panasonic FP0-C14CRS PLC initially failed with a one-shot-then-error pattern: the first command after PLC power-up would succeed, every command after that returned `!4001` (BCC error) until the PLC was power-cycled. The root cause was **signal integrity**, not a protocol bug: the MAX3232 level shifter loads down the PLC's RS232 transmitter when powered from the RPi's 3.3V rail.

## Root Cause

Baseline measurement (FP0 S terminal to G, nothing connected): **−10.24V** — healthy RS232 transmit level.

With the MAX3232 connected: **−8V** on the same terminal — the MAX3232's RS232 receiver input pulled the PLC's transmitter down by 2.24V. This is enough to push the signal toward the ±3V minimum RS232 threshold, causing intermittent bit errors. Symptoms matched exactly: high retry counts (up to 80 retries needed for a single command to succeed), inconsistent failure rate, and no fixed pattern other than "more retries eventually work."

**Fix in progress:** replace the MAX3232 with a USB-RS232 adapter, which has its own onboard power and proper input impedance, so it won't load the PLC's transmitter.

## Dead Ends Investigated (for future reference)

These were all ruled out before reaching the signal integrity diagnosis — documenting them so the same ground isn't re-covered:

- **PLC error code 40 (I/O verify)** — present on the FP0 status display at one point, traced to the I/O allocation table not matching physical module layout after a ladder program recompile. Confirmed **not** the cause of the MEWTOCOL one-shot failure (error 40 was absent during the actual failing MEWTOCOL test sessions).
- **BCC calculation scope** — initially suspected the XOR should exclude the leading `%`. Verified character-by-character against the manual's own example (`%01$RD0000` → BCC `16`, matches exactly) and against the W5 sweep data response (`%01$RD000016`). XOR is computed from `%` **inclusive** through the end of the data field. This was correct all along; the failures were not a BCC formula bug.
- **MEWTOCOL not supported on FP0 / need F144 (TRNS) general-use serial** — the manual's section on "Setting the Usage Purpose of the RS232C Port (SR412)" was initially misread as meaning MEWTOCOL needed to be replaced with general-use serial. Re-reading confirmed the opposite: **MEWTOCOL-COM is the default port mode**; SR412=K2 is only needed if you want to bypass MEWTOCOL for F144/TRNS. No SR412 change was needed.
- **PLC retry/timeout tuning** — tightening `PLC_MAX_RETRIES` and `PLC_TIMEOUT` was tried as a workaround but made things worse: with the real per-command failure rate (sometimes 80 retries needed), a low retry ceiling caused the test to give up and advance with a stale K value still on the PLC. These constants were reverted to high values (`PLC_MAX_RETRIES=100`, `PLC_RETRY_DELAY=0.1s`, `PLC_TIMEOUT=1.0s`) and should **not** be lowered until the USB-RS232 adapter swap is confirmed to fix the signal integrity issue at the source.

## MEWTOCOL Command Reference (FP0, confirmed working)

Write K value to DT100:
```
%<unit>#WDD<start5dec><end5dec><value4hex_LE><BCC2hex>\r
```

Read DT100:
```
%<unit>#RDD<start5dec><end5dec><BCC2hex>\r
```

- BCC = XOR of every ASCII character in the frame, from `%` inclusive through the last data character, formatted as 2-character uppercase hex.
- DT values are sent/received **little-endian** (low byte first). Example: K=1000 (`0x03E8`) is sent as `E803`. A response of `6300` decodes to actual value `0x0063`.
- Success response contains `$WD` (write) or `$RD` (read). Error response contains `!` followed by a 4-digit error code (e.g. `!4001` = BCC error).

## Loopback Test for the Level Shifter

To test the MAX3232 in isolation from the PLC: jumper the RS232-side TX pin directly to the RS232-side RX pin (not the TTL side), then:

```python
import serial, time
ser = serial.Serial('/dev/ttyAMA0', 9600, parity='O', timeout=1)
ser.write(b'HELLO')
time.sleep(0.1)
print('Echo:', ser.read(5))
ser.close()
```

`b'HELLO'` echoed back confirms the chip converts TTL↔RS232 correctly in both directions; this isolates the chip itself from the PLC-loading issue described above (both can be true at once — the chip can work correctly and still load the line down when connected to a marginal-impedance source).
