# Function: migrateLegacyStorage()

> **migrateLegacyStorage**(): `Promise`\<`void`\>

Defined in: [lib/secureStorage.ts:289](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/lib/secureStorage.ts#L289)

Eagerly migrates all known [SecureStorageKeys](../variables/SecureStorageKeys.md) from legacy AsyncStorage.

## Returns

`Promise`\<`void`\>

## Remarks

Call once at app start so subsequent reads do not hit legacy paths on the critical path.
