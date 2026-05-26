# Function: recordFailedPinAttempt()

> **recordFailedPinAttempt**(): `Promise`\<`number`\>

Defined in: [service/authPolicyStore.ts:66](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/service/authPolicyStore.ts#L66)

Increments the failed PIN attempt counter by one.

## Returns

`Promise`\<`number`\>

The new attempt count after increment.

## Remarks

Used with [getSelfDestructAfterFailedAttempts](getSelfDestructAfterFailedAttempts.md) and privacy self-destruct. Call [resetFailedPinAttempts](resetFailedPinAttempts.md) after a successful login.
