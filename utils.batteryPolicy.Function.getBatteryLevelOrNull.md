# Function: getBatteryLevelOrNull()

> **getBatteryLevelOrNull**(): `Promise`\<`number` \| `null`\>

Defined in: [utils/batteryPolicy.ts:41](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/utils/batteryPolicy.ts#L41)

Reads the current battery level when the platform exposes it.

## Returns

`Promise`\<`number` \| `null`\>

Fraction 0–1, or `null` when battery state cannot be read.
