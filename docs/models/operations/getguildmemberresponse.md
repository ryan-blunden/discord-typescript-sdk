# GetGuildMemberResponse

## Example Usage

```typescript
import { GetGuildMemberResponse } from "@ryan.blunden/discord-sdk/models/operations";

let value: GetGuildMemberResponse = {
  headers: {},
  result: {
    avatar: "https://picsum.photos/seed/QVLEEarqW/5/458",
    banner: "<value>",
    communicationDisabledUntil: new Date("2027-09-19T03:55:11.508Z"),
    flags: 606146,
    joinedAt: new Date("2025-12-13T07:27:26.544Z"),
    nick: "<value>",
    pending: true,
    premiumSince: new Date("2026-04-08T13:55:28.271Z"),
    roles: [],
    user: {
      id: "<value>",
      username: "Dora.Toy69",
      avatar: "https://picsum.photos/seed/pDlBtcXCMY/256/2517",
      discriminator: "<value>",
      publicFlags: 159404,
      flags: 192637,
      globalName: null,
      primaryGuild: {
        identityGuildId: "<value>",
        identityEnabled: false,
        tag: "<value>",
        badge: "<value>",
      },
    },
    mute: false,
    deaf: false,
  },
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `headers`                                                                        | Record<string, *string*[]>                                                       | :heavy_check_mark:                                                               | N/A                                                                              |
| `result`                                                                         | [components.GuildMemberResponse](../../models/components/guildmemberresponse.md) | :heavy_check_mark:                                                               | N/A                                                                              |