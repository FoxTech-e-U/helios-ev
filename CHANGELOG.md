# Changelog

## [2.8.1] - 2026-12-01
### Fixed
- **serial-starter griff nach Firmware-Updates wieder auf den ABB-Port zu.** Die udev-Regel,
  die den RS485-Adapter vom serial-starter ausschließt, liegt in `/etc` und wird bei jedem
  Venus-OS-Update gelöscht. Danach startete der serial-starter alle ~30 s gps-dbus,
  vedirect-interface, dbus-modbus-client usw. auf demselben Port wie der Daemon.
  `rc.local` stellt die Regel jetzt bei jedem Boot wieder her, wendet sie per
  `udevadm trigger` an und stoppt bereits gestartete Dienste (`stop-tty.sh`).
- `install.sh`: bestehender `rc.local`-Block wurde bei Updates nie ersetzt
  („already configured“) – wird jetzt immer neu geschrieben (mit End-Marker),
  Legacy-Block „helios-ev service restore“ wird entfernt
- `install.sh`: Update startete den laufenden Daemon nie neu (alter Code lief weiter)
- `install.sh`: Verbindungstest kollidierte auf dem Bus mit dem laufenden Daemon –
  Daemon wird für den Test pausiert
- `install.sh`: udev-Regel wird sofort angewendet, kein Reboot mehr nötig

## [2.8.0] - 2026-12-01
### Added
- **PV-Plan (VRM-Prognose):** Akku und Auto laden gleichzeitig, wenn die
  stündliche VRM-Solar- und Verbrauchsprognose bestätigt, dass der Akku heute
  trotzdem voll wird. Bisher wurde zuerst der Akku auf 98 % geladen und das
  Auto erst danach ab ≥ 4,1 kW Einspeisung.
  - Akku-Anteil = Bedarf bis 100 % / (prognostizierter Überschuss bis PV-Ende × 0,75),
    jeden Zyklus aus dem echten SOC neu berechnet
  - Auto bekommt (Einspeisung + Akku-Ladeleistung + EV-Leistung) × (1 − Akku-Anteil)
  - Rückfall auf „Akku zuerst“ bei fehlender/veralteter Prognose, Nacht oder
    Akku-Anteil ≥ 100 %; Entlade-Schutz bleibt aktiv
  - VRM-Installation wird automatisch über `/data/venus/unique-id` erkannt,
    Token liegt nur auf dem GX (`/data/helios-abb-terra-ac/.vrm_token`)
  - Abschaltbar über `PV_PLAN_ENABLED = False`

## [2.7.2] - 2026-12-01
### Fixed
- Wallbox erschien in GUI/VRM am AC-Input statt am AC-Output. Bei EV-Chargern
  ist das `/Position`-Enum umgekehrt zu PV-Wechselrichtern (0 = AC-Out,
  1 = AC-In); der Daemon setzt jetzt `0`.

## [2.1.0] - 2026-09-05
### Changed
- Grid-Messquelle auf `com.victronenergy.system` (/Ac/Grid/Lx/Power) umgestellt,
  passend zur neuen Anlagentopologie (Grid → 3x Multiplus → Haus mit EVCS/WR)
- Default RS485-Port auf `/dev/ttyUSB0` geändert (bisher ttyUSB1)

### Fixed
- Neustart-Bug: ein bereits laufender PV-Ladevorgang wurde nach einem
  Daemon-Neustart fälschlich als externer Trigger erkannt und auf
  MAX_CURRENT gezwungen. Der Daemon übernimmt jetzt beim Start den echten
  ABB-Status und bleibt bei einer laufenden Session im PV_CHARGE-Modus.
- "resume_sent"-Bug: eine Session konnte nach einem kurzen Kommunikations-
  aussetzer oder bei vollem Fahrzeug dauerhaft hängen bleiben, weil der
  Daemon nur einmal einen Neustartversuch unternahm. Er sendet jetzt bei
  Bedarf jeden Zyklus erneut ein (idempotentes) Start-Kommando.

## v1.0.0 (2026-06-09)

Initial release.

### Features
- `abb_terra.py`: dbus-modbus-client plugin for ABB Terra AC wallbox
  - Exposes EV charger in Victron dashboard and VRM portal
  - Supports all ABB Terra AC models (6A–32A) via MaxCurrent auto-detection
  - Fixed: `/Position` set in `device_init_late()` to avoid NoneType crash
  - Fixed: removed unwritable `SetCurrent` register 0x4100 (IllegalAddress on 16A)
- `helios-abb-solar-charger.py`: PV surplus charging daemon
  - Automatic PV surplus charging with dynamic current control (6–16A)
  - Force mode via RFID tap or ABB app (detected automatically)
  - 60s hysteresis before starting and stopping
  - Reads all sensor data from Victron D-Bus (no bus conflicts)
  - Writes Modbus commands only when needed (SetCurrent, Start/Stop)
  - Keepalive to prevent ABB communication timeout
  - runit service integration for Venus OS
- `install.sh`: automated installation script
  - Installs both components
  - Verifies ABB Terra and grid meter connectivity
  - Installs and starts runit service
