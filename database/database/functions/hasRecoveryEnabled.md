# Function: hasRecoveryEnabled()

> **hasRecoveryEnabled**(): `Promise`\<`boolean`\>

Defined in: [database/database.ts:147](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/database/database.ts#L147)

Whether the account was created with BIP39 recovery (mnemonic wrap present).

## Returns

`Promise`\<`boolean`\>

`true` when the mnemonic-wrapped master key is present in secure storage.
