# ModalInteractionCallbackRequestDataComponents


## Supported Types

### `components.ActionRowComponentForModalRequest`

```typescript
const value: components.ActionRowComponentForModalRequest = {
  type: 18,
  components: [
    {
      type: 8,
      customId: "<id>",
      style: 2,
    },
  ],
};
```

### `components.LabelComponentForModalRequest`

```typescript
const value: components.LabelComponentForModalRequest = {
  type: 18,
  label: "<value>",
  component: {
    type: 4,
    customId: "<id>",
  },
};
```

### `components.TextDisplayComponentForModalRequest`

```typescript
const value: components.TextDisplayComponentForModalRequest = {
  type: 28,
  content: "<value>",
};
```

