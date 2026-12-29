# Airobot TE1 Local API Reference

This document records the vendor-specific details used by `AirobotThermostatReader`. The supported deployment is Airobot TE1 firmware 2.1 or later (`FW_VERSION` 513+), corresponding to the latest behavior in the supplied Local API datasheet.

## Connection and Units

- The Local API uses HTTP over the home LAN with Basic Authentication.
- Username: thermostat Device ID.
- Password: thermostat password.
- Base path: `http://<ip-address>/api/thermostat/`.
- Temperatures, setpoints, and hysteresis are signed integers scaled by 10.
- Relative humidity is scaled by 10; valid humidity is rounded to whole percent.
- Unix holiday times and uptime values are seconds, not milliseconds.

| Value | Meaning |
| --- | --- |
| Temperature `220` | 22.0 C |
| Temperature `-50` | -5.0 C |
| Temperature `32767` | No reading or no applicable sensor |
| `HUM_AIR = 400` | 40% relative humidity |
| `HUM_AIR = 4` | No humidity reading |
| `CO2 = 65535` | No CO2 sensor |

## Status Fields

| Field or path | Meaning |
| --- | --- |
| `DEVICE_ID` | Unique thermostat identifier. |
| `HW_VERSION` / `FW_VERSION` | String codes: major x 256 + minor. `"512"` is 2.0 and `"513"` is 2.1. |
| `TEMP_AIR` | Room temperature x10; `32767` means no reading. |
| `HUM_AIR` | Humidity x10; `4` means no reading. |
| `TEMP_FLOOR` | Floor sensor temperature x10; `32767` means unavailable. |
| `CO2` | CO2 ppm; `65535` means no sensor. |
| `AQI` | 5 below 800 ppm, 4 for 800-999, 3 for 1000-1399, 2 for 1400-1799, 1 for 1800+, 0 without a sensor. Ignore while `CO2` is `65535`. |
| `DEVICE_UPTIME` | Seconds since the last start. |
| `HEATING_UPTIME` | Heating seconds since the last start. |
| `ERRORS` | Legacy error summary. Use `FAULTS` instead. |
| `SETPOINT_TEMP` | Effective target currently in force x10. It may be the mode, window-open, holiday, or adaptive-start target. |
| `FAULTS` | Sum of active fault bit values. |
| `HEATING_REASON` | Numeric reason the thermostat is or is not heating. Unknown values mean other. |
| `RELAY_STARTS` | Heating starts since firmware 2.0 was installed. |
| `BUILD_ID` / `BUILD_TYPE` | Build identifier and release/rebuild type. |
| `HOLIDAY_ACTIVE` | 1 during a running holiday; 0 for no holiday or a planned future holiday. |
| `STATUS_FLAGS[0].WINDOW_OPEN_DETECTED` | 1 while heating is paused for an open window. |
| `STATUS_FLAGS[0].HEATING_ON` | 1 while the thermostat calls for heat. Authoritative heating state. |
| `STATUS_FLAGS[0].INPUT_CONTACT` | 1 while the heating-block contact is closed; meaningful with `PROBE_INPUT_MODE = 1`. |

## Fault Bitmask

`FAULTS` is the sum of the active values. Faults clear when their causes disappear.

| Value | Code | Class | Meaning |
| --- | --- | --- | --- |
| 1 | E1 | Error | Room sensor fault. |
| 2 | E2 | Error | Required floor sensor has no reading. |
| 4 | E3 | Error | Required floor sensor is short-circuited. |
| 8 | E4 | Information | Floor limit reached. |
| 16 | E5 | Information | Room below frost limit. |
| 32 | E6 | Information | Heating ineffective over the recent period. |
| 64 | E7 | Information | Unexpected heat while far above target. |
| 128 | - | Reserved | Always zero. |
| 256 | E9 | Information | Settings repaired at startup; reported for 24 hours. |
| 512 | E10 | Error | Safe mode after repeated restarts. The Local API is off, so this cannot be read over it. |
| 1024 | W1 | Information | Wi-Fi configured but not connected. |
| 2048 | W2 | Information | Wi-Fi connected without cloud connection. |
| 4096 | W3 | Warning | Schedule enabled but thermostat time is unknown. |
| 8192 | W4 | Information | Display does not respond. |

## Heating Reasons

`HEATING_REASON` describes the active rule, not whether the output is on; also inspect `STATUS_FLAGS[0].HEATING_ON`.

| Code | Meaning |
| --- | --- |
| 0 | No reason yet after startup. |
| 1 | Below setpoint. |
| 2 | Setpoint reached. |
| 3 | Smart Control off-cycle or very small demand. |
| 4 | Switched off; frost protection may still apply. |
| 5 | A required sensor is invalid. |
| 6 | Valve exercise. |
| 7 | Sensor-only device; never heats. |
| 8 | Invalid configuration. |
| 9 | Floor limit reached. |
| 10 | Frost protection. |
| 11 | Waiting for minimum on/off time. |
| 12-13 | Reserved. |
| 14 | Window-open pause. |
| 15 | Holiday setpoint. |
| 16 | Adaptive start. |
| 17 | Floor minimum. |
| 18 | Heating blocked by the input contact. Frost protection and valve exercise remain active. |

## Settings Fields

| Field or path | Meaning and range |
| --- | --- |
| `MODE` | 1 Home, 2 Away, 3 Sleep. A schedule can overwrite a manual value at its next switch. |
| `SETPOINT_TEMP` | Home setpoint x10, within the active air or floor limits. This is not status `SETPOINT_TEMP`. |
| `SETPOINT_TEMP_AWAY` | Away setpoint x10. |
| `SETPOINT_TEMP_SLEEP` | Sleep setpoint x10. |
| `SETPOINT_TEMP_AIR_MIN` / `MAX` | Allowed room target range x10. |
| `SETPOINT_TEMP_FLOOR_MIN` / `MAX` | Allowed floor target range x10. |
| `HYSTERESIS_BAND` | 0-5, x10; 1 means 0.1 C. |
| `DEVICE_NAME` | UTF-8 name, maximum 20 bytes. |
| `SETTING_FLAGS[0].REBOOT` | Setting 1 restarts the thermostat. |
| `SETTING_FLAGS[0].ACTUATOR_EXERCISE_DISABLED` | 1 disables valve exercise. |
| `SETTING_FLAGS[0].RECALIBRATE_CO2` | 1 starts calibration at 400 ppm; use only in clean air. |
| `SETTING_FLAGS[0].CHILDLOCK_ENABLED` | 1 locks thermostat buttons. |
| `SETTING_FLAGS[0].BOOST_ENABLED` | No function in firmware 2.0+; always 0. |
| `WINDOW_OPEN_DETECTION` | Enables room-control window-open detection. |
| `ADAPTIVE_START` | Enables adaptive start; requires the weekly schedule. |
| `HOLIDAY_END` | Holiday end as Unix seconds; 0 cancels and clears the holiday/start. |
| `HOLIDAY_SETPOINT` | Holiday target x10; 0 means use the Away target. |
| `HOLIDAY_START` | Planned start as Unix seconds; 0 means immediate or no planned start. |
| `FLOOR_MINIMUM` | Minimum floor temperature x10; 0 disables. |
| `PROBE_INPUT_MODE` | 0 floor sensor, 1 heating-block input. Setting 1 disables floor control and floor minimum. |

## `setSettings` Rules

- Send only keys being changed and use whole JSON numbers.
- `REBOOT`, `ACTUATOR_EXERCISE_DISABLED`, `RECALIBRATE_CO2`, `CHILDLOCK_ENABLED`, `WINDOW_OPEN_DETECTION`, and `ADAPTIVE_START` also accept `true` or `false`.
- Keep the body below 100 bytes.
- Values outside allowed ranges and unsupported keys are refused.
- The response echoes the request even when a value was refused. Read `getSettings` to verify.
- Send flags at the top level. A `SETTING_FLAGS` array in a request is ignored.
- New setpoint limits are applied before setpoints in the same request. Changing limits does not modify a stored out-of-range setpoint; send that setpoint again.
- During a running holiday, mode and normal setpoint writes are stored for after the holiday, except an Away target can apply immediately when `HOLIDAY_SETPOINT = 0`.
- To cancel a holiday, send `{"HOLIDAY_END":0}` first, then send a mode or setpoint in another request.
- Holiday start planning requires firmware 2.1+. Send `HOLIDAY_END` and `HOLIDAY_START` together.
- Holiday values are applied as setpoint, end, then start, regardless of JSON key order.
- `HOLIDAY_START` is rounded down to the minute and must be before the end. A past start is stored as 0, making the holiday active immediately.
- Invalid starts can cause a supplied end to be refused too. Use `getSettings` to confirm.
- Times must be seconds in the supported range, not millisecond timestamps from `Date.now()`.

The Local API cannot set the main on/off state, weekly schedule, control logic or sensor, calibration, floor limit, floor sensor type, actuator type, heating type, frost protection, PIN settings, Local API or Modbus switches, time zone, or password.

## Captured Responses

The JSON below is retained without formatting changes from the responses supplied for the integration.

### `getSettings`

```json
{
	"DEVICE_ID":	"T01223344",
	"MODE":	1,
	"SETPOINT_TEMP":	220,
	"SETPOINT_TEMP_AIR_MAX":	350,
	"SETPOINT_TEMP_AIR_MIN":	50,
	"SETPOINT_TEMP_FLOOR_MAX":	350,
	"SETPOINT_TEMP_FLOOR_MIN":	50,
	"SETPOINT_TEMP_AWAY":	215,
	"SETPOINT_TEMP_SLEEP":	225,
	"HYSTERESIS_BAND":	1,
	"DEVICE_NAME":	"",
	"SETTING_FLAGS":	[{
			"REBOOT":	0,
			"ACTUATOR_EXERCISE_DISABLED":	0,
			"RECALIBRATE_CO2":	0,
			"CHILDLOCK_ENABLED":	0,
			"BOOST_ENABLED":	0
		}],
	"WINDOW_OPEN_DETECTION":	0,
	"ADAPTIVE_START":	0,
	"HOLIDAY_END":	0,
	"HOLIDAY_SETPOINT":	0,
	"HOLIDAY_START":	0,
	"FLOOR_MINIMUM":	0,
	"PROBE_INPUT_MODE":	0
}
```

### `getStatuses`

```json
{
	"DEVICE_ID":	"T01223344",
	"HW_VERSION":	"257",
	"FW_VERSION":	"513",
	"TEMP_AIR":	220,
	"HUM_AIR":	400,
	"TEMP_FLOOR":	32767,
	"CO2":	720,
	"AQI":	5,
	"DEVICE_UPTIME":	4270067,
	"HEATING_UPTIME":	924180,
	"ERRORS":	0,
	"SETPOINT_TEMP":	220,
	"FAULTS":	0,
	"HEATING_REASON":	2,
	"RELAY_STARTS":	97,
	"BUILD_ID":	"d86bbfde",
	"BUILD_TYPE":	0,
	"HOLIDAY_ACTIVE":	0,
	"STATUS_FLAGS":	[{
			"WINDOW_OPEN_DETECTED":	0,
			"HEATING_ON":	0,
			"INPUT_CONTACT":	0
		}]
}
```

## Source

Derived from `Airobot-Thermostat-TE1-Local-API-Datasheet-EN.pdf`, supplied with the integration and dated 12 November 2026.
