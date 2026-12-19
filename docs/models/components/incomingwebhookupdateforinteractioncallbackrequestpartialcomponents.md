# IncomingWebhookUpdateForInteractionCallbackRequestPartialComponents


## Supported Types

### `components.ActionRowComponentForMessageRequest`

```typescript
const value: components.ActionRowComponentForMessageRequest = {
  type: 26,
  components: [
    {
      type: 10,
      customId: "<id>",
    },
  ],
};
```

### `components.CollapsibleComponentForMessageRequest`

```typescript
const value: components.CollapsibleComponentForMessageRequest = {
  type: 12,
  items: [
    {
      label: "<value>",
      components: [],
    },
  ],
};
```

### `components.ContainerComponentForMessageRequest`

```typescript
const value: components.ContainerComponentForMessageRequest = {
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

### `components.FileComponentForMessageRequest`

```typescript
const value: components.FileComponentForMessageRequest = {
  type: 19,
  file: {
    url: "https://rigid-import.com/",
  },
};
```

### `components.MediaGalleryComponentForMessageRequest`

```typescript
const value: components.MediaGalleryComponentForMessageRequest = {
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

### `components.SectionComponentForMessageRequest`

```typescript
const value: components.SectionComponentForMessageRequest = {
  type: 19,
  components: [],
  accessory: {
    type: 21,
    media: {
      url: "https://optimal-tuba.info",
    },
  },
};
```

### `components.SeparatorComponentForMessageRequest`

```typescript
const value: components.SeparatorComponentForMessageRequest = {
  type: 4,
};
```

### `components.TextDisplayComponentForMessageRequest`

```typescript
const value: components.TextDisplayComponentForMessageRequest = {
  type: 11,
  content: "<value>",
};
```

