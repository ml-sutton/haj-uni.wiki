# Function: formatBatteryPercent()

> **formatBatteryPercent**(`fraction`): `string`

Defined in: [utils/batteryPolicy.ts:17](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/utils/batteryPolicy.ts#L17)

Formats a battery level fraction as a whole-number percentage string.

## Parameters

### fraction

`number`

Level from 0 to 1 (as returned by Expo Battery APIs).

## Returns

`string`

Human-readable string such as `"42%"`.
