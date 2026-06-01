# Function: normalizeMnemonicPhrase()

> **normalizeMnemonicPhrase**(`phrase`): `string`

Defined in: [service/mnemonicCrypto.ts:42](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/service/mnemonicCrypto.ts#L42)

Normalizes user-entered mnemonic text for validation and KDF input.

## Parameters

### phrase

`string`

Raw phrase from input (any casing/spacing).

## Returns

`string`

Lowercase words separated by single spaces, trimmed.
