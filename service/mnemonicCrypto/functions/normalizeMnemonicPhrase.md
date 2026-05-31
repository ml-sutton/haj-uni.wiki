# Function: normalizeMnemonicPhrase()

> **normalizeMnemonicPhrase**(`phrase`): `string`

Defined in: [service/mnemonicCrypto.ts:42](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/mnemonicCrypto.ts#L42)

Normalizes user-entered mnemonic text for validation and KDF input.

## Parameters

### phrase

`string`

Raw phrase from input (any casing/spacing).

## Returns

`string`

Lowercase words separated by single spaces, trimmed.
