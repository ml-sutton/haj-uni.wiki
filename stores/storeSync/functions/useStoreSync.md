# Function: useStoreSync()

> **useStoreSync**(): `void`

Defined in: [stores/storeSync.ts:20](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/storeSync.ts#L20)

Keeps the encrypted user store in sync with on-disk data while the tabs layout is mounted.

## Returns

`void`

Nothing; side effects only.

## Remarks

On mount: hydrates `user` from DB when `encryptionKey` exists but `user` is null. Then persists store → DB every [SYNC\_INTERVAL](../../databaseStore/variables/SYNC_INTERVAL.md) and when the app leaves the active foreground state. Mount only inside the tabs layout.

## Example

```tsx
export default function TabsLayout() {
  useStoreSync();
  return <Tabs />;
}
```
