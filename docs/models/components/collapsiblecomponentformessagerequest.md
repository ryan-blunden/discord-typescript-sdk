# CollapsibleComponentForMessageRequest

## Example Usage

```typescript
import { CollapsibleComponentForMessageRequest } from "@ryan.blunden/discord-sdk/models/components";

let value: CollapsibleComponentForMessageRequest = {
  type: 12,
  items: [
    {
      label: "<value>",
      components: [],
    },
  ],
};
```

## Fields

| Field                                                                                                                        | Type                                                                                                                         | Required                                                                                                                     | Description                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `type`                                                                                                                       | [components.CollapsibleComponentForMessageRequestType](../../models/components/collapsiblecomponentformessagerequesttype.md) | :heavy_check_mark:                                                                                                           | N/A                                                                                                                          |
| `id`                                                                                                                         | *number*                                                                                                                     | :heavy_minus_sign:                                                                                                           | N/A                                                                                                                          |
| `items`                                                                                                                      | [components.CollapsibleItemRequest](../../models/components/collapsibleitemrequest.md)[]                                     | :heavy_check_mark:                                                                                                           | N/A                                                                                                                          |