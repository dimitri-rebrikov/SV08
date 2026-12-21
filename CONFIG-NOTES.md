# SV08 — Konfiguration auf dem Gerät

Fork von `Sovol3d/SV08` (Dimitri Rebrikov). Die Commit-Kette auf dem Branch
`klipper-config` ist die Herkunft der Konfiguration, wie sie auf dem Drucker liegt
(SPI-XI 2.3.3, Klipper-Stand 2.5.0-eddy, Eddy-Kit A2 4 mm).

| Commit | Inhalt |
|---|---|
| `main` | Repo wie geforkt: Hersteller-Stand **vor** dem Eddy-Kit |
| `45bca06` | `2.4.9-eddy` — Config und `z_offset_calibration.py` aus `Sovol_Update_Package-06-05_2-4-9-eddy.deb` (Kit-Stick) |
| `e7224ae` | `2.5.0-eddy` — aus `Sovol_Update_Package-10-20_2.5.0-eddy.deb` (4mm A2), Baseline für Vergleiche |
| `558d30c` | unsere Änderungen auf diesem Gerät (Gerätestand) |
| `3c084bb` | Kit-Firmware als Beilage (`firmware/`) |
| `abeeedf`, `9d7f275` | `HEAT_SOAK` / `CANCEL_HEAT_SOAK`, Einbau in `START_PRINT` |
| `36be46f` | `internal_endstop_offset` −0.25 → −0.15, `position_min` −1.5 → −1.55 |

Diff gegen den Hersteller ist `e7224ae` → HEAD, der reine Kit-Diff ist `45bca06` → `e7224ae`.

## Unsere Änderungen

- `home/sovol/printer_data/config/printer.cfg`
  - `[stepper_z] position_min: -1.55` (Stock −5). `CLEAN_NOZZLE` fährt `G1 Z-1.5`; mit
    `position_min: -1.5` brach der Druck am 21.12. mit `Move out of range: … -1.550` ab.
  - `[z_offset_calibration] internal_endstop_offset: -0.15` (Stock 2.5.0: −0.25).
    Weniger negativ = Düse tiefer. Am 21.12. war die erste Schicht 0,10 mm zu hoch
    (per Babystepping ermittelt: 2 × −0.05).
  - MCU-Serials als `/dev/serial/by-path/…`
  - `SAVE_CONFIG`-Block: Eddy-Kalibriertabelle und `reg_drive_current` (autogeneriert;
    wird von jedem `START_PRINT` über `Z_OFFSET_CALIBRATION` neu gebaut und nur mit
    `SAVE_CONFIG` in die Datei geschrieben)
- `home/sovol/printer_data/config/Macro.cfg`
  - `CLEAN_NOZZLE` (neue Fassung: X235/Y360, `G1 Z-1.5`, 235 °C putzen, Tap bei 130 °C)
  - `HEAT_SOAK`: Haltezeit nach Betttemperatur (≤55 °C 10 min, ≤75 °C 20 min, sonst
    30 min), Kopf vor dem Heizen auf Z10, `M117` nur bei Zustandswechsel, leerer
    `BED_TEMP` fällt auf 60 °C zurück (`default(60, true)`)
  - `CANCEL_HEAT_SOAK` setzt die Variable von `HEAT_SOAK`; die Meldung erscheint erst
    nach der Warteschleife (kein `delayed_gcode`, der Gcode-Mutex hält das Makro)
  - `START_PRINT`: `CLEAN_NOZZLE` → `HEAT_SOAK BED_TEMP=…` → `SET_GCODE_OFFSET Z=0` →
    `QUAD_GANTRY_LEVEL` → `Z_OFFSET_CALIBRATION METHOD=force_overlay` →
    `BED_MESH_CALIBRATE`
- `home/sovol/printer_data/config/moonraker.conf`
  - Moonraker nur `127.0.0.1:7125`, `trusted_clients` Loopback, `cors` ohne mainsail/fluidd
- `home/sovol/klipper/klippy/extras/z_offset_calibration.py`
  - Fehlerpfad: vor dem `raise` nach 10 Taps fährt der Kopf auf Z10 zurück
  - als Patch: `patches/z_offset_calibration-z10.patch`

## Z-Offset in diesem Aufbau (Stand 21.12.26)

Es gibt keine gespeicherte Z-Offset-Zahl, die die erste Schicht verschiebt. Der Nullpunkt
entsteht bei jedem `START_PRINT` neu:

- `Z_OFFSET_CALIBRATION` tappt die Düse (130 °C) und legt die Eddy-Tabelle relativ zu
  diesem Punkt an (`z_offset_calibration.py`, `probe_eddy_current.py`).
- `z_offset: 4.0` in `[probe_eddy_current eddy]` (Kit A2, Stock) ist die Triggerhöhe beim
  `G28 Z`: gehomt wird auf die Tabellenfrequenz für diese Höhe, die Position wird auf
  denselben Wert gesetzt → ändert die erste Schicht nicht. `Z_OFFSET_APPLY_PROBE`
  (Mainsail-Knopf „Save“) schreibt genau diesen Wert und ist hier wirkungslos.
- Der Mainsail-Knopf „Z-Offset ±“ sendet `SET_GCODE_OFFSET Z_ADJUST=… MOVE=1`; der Wert
  lebt nur im RAM (`gcode_move.homing_origin`). `START_PRINT` setzt ihn auf 0, alles vor
  dem Mesh wird genullt — wirksam nur nach dem Mesh bis Druckende.
- Dauerhafter Stellhebel ist `internal_endstop_offset` (weniger negativ = tiefer).
  Vorgehen: Babystep im laufenden Druck, bis die Bahnen der ersten Schicht verschmelzen,
  Wert ablesen, `internal_endstop_offset` um den Betrag erhöhen, `FIRMWARE_RESTART`.
- Kalibriertabelle und `reg_drive_current` im `SAVE_CONFIG`-Block sind der letzte
  gespeicherte Stand, nicht die Quelle der Wahrheit für den nächsten Druck.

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
