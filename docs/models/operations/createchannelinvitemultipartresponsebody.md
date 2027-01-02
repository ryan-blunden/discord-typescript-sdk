# CreateChannelInviteMultipartResponseBody

200 response for create_channel_invite


## Supported Types

### `components.FriendInviteResponse`

```typescript
const value: components.FriendInviteResponse = {
  type: 1,
  code: "<value>",
  expiresAt: new Date("2025-10-13T21:11:11.252Z"),
  channel: {
    id: "<value>",
    type: 4,
    name: "<value>",
  },
};
```

### `components.GroupDMInviteResponse`

```typescript
const value: components.GroupDMInviteResponse = {
  type: 0,
  code: "<value>",
  expiresAt: new Date("2027-10-24T03:58:41.151Z"),
  channel: {
    id: "<value>",
    type: 4,
    name: "<value>",
  },
};
```

### `components.GuildInviteResponse`

```typescript
const value: components.GuildInviteResponse = {
  type: 0,
  code: "<value>",
  expiresAt: new Date("2025-03-19T19:31:20.196Z"),
  guild: {
    id: "<value>",
    name: "<value>",
    splash: "<value>",
    banner: null,
    description:
      "spattering agitated over victoriously stack ew in absent which brr",
    icon: "<value>",
    features: [
      "DEVELOPER_SUPPORT_SERVER",
    ],
    verificationLevel: 4,
    vanityUrlCode: null,
    nsfwLevel: 0,
    nsfw: null,
    premiumSubscriptionCount: 325878,
  },
  guildId: "<value>",
  channel: {
    id: "<value>",
    type: 4,
    name: "<value>",
  },
};
```

