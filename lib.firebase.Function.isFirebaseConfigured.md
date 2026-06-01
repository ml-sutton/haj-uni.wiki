# Function: isFirebaseConfigured()

> **isFirebaseConfigured**(): `boolean`

Defined in: [lib/firebase.ts:29](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/lib/firebase.ts#L29)

Whether the minimum Firebase client configuration is present in the environment.

## Returns

`boolean`

`true` when `apiKey`, `authDomain`, `projectId`, and `appId` are all non-empty.

## Remarks

Optional fields such as `storageBucket` are not required for auth or Firestore.
