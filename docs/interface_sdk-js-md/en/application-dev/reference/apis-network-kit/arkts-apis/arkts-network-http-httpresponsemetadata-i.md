# HttpResponseMetadata

```TypeScript
export interface HttpResponseMetadata
```

HTTP response metadata, including the response status code and response headers, but not the response body.

**Since:** 26.1.0

<!--Device-http-export interface HttpResponseMetadata--><!--Device-http-export interface HttpResponseMetadata-End-->

**System capability:** SystemCapability.Communication.NetStack

## Modules to Import

```TypeScript
import { http } from '@kit.NetworkKit';
```

## header

```TypeScript
header: Record<string, string>
```

Current complete response headers. Header names are lowercase. Multiple Set-Cookie headers are concatenated into a single string using `\r\n`. Response header fields whose parsed values are empty are not returned.

**Type:** Record&lt;string, string&gt;

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-HttpResponseMetadata-header: Record<string, string>--><!--Device-HttpResponseMetadata-header: Record<string, string>-End-->

**System capability:** SystemCapability.Communication.NetStack

## responseCode

```TypeScript
responseCode: ResponseCode | number
```

Current response status code.

**Type:** [ResponseCode](arkts-network-http-responsecode-e.md) &#124; number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-HttpResponseMetadata-responseCode: ResponseCode | int--><!--Device-HttpResponseMetadata-responseCode: ResponseCode | int-End-->

**System capability:** SystemCapability.Communication.NetStack
