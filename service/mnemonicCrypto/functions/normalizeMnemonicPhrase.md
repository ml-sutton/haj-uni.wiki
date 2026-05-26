# Function: normalizeMnemonicPhrase()

> **normalizeMnemonicPhrase**(`phrase`): `string`

Defined in: [service/mnemonicCrypto.ts:42](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/service/mnemonicCrypto.ts#L42)

Normalizes user-entered mnemonic text for validation and KDF input.

## Parameters

### phrase

`string`

Raw phrase from input (any casing/spacing).

## Returns

`string`

Lowercase words separated by single spaces, trimmed.
