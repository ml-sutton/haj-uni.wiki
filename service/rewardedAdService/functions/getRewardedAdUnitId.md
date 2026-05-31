# Function: getRewardedAdUnitId()

> **getRewardedAdUnitId**(`options?`): `string`

Defined in: [service/rewardedAdService.ts:40](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/service/rewardedAdService.ts#L40)

Resolves the rewarded ad unit id from environment configuration.

Falls back to Google's platform-specific rewarded test unit when unset or
when a known banner test id was configured by mistake.

## Parameters

### options?

[`RewardedAdUnitIdOptions`](../type-aliases/RewardedAdUnitIdOptions.md) = `{}`

## Returns

`string`
