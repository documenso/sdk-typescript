# EnvelopeAuditLogFindDataContentCreated

## Example Usage

```typescript
import { EnvelopeAuditLogFindDataContentCreated } from "@documenso/sdk-typescript/models/operations";

let value: EnvelopeAuditLogFindDataContentCreated = {
  contentId: "<id>",
  contentType: "<value>",
  envelopeItemId: "<id>",
  contentMeta: {
    "key": "<value>",
    "key1": "<value>",
  },
  dataContentId: "<id>",
};
```

## Fields

| Field                 | Type                  | Required              | Description           |
| --------------------- | --------------------- | --------------------- | --------------------- |
| `contentId`           | *string*              | :heavy_check_mark:    | N/A                   |
| `contentType`         | *string*              | :heavy_check_mark:    | N/A                   |
| `envelopeItemId`      | *string*              | :heavy_check_mark:    | N/A                   |
| `contentMeta`         | Record<string, *any*> | :heavy_check_mark:    | N/A                   |
| `dataContentId`       | *string*              | :heavy_check_mark:    | N/A                   |