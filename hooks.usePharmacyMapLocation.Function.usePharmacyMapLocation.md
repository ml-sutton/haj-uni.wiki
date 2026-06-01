# Function: usePharmacyMapLocation()

> **usePharmacyMapLocation**(): [`UsePharmacyMapLocationResult`](../wiki/hooks.usePharmacyMapLocation.TypeAlias.UsePharmacyMapLocationResult)

Defined in: [hooks/usePharmacyMapLocation.ts:36](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/hooks/usePharmacyMapLocation.ts#L36)

Provides foreground location updates for the pharmacy map while mounted.

## Returns

[`UsePharmacyMapLocationResult`](../wiki/hooks.usePharmacyMapLocation.TypeAlias.UsePharmacyMapLocationResult)

`coords` (latest fix or null), `error` message, `loading` until first fix or failure, and `batteryBlocked` when tracking stopped due to low battery.

## Remarks

Requests foreground permission only. Stops watching when battery drops below [MIN\_BATTERY\_FRACTION\_FOR\_LOCATION](../wiki/utils.batteryPolicy.Variable.MIN_BATTERY_FRACTION_FOR_LOCATION) (30%). Subscription is removed on unmount.

## Example

```tsx
const { coords, error, loading, batteryBlocked } = usePharmacyMapLocation();
```
