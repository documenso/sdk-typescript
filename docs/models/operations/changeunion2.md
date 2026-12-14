# ChangeUnion2


## Supported Types

### `operations.ChangeDimension`

```typescript
const value: operations.ChangeDimension = {
  type: "DIMENSION",
  from: {
    width: 3148.09,
    height: 626.91,
  },
  to: {
    width: 76.63,
    height: 9050.09,
  },
};
```

### `operations.ChangePosition`

```typescript
const value: operations.ChangePosition = {
  type: "POSITION",
  from: {
    page: 6349.45,
    positionX: 9065.35,
    positionY: 5207.41,
  },
  to: {
    page: 3540.14,
    positionX: 9008.77,
    positionY: 3467.71,
  },
};
```

### `operations.ChangeGroupID`

```typescript
const value: operations.ChangeGroupID = {
  type: "GROUP_ID",
  from: "<value>",
  to: "<value>",
};
```

### `operations.ChangeExternalID`

```typescript
const value: operations.ChangeExternalID = {
  type: "EXTERNAL_ID",
  from: null,
  to: "<value>",
};
```

