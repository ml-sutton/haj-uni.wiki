# Function: hasRecoveryEnabled()

> **hasRecoveryEnabled**(): `Promise`\<`boolean`\>

Defined in: [database/database.ts:147](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/database/database.ts#L147)

Whether the account was created with BIP39 recovery (mnemonic wrap present).

## Returns

`Promise`\<`boolean`\>

`true` when the mnemonic-wrapped master key is present in secure storage.
