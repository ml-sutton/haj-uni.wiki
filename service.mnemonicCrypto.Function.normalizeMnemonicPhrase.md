# Function: normalizeMnemonicPhrase()

> **normalizeMnemonicPhrase**(`phrase`): `string`

Defined in: [service/mnemonicCrypto.ts:42](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/service/mnemonicCrypto.ts#L42)

Normalizes user-entered mnemonic text for validation and KDF input.

## Parameters

### phrase

`string`

Raw phrase from input (any casing/spacing).

## Returns

`string`

Lowercase words separated by single spaces, trimmed.
