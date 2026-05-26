# Function: setSelfDestructAfterFailedAttempts()

> **setSelfDestructAfterFailedAttempts**(`limit`): `Promise`\<`void`\>

Defined in: [service/authPolicyStore.ts:41](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/service/authPolicyStore.ts#L41)

Persists the failed-PIN threshold that triggers self-destruct.

## Parameters

### limit

`number`

Desired threshold; floored to a non-negative integer before save.

## Returns

`Promise`\<`void`\>

Resolves when the policy is written to secure storage.
