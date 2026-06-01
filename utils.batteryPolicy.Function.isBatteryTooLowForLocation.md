# Function: isBatteryTooLowForLocation()

> **isBatteryTooLowForLocation**(): `Promise`\<`boolean`\>

Defined in: [utils/batteryPolicy.ts:29](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/utils/batteryPolicy.ts#L29)

Whether battery is known and below [MIN\_BATTERY\_FRACTION\_FOR\_LOCATION](../wiki/utils.batteryPolicy.Variable.MIN_BATTERY_FRACTION_FOR_LOCATION).

## Returns

`Promise`\<`boolean`\>

`true` when location features should be blocked; `false` when level is unknown or sufficient.

## Remarks

Returns `false` when the battery API is unavailable (some simulators) or reports an invalid level (`< 0`).
