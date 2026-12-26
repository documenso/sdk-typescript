# EnvelopeGetResponse

Successful response

## Example Usage

```typescript
import { EnvelopeGetResponse } from "@documenso/sdk-typescript/models/operations";

let value: EnvelopeGetResponse = {
  internalVersion: 4042.29,
  type: "TEMPLATE",
  status: "PENDING",
  source: "DOCUMENT",
  visibility: "EVERYONE",
  templateType: "PRIVATE",
  id: "<id>",
  secondaryId: "<id>",
  externalId: "<id>",
  createdAt: "1719391654079",
  updatedAt: "1735620141093",
  completedAt: "<value>",
  deletedAt: null,
  title: "<value>",
  authOptions: {
    globalAccessAuth: [
      "EXTERNAL_TWO_FACTOR_AUTH",
    ],
    globalActionAuth: [
      "TWO_FACTOR_AUTH",
    ],
  },
  formValues: {},
  publicTitle: "<value>",
  publicDescription: "<value>",
  userId: 5185.73,
  teamId: 2295.93,
  folderId: null,
  templateId: 278.8,
  documentMeta: {
    signingOrder: "PARALLEL",
    distributionMethod: "EMAIL",
    id: "<id>",
    subject: "<value>",
    message: "<value>",
    timezone: "America/Phoenix",
    dateFormat: "<value>",
    redirectUrl: "https://haunting-fork.biz/",
    typedSignatureEnabled: false,
    uploadSignatureEnabled: true,
    drawSignatureEnabled: false,
    allowDictateNextSigner: true,
    allowDocumentRejection: false,
    language: "<value>",
    emailSettings: null,
    emailId: "<id>",
    emailReplyTo: "<value>",
    envelopeExpirationPeriod: {
      unit: "day",
      amount: 353025,
    },
  },
  recipients: [],
  fields: [],
  contents: [
    {
      id: "<id>",
      envelopeId: "<id>",
      envelopeItemId: "<id>",
      contentMeta: {
        page: 805174,
        zIndex: 0,
        type: "line",
        x1: 2629.05,
        y1: 3860.07,
        x2: 1761.29,
        y2: 2095.1,
        strokeWidth: 1,
        strokeColor: "#000000",
        strokeStyle: "solid",
      },
      dataContentId: "<id>",
    },
  ],
  envelopeItems: [
    {
      envelopeId: "<id>",
      documentDataId: "<id>",
      id: "<id>",
      title: "<value>",
      order: 6893.47,
    },
  ],
  directLink: {
    directTemplateRecipientId: 6378.63,
    enabled: false,
    id: "<id>",
    token: "<value>",
  },
  team: {
    id: 6586.11,
    url: "https://sizzling-grandpa.biz",
  },
  user: {
    id: 8865.64,
    name: "<value>",
    email: "Amani27@yahoo.com",
  },
};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `internalVersion`                                                                          | *number*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `type`                                                                                     | [operations.EnvelopeGetTypeEnum](../../models/operations/envelopegettypeenum.md)           | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `status`                                                                                   | [operations.EnvelopeGetStatus](../../models/operations/envelopegetstatus.md)               | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `source`                                                                                   | [operations.EnvelopeGetSource](../../models/operations/envelopegetsource.md)               | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `visibility`                                                                               | [operations.EnvelopeGetVisibility](../../models/operations/envelopegetvisibility.md)       | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `templateType`                                                                             | [operations.EnvelopeGetTemplateType](../../models/operations/envelopegettemplatetype.md)   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `id`                                                                                       | *string*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `secondaryId`                                                                              | *string*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `externalId`                                                                               | *string*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `createdAt`                                                                                | *string*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `updatedAt`                                                                                | *string*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `completedAt`                                                                              | *string*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `deletedAt`                                                                                | *string*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `title`                                                                                    | *string*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `authOptions`                                                                              | [operations.EnvelopeGetAuthOptions](../../models/operations/envelopegetauthoptions.md)     | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `formValues`                                                                               | Record<string, *operations.EnvelopeGetFormValues*>                                         | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `publicTitle`                                                                              | *string*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `publicDescription`                                                                        | *string*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `userId`                                                                                   | *number*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `teamId`                                                                                   | *number*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `folderId`                                                                                 | *string*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `templateId`                                                                               | *number*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `documentMeta`                                                                             | [operations.EnvelopeGetDocumentMeta](../../models/operations/envelopegetdocumentmeta.md)   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `recipients`                                                                               | [operations.EnvelopeGetRecipient](../../models/operations/envelopegetrecipient.md)[]       | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `fields`                                                                                   | [operations.EnvelopeGetField](../../models/operations/envelopegetfield.md)[]               | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `contents`                                                                                 | [operations.EnvelopeGetContent](../../models/operations/envelopegetcontent.md)[]           | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `envelopeItems`                                                                            | [operations.EnvelopeGetEnvelopeItem](../../models/operations/envelopegetenvelopeitem.md)[] | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `directLink`                                                                               | [operations.EnvelopeGetDirectLink](../../models/operations/envelopegetdirectlink.md)       | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `team`                                                                                     | [operations.EnvelopeGetTeam](../../models/operations/envelopegetteam.md)                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `user`                                                                                     | [operations.EnvelopeGetUser](../../models/operations/envelopegetuser.md)                   | :heavy_check_mark:                                                                         | N/A                                                                                        |