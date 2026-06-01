# Function: recordFailedPinAttempt()

> **recordFailedPinAttempt**(): `Promise`\<`number`\>

Defined in: [service/authPolicyStore.ts:66](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/service/authPolicyStore.ts#L66)

Increments the failed PIN attempt counter by one.

## Returns

`Promise`\<`number`\>

The new attempt count after increment.

## Remarks

Used with [getSelfDestructAfterFailedAttempts](../wiki/service.authPolicyStore.Function.getSelfDestructAfterFailedAttempts) and privacy self-destruct. Call [resetFailedPinAttempts](../wiki/service.authPolicyStore.Function.resetFailedPinAttempts) after a successful login.
