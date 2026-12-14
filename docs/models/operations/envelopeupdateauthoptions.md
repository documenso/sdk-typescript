# EnvelopeUpdateAuthOptions

## Example Usage

```typescript
import { EnvelopeUpdateAuthOptions } from "@documenso/sdk-typescript/models/operations";

let value: EnvelopeUpdateAuthOptions = {
  globalAccessAuth: [
    "TWO_FACTOR_AUTH",
  ],
  globalActionAuth: [],
};
```

## Fields

| Field                                                                                                                    | Type                                                                                                                     | Required                                                                                                                 | Description                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `globalAccessAuth`                                                                                                       | [operations.EnvelopeUpdateGlobalAccessAuthResponse](../../models/operations/envelopeupdateglobalaccessauthresponse.md)[] | :heavy_check_mark:                                                                                                       | N/A                                                                                                                      |
| `globalActionAuth`                                                                                                       | [operations.EnvelopeUpdateGlobalActionAuthResponse](../../models/operations/envelopeupdateglobalactionauthresponse.md)[] | :heavy_check_mark:                                                                                                       | N/A                                                                                                                      |