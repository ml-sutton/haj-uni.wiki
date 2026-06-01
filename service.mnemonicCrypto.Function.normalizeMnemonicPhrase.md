# Function: normalizeMnemonicPhrase()

> **normalizeMnemonicPhrase**(`phrase`): `string`

Defined in: [service/mnemonicCrypto.ts:42](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/service/mnemonicCrypto.ts#L42)

Normalizes user-entered mnemonic text for validation and KDF input.

## Parameters

### phrase

`string`

Raw phrase from input (any casing/spacing).

## Returns

`string`

Lowercase words separated by single spaces, trimmed.
