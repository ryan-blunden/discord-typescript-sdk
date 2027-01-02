# ContainerComponentForMessageRequest

## Example Usage

```typescript
import { ContainerComponentForMessageRequest } from "@ryan.blunden/discord-sdk/models/components";

let value: ContainerComponentForMessageRequest = {
  type: 11,
  components: [
    {
      type: 25,
      components: [
        {
          type: 2,
          customId: "<id>",
        },
      ],
    },
  ],
};
```

## Fields

| Field                                                                                                                    | Type                                                                                                                     | Required                                                                                                                 | Description                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `type`                                                                                                                   | [components.ContainerComponentForMessageRequestType](../../models/components/containercomponentformessagerequesttype.md) | :heavy_check_mark:                                                                                                       | N/A                                                                                                                      |
| `id`                                                                                                                     | *number*                                                                                                                 | :heavy_minus_sign:                                                                                                       | N/A                                                                                                                      |
| `accentColor`                                                                                                            | *number*                                                                                                                 | :heavy_minus_sign:                                                                                                       | N/A                                                                                                                      |
| `components`                                                                                                             | *components.ContainerComponentForMessageRequestComponents*[]                                                             | :heavy_check_mark:                                                                                                       | N/A                                                                                                                      |
| `spoiler`                                                                                                                | *boolean*                                                                                                                | :heavy_minus_sign:                                                                                                       | N/A                                                                                                                      |