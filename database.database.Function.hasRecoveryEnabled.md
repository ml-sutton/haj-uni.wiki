# Function: hasRecoveryEnabled()

> **hasRecoveryEnabled**(): `Promise`\<`boolean`\>

Defined in: [database/database.ts:147](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/database/database.ts#L147)

Whether the account was created with BIP39 recovery (mnemonic wrap present).

## Returns

`Promise`\<`boolean`\>

`true` when the mnemonic-wrapped master key is present in secure storage.
