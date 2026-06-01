# Function: isBatteryTooLowForLocation()

> **isBatteryTooLowForLocation**(): `Promise`\<`boolean`\>

Defined in: [utils/batteryPolicy.ts:29](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/utils/batteryPolicy.ts#L29)

Whether battery is known and below [MIN\_BATTERY\_FRACTION\_FOR\_LOCATION](../wiki/utils.batteryPolicy.Variable.MIN_BATTERY_FRACTION_FOR_LOCATION).

## Returns

`Promise`\<`boolean`\>

`true` when location features should be blocked; `false` when level is unknown or sufficient.

## Remarks

Returns `false` when the battery API is unavailable (some simulators) or reports an invalid level (`< 0`).
