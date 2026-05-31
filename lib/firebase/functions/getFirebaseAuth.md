# Function: getFirebaseAuth()

> **getFirebaseAuth**(): `Auth`

Defined in: [lib/firebase.ts:76](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/lib/firebase.ts#L76)

Returns the singleton Firebase Auth instance for the current platform.

## Returns

`Auth`

Auth with React Native persistence on iOS/Android, or default web auth on web.

## Throws

When Firebase is not configured (via [getFirebaseApp](getFirebaseApp.md)).

## Remarks

On native, prefers `initializeAuth` with AsyncStorage persistence; falls back to `getAuth`
if auth was already initialized (e.g. during fast refresh).
