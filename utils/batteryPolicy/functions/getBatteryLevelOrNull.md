# Function: getBatteryLevelOrNull()

> **getBatteryLevelOrNull**(): `Promise`\<`number` \| `null`\>

Defined in: [utils/batteryPolicy.ts:41](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/utils/batteryPolicy.ts#L41)

Reads the current battery level when the platform exposes it.

## Returns

`Promise`\<`number` \| `null`\>

Fraction 0–1, or `null` when battery state cannot be read.
