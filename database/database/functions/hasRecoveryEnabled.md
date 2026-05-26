# Function: hasRecoveryEnabled()

> **hasRecoveryEnabled**(): `Promise`\<`boolean`\>

Defined in: [database/database.ts:147](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/database/database.ts#L147)

Whether the account was created with BIP39 recovery (mnemonic wrap present).

## Returns

`Promise`\<`boolean`\>

`true` when the mnemonic-wrapped master key is present in secure storage.
