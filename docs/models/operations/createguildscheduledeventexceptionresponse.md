# CreateGuildScheduledEventExceptionResponse

## Example Usage

```typescript
import { CreateGuildScheduledEventExceptionResponse } from "@ryan.blunden/discord-sdk/models/operations";

let value: CreateGuildScheduledEventExceptionResponse = {
  headers: {
    "key": [],
  },
  result: {
    eventId: "<value>",
    eventExceptionId: "<value>",
    scheduledStartTime: new Date("2027-12-04T16:45:21.120Z"),
    scheduledEndTime: null,
    isCanceled: false,
  },
};
```

## Fields

| Field                                                                                                              | Type                                                                                                               | Required                                                                                                           | Description                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `headers`                                                                                                          | Record<string, *string*[]>                                                                                         | :heavy_check_mark:                                                                                                 | N/A                                                                                                                |
| `result`                                                                                                           | [components.GuildScheduledEventExceptionResponse](../../models/components/guildscheduledeventexceptionresponse.md) | :heavy_check_mark:                                                                                                 | N/A                                                                                                                |