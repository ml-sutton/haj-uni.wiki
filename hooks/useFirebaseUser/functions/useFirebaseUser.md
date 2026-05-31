# Function: useFirebaseUser()

> **useFirebaseUser**(): `object`

Defined in: [hooks/useFirebaseUser.ts:16](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/hooks/useFirebaseUser.ts#L16)

Subscribes to Firebase Authentication state for cloud backup sign-in UI.

## Returns

`object`

`user` (Firebase `User` or null), `loading` until the first auth event, and `isSignedIn`.

### isSignedIn

> **isSignedIn**: `boolean`

### loading

> **loading**: `boolean`

### user

> **user**: `User` \| `null`

## Remarks

When Firebase is not configured, `loading` becomes false immediately and `user` stays null.

## Example

```tsx
const { user, loading, isSignedIn } = useFirebaseUser();
if (loading) return <Spinner />;
```
