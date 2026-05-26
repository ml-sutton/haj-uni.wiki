# Function: isBatteryTooLowForLocation()

> **isBatteryTooLowForLocation**(): `Promise`\<`boolean`\>

Defined in: [utils/batteryPolicy.ts:29](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/utils/batteryPolicy.ts#L29)

Whether battery is known and below [MIN\_BATTERY\_FRACTION\_FOR\_LOCATION](../variables/MIN_BATTERY_FRACTION_FOR_LOCATION.md).

## Returns

`Promise`\<`boolean`\>

`true` when location features should be blocked; `false` when level is unknown or sufficient.

## Remarks

Returns `false` when the battery API is unavailable (some simulators) or reports an invalid level (`< 0`).
