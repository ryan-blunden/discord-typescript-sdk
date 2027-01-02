# GetInviteTargetUsersJobStatusResponse

## Example Usage

```typescript
import { GetInviteTargetUsersJobStatusResponse } from "@ryan.blunden/discord-sdk/models/operations";

let value: GetInviteTargetUsersJobStatusResponse = {
  headers: {},
  result: {
    status: 1,
    totalUsers: 845345,
    processedUsers: 87804,
    createdAt: new Date("2027-08-22T20:37:40.280Z"),
    completedAt: new Date("2026-05-17T22:00:26.992Z"),
    errorMessage: "<value>",
  },
};
```

## Fields

| Field                                                                                              | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `headers`                                                                                          | Record<string, *string*[]>                                                                         | :heavy_check_mark:                                                                                 | N/A                                                                                                |
| `result`                                                                                           | [components.TargetUsersJobStatusResponse](../../models/components/targetusersjobstatusresponse.md) | :heavy_check_mark:                                                                                 | N/A                                                                                                |