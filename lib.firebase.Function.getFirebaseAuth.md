# Function: getFirebaseAuth()

> **getFirebaseAuth**(): `Auth`

Defined in: [lib/firebase.ts:76](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/lib/firebase.ts#L76)

Returns the singleton Firebase Auth instance for the current platform.

## Returns

`Auth`

Auth with React Native persistence on iOS/Android, or default web auth on web.

## Throws

When Firebase is not configured (via [getFirebaseApp](../wiki/lib.firebase.Function.getFirebaseApp)).

## Remarks

On native, prefers `initializeAuth` with AsyncStorage persistence; falls back to `getAuth`
if auth was already initialized (e.g. during fast refresh).
