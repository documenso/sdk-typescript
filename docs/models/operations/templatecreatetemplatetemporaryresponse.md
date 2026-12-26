# TemplateCreateTemplateTemporaryResponse

Successful response

## Example Usage

```typescript
import { TemplateCreateTemplateTemporaryResponse } from "@documenso/sdk-typescript/models/operations";

let value: TemplateCreateTemplateTemporaryResponse = {
  template: {
    type: "ORGANISATION",
    visibility: "MANAGER_AND_ABOVE",
    id: 6302.86,
    externalId: "<id>",
    title: "<value>",
    userId: 7083.99,
    teamId: 1555.46,
    authOptions: {
      globalAccessAuth: [],
      globalActionAuth: [],
    },
    createdAt: "1735365426728",
    updatedAt: "1735677554870",
    publicTitle: "<value>",
    publicDescription: "<value>",
    folderId: "<id>",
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
    directLink: null,
    user: {
      id: 2012.56,
      name: "<value>",
      email: "Domenica.DuBuque@hotmail.com",
    },
    recipients: [],
    fields: [
      {
        envelopeId: "<id>",
        envelopeItemId: "<id>",
        type: "FREE_SIGNATURE",
        id: 3408.88,
        secondaryId: "<id>",
        recipientId: 6489.9,
        page: 9528.83,
        positionX: "<value>",
        positionY: "<value>",
        width: "<value>",
        height: "<value>",
        customText: "<value>",
        inserted: false,
        fieldMeta: {
          fontSize: 12,
          overflow: "auto",
          type: "date",
        },
        groupId: "<id>",
        externalId: "<id>",
      },
    ],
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
  },
  uploadUrl: "https://graceful-meadow.net/",
};
```

## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `template`                                                 | [operations.Template](../../models/operations/template.md) | :heavy_check_mark:                                         | N/A                                                        |
| `uploadUrl`                                                | *string*                                                   | :heavy_check_mark:                                         | N/A                                                        |