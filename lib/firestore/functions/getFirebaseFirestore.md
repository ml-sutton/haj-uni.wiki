# Function: getFirebaseFirestore()

> **getFirebaseFirestore**(): [`Firestore`](https://firebase.google.com/docs/reference/js/firestore_.firestore)

Defined in: [lib/firestore.ts:19](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/lib/firestore.ts#L19)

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
