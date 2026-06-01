# Variable: FORCE\_ASYNC\_STORAGE\_BACKEND

> `const` **FORCE\_ASYNC\_STORAGE\_BACKEND**: `true` = `true`

Defined in: [lib/secureStorage.ts:10](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/lib/secureStorage.ts#L10)

Temporary workaround: force [secureGetItem](../wiki/lib.secureStorage.Function.secureGetItem) / [secureSetItem](../wiki/lib.secureStorage.Function.secureSetItem) to use
AsyncStorage only. See `git-issue.md` (Pixel 7a / Android SecureStore persistence).

## Remarks

Re-enable SecureStore after verifying writes on affected devices.
