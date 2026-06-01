# Function: useStoreSync()

> **useStoreSync**(): `void`

Defined in: [stores/storeSync.ts:20](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/stores/storeSync.ts#L20)

Keeps the encrypted user store in sync with on-disk data while the tabs layout is mounted.

## Returns

`void`

Nothing; side effects only.

## Remarks

On mount: hydrates `user` from DB when `encryptionKey` exists but `user` is null. Then persists store → DB every [SYNC\_INTERVAL](../wiki/stores.databaseStore.Variable.SYNC_INTERVAL) and when the app leaves the active foreground state. Mount only inside the tabs layout.

## Example

```tsx
export default function TabsLayout() {
  useStoreSync();
  return <Tabs />;
}
```
