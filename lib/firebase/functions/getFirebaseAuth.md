# Function: getFirebaseAuth()

> **getFirebaseAuth**(): `Auth`

Defined in: [lib/firebase.ts:76](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/lib/firebase.ts#L76)

Returns the singleton Firebase Auth instance for the current platform.

## Returns

`Auth`

Auth with React Native persistence on iOS/Android, or default web auth on web.

## Throws

When Firebase is not configured (via [getFirebaseApp](getFirebaseApp.md)).

## Remarks

On native, prefers `initializeAuth` with AsyncStorage persistence; falls back to `getAuth`
if auth was already initialized (e.g. during fast refresh).
