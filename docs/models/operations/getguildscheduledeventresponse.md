# GetGuildScheduledEventResponse

## Example Usage

```typescript
import { GetGuildScheduledEventResponse } from "@ryan.blunden/discord-sdk/models/operations";

let value: GetGuildScheduledEventResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
    ],
    "key2": [],
  },
  result: {
    id: "<value>",
    guildId: "<value>",
    name: "<value>",
    description: "coaxingly pish baggy wound narrow but firm abaft if instead",
    channelId: "<value>",
    creatorId: "<value>",
    image: "https://loremflickr.com/3162/1827?lock=1932062679932636",
    scheduledStartTime: new Date("2027-04-10T06:20:41.388Z"),
    scheduledEndTime: new Date("2027-09-05T21:52:40.985Z"),
    status: 2,
    entityType: 3,
    entityId: "<value>",
    recurrenceRule: {
      start: new Date("2025-12-19T03:12:47.379Z"),
      frequency: 3,
      interval: 174956,
      byWeekday: [
        1,
      ],
      byNWeekday: [],
      byMonth: [],
      byMonthDay: [
        733968,
        671056,
      ],
    },
    privacyLevel: 2,
    guildScheduledEventExceptions: [],
    entityMetadata: {},
  },
};
```

## Fields

| Field                                           | Type                                            | Required                                        | Description                                     |
| ----------------------------------------------- | ----------------------------------------------- | ----------------------------------------------- | ----------------------------------------------- |
| `headers`                                       | Record<string, *string*[]>                      | :heavy_check_mark:                              | N/A                                             |
| `result`                                        | *operations.GetGuildScheduledEventResponseBody* | :heavy_check_mark:                              | N/A                                             |