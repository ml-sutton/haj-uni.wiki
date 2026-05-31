# Function: secureSetItem()

> **secureSetItem**(`secureKey`, `value`): `Promise`\<`void`\>

Defined in: [lib/secureStorage.ts:248](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/lib/secureStorage.ts#L248)

Writes a value to secure storage and clears any legacy AsyncStorage copy for that key.

## Parameters

### secureKey

`string`

Key from [SecureStorageKeys](../variables/SecureStorageKeys.md).

### value

`string`

String to store (encrypted payloads may be large and will be chunked on Android).

## Returns

`Promise`\<`void`\>
