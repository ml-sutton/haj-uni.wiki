# Function: getBatteryLevelOrNull()

> **getBatteryLevelOrNull**(): `Promise`\<`number` \| `null`\>

Defined in: [utils/batteryPolicy.ts:41](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/utils/batteryPolicy.ts#L41)

Reads the current battery level when the platform exposes it.

## Returns

`Promise`\<`number` \| `null`\>

Fraction 0–1, or `null` when battery state cannot be read.
