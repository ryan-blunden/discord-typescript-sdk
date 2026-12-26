# OverflowMenuGroupRequest

## Example Usage

```typescript
import { OverflowMenuGroupRequest } from "@ryan.blunden/discord-sdk/models/components";

let value: OverflowMenuGroupRequest = {
  components: [
    {
      type: 17,
      label: "<value>",
    },
  ],
};
```

## Fields

| Field                                                                                                                        | Type                                                                                                                         | Required                                                                                                                     | Description                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `label`                                                                                                                      | *string*                                                                                                                     | :heavy_minus_sign:                                                                                                           | N/A                                                                                                                          |
| `components`                                                                                                                 | [components.MenuActionItemComponentForMessageRequest](../../models/components/menuactionitemcomponentformessagerequest.md)[] | :heavy_check_mark:                                                                                                           | N/A                                                                                                                          |