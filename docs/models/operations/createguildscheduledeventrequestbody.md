# CreateGuildScheduledEventRequestBody


## Supported Types

### `components.ExternalScheduledEventCreateRequest`

```typescript
const value: components.ExternalScheduledEventCreateRequest = {
  name: "<value>",
  scheduledStartTime: new Date("2027-12-12T06:52:25.384Z"),
  privacyLevel: 2,
  entityType: 1,
  entityMetadata: {
    location: "<value>",
  },
};
```

### `components.StageScheduledEventCreateRequest`

```typescript
const value: components.StageScheduledEventCreateRequest = {
  name: "<value>",
  scheduledStartTime: new Date("2027-09-12T08:28:47.990Z"),
  privacyLevel: 2,
  entityType: 3,
};
```

### `components.VoiceScheduledEventCreateRequest`

```typescript
const value: components.VoiceScheduledEventCreateRequest = {
  name: "<value>",
  scheduledStartTime: new Date("2026-12-11T03:53:58.745Z"),
  privacyLevel: 2,
  entityType: 0,
};
```

