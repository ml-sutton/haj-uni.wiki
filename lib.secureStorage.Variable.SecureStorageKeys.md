# Variable: SecureStorageKeys

> `const` **SecureStorageKeys**: `object`

Defined in: [lib/secureStorage.ts:25](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/lib/secureStorage.ts#L25)

Canonical SecureStore / AsyncStorage keys for app secrets and database blobs.

## Type Declaration

### authPolicy

> `readonly` **authPolicy**: `"haj_auth_policy"` = `"haj_auth_policy"`

### encrypted

> `readonly` **encrypted**: `"haj_database_encrypted"` = `"haj_database_encrypted"`

### failedPinAttempts

> `readonly` **failedPinAttempts**: `"haj_auth_failed_pin_attempts"` = `"haj_auth_failed_pin_attempts"`

### safe

> `readonly` **safe**: `"haj_database_safe"` = `"haj_database_safe"`

### salt

> `readonly` **salt**: `"haj_database_salt"` = `"haj_database_salt"`

### wrappedMasterMnemonic

> `readonly` **wrappedMasterMnemonic**: `"haj_database_wrapped_master_mnemonic"` = `"haj_database_wrapped_master_mnemonic"`

### wrappedMasterPin

> `readonly` **wrappedMasterPin**: `"haj_database_wrapped_master_pin"` = `"haj_database_wrapped_master_pin"`

## Remarks

Keys must match `[A-Za-z0-9._-]` per SecureStore constraints. Use only these constants
when reading or writing sensitive data so migration and multi-remove stay consistent.
