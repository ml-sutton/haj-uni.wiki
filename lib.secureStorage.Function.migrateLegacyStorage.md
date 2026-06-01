# Function: migrateLegacyStorage()

> **migrateLegacyStorage**(): `Promise`\<`void`\>

Defined in: [lib/secureStorage.ts:351](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/lib/secureStorage.ts#L351)

Eagerly migrates all known [SecureStorageKeys](../wiki/lib.secureStorage.Variable.SecureStorageKeys) from legacy AsyncStorage.

## Returns

`Promise`\<`void`\>

## Remarks

Call once at app start so subsequent reads do not hit legacy paths on the critical path.
