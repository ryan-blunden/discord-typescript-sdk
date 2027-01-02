# ListPrivateArchivedThreadsResponse

## Example Usage

```typescript
import { ListPrivateArchivedThreadsResponse } from "@ryan.blunden/discord-sdk/models/operations";

let value: ListPrivateArchivedThreadsResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    threads: [
      {
        id: "<value>",
        type: 12,
        flags: 208413,
        guildId: "<value>",
        name: "<value>",
        ownerId: "<value>",
        threadMetadata: {
          archived: true,
          archiveTimestamp: new Date("2027-11-25T20:57:55.901Z"),
          autoArchiveDuration: 4320,
          locked: true,
        },
        messageCount: 861725,
        memberCount: 120176,
        totalMessageSent: 694491,
      },
    ],
    members: [
      {
        id: "<value>",
        userId: "<value>",
        joinTimestamp: new Date("2025-02-27T20:54:23.609Z"),
        flags: 189669,
      },
    ],
    hasMore: false,
  },
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `headers`                                                                | Record<string, *string*[]>                                               | :heavy_check_mark:                                                       | N/A                                                                      |
| `result`                                                                 | [components.ThreadsResponse](../../models/components/threadsresponse.md) | :heavy_check_mark:                                                       | N/A                                                                      |