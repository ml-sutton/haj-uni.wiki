# Function: secureGetItem()

> **secureGetItem**(`secureKey`): `Promise`\<`string` \| `null`\>

Defined in: [lib/secureStorage.ts:227](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/lib/secureStorage.ts#L227)

Reads a value from secure storage, migrating legacy AsyncStorage on first access.

## Parameters

### secureKey

`string`

Key from [SecureStorageKeys](../wiki/lib.secureStorage.Variable.SecureStorageKeys) or another allowed secure key.

## Returns

`Promise`\<`string` \| `null`\>

Stored string, or `null` if the key has never been set.

## Remarks

On devices without SecureStore, falls back to AsyncStorage and normalizes legacy paths.
