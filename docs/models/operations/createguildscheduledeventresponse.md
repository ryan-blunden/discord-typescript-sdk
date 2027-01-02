# CreateGuildScheduledEventResponse

## Example Usage

```typescript
import { CreateGuildScheduledEventResponse } from "@ryan.blunden/discord-sdk/models/operations";

let value: CreateGuildScheduledEventResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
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
    description:
      "boohoo ponder anenst co-producer ack euphonium once whereas yearly",
    channelId: "<value>",
    creatorId: "<value>",
    image: "https://loremflickr.com/106/1131?lock=5144088319130694",
    scheduledStartTime: new Date("2025-03-29T11:08:07.869Z"),
    scheduledEndTime: new Date("2027-09-24T22:32:20.471Z"),
    status: 4,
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
    guildScheduledEventExceptions: [
      {
        eventId: "<value>",
        eventExceptionId: "<value>",
        scheduledStartTime: new Date("2027-02-21T02:46:13.892Z"),
        scheduledEndTime: new Date("2027-01-16T11:04:19.754Z"),
        isCanceled: false,
      },
    ],
    entityMetadata: {},
  },
};
```

## Fields

| Field                                              | Type                                               | Required                                           | Description                                        |
| -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| `headers`                                          | Record<string, *string*[]>                         | :heavy_check_mark:                                 | N/A                                                |
| `result`                                           | *operations.CreateGuildScheduledEventResponseBody* | :heavy_check_mark:                                 | N/A                                                |