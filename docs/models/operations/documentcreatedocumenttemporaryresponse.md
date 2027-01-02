# DocumentCreateDocumentTemporaryResponse

Successful response

## Example Usage

```typescript
import { DocumentCreateDocumentTemporaryResponse } from "@documenso/sdk-typescript/models/operations";

let value: DocumentCreateDocumentTemporaryResponse = {
  document: {
    visibility: "ADMIN",
    status: "DRAFT",
    source: "TEMPLATE",
    id: 2068.59,
    externalId: "<id>",
    userId: 4465.62,
    authOptions: {
      globalAccessAuth: [],
      globalActionAuth: [],
    },
    formValues: {
      "key": "<value>",
    },
    title: "<value>",
    createdAt: "1710221001590",
    updatedAt: "1735684112912",
    completedAt: "<value>",
    deletedAt: "<value>",
    teamId: 1389.58,
    folderId: "<id>",
    envelopeId: "<id>",
    internalVersion: 2750.13,
    documentData: {
      type: "BYTES",
      id: "<id>",
      data: "<value>",
      initialData: "<value>",
      envelopeItemId: "<id>",
    },
    documentMeta: {
      signingOrder: "PARALLEL",
      distributionMethod: "EMAIL",
      id: "<id>",
      subject: "<value>",
      message: null,
      timezone: "America/Campo_Grande",
      dateFormat: "<value>",
      redirectUrl: "https://wise-bend.org/",
      typedSignatureEnabled: false,
      uploadSignatureEnabled: false,
      drawSignatureEnabled: true,
      allowDictateNextSigner: false,
      allowDocumentRejection: false,
      language: "<value>",
      emailSettings: {},
      emailId: "<id>",
      emailReplyTo: "<value>",
      envelopeExpirationPeriod: {
        disabled: true,
      },
      reminderSettings: {
        sendAfter: {
          disabled: true,
        },
        repeatEvery: {
          unit: "week",
          amount: 971557,
        },
      },
    },
    envelopeItems: [],
    folder: {
      id: "<id>",
      name: "<value>",
      type: "TEMPLATE",
      visibility: "ADMIN",
      userId: 2164.05,
      teamId: 9991.71,
      pinned: false,
      parentId: "<id>",
      createdAt: "1734396987648",
      updatedAt: "1735629454232",
    },
    recipients: [
      {
        envelopeId: "<id>",
        role: "APPROVER",
        readStatus: "OPENED",
        signingStatus: "SIGNED",
        sendStatus: "SENT",
        id: 2573.19,
        email: "Kimberly83@gmail.com",
        name: "<value>",
        token: "<value>",
        documentDeletedAt: "<value>",
        expired: "<value>",
        expiresAt: "1746622072278",
        expirationNotifiedAt: "<value>",
        signedAt: "<value>",
        authOptions: {
          accessAuth: [],
          actionAuth: [],
        },
        signingOrder: 344.22,
        rejectionReason: "<value>",
      },
    ],
    fields: [
      {
        envelopeId: "<id>",
        envelopeItemId: "<id>",
        type: "EMAIL",
        id: 6986.77,
        secondaryId: "<id>",
        recipientId: 7059.59,
        page: 135.53,
        positionX: "<value>",
        positionY: "<value>",
        width: "<value>",
        height: "<value>",
        customText: "<value>",
        inserted: false,
        fieldMeta: {
          fontSize: 12,
          type: "number",
        },
        groupId: "<id>",
        externalId: "<id>",
      },
    ],
  },
  uploadUrl: "https://dutiful-wriggler.biz/",
};
```

## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `document`                                                 | [operations.Document](../../models/operations/document.md) | :heavy_check_mark:                                         | N/A                                                        |
| `uploadUrl`                                                | *string*                                                   | :heavy_check_mark:                                         | N/A                                                        |