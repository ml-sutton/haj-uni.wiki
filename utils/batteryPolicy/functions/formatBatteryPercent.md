# Function: formatBatteryPercent()

> **formatBatteryPercent**(`fraction`): `string`

Defined in: [utils/batteryPolicy.ts:17](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/utils/batteryPolicy.ts#L17)

Formats a battery level fraction as a whole-number percentage string.

## Parameters

### fraction

`number`

Level from 0 to 1 (as returned by Expo Battery APIs).

## Returns

`string`

Human-readable string such as `"42%"`.
