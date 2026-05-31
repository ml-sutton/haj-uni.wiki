# Function: setSelfDestructAfterFailedAttempts()

> **setSelfDestructAfterFailedAttempts**(`limit`): `Promise`\<`void`\>

Defined in: [service/authPolicyStore.ts:41](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/authPolicyStore.ts#L41)

Persists the failed-PIN threshold that triggers self-destruct.

## Parameters

### limit

`number`

Desired threshold; floored to a non-negative integer before save.

## Returns

`Promise`\<`void`\>

Resolves when the policy is written to secure storage.
