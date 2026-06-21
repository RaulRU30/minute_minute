# SATA No-Device BOOT1 Recovery Payload

This is a narrowly scoped recovery build for Wii U consoles that cannot boot
because IOSU still tries to initialize a missing or faulty optical disc drive.

The payload is intended to be launched by `recovery_menu` as `sd:/boot1now.img`.
It runs in the early BOOT1 context, updates the SEEPROM BoardConfig
`sata_device` field to `SATA_TYPE_NODRIVE` (`2`), recalculates `bc_crc32`,
writes SEEPROM, verifies the readback, then powers off.

## Build

```sh
make -f Makefile.boot1 clean
make -f Makefile.boot1 EXTRA_CFLAGS=-DMINUTE_BOOT1_SATAFIX
```

The resulting file is `boot1.img`. Rename or copy it to `boot1now.img` on the
root of the recovery SD card.

## Usage

1. Back up OTP and SEEPROM first, if possible.
2. Copy the generated `boot1.img` to `sd:/boot1now.img`.
3. Boot `recovery_menu` with UDPiH.
4. Do not cancel the `boot1now.img` autoboot countdown.
5. The payload should power off the console after a few seconds.
6. Remove or rename `boot1now.img`.
7. Boot `recovery_menu` again and dump SEEPROM.
8. Verify that the SEEPROM word at offset `0x58` is `0002`.

## LED Status

- Orange pulse: payload is running and writing SEEPROM.
- Purple: write and readback verification succeeded.
- Red: readback verification failed.

The payload powers off after the status LED is set.

## Warning

This writes SEEPROM persistently. A bad SEEPROM write can make recovery harder.
Keep `otp.bin` and `seeprom.bin` backups from the same console.
