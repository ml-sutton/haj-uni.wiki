# Function: isFirebaseConfigured()

> **isFirebaseConfigured**(): `boolean`

Defined in: [lib/firebase.ts:29](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/lib/firebase.ts#L29)

Whether the minimum Firebase client configuration is present in the environment.

## Returns

`boolean`

`true` when `apiKey`, `authDomain`, `projectId`, and `appId` are all non-empty.

## Remarks

Optional fields such as `storageBucket` are not required for auth or Firestore.
