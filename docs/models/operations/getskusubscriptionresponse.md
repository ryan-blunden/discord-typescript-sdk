# GetSkuSubscriptionResponse

## Example Usage

```typescript
import { GetSkuSubscriptionResponse } from "@ryan.blunden/discord-sdk/models/operations";

let value: GetSkuSubscriptionResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
  },
  result: {
    id: "<value>",
    userId: "<value>",
    skuIds: [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    renewalSkuIds: [
      "<value 1>",
    ],
    entitlementIds: [],
    currentPeriodStart: new Date("2025-01-27T15:07:51.654Z"),
    currentPeriodEnd: new Date("2027-07-05T00:01:07.975Z"),
    status: 0,
    canceledAt: new Date("2027-01-10T11:13:26.768Z"),
  },
};
```

## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `headers`                                                                          | Record<string, *string*[]>                                                         | :heavy_check_mark:                                                                 | N/A                                                                                |
| `result`                                                                           | [components.SubscriptionResponse](../../models/components/subscriptionresponse.md) | :heavy_check_mark:                                                                 | N/A                                                                                |