# Function: formatBatteryPercent()

> **formatBatteryPercent**(`fraction`): `string`

Defined in: [utils/batteryPolicy.ts:17](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/utils/batteryPolicy.ts#L17)

Formats a battery level fraction as a whole-number percentage string.

## Parameters

### fraction

`number`

Level from 0 to 1 (as returned by Expo Battery APIs).

## Returns

`string`

Human-readable string such as `"42%"`.
