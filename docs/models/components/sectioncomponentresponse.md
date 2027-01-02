# SectionComponentResponse

## Example Usage

```typescript
import { SectionComponentResponse } from "@ryan.blunden/discord-sdk/models/components";

let value: SectionComponentResponse = {
  type: 18,
  id: 713017,
  components: [
    {
      type: 5,
      id: 579931,
      content: "<value>",
    },
  ],
  accessory: {
    type: 24,
    id: 836492,
    media: {
      id: "<value>",
      url: "https://faint-maintainer.biz",
    },
    description:
      "rewrite obediently unabashedly shovel apud wallaby fooey smog",
    spoiler: false,
  },
};
```

## Fields

| Field                                                                                                | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `type`                                                                                               | [components.SectionComponentResponseType](../../models/components/sectioncomponentresponsetype.md)   | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `id`                                                                                                 | *number*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `components`                                                                                         | [components.TextDisplayComponentResponse](../../models/components/textdisplaycomponentresponse.md)[] | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `accessory`                                                                                          | *components.Accessory*                                                                               | :heavy_check_mark:                                                                                   | N/A                                                                                                  |