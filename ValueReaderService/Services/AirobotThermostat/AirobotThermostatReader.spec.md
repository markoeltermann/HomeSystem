# AirobotThermostatReader

## Purpose & Scope

Reads Airobot TE1 thermostat values from the local HTTP API and writes Home/Away mode. It does not use the cloud API, implement general thermostat configuration, or support multiple credential sets.

Firmware 2.1 or later (`FW_VERSION` 513+) is the supported deployment contract. The reader does not perform a firmware check; older firmware behavior is intentionally unsupported.

## Configuration & Contracts

- `Device.Address` must deserialize as `DeviceAddress` and contain `IP`. `Port` is optional. Missing address data throws `InvalidOperationException`.
- `AuthenticationId` is the thermostat Device ID and `AuthenticationSecret` is its password. Both are required; missing credentials throw `InvalidOperationException`.
- The reader uses HTTP Basic Authentication against:
  - `GET /api/thermostat/getStatuses`
  - `GET /api/thermostat/getSettings`
  - `POST /api/thermostat/setSettings`
- The Local API must be enabled, the password must be set, and the integration must remain on the trusted home LAN. The endpoint is unavailable in safe mode (E10) and during browser-based Wi-Fi setup.
- Each read fetches both status and settings responses, then searches statuses first and settings second for every configured `DevicePoint`.
- `DevicePoint.Address` is a dot-separated JSON path with optional zero-based array indexes, followed optionally by an invariant-culture numeric multiplier:
  - `TEMP_AIR*0.1`
  - `STATUS_FLAGS[0].HEATING_ON`
  - `SETTING_FLAGS[0].CHILDLOCK_ENABLED`
- The address may contain at most one `*`. Missing properties and unconvertible values are skipped.

## Conversion Contract

| `DevicePoint` type | Conversion |
| --- | --- |
| `Float` | Convert the JSON decimal, apply the optional multiplier, and serialize with invariant culture. |
| `Boolean` | Convert a JSON integer: values greater than zero are `"True"`; other integers are `"False"`. |
| `Enum` | Convert a JSON integer to its numeric string. |
| Other | Unsupported and skipped, including API string fields. |

Temperature and setpoint fields use integer values scaled by 10. A typical point address therefore uses `*0.1`. Fixed vendor sentinels must not be normalized away:

- `32767`: no temperature reading, no floor sensor, or no applicable floor reading, depending on the field.
- `CO2 = 65535`: no CO2 sensor.
- `HUM_AIR = 4`: no humidity reading.

The status `SETPOINT_TEMP` is the effective target currently in force. The settings `SETPOINT_TEMP` is specifically the stored Home target; prefer the property source intentionally when configuring points.

## Write Contract

`WriteMode` supports only:

| Enum value | Posted `MODE` |
| --- | --- |
| `Home` | 1 |
| `Away` | 2 |

Sleep (`MODE = 3`) is intentionally absent from `AirobotThermostatMode`.

A mode write is a single JSON object sent to `setSettings`. A non-success HTTP status is logged and not thrown. A successful response is not proof that the API applied the change: Airobot echoes refused requests too, and this method currently does not read settings back for verification.

Mode writes made during a running holiday are stored until the holiday ends. With a weekly schedule, a written mode lasts only until the next schedule switch point. To use additional `setSettings` fields later, preserve the vendor constraints in the [Airobot TE1 thermostat Local API reference](../../../docs/airobot/te1-thermostat-local-api.md), especially the 100-byte body limit, integer-only rules, limits-before-setpoints behavior, and holiday transaction rules.

## Invariants & Non-Obvious Behavior

- Status wins when the same property exists in both responses.
- `HEATING_REASON` explains why heating is or is not active; use `STATUS_FLAGS[0].HEATING_ON` to determine actual heat demand.
- `FAULTS` is the preferred fault bitmask; `ERRORS` is a legacy summary.
- Holiday, window-open, and adaptive-start conditions can make status `SETPOINT_TEMP` differ from every stored mode setpoint.
- Numeric parsing and output are culture-invariant.
- Missing, unsupported, or non-numeric point values produce no `PointValue`; the reader does not substitute defaults.
- The current configuration allows one global credential pair, not credentials per `Device`.

## Known Gaps / Tech Debt

- GET responses are parsed without checking `IsSuccessStatusCode`.
- HTTP retries, explicit timeouts, and rate limiting are not implemented here.
- `WriteMode` does not verify the resulting stored mode.
- String-valued API fields cannot be mapped.
- Authentication is global configuration rather than device-specific address data.
- Older-firmware compatibility and firmware validation are not implemented.

## References

- [Airobot TE1 thermostat Local API reference](../../../docs/airobot/te1-thermostat-local-api.md) contains the firmware 2.1+ field catalog, fault/heating codes, write rules, and preserved sample responses.
- [Airobot Thermostat TE1 Local API Datasheet](../../../docs/airobot/Airobot-Thermostat-TE1-Local-API-Datasheet-EN.pdf) is the vendor source.
