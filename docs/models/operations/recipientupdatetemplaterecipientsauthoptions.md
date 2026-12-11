# RecipientUpdateTemplateRecipientsAuthOptions

## Example Usage

```typescript
import { RecipientUpdateTemplateRecipientsAuthOptions } from "@documenso/sdk-typescript/models/operations";

let value: RecipientUpdateTemplateRecipientsAuthOptions = {
  accessAuth: [
    "EXTERNAL_TWO_FACTOR_AUTH",
  ],
  actionAuth: [
    "PASSKEY",
  ],
};
```

## Fields

| Field                                                                                                                                                    | Type                                                                                                                                                     | Required                                                                                                                                                 | Description                                                                                                                                              |
| -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `accessAuth`                                                                                                                                             | [operations.RecipientUpdateTemplateRecipientsAuthOptionsAccessAuth](../../models/operations/recipientupdatetemplaterecipientsauthoptionsaccessauth.md)[] | :heavy_check_mark:                                                                                                                                       | N/A                                                                                                                                                      |
| `actionAuth`                                                                                                                                             | [operations.RecipientUpdateTemplateRecipientsAuthOptionsActionAuth](../../models/operations/recipientupdatetemplaterecipientsauthoptionsactionauth.md)[] | :heavy_check_mark:                                                                                                                                       | N/A                                                                                                                                                      |