# Function: setSelfDestructAfterFailedAttempts()

> **setSelfDestructAfterFailedAttempts**(`limit`): `Promise`\<`void`\>

Defined in: [service/authPolicyStore.ts:41](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/service/authPolicyStore.ts#L41)

Persists the failed-PIN threshold that triggers self-destruct.

## Parameters

### limit

`number`

Desired threshold; floored to a non-negative integer before save.

## Returns

`Promise`\<`void`\>

Resolves when the policy is written to secure storage.
