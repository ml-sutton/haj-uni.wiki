# Function: recordFailedPinAttempt()

> **recordFailedPinAttempt**(): `Promise`\<`number`\>

Defined in: [service/authPolicyStore.ts:66](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/authPolicyStore.ts#L66)

Increments the failed PIN attempt counter by one.

## Returns

`Promise`\<`number`\>

The new attempt count after increment.

## Remarks

Used with [getSelfDestructAfterFailedAttempts](getSelfDestructAfterFailedAttempts.md) and privacy self-destruct. Call [resetFailedPinAttempts](resetFailedPinAttempts.md) after a successful login.
