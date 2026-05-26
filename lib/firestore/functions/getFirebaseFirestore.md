# Function: getFirebaseFirestore()

> **getFirebaseFirestore**(): [`Firestore`](https://firebase.google.com/docs/reference/js/firestore_.firestore)

Defined in: [lib/firestore.ts:19](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/lib/firestore.ts#L19)

Returns the singleton Cloud Firestore client bound to the Firebase app.

## Returns

[`Firestore`](https://firebase.google.com/docs/reference/js/firestore_.firestore)

The initialized [Firestore](https://firebase.google.com/docs/reference/js/firestore_.firestore) instance.

## Throws

When Firebase is not configured (via [getFirebaseApp](../../firebase/functions/getFirebaseApp.md)).

## Example

```ts
const db = getFirebaseFirestore();
// use with collection(db, "users") ...
```
