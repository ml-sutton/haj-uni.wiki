# Function: getFailedPinAttempts()

> **getFailedPinAttempts**(): `Promise`\<`number`\>

Defined in: [service/authPolicyStore.ts:52](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/service/authPolicyStore.ts#L52)

Returns the current count of consecutive failed PIN attempts since last success.

## Returns

`Promise`\<`number`\>

A non-negative integer; `0` when unset or corrupt.
