# Function: getBatteryLevelOrNull()

> **getBatteryLevelOrNull**(): `Promise`\<`number` \| `null`\>

Defined in: [utils/batteryPolicy.ts:41](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/utils/batteryPolicy.ts#L41)

Reads the current battery level when the platform exposes it.

## Returns

`Promise`\<`number` \| `null`\>

Fraction 0–1, or `null` when battery state cannot be read.
