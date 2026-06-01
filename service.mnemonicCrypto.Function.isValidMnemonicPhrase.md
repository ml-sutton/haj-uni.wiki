# Function: isValidMnemonicPhrase()

> **isValidMnemonicPhrase**(`phrase`): `boolean`

Defined in: [service/mnemonicCrypto.ts:52](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/service/mnemonicCrypto.ts#L52)

Checks whether a phrase is a valid BIP39 mnemonic in the English wordlist.

## Parameters

### phrase

`string`

User input; normalized internally.

## Returns

`boolean`

`true` when checksum and word count are valid.
