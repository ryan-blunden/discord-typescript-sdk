# CreateEntitlementResponse

## Example Usage

```typescript
import { CreateEntitlementResponse } from "@ryan.blunden/discord-sdk/models/operations";

let value: CreateEntitlementResponse = {
  headers: {
    "key": [],
  },
  result: {
    id: "<value>",
    skuId: "<value>",
    applicationId: "<value>",
    userId: "<value>",
    deleted: false,
    startsAt: new Date("2025-03-28T19:27:41.852Z"),
    endsAt: new Date("2026-08-21T08:51:08.827Z"),
    type: 8,
  },
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `headers`                                                                        | Record<string, *string*[]>                                                       | :heavy_check_mark:                                                               | N/A                                                                              |
| `result`                                                                         | [components.EntitlementResponse](../../models/components/entitlementresponse.md) | :heavy_check_mark:                                                               | N/A                                                                              |