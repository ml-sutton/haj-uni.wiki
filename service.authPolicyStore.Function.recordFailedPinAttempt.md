# Function: recordFailedPinAttempt()

> **recordFailedPinAttempt**(): `Promise`\<`number`\>

Defined in: [service/authPolicyStore.ts:66](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/service/authPolicyStore.ts#L66)

Increments the failed PIN attempt counter by one.

## Returns

`Promise`\<`number`\>

The new attempt count after increment.

## Remarks

Used with [getSelfDestructAfterFailedAttempts](../wiki/service.authPolicyStore.Function.getSelfDestructAfterFailedAttempts) and privacy self-destruct. Call [resetFailedPinAttempts](../wiki/service.authPolicyStore.Function.resetFailedPinAttempts) after a successful login.
