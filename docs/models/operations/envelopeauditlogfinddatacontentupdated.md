# EnvelopeAuditLogFindDataContentUpdated

## Example Usage

```typescript
import { EnvelopeAuditLogFindDataContentUpdated } from "@documenso/sdk-typescript/models/operations";

let value: EnvelopeAuditLogFindDataContentUpdated = {
  contentId: "<id>",
  contentType: "<value>",
  envelopeItemId: "<id>",
  changes: [
    {
      type: "PROPERTY",
      key: "<key>",
      from: true,
      to: "<value>",
    },
  ],
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `contentId`                                                              | *string*                                                                 | :heavy_check_mark:                                                       | N/A                                                                      |
| `contentType`                                                            | *string*                                                                 | :heavy_check_mark:                                                       | N/A                                                                      |
| `envelopeItemId`                                                         | *string*                                                                 | :heavy_check_mark:                                                       | N/A                                                                      |
| `changes`                                                                | [operations.ChangeProperty](../../models/operations/changeproperty.md)[] | :heavy_check_mark:                                                       | N/A                                                                      |