# Function: changePin()

> **changePin**(`oldPin`, `newPin`): `Promise`\<`void`\>

Defined in: [database/database.ts:247](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/database/database.ts#L247)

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
