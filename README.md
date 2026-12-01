# ⚡ Helios EV

**ABB Terra AC Wallbox PV Surplus Charger for Victron Venus OS**

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Victron Venus OS](https://img.shields.io/badge/Victron-Venus%20OS%203.70+-blue)](https://www.victronenergy.com/)
[![ABB Terra AC](https://img.shields.io/badge/ABB-Terra%20AC-red)](https://new.abb.com/ev-charging)
[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://buymeacoffee.com/olli_foxtech)

Standalone daemon that integrates an ABB Terra AC wallbox into a Victron Energy GX
system and automatically charges an EV using PV surplus.

**`helios-abb-solar-charger.py`** does two jobs in one process:
1. Reads all ABB Terra data via Modbus RTU and publishes it to D-Bus
   (`com.victronenergy.evcharger.abb_terra_ac_2`) - the wallbox appears natively
   in the Victron dashboard and VRM Portal, with no `dbus-modbus-client` plugin needed
2. Controls charging current and start/stop based on available PV surplus

## ⚠️ Why this daemon owns the RS485 bus exclusively

Earlier versions of this project used a `dbus-modbus-client` plugin (`abb_terra.py`)
to read the ABB, with a separate daemon writing `SetCurrent`/`Start`/`Stop` commands.
Both processes accessed the same RS485 bus independently. RS485 is half-duplex:
simultaneous access from two processes caused packet collisions, corrupted reads,
and repeated `dbus-modbus-client` crashes (`Device failed: Error reading registers...`
in its logs).

**The fix: one process, exclusive bus ownership.** This daemon now reads AND writes
the ABB directly, and registers its own D-Bus service. `dbus-modbus-client` is
explicitly configured to never touch this Modbus address. `install.sh` handles this
automatically, including removing any leftover legacy plugin.

### If you have (or had) a Huawei inverter on the same RS485 cable

Earlier versions of this README blamed the Huawei inverter itself for transmitting
unsolicited data on the RS485 bus. **That was a wiring mistake, not a Huawei
problem:** the documented wiring used COM port Pin 7/9, which most likely belong to
the inverter's RS485_2 port (Huawei power meter), where the inverter acts as bus
**master** and transmits on its own. That traffic corrupted communication for every
device on the same wire, including a perfectly healthy ABB Terra setup.

**Wire the Huawei to RS485_1 instead: Pin 1 = A, Pin 3 = B, Pin 13 = GND.** On RS485_1
the inverter is a plain slave and only answers when asked, so it can share the bus
with the ABB as long as each device has its own Modbus address (Huawei 1, ABB 2).
See [helios-victron](https://github.com/FoxTech-e-U/helios-victron) (v2.1.0+) for the
Huawei RTU setup.

Note: this daemon owns the serial port exclusively, so `dbus-modbus-client` can't
poll the Huawei on the *same* USB adapter - use a second RS485-USB adapter for the
Huawei, or read it via Modbus TCP.

If you still see intermittent, hard-to-explain failures on a shared bus, check for
unsolicited traffic (see Troubleshooting) - a device wired to a master port is the
most likely cause.

## 🌟 Features

- ✅ **Native Victron Integration** — EV Charger in Device List and VRM, no separate plugin
- ✅ **Exclusive RS485 ownership** — eliminates the bus-collision class of failures entirely
- ✅ **PV Surplus Charging** — dynamic current control (6–16A) based on solar surplus
- ✅ **Force Charge Mode** — RFID tap or ABB app/ChargerSync → charges at full power immediately
- ✅ **Smart Hysteresis** — 60s before starting, 300s before stopping (avoids rapid switching)
- ✅ **RFID Support** — vehicle plugged in waits for RFID authorization before PV charging
- ✅ **Restart-safe** — resumes an already-active PV session correctly on daemon restart
  instead of misreading it as an external trigger and forcing max current
- ✅ **Fully-charged / paused vehicle handling** — keeps nudging a (harmless, idempotent)
  start command every cycle whenever surplus is sufficient but the ABB isn't reporting
  an active charge, instead of getting permanently stuck waiting for a state change
- ✅ **Venus OS 3.70+** — compatible with read-only filesystem via `/data/` + rc.local

## 📋 Compatibility

### Tested Hardware
- **Wallbox**: ABB Terra AC 16A (W11-T-0)
- **GX Device**: Cerbo GX (Venus OS v3.70)
- **Interface**: dedicated RS485 bus (see note above if sharing with other devices)
- **Vehicle**: BMW iX3 G08

### ABB Terra AC Configuration (Terra Config App)
- **Mode**: Secondary (Local Controller → Modbus RTU)
- **Baud Rate**: 9600, 8N1
- **Address**: 2 (or your choice, configurable in `install.sh`)
- **Authorization**: RFID recommended (prevents immediate charging on plug-in)
- **Max Current**: 16A (set to your installation limit)

## 🔌 Hardware Connection

```
ABB Terra AC (RS485 terminals)     RS485-USB Adapter
┌──────────────┐                  ┌─────────────┐
│ A+           │──────────────────│ A / DATA+   │
│ B-           │──────────────────│ B / DATA-   │
│ GND          │──────────────────│ GND         │
└──────────────┘                  └─────────────┘
                                          │ USB
                                   Cerbo GX USB Port
```

If other RS485 devices need to share this bus, be aware that the daemon requires
**exclusive** access to the ABB's Modbus address - other devices at *different*
addresses on the same physical bus are fine as long as nothing else polls or writes
the ABB's address, and as long as none of the other devices transmits unsolicited
data (see the Huawei note above).

## 🚀 Installation

### One-line install (recommended)
```bash
wget -O /tmp/install.sh https://raw.githubusercontent.com/FoxTech-e-U/helios-ev/master/install.sh
bash /tmp/install.sh ttyUSB0 2
```
Arguments: `<serial device>` `<Modbus address>` (both optional, default `ttyUSB0` / `2`)

### What the installer does
1. Downloads `helios-abb-solar-charger.py` from GitHub (or uses local copy)
2. **Removes any legacy `abb_terra.py` `dbus-modbus-client` plugin**, if found
3. Configures `dbus-modbus-client` to exclude the ABB's Modbus address
4. Installs the daemon to `/data/helios-abb-terra-ac/` (survives firmware updates)
5. Verifies ABB connectivity before handing over exclusive access
6. Installs and starts a runit service
7. Adds `rc.local` entries to restore the bus exclusion and service after
   firmware updates

### Update to latest version
```bash
wget -O /tmp/install.sh https://raw.githubusercontent.com/FoxTech-e-U/helios-ev/master/install.sh
bash /tmp/install.sh ttyUSB0 2
```

## ⚙️ Configuration

Edit the top of `helios-abb-solar-charger.py` (or pass device/address to `install.sh`):

```python
MODBUS_PORT    = '/dev/ttyUSB0'                           # RS485 adapter
MODBUS_ADDRESS = 2                                        # ABB Terra address
MIN_CURRENT    = 6                                        # A (IEC 61851 minimum)
MAX_CURRENT    = 16                                       # A (your installation limit)
PHASES         = 3                                        # number of phases
START_HYSTERESIS_S = 60                                   # seconds before starting
STOP_HYSTERESIS_S  = 300                                  # seconds before stopping
POLL_INTERVAL  = 10                                       # seconds
GRID_SERVICE   = 'com.victronenergy.system'               # real Multiplus AC-In grid power
GRID_PATHS     = ['/Ac/Grid/L1/Power', '/Ac/Grid/L2/Power', '/Ac/Grid/L3/Power']
```

`GRID_SERVICE`/`GRID_PATHS` assume an ESS topology (Grid → Multiplus AC-In, house
loads on AC-Out) with free feed-in allowed - a genuine PV surplus then shows up
directly as grid export once the battery is full, no separate PV or battery
reading needed.

If you don't run an ESS/Multiplus setup, or have an export limit configured, point
this at your own grid meter service instead:
```bash
dbus -y | grep grid
```

## 📊 Charging Modes

### PV Surplus Mode (automatic)
```
surplus_W  = -(grid_L1 + grid_L2 + grid_L3) + charging_W
charge_A   = surplus_W / 230V / 3 phases
charge_A   = clamp(6A, 16A)

surplus >= 4140W (6A×3ph) for 60s  → start charging
surplus <  4140W for 300s          → pause (stop session)
```

By default the battery comes first: below `MIN_BATTERY_SOC_FOR_CHARGING` (98%) the
vehicle gets nothing, so it only starts once the battery is full *and* ≥4.1 kW
are being exported.

### PV Plan Mode (VRM forecast, battery + vehicle simultaneously)
With `PV_PLAN_ENABLED = True` the daemon fetches the hourly VRM solar and
consumption forecast for this installation every 30 minutes. If the forecast
says the battery will still get full today, the battery and the vehicle share
the PV surplus instead of charging one after the other:

```
battery_need_Wh = (100% − SOC) × capacity                     (BMS InstalledCapacity × voltage)
forecast_Wh     = Σ max(0, solar_fc − consumption_fc)  from now until today's PV ends
battery_share   = battery_need_Wh / (forecast_Wh × 0.75)      (FORECAST_TRUST)

spare_W         = export + battery_charge_W + ev_W
ev_W            = spare_W × (1 − battery_share)               → same 6–16A / 4.1kW rules
```

- The share is recomputed every 10 s from the real SOC: if the day turns out
  worse than forecast, the share grows and the vehicle backs off automatically.
- `battery_share ≥ 1`, no/stale forecast (> 3 h), night, or no VRM access →
  the battery-first rule above applies unchanged.
- The "never charge while the battery is discharging" gate stays active.
- Every log line shows the current plan, e.g.
  `Plan: battery needs 6.2kWh, forecast surplus 21.0kWh → battery share 39%`.

Setup: create a VRM access token (VRM → Preferences → Integrations → Access
tokens) and store it **on the GX device only** - never in the repo:
```bash
echo "<token>" > /data/helios-abb-terra-ac/.vrm_token
chmod 600 /data/helios-abb-terra-ac/.vrm_token
```
The VRM installation is detected automatically via `/data/venus/unique-id`.

### Force Mode (RFID / App / ChargerSync)
- Triggered when charging starts externally (RFID, ABB app/ChargerSync)
- Charges at `MAX_CURRENT` until vehicle unplugged or charging stopped externally
- On daemon restart, an already-active session is **not** treated as an external
  trigger - the daemon adopts it into PV_CHARGE at whatever surplus currently
  allows, so a restart during normal PV charging never jumps to max current

### Fully-charged / paused vehicle
If the vehicle stops drawing current despite an active PV charge session (e.g. it
reached 100%, or a brief comms hiccup happened), the daemon keeps sending a
start command every cycle as long as surplus remains sufficient. This is
idempotent and harmless, so there's no special-case bookkeeping and no risk of
a session getting stuck waiting for a state change that never arrives.

### Charging State Reference
| ABB State (register 0x400C, low byte) | Meaning |
|----------------------------------------|---------|
| 0 | A — Idle, no vehicle |
| 1 | B1 — Vehicle plugged, pending RFID auth |
| 2 | B2 — Vehicle plugged, EVSE ready (PWM active) |
| 4 | C2 — Charging |
| 5 | Session stopped externally |

## 📊 Available D-Bus Data Points

Service: `com.victronenergy.evcharger.abb_terra_ac_2`

| Path | Unit | Description |
|------|------|-------------|
| `/Ac/Power` | W | Active charging power |
| `/Ac/L1/Current`, `L2`, `L3` | A | Phase currents |
| `/Ac/L1/Voltage`, `L2`, `L3` | V | Phase voltages |
| `/Ac/Energy/Forward` | kWh | Session energy |
| `/Current` | A | Active current limit |
| `/MaxCurrent` | A | Hardware maximum |
| `/Status` | - | Raw charging state register |
| `/ErrorCode` | - | Error code (0 = OK) |
| `/Connected` | - | 1 if the last poll cycle read at least one register successfully |
| `/Position` | - | 1 = AC Output (behind the Multiplus, in the house) |

## 🔧 Monitoring & Troubleshooting

```bash
# Service status
svstat /service/helios-abb-solar-charger

# Live log
tail -f /var/log/helios-abb-solar-charger/current | tai64nlocal

# D-Bus values
dbus -y com.victronenergy.evcharger.abb_terra_ac_2 / GetValue

# Restart daemon
svc -t /service/helios-abb-solar-charger
```

### "Could not read ABB status via Modbus"
Occasional single occurrences (e.g. during manual interaction with the ABB app)
are normal and self-recover. If this repeats continuously:
1. Confirm nothing else is accessing this Modbus address — check for a
   `dbus-modbus-client` process still polling it:
   ```bash
   dbus -y com.victronenergy.settings /Settings/ModbusClient/ttyUSB0/Devices GetValue
   ```
   should NOT list your ABB's address.
2. Check for unsolicited traffic on the bus from another device (see the Huawei
   note above) — capture raw serial data with nothing sending requests:
   ```bash
   python3 -c "
   import serial, time
   s = serial.Serial('/dev/ttyUSB0', baudrate=9600, bytesize=8, parity='N', stopbits=1, timeout=2)
   print('Listening for 15s...')
   start = time.time(); data = b''
   while time.time() - start < 15:
       chunk = s.read(256)
       if chunk: data += chunk
   print(f'{len(data)} bytes received without any request sent')
   s.close()"
   ```
   Any non-zero byte count here means something is transmitting unsolicited data.
3. If you've re-wired or re-plugged RS485/USB adapters, double check that
   `MODBUS_PORT` still points to the right `/dev/ttyUSBx` - USB serial devices can
   re-enumerate to a different number when the set of connected adapters changes.
   Using a persistent path from `ls /dev/serial/by-id/` avoids this entirely.

### ABB Terra not responding at all
Power-cycle the wallbox (circuit breaker off, 10s, back on).

### After Venus OS update
`rc.local` restores the service and re-excludes the ABB address from
`dbus-modbus-client` automatically on boot. If it doesn't come back, re-run
`install.sh`.

### Dashboard shows the wallbox as "offline" right after switching to this daemon
The Cerbo GUI / VRM Portal can cache the old device state briefly when migrating
from the `dbus-modbus-client` plugin. Toggling charging mode once in the ABB app,
or a hard refresh of the VRM Portal page, typically resolves this immediately.

### Dashboard shows the wallbox as "AC Input" instead of "AC Output"
Fixed in v2.7.2. For EV chargers Victron's `/Position` enum is the **reverse** of
the PV inverter one: `0` = AC Output, `1` = AC Input (see `EVC_POSITION` in
`dbus-modbus-client/ev_charger.py`). Earlier versions set `1`, which put the
wallbox on AC Input. The daemon now sets `0`, matching a wallbox installed behind
the Multiplus. It doesn't affect the PV surplus calculation, which reads grid
power directly rather than relying on this field.

## 🤝 Contributing

Contributions welcome! Especially:
- Testing with other ABB Terra AC models
- Testing with different vehicles (phase switching compatibility)
- Reports on shared-bus setups with other Modbus devices

## 📜 License

GPL-3.0 — see [LICENSE](LICENSE)

## 🙏 Acknowledgments

- Victron Energy for the open GX platform
- ABB for publishing the Modbus interface documentation
- [helios-victron](https://github.com/FoxTech-e-U/helios-victron) — sister project

## ⚠️ Disclaimer

Provided "as-is" without warranty. Use at your own risk.

## 📧 Support

- **Issues**: [GitHub Issues](https://github.com/FoxTech-e-U/helios-ev/issues)
- **Buy Me a Coffee**: [!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://buymeacoffee.com/olli_foxtech)

---

**Named after Helios** ⚡ — sister project to [helios-victron](https://github.com/FoxTech-e-U/helios-victron)
