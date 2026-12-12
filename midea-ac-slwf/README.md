# Midea / Comfee AC on SMLIGHT SLWF-01Pro – extended diagnostics

Shared ESPHome package for Midea-based split ACs (tested on Comfee units) connected through an
[SMLIGHT SLWF-01Pro](https://smlight.tech/) dongle (ESP8266, UART + IR). It builds on ESPHome's
[`midea`](https://esphome.io/components/climate/midea/) climate component and adds data the component
does not expose, by tapping the UART traffic and sending a few extra queries.

## What you get

On top of the normal climate entity (modes, fan, swing, presets, outdoor temperature):

| Entity | Source | Notes |
|---|---|---|
| Energy (kWh, `total_increasing`) | group 0x44, BCD | lifetime counter, Energy-dashboard ready |
| Error Code | status frame `C0` | 0 = no error |
| AC Link | status frame timestamp | off if no valid status for 30 s |
| Compressor Frequency / Target Frequency | groups 0x41 / 0x43 | Hz |
| Compressor Running | group 0x41 | frequency > 0 – count starts / runtime in HA |
| Indoor Coil / Outdoor Coil Temperature | group 0x41 (T2 / T3) | °C |
| Indoor / Outdoor Fan Speed | groups 0x42 / 0x43 | raw × 8 = rpm |
| Indoor / Outdoor Fault Bits, Frequency Limit Bits, Load State Bits | groups 0x42 / 0x43 | hex; `00` = nothing active |
| Protection Active | fault bits | `problem` binary sensor for alerts |
| Filter | status frame | only meaningful if the unit has a filter check |
| Self Clean button | IR special code `A2 0D` | toggle, like the remote's button |

Also included: Follow-Me from an HA room thermometer (on change, 60 s heartbeat, on boot),
Display Toggle / Swing Step buttons, beeper switch, extra fan modes `SILENT`/`TURBO` and preset `SLEEP`.

## Usage

1. Put a device file (see [`example-device.yaml`](example-device.yaml)) in your ESPHome config folder.
2. Add `ac_ap_password: "<your password>"` to `secrets.yaml`.
3. Keep `name` and `friendly_name` of an existing device unchanged – ESPHome entity unique IDs are
   built from MAC + entity name, so existing HA entities and automations keep working.
4. Install. To roll out a newer version, change `ref` to the new tag and reinstall.

## How it works

- `midea` polls the status every **2 s** (`period: 2s`, default is 1 s).
- A `uart.debug` lambda sees every frame the AC sends. It validates checksum and decodes:
  status `C0` (error code byte 26, filter flag), group replies `C1 21 01 4x`.
- Right after each status reply – when the AC is idle – the lambda sends one extra group query,
  every 15 s, rotating `0x41, 0x42, 0x41, 0x43`. The AC answers only one request at a time and
  silently drops requests that arrive while it is busy; sending right after a status reply avoids
  collisions with the climate component's own polling (verified: no response timeouts).
- Group 0x44 (energy) is already queried by the `midea` component; the tap only decodes it.

## Findings on the tested units (Comfee)

- Data groups: only **4** exist (0x41–0x44). The AC dispatches on `group & 0x0F`, so 0x11, 0x21 … are aliases.
  Groups 0x40, 0x45–0x4F return zeros; extended pages `C1 01/02` and the `B1` property protocol get no reply.
- Not available on these units: compressor start counter, operating hours, defrost state/count,
  discharge temperature, expansion valve position, heat output / COP, live power (reports 0 W).
  Starts and runtime can be derived in HA from *Compressor Running*.
- Capabilities (`B5`): eco, frost protection, modes, swing both, power calc, turbo; **no filter check**.
- Setpoint: whole degrees only.
- Energy counter is **BCD** on these units (consecutive readings …89 → 90 rule out linear encoding).
  Other models may use linear encoding (capability 0x16 = 4/5).

## Caveats

- Field meanings of groups 0x42/0x43 (fault, limit, load bits; fan ×8) follow the community map in
  [blaueis-hvacshark](https://github.com/fabcoded/blaueis-hvacshark) and are **not verified** against a real fault.
- `SILENT`/`TURBO`/`SLEEP` and the Self Clean IR code are not verified on every model.
  Self Clean usually only starts in certain states (e.g. standby or cool/dry), like on the remote.
- Each IR transmission (Follow-Me etc.) blocks the ESP8266 for ~190 ms; avoid sending IR more often than needed.

## References

- [dudanov/MideaUART](https://github.com/dudanov/MideaUART) – library behind ESPHome's `midea` component
- [chemelli74/midea-local](https://github.com/chemelli74/midea-local) – group 0x41 field map
- [fabcoded/blaueis-hvacshark](https://github.com/fabcoded/blaueis-hvacshark) – serial protocol notes
- [crankyoldgit/IRremoteESP8266](https://github.com/crankyoldgit/IRremoteESP8266) – Midea IR special codes
