# Function: changePin()

> **changePin**(`oldPin`, `newPin`): `Promise`\<`void`\>

Defined in: [database/database.ts:247](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/database/database.ts#L247)

Changes the PIN while preserving the master key and re-encrypting user data.

## Parameters

### oldPin

`string`

Current PIN for verification.

### newPin

`string`

Replacement PIN.

## Returns

`Promise`\<`void`\>

## Throws

When no account exists or the current PIN is wrong.

## Remarks

Rotates salt and PIN wrap when master-key wrapping is enabled; legacy accounts rotate salt and derived key only.
