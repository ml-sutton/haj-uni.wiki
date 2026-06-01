# Function: getFailedPinAttempts()

> **getFailedPinAttempts**(): `Promise`\<`number`\>

Defined in: [service/authPolicyStore.ts:52](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/service/authPolicyStore.ts#L52)

Returns the current count of consecutive failed PIN attempts since last success.

## Returns

`Promise`\<`number`\>

A non-negative integer; `0` when unset or corrupt.
