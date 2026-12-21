# SV08 — Konfiguration auf dem Gerät

Fork von `Sovol3d/SV08` (Dimitri Rebrikov). Die Commit-Kette auf dem Branch
`klipper-config` ist die Herkunft der Konfiguration, wie sie auf dem Drucker liegt
(SPI-XI 2.3.3, Klipper-Stand 2.5.0-eddy, Eddy-Kit A2 4 mm).

| Commit | Inhalt |
|---|---|
| `main` | Repo wie geforkt: Hersteller-Stand **vor** dem Eddy-Kit |
| 1 | `2.4.9-eddy` — Config und `z_offset_calibration.py` aus `Sovol_Update_Package-06-05_2-4-9-eddy.deb` (Kit-Stick) |
| 2 | `2.5.0-eddy` — aus `Sovol_Update_Package-10-20_2.5.0-eddy.deb` (4mm A2), Baseline für Vergleiche |
| 3 | unsere Änderungen auf diesem Gerät |

Diff gegen den Hersteller ist Commit 1 → 3, der reine Kit-Diff ist 1 → 2.

## Unsere Änderungen (Commit 3)

- `home/sovol/printer_data/config/printer.cfg`
  - `[stepper_z] position_min: -1.5` (Stock −5); CLEAN_NOZZLE fährt `G1 Z-1.5`
  - MCU-Serials als `/dev/serial/by-path/…`
  - `SAVE_CONFIG`-Block mit Eddy-Kalibriertabelle (`z_offset: 4.0` gilt nur für diese Montage)
- `home/sovol/printer_data/config/Macro.cfg`
  - `CLEAN_NOZZLE` (neue Fassung: X235/Y360, `G1 Z-1.5`, 235 °C putzen, Tap bei 130 °C)
- `home/sovol/printer_data/config/moonraker.conf`
  - Moonraker nur `127.0.0.1:7125`, `trusted_clients` Loopback, `cors` ohne mainsail/fluidd
- `home/sovol/klipper/klippy/extras/z_offset_calibration.py`
  - Fehlerpfad: vor dem `raise` nach 10 Taps fährt der Kopf auf Z10 zurück
  - als Patch: `patches/z_offset_calibration-z10.patch`

## MCU-Firmware

`firmware/SV08_klipper_2.4.9-eddy.bin` — Kit-Stick `2.Firmware/SV08 klipper.bin`
(31.976 B, Juni 2025, sha256 `dfbe7997…cabb1`), Stand 2.4.9-eddy.

Laut Kit-Handbuch (S. 19/28) ist dasselbe Image für Mainboard und Toolhead gedacht
(„common to both the motherboard and the adapter board"), geflasht per ST-LINK.
Das Repo selbst bringt nur ein älteres `home/sovol/klipper/out/klipper.bin` (35.988 B,
2024-11-11, vor dem Eddy-Kit) mit; im 2.5.0-RAR ist die gleichnamige Datei 0 Bytes.

## Nicht im Repo

`KlipperScreen.conf` (enthält `moonraker_api_key`), `printer-backup.cfg`, `*.bak-*`,
`config-*.zip`.

## Rückspielen

```bash
scp home/sovol/printer_data/config/{printer.cfg,Macro.cfg,moonraker.conf} \
    sovol@192.168.74.180:/home/sovol/printer_data/config/
scp home/sovol/klipper/klippy/extras/z_offset_calibration.py \
    sovol@192.168.74.180:/home/sovol/klipper/klippy/extras/
# danach auf dem Drucker: FIRMWARE_RESTART; für die .py zusätzlich
#   sudo systemctl restart klipper
```
