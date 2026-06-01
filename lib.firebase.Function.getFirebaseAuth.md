# Function: getFirebaseAuth()

> **getFirebaseAuth**(): `Auth`

Defined in: [lib/firebase.ts:76](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/lib/firebase.ts#L76)

Returns the singleton Firebase Auth instance for the current platform.

## Returns

`Auth`

Auth with React Native persistence on iOS/Android, or default web auth on web.

## Throws

When Firebase is not configured (via [getFirebaseApp](../wiki/lib.firebase.Function.getFirebaseApp)).

## Remarks

On native, prefers `initializeAuth` with AsyncStorage persistence; falls back to `getAuth`
if auth was already initialized (e.g. during fast refresh).
