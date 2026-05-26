# Function: usePharmacyMapLocation()

> **usePharmacyMapLocation**(): [`UsePharmacyMapLocationResult`](../type-aliases/UsePharmacyMapLocationResult.md)

Defined in: [hooks/usePharmacyMapLocation.ts:36](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/hooks/usePharmacyMapLocation.ts#L36)

Provides foreground location updates for the pharmacy map while mounted.

## Returns

[`UsePharmacyMapLocationResult`](../type-aliases/UsePharmacyMapLocationResult.md)

`coords` (latest fix or null), `error` message, `loading` until first fix or failure, and `batteryBlocked` when tracking stopped due to low battery.

## Remarks

Requests foreground permission only. Stops watching when battery drops below [MIN\_BATTERY\_FRACTION\_FOR\_LOCATION](../../../utils/batteryPolicy/variables/MIN_BATTERY_FRACTION_FOR_LOCATION.md) (30%). Subscription is removed on unmount.

## Example

```tsx
const { coords, error, loading, batteryBlocked } = usePharmacyMapLocation();
```
