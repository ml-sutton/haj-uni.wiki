# Function: registerWithMnemonic()

> **registerWithMnemonic**(`pin`, `mnemonicNormalized`): `Promise`\<`string`\>

Defined in: [database/database.ts:125](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/database/database.ts#L125)

Registers a new account: random master key encrypts user data; PIN and mnemonic each wrap the master key.

## Parameters

### pin

`string`

User-chosen PIN (not persisted).

### mnemonicNormalized

`string`

BIP39 phrase normalized by [deriveMnemonicWrapKey](../../../service/mnemonicCrypto/functions/deriveMnemonicWrapKey.md).

## Returns

`Promise`\<`string`\>

Master key hex for the current session (caller encrypts/writes user data).

## Remarks

Never stores the PIN or plaintext mnemonic—only salt and wrapped master key blobs.
