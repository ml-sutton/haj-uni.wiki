# Function: isValidMnemonicPhrase()

> **isValidMnemonicPhrase**(`phrase`): `boolean`

Defined in: [service/mnemonicCrypto.ts:52](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/service/mnemonicCrypto.ts#L52)

Checks whether a phrase is a valid BIP39 mnemonic in the English wordlist.

## Parameters

### phrase

`string`

User input; normalized internally.

## Returns

`boolean`

`true` when checksum and word count are valid.
