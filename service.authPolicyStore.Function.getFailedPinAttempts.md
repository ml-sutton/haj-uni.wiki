# Function: getFailedPinAttempts()

> **getFailedPinAttempts**(): `Promise`\<`number`\>

Defined in: [service/authPolicyStore.ts:52](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/service/authPolicyStore.ts#L52)

Returns the current count of consecutive failed PIN attempts since last success.

## Returns

`Promise`\<`number`\>

A non-negative integer; `0` when unset or corrupt.
