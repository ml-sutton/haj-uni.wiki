# Function: formatBatteryPercent()

> **formatBatteryPercent**(`fraction`): `string`

Defined in: [utils/batteryPolicy.ts:17](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/utils/batteryPolicy.ts#L17)

Formats a battery level fraction as a whole-number percentage string.

## Parameters

### fraction

`number`

Level from 0 to 1 (as returned by Expo Battery APIs).

## Returns

`string`

Human-readable string such as `"42%"`.
