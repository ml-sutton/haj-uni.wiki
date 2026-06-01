# Function: migrateLegacyStorage()

> **migrateLegacyStorage**(): `Promise`\<`void`\>

Defined in: [lib/secureStorage.ts:289](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/lib/secureStorage.ts#L289)

Eagerly migrates all known [SecureStorageKeys](../wiki/lib.secureStorage.Variable.SecureStorageKeys) from legacy AsyncStorage.

## Returns

`Promise`\<`void`\>

## Remarks

Call once at app start so subsequent reads do not hit legacy paths on the critical path.
