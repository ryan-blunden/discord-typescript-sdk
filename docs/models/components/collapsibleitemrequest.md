# CollapsibleItemRequest

## Example Usage

```typescript
import { CollapsibleItemRequest } from "@ryan.blunden/discord-sdk/models/components";

let value: CollapsibleItemRequest = {
  label: "<value>",
  components: [],
};
```

## Fields

| Field                                           | Type                                            | Required                                        | Description                                     |
| ----------------------------------------------- | ----------------------------------------------- | ----------------------------------------------- | ----------------------------------------------- |
| `label`                                         | *string*                                        | :heavy_check_mark:                              | N/A                                             |
| `description`                                   | *string*                                        | :heavy_minus_sign:                              | N/A                                             |
| `expanded`                                      | *boolean*                                       | :heavy_minus_sign:                              | N/A                                             |
| `components`                                    | *components.CollapsibleItemRequestComponents*[] | :heavy_check_mark:                              | N/A                                             |