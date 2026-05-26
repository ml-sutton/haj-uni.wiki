# Function: getFirebaseApp()

> **getFirebaseApp**(): [`FirebaseApp`](https://firebase.google.com/docs/reference/js/app.firebaseapp)

Defined in: [lib/firebase.ts:50](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/lib/firebase.ts#L50)

Returns the singleton Firebase app, initializing it on first use.

## Returns

[`FirebaseApp`](https://firebase.google.com/docs/reference/js/app.firebaseapp)

The initialized [FirebaseApp](https://firebase.google.com/docs/reference/js/app.firebaseapp).

## Throws

When Firebase is not configured (see [isFirebaseConfigured](isFirebaseConfigured.md)).

## Remarks

Reuses an existing app if `getApps()` already has entries (e.g. hot reload).
