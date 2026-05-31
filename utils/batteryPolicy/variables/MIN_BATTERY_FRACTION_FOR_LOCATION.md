# Variable: MIN\_BATTERY\_FRACTION\_FOR\_LOCATION

> `const` **MIN\_BATTERY\_FRACTION\_FOR\_LOCATION**: `0.3` = `0.3`

Defined in: [utils/batteryPolicy.ts:9](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/utils/batteryPolicy.ts#L9)

Minimum battery fraction (0–1) required before the pharmacy map may use device location.

## Remarks

Reduces location use on critically low battery; see [isBatteryTooLowForLocation](../functions/isBatteryTooLowForLocation.md).
