
Redline is a free, open-source OBD-II app for Android. It connects to an ELM327-compatible adapter over Bluetooth Classic, Bluetooth LE or Wi-Fi, and gives you live gauges, trouble codes, drive logs and performance timers.

This wiki covers what every screen does and how it works under the hood. If you're new, start with [Getting started](Getting-Started).

## Using the app

| Page | What's in it |
|---|---|
| [Getting started](Getting-Started) | Installing, pairing an adapter and your first connection |
| [Choosing an adapter](Choosing-an-Adapter) | Which adapters work, Classic vs BLE vs Wi-Fi, and what to buy |
| [Connecting](Connecting) | The connect screen, what happens during a connection, reconnecting |
| [Dashboards](Dashboards) | Pages, gauges, warning colours, dashboard mode and the HUD |
| [Live data](Live-Data) | Every sensor your car reports, with a minute of history |
| [Calculated values](Calculated-Values) | Boost, fuel economy, power, range, trip computer and how they're worked out |
| [Diagnostics](Diagnostics) | Trouble codes, clearing codes, readiness, freeze frame, vehicle info |
| [Advanced diagnostics](Advanced-Diagnostics) | All-module scan, Mode 06 test results, Mode 05, Mode 09 |
| [Drive logs](Drive-Logs) | Recording, the log viewer, route maps, CSV export and replay |
| [Terrain and fuel use](Terrain-and-Fuel) | Climb, road grade, and expected vs actual fuel per drive |
| [Performance](Performance) | 0–60, quarter mile, braking, road dyno and G-meter |
| [Vehicle profiles](Vehicle-Profiles) | Engine size, tank, weight and drag, and what they're used for |
| [Alerts](Alerts) | Tone and voice warnings when a value crosses a limit |
| [Custom PIDs](Custom-PIDs) | Manufacturer sensors, the equation language, Torque CSV import |
| [CAN bus and DBC](CAN-Bus-and-DBC) | The bus monitor and decoding broadcast signals with DBC files |
| [Automation and integrations](Automation-and-Integrations) | Auto-start with your car, widget, Tasker broadcast, HTTP upload |
| [Heavy-duty trucks (J1939)](Heavy-Duty-J1939) | What works on J1939 trucks and buses |
| [Simulator](Simulator) | The built-in simulated car, K-line car and truck |
| [Settings reference](Settings-Reference) | Every setting and its default |
| [Sensor reference](Sensor-Reference) | Every PID and value key, with formulas |
| [Troubleshooting](Troubleshooting) | Connection problems, missing data, clone adapters |
| [FAQ](FAQ) | Short answers to common questions |

## Working on the code

| Page | What's in it |
|---|---|
| [Architecture](Architecture) | How the app is put together, and how data flows from adapter to gauge |
| [Building and testing](Building-and-Testing) | Build from source, run the tests, render screenshots |
| [Code recipes](Code-Recipes) | Step-by-step: add a PID, a setting, a calculated value, a transport, a screen |
| [Protocol notes](Protocol-Notes) | ELM327 commands used, adapter quirks, ISO-TP, UDS |
| [Releasing](Releasing) | Versioning, the release workflow and signing keys |

Contribution guidelines are in [CONTRIBUTING.md](https://github.com/lionblaze55/redline/blob/main/CONTRIBUTING.md).

## Links

- [Website](https://lionblaze55.github.io/redline/)
- [Download the latest APK](https://github.com/lionblaze55/redline/releases/latest/download/redline.apk)
- [Report a problem](https://github.com/lionblaze55/redline/issues)
- [Support on Ko-fi](https://ko-fi.com/lionblaze55)
