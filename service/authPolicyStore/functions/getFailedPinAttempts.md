# Function: getFailedPinAttempts()

> **getFailedPinAttempts**(): `Promise`\<`number`\>

Defined in: [service/authPolicyStore.ts:52](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/service/authPolicyStore.ts#L52)

Returns the current count of consecutive failed PIN attempts since last success.

## Returns

`Promise`\<`number`\>

A non-negative integer; `0` when unset or corrupt.
