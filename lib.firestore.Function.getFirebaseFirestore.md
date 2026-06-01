# Function: getFirebaseFirestore()

> **getFirebaseFirestore**(): [`Firestore`](https://firebase.google.com/docs/reference/js/firestore_.firestore)

Defined in: [lib/firestore.ts:19](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/lib/firestore.ts#L19)

Returns the singleton Cloud Firestore client bound to the Firebase app.

## Returns

[`Firestore`](https://firebase.google.com/docs/reference/js/firestore_.firestore)

The initialized [Firestore](https://firebase.google.com/docs/reference/js/firestore_.firestore) instance.

## Throws

When Firebase is not configured (via [getFirebaseApp](../wiki/lib.firebase.Function.getFirebaseApp)).

## Example

```ts
const db = getFirebaseFirestore();
// use with collection(db, "users") ...
```
