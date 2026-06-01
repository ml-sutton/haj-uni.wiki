# Function: getBatteryLevelOrNull()

> **getBatteryLevelOrNull**(): `Promise`\<`number` \| `null`\>

Defined in: [utils/batteryPolicy.ts:41](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/utils/batteryPolicy.ts#L41)

Reads the current battery level when the platform exposes it.

## Returns

`Promise`\<`number` \| `null`\>

Fraction 0–1, or `null` when battery state cannot be read.
