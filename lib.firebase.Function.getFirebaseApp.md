# Function: getFirebaseApp()

> **getFirebaseApp**(): [`FirebaseApp`](https://firebase.google.com/docs/reference/js/app.firebaseapp)

Defined in: [lib/firebase.ts:50](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/lib/firebase.ts#L50)

Returns the singleton Firebase app, initializing it on first use.

## Returns

[`FirebaseApp`](https://firebase.google.com/docs/reference/js/app.firebaseapp)

The initialized [FirebaseApp](https://firebase.google.com/docs/reference/js/app.firebaseapp).

## Throws

When Firebase is not configured (see [isFirebaseConfigured](../wiki/lib.firebase.Function.isFirebaseConfigured)).

## Remarks

Reuses an existing app if `getApps()` already has entries (e.g. hot reload).
