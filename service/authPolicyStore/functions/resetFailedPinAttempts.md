# Function: resetFailedPinAttempts()

> **resetFailedPinAttempts**(): `Promise`\<`void`\>

Defined in: [service/authPolicyStore.ts:77](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/service/authPolicyStore.ts#L77)

Resets the failed PIN attempt counter to zero (e.g. after successful unlock or quick exit).

## Returns

`Promise`\<`void`\>

Resolves when secure storage is updated.
