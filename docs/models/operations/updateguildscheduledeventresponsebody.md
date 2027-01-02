# UpdateGuildScheduledEventResponseBody

200 response for update_guild_scheduled_event


## Supported Types

### `components.ExternalScheduledEventResponse`

```typescript
const value: components.ExternalScheduledEventResponse = {
  id: "<value>",
  guildId: "<value>",
  name: "<value>",
  description: "afore whenever handful yippee winding",
  channelId: "<value>",
  creatorId: "<value>",
  image: "https://loremflickr.com/3577/1607?lock=6349866159039430",
  scheduledStartTime: new Date("2026-02-23T05:37:59.780Z"),
  scheduledEndTime: new Date("2025-02-01T06:11:54.428Z"),
  status: 1,
  entityType: 1,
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
  entityMetadata: {
    location: "<value>",
  },
};
```

### `components.StageScheduledEventResponse`

```typescript
const value: components.StageScheduledEventResponse = {
  id: "<value>",
  guildId: "<value>",
  name: "<value>",
  description: "mid porter however fatally now phooey extremely",
  channelId: "<value>",
  creatorId: "<value>",
  image: "https://picsum.photos/seed/FTjF1LIvDF/3111/3057",
  scheduledStartTime: new Date("2025-09-16T01:01:27.277Z"),
  scheduledEndTime: new Date("2025-04-15T22:54:43.075Z"),
  status: 2,
  entityType: 2,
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
};
```

### `components.VoiceScheduledEventResponse`

```typescript
const value: components.VoiceScheduledEventResponse = {
  id: "<value>",
  guildId: "<value>",
  name: "<value>",
  description: null,
  channelId: "<value>",
  creatorId: "<value>",
  image: null,
  scheduledStartTime: new Date("2026-10-29T03:52:57.304Z"),
  scheduledEndTime: null,
  status: 3,
  entityType: 2,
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
};
```

