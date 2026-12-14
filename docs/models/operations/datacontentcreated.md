# DataContentCreated

## Example Usage

```typescript
import { DataContentCreated } from "@documenso/sdk-typescript/models/operations";

let value: DataContentCreated = {
  type: "CONTENT_CREATED",
  data: {
    contentId: "<id>",
    contentType: "<value>",
    envelopeItemId: "<id>",
    contentMeta: {
      "key": "<value>",
      "key1": "<value>",
      "key2": "<value>",
    },
    dataContentId: "<id>",
  },
  id: "<id>",
  createdAt: "1732381742482",
  envelopeId: "<id>",
};
```

## Fields

| Field                                                                                                                  | Type                                                                                                                   | Required                                                                                                               | Description                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `type`                                                                                                                 | *"CONTENT_CREATED"*                                                                                                    | :heavy_check_mark:                                                                                                     | N/A                                                                                                                    |
| `data`                                                                                                                 | [operations.EnvelopeAuditLogFindDataContentCreated](../../models/operations/envelopeauditlogfinddatacontentcreated.md) | :heavy_check_mark:                                                                                                     | N/A                                                                                                                    |
| `id`                                                                                                                   | *string*                                                                                                               | :heavy_check_mark:                                                                                                     | N/A                                                                                                                    |
| `createdAt`                                                                                                            | *string*                                                                                                               | :heavy_check_mark:                                                                                                     | N/A                                                                                                                    |
| `envelopeId`                                                                                                           | *string*                                                                                                               | :heavy_check_mark:                                                                                                     | N/A                                                                                                                    |
| `name`                                                                                                                 | *string*                                                                                                               | :heavy_minus_sign:                                                                                                     | N/A                                                                                                                    |
| `email`                                                                                                                | *string*                                                                                                               | :heavy_minus_sign:                                                                                                     | N/A                                                                                                                    |
| `userId`                                                                                                               | *number*                                                                                                               | :heavy_minus_sign:                                                                                                     | N/A                                                                                                                    |
| `userAgent`                                                                                                            | *string*                                                                                                               | :heavy_minus_sign:                                                                                                     | N/A                                                                                                                    |
| `ipAddress`                                                                                                            | *string*                                                                                                               | :heavy_minus_sign:                                                                                                     | N/A                                                                                                                    |