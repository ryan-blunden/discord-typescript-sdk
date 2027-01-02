# OverflowMenuComponentForMessageRequest

## Example Usage

```typescript
import { OverflowMenuComponentForMessageRequest } from "@ryan.blunden/discord-sdk/models/components";

let value: OverflowMenuComponentForMessageRequest = {
  type: 8,
  groups: [
    {
      components: [],
    },
  ],
};
```

## Fields

| Field                                                                                                                          | Type                                                                                                                           | Required                                                                                                                       | Description                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `type`                                                                                                                         | [components.OverflowMenuComponentForMessageRequestType](../../models/components/overflowmenucomponentformessagerequesttype.md) | :heavy_check_mark:                                                                                                             | N/A                                                                                                                            |
| `id`                                                                                                                           | *number*                                                                                                                       | :heavy_minus_sign:                                                                                                             | N/A                                                                                                                            |
| `groups`                                                                                                                       | [components.OverflowMenuGroupRequest](../../models/components/overflowmenugrouprequest.md)[]                                   | :heavy_check_mark:                                                                                                             | N/A                                                                                                                            |