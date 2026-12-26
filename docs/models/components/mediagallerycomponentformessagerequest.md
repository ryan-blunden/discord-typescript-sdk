# MediaGalleryComponentForMessageRequest

## Example Usage

```typescript
import { MediaGalleryComponentForMessageRequest } from "@ryan.blunden/discord-sdk/models/components";

let value: MediaGalleryComponentForMessageRequest = {
  type: 10,
  items: [
    {
      media: {
        url: "https://optimal-tuba.info",
      },
    },
  ],
};
```

## Fields

| Field                                                                                                                          | Type                                                                                                                           | Required                                                                                                                       | Description                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `type`                                                                                                                         | [components.MediaGalleryComponentForMessageRequestType](../../models/components/mediagallerycomponentformessagerequesttype.md) | :heavy_check_mark:                                                                                                             | N/A                                                                                                                            |
| `id`                                                                                                                           | *number*                                                                                                                       | :heavy_minus_sign:                                                                                                             | N/A                                                                                                                            |
| `items`                                                                                                                        | [components.MediaGalleryItemForMessageRequest](../../models/components/mediagalleryitemformessagerequest.md)[]                 | :heavy_check_mark:                                                                                                             | N/A                                                                                                                            |