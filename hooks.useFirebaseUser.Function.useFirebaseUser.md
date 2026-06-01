# Function: useFirebaseUser()

> **useFirebaseUser**(): `object`

Defined in: [hooks/useFirebaseUser.ts:16](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/hooks/useFirebaseUser.ts#L16)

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
