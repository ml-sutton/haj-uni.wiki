# Function: migrateLegacyStorage()

> **migrateLegacyStorage**(): `Promise`\<`void`\>

Defined in: [lib/secureStorage.ts:289](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/lib/secureStorage.ts#L289)

Eagerly migrates all known [SecureStorageKeys](../variables/SecureStorageKeys.md) from legacy AsyncStorage.

## Returns

`Promise`\<`void`\>

## Remarks

Call once at app start so subsequent reads do not hit legacy paths on the critical path.
