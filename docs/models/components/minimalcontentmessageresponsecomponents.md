# MinimalContentMessageResponseComponents


## Supported Types

### `components.ActionRowComponentResponse`

```typescript
const value: components.ActionRowComponentResponse = {
  type: 4,
  id: 986061,
  components: [
    {
      type: 19,
      id: 364020,
      customId: "<id>",
      minValues: 296105,
      maxValues: 655584,
    },
  ],
};
```

### `components.CollapsibleComponentResponse`

```typescript
const value: components.CollapsibleComponentResponse = {
  id: 321123,
};
```

### `components.ContainerComponentResponse`

```typescript
const value: components.ContainerComponentResponse = {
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

### `components.FileComponentResponse`

```typescript
const value: components.FileComponentResponse = {
  type: 17,
  id: 173185,
  file: {
    id: "<value>",
    url: "https://untidy-chow.biz/",
  },
  name: "<value>",
  size: 961209,
  spoiler: true,
};
```

### `components.MediaGalleryComponentResponse`

```typescript
const value: components.MediaGalleryComponentResponse = {
  type: 12,
  id: 388742,
  items: [
    {
      media: {
        id: "<value>",
        url: "https://faint-maintainer.biz",
      },
      description: "incidentally orange homeschool wherever",
      spoiler: true,
    },
  ],
};
```

### `components.SectionComponentResponse`

```typescript
const value: components.SectionComponentResponse = {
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

### `components.SeparatorComponentResponse`

```typescript
const value: components.SeparatorComponentResponse = {
  type: 5,
  id: 766653,
  spacing: 2,
  divider: false,
};
```

### `components.TextDisplayComponentResponse`

```typescript
const value: components.TextDisplayComponentResponse = {
  type: 3,
  id: 16908,
  content: "<value>",
};
```

