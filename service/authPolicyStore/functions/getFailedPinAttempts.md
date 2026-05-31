# Function: getFailedPinAttempts()

> **getFailedPinAttempts**(): `Promise`\<`number`\>

Defined in: [service/authPolicyStore.ts:52](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/service/authPolicyStore.ts#L52)

Returns the current count of consecutive failed PIN attempts since last success.

## Returns

`Promise`\<`number`\>

A non-negative integer; `0` when unset or corrupt.
