# Function: secureGetItem()

> **secureGetItem**(`secureKey`): `Promise`\<`string` \| `null`\>

Defined in: [lib/secureStorage.ts:227](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/lib/secureStorage.ts#L227)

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
