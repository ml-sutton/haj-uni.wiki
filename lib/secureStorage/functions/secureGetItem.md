# Function: secureGetItem()

> **secureGetItem**(`secureKey`): `Promise`\<`string` \| `null`\>

Defined in: [lib/secureStorage.ts:227](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/lib/secureStorage.ts#L227)

Reads a value from secure storage, migrating legacy AsyncStorage on first access.

## Parameters

### secureKey

`string`

Key from [SecureStorageKeys](../variables/SecureStorageKeys.md) or another allowed secure key.

## Returns

`Promise`\<`string` \| `null`\>

Stored string, or `null` if the key has never been set.

## Remarks

On devices without SecureStore, falls back to AsyncStorage and normalizes legacy paths.
