# Function: getSelfDestructAfterFailedAttempts()

> **getSelfDestructAfterFailedAttempts**(): `Promise`\<`number`\>

Defined in: [service/authPolicyStore.ts:22](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/authPolicyStore.ts#L22)

Reads how many consecutive failed PIN attempts trigger self-destruct.

## Returns

`Promise`\<`number`\>

A non-negative integer; defaults to `5` when unset or invalid.

## Remarks

Stored in secure storage. A value of `0` disables the attempt counter threshold (policy UI may still gate self-destruct).
