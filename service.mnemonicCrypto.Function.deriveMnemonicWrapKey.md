# Function: deriveMnemonicWrapKey()

> **deriveMnemonicWrapKey**(`normalizedMnemonic`): `Promise`\<`string`\>

Defined in: [service/mnemonicCrypto.ts:66](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/service/mnemonicCrypto.ts#L66)

Derives a 256-bit hex wrap key from a valid BIP39 mnemonic.

## Parameters

### normalizedMnemonic

`string`

Already normalized phrase (see [normalizeMnemonicPhrase](../wiki/service.mnemonicCrypto.Function.normalizeMnemonicPhrase)).

## Returns

`Promise`\<`string`\>

Hex-encoded key used to unwrap the master encryption key (same shape as PIN KDF output).

## Throws

When the mnemonic fails BIP39 validation (`"Invalid recovery phrase"`).

## Remarks

**Security:** The mnemonic itself is never stored. This key is derived via domain-separated SHA-256 iterations; do not use the mnemonic or derived key for unrelated purposes.
