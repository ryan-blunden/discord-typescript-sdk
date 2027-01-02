# ActionRowComponentForMessageRequestComponents


## Supported Types

### `components.ButtonComponentForMessageRequest`

```typescript
const value: components.ButtonComponentForMessageRequest = {
  type: 6,
  style: 4,
};
```

### `components.ChannelSelectComponentForMessageRequest`

```typescript
const value: components.ChannelSelectComponentForMessageRequest = {
  type: 17,
  customId: "<id>",
};
```

### `components.MentionableSelectComponentForMessageRequest`

```typescript
const value: components.MentionableSelectComponentForMessageRequest = {
  type: 17,
  customId: "<id>",
};
```

### `components.OverflowMenuComponentForMessageRequest`

```typescript
const value: components.OverflowMenuComponentForMessageRequest = {
  type: 8,
  groups: [
    {
      components: [],
    },
  ],
};
```

### `components.RoleSelectComponentForMessageRequest`

```typescript
const value: components.RoleSelectComponentForMessageRequest = {
  type: 22,
  customId: "<id>",
};
```

### `components.StringSelectComponentForMessageRequest`

```typescript
const value: components.StringSelectComponentForMessageRequest = {
  type: 17,
  customId: "<id>",
  options: [
    {
      label: "<value>",
      value: "<value>",
    },
  ],
};
```

### `components.UserSelectComponentForMessageRequest`

```typescript
const value: components.UserSelectComponentForMessageRequest = {
  type: 10,
  customId: "<id>",
};
```

