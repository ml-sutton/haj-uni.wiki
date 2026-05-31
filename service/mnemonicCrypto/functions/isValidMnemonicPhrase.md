# Function: isValidMnemonicPhrase()

> **isValidMnemonicPhrase**(`phrase`): `boolean`

Defined in: [service/mnemonicCrypto.ts:52](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/mnemonicCrypto.ts#L52)

Checks whether a phrase is a valid BIP39 mnemonic in the English wordlist.

## Parameters

### phrase

`string`

User input; normalized internally.

## Returns

`boolean`

`true` when checksum and word count are valid.
