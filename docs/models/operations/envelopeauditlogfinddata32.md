# EnvelopeAuditLogFindData32

## Example Usage

```typescript
import { EnvelopeAuditLogFindData32 } from "@documenso/sdk-typescript/models/operations";

let value: EnvelopeAuditLogFindData32 = {
  fieldId: "<id>",
  fieldRecipientEmail: "<value>",
  fieldRecipientId: 3907.49,
  fieldType: "<value>",
  changes: [
    {
      type: "EXTERNAL_ID",
      from: null,
      to: "<value>",
    },
  ],
};
```

## Fields

| Field                       | Type                        | Required                    | Description                 |
| --------------------------- | --------------------------- | --------------------------- | --------------------------- |
| `fieldId`                   | *string*                    | :heavy_check_mark:          | N/A                         |
| `fieldRecipientEmail`       | *string*                    | :heavy_check_mark:          | N/A                         |
| `fieldRecipientId`          | *number*                    | :heavy_check_mark:          | N/A                         |
| `fieldType`                 | *string*                    | :heavy_check_mark:          | N/A                         |
| `changes`                   | *operations.ChangeUnion2*[] | :heavy_check_mark:          | N/A                         |