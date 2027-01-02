# ContainerComponentResponse

## Example Usage

```typescript
import { ContainerComponentResponse } from "@ryan.blunden/discord-sdk/models/components";

let value: ContainerComponentResponse = {
  type: 28,
  id: 398043,
  accentColor: 54599,
  components: [
    {
      type: 8,
      id: 388461,
      components: [
        {
          type: 5,
          id: 579931,
          content: "<value>",
        },
      ],
      accessory: {
        type: 11,
        id: 448986,
        style: 1,
      },
    },
  ],
  spoiler: false,
};
```

## Fields

| Field                                                                                                  | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `type`                                                                                                 | [components.ContainerComponentResponseType](../../models/components/containercomponentresponsetype.md) | :heavy_check_mark:                                                                                     | N/A                                                                                                    |
| `id`                                                                                                   | *number*                                                                                               | :heavy_check_mark:                                                                                     | N/A                                                                                                    |
| `accentColor`                                                                                          | *number*                                                                                               | :heavy_check_mark:                                                                                     | N/A                                                                                                    |
| `components`                                                                                           | *components.ContainerComponentResponseComponents*[]                                                    | :heavy_check_mark:                                                                                     | N/A                                                                                                    |
| `spoiler`                                                                                              | *boolean*                                                                                              | :heavy_check_mark:                                                                                     | N/A                                                                                                    |