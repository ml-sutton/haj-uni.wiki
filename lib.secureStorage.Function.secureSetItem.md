# Function: secureSetItem()

> **secureSetItem**(`secureKey`, `value`): `Promise`\<`void`\>

Defined in: [lib/secureStorage.ts:248](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/lib/secureStorage.ts#L248)

Writes a value to secure storage and clears any legacy AsyncStorage copy for that key.

## Parameters

### secureKey

`string`

Key from [SecureStorageKeys](../wiki/lib.secureStorage.Variable.SecureStorageKeys).

### value

`string`

String to store (encrypted payloads may be large and will be chunked on Android).

## Returns

`Promise`\<`void`\>
