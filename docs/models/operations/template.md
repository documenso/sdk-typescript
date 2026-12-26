# Template

## Example Usage

```typescript
import { Template } from "@documenso/sdk-typescript/models/operations";

let value: Template = {
  type: "PRIVATE",
  visibility: "EVERYONE",
  id: 284.99,
  externalId: "<id>",
  title: "<value>",
  userId: 9079.13,
  teamId: 6126.29,
  authOptions: {
    globalAccessAuth: [],
    globalActionAuth: [],
  },
  createdAt: "1706149971951",
  updatedAt: "1735654227391",
  publicTitle: "<value>",
  publicDescription: "<value>",
  folderId: null,
  envelopeId: "<id>",
  templateDocumentData: {
    type: "S3_PATH",
    id: "<id>",
    data: "<value>",
    initialData: "<value>",
    envelopeItemId: "<id>",
  },
  templateMeta: {
    id: "<id>",
    subject: "<value>",
    message: "<value>",
    timezone: "America/Anchorage",
    dateFormat: "<value>",
    signingOrder: "PARALLEL",
    typedSignatureEnabled: false,
    uploadSignatureEnabled: true,
    drawSignatureEnabled: false,
    allowDictateNextSigner: false,
    allowDocumentRejection: true,
    distributionMethod: "EMAIL",
    redirectUrl: "https://lovable-tennis.name/",
    language: "<value>",
    emailSettings: {},
    emailId: null,
    emailReplyTo: "<value>",
    templateId: 9940.22,
  },
  directLink: {
    id: "<id>",
    envelopeId: "<id>",
    token: "<value>",
    createdAt: "1713319018002",
    enabled: true,
    directTemplateRecipientId: 4407.15,
    templateId: 7492.04,
  },
  user: {
    id: 2012.56,
    name: "<value>",
    email: "Domenica.DuBuque@hotmail.com",
  },
  recipients: [
    {
      envelopeId: "<id>",
      role: "ASSISTANT",
      readStatus: "OPENED",
      signingStatus: "SIGNED",
      sendStatus: "NOT_SENT",
      id: 1921.91,
      email: "Ruby23@gmail.com",
      name: "<value>",
      token: "<value>",
      documentDeletedAt: "<value>",
      expired: "<value>",
      expiresAt: "1755058756754",
      expirationNotifiedAt: "<value>",
      signedAt: "<value>",
      authOptions: {
        accessAuth: [
          "ACCOUNT",
        ],
        actionAuth: [
          "PASSKEY",
        ],
      },
      signingOrder: 135.48,
      rejectionReason: null,
    },
  ],
  fields: [],
  folder: {
    id: "<id>",
    name: "<value>",
    type: "DOCUMENT",
    visibility: "ADMIN",
    userId: 9120.37,
    teamId: 5757.17,
    pinned: true,
    parentId: null,
    createdAt: "1729360187536",
    updatedAt: "1735634686334",
  },
  envelopeItems: [
    {
      id: "<id>",
      envelopeId: "<id>",
    },
  ],
};
```

## Fields

| Field                                                                                                                                            | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `type`                                                                                                                                           | [operations.TemplateCreateTemplateTemporaryTypeResponseEnum](../../models/operations/templatecreatetemplatetemporarytyperesponseenum.md)         | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `visibility`                                                                                                                                     | [operations.TemplateCreateTemplateTemporaryVisibilityResponse](../../models/operations/templatecreatetemplatetemporaryvisibilityresponse.md)     | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `id`                                                                                                                                             | *number*                                                                                                                                         | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `externalId`                                                                                                                                     | *string*                                                                                                                                         | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `title`                                                                                                                                          | *string*                                                                                                                                         | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `userId`                                                                                                                                         | *number*                                                                                                                                         | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `teamId`                                                                                                                                         | *number*                                                                                                                                         | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `authOptions`                                                                                                                                    | [operations.TemplateCreateTemplateTemporaryAuthOptions](../../models/operations/templatecreatetemplatetemporaryauthoptions.md)                   | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `createdAt`                                                                                                                                      | *string*                                                                                                                                         | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `updatedAt`                                                                                                                                      | *string*                                                                                                                                         | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `publicTitle`                                                                                                                                    | *string*                                                                                                                                         | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `publicDescription`                                                                                                                              | *string*                                                                                                                                         | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `folderId`                                                                                                                                       | *string*                                                                                                                                         | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `envelopeId`                                                                                                                                     | *string*                                                                                                                                         | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `templateDocumentDataId`                                                                                                                         | *string*                                                                                                                                         | :heavy_minus_sign:                                                                                                                               | N/A                                                                                                                                              |
| `templateDocumentData`                                                                                                                           | [operations.TemplateCreateTemplateTemporaryTemplateDocumentData](../../models/operations/templatecreatetemplatetemporarytemplatedocumentdata.md) | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `templateMeta`                                                                                                                                   | [operations.TemplateCreateTemplateTemporaryTemplateMeta](../../models/operations/templatecreatetemplatetemporarytemplatemeta.md)                 | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `directLink`                                                                                                                                     | [operations.TemplateCreateTemplateTemporaryDirectLink](../../models/operations/templatecreatetemplatetemporarydirectlink.md)                     | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `user`                                                                                                                                           | [operations.TemplateCreateTemplateTemporaryUser](../../models/operations/templatecreatetemplatetemporaryuser.md)                                 | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `recipients`                                                                                                                                     | [operations.TemplateCreateTemplateTemporaryRecipient](../../models/operations/templatecreatetemplatetemporaryrecipient.md)[]                     | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `fields`                                                                                                                                         | [operations.TemplateCreateTemplateTemporaryField](../../models/operations/templatecreatetemplatetemporaryfield.md)[]                             | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `folder`                                                                                                                                         | [operations.TemplateCreateTemplateTemporaryFolder](../../models/operations/templatecreatetemplatetemporaryfolder.md)                             | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `envelopeItems`                                                                                                                                  | [operations.TemplateCreateTemplateTemporaryEnvelopeItem](../../models/operations/templatecreatetemplatetemporaryenvelopeitem.md)[]               | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |