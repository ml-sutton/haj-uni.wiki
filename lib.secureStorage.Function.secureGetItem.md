# Function: secureGetItem()

> **secureGetItem**(`secureKey`): `Promise`\<`string` \| `null`\>

Defined in: [lib/secureStorage.ts:271](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/lib/secureStorage.ts#L271)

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
