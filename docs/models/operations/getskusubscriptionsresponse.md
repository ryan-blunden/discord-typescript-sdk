# GetSkuSubscriptionsResponse

## Example Usage

```typescript
import { GetSkuSubscriptionsResponse } from "@ryan.blunden/discord-sdk/models/operations";

let value: GetSkuSubscriptionsResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: [
    {
      id: "<value>",
      userId: "<value>",
      skuIds: [
        "<value 1>",
        "<value 2>",
        "<value 3>",
      ],
      renewalSkuIds: [],
      entitlementIds: [
        "<value 1>",
        "<value 2>",
        "<value 3>",
      ],
      currentPeriodStart: new Date("2025-09-13T06:28:05.391Z"),
      currentPeriodEnd: new Date("2025-07-17T00:40:29.551Z"),
      status: 0,
      canceledAt: new Date("2025-05-14T08:55:38.923Z"),
    },
  ],
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `headers`                                                                            | Record<string, *string*[]>                                                           | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `result`                                                                             | [components.SubscriptionResponse](../../models/components/subscriptionresponse.md)[] | :heavy_check_mark:                                                                   | N/A                                                                                  |