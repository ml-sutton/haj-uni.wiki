# Function: setSelfDestructAfterFailedAttempts()

> **setSelfDestructAfterFailedAttempts**(`limit`): `Promise`\<`void`\>

Defined in: [service/authPolicyStore.ts:41](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/service/authPolicyStore.ts#L41)

Persists the failed-PIN threshold that triggers self-destruct.

## Parameters

### limit

`number`

Desired threshold; floored to a non-negative integer before save.

## Returns

`Promise`\<`void`\>

Resolves when the policy is written to secure storage.
