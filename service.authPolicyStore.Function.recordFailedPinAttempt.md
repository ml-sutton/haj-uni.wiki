# Function: recordFailedPinAttempt()

> **recordFailedPinAttempt**(): `Promise`\<`number`\>

Defined in: [service/authPolicyStore.ts:66](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/service/authPolicyStore.ts#L66)

Increments the failed PIN attempt counter by one.

## Returns

`Promise`\<`number`\>

The new attempt count after increment.

## Remarks

Used with [getSelfDestructAfterFailedAttempts](../wiki/service.authPolicyStore.Function.getSelfDestructAfterFailedAttempts) and privacy self-destruct. Call [resetFailedPinAttempts](../wiki/service.authPolicyStore.Function.resetFailedPinAttempts) after a successful login.
