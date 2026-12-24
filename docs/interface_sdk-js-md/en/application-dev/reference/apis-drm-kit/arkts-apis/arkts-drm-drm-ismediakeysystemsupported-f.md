# isMediaKeySystemSupported

## Modules to Import

```TypeScript
import { drm } from '@kit.DrmKit';
```

## isMediaKeySystemSupported

```TypeScript
function isMediaKeySystemSupported(name: string, mimeType: string, level: ContentProtectionLevel): boolean
```

Checks whether the device supports the combination of the DRM solution, MIME type, and content protection level.

**Since:** 11

**Atomic service API:** This API can be used in atomic services since API version 14.

<!--Device-drm-function isMediaKeySystemSupported(name: string, mimeType: string, level: ContentProtectionLevel): boolean--><!--Device-drm-function isMediaKeySystemSupported(name: string, mimeType: string, level: ContentProtectionLevel): boolean-End-->

**System capability:** SystemCapability.Multimedia.Drm.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| name | string | Yes | DRM solution name. You can invoke the [getMediaKeySystems](arkts-drm-drm-getmediakeysystems-f.md) interface to obtain the DRM solution name supported by the device, for example, com.clearplay.drm. The length of the name must be within the range of 1 to 256 bytes. If the length of the name exceeds the range, the 401 exception is thrown. |
| mimeType | string | Yes | MIME type. The supported MIME types depend on the DRM solution. |
| level | [ContentProtectionLevel](arkts-drm-drm-contentprotectionlevel-e.md) | Yes | Content protection level, which specifies the security protection level of DRM content. Different levels correspond to different decryption capabilities and security requirements. The value range is [0, 4]. If the value is out of the range, the 401 exception is thrown. |

**Return value:**

| Type | Description |
| --- | --- |
| boolean | Check result for the support of the combination. **true** if supported, **false** otherwise. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | The parameter check failed. Possibly because: 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. 3.Parameter verification failed. |
| [24700101](../errorcode-drm.md#24700101-unknown-error) | All unknown errors. |
| [24700201](../errorcode-drm.md#24700201-service-exception) | Fatal service error, for example, service died. |

**Examples**

```TypeScript
import { drm } from '@kit.DrmKit';

let supported: boolean = drm.isMediaKeySystemSupported('com.clearplay.drm', 'video/avc', drm.ContentProtectionLevel.CONTENT_PROTECTION_LEVEL_SW_CRYPTO);
console.info("isMediaKeySystemSupported: ", supported);
```


## isMediaKeySystemSupported

```TypeScript
function isMediaKeySystemSupported(name: string, mimeType: string): boolean
```

Checks whether the device supports the combination of the DRM solution and MIME type.

**Since:** 11

**Atomic service API:** This API can be used in atomic services since API version 14.

<!--Device-drm-function isMediaKeySystemSupported(name: string, mimeType: string): boolean--><!--Device-drm-function isMediaKeySystemSupported(name: string, mimeType: string): boolean-End-->

**System capability:** SystemCapability.Multimedia.Drm.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| name | string | Yes | DRM solution name. In API version 12 and later versions, you can invoke the [getMediaKeySystems](arkts-drm-drm-getmediakeysystems-f.md) interface to obtain the DRM solution name supported by the device, for example, com.clearplay.drm. The length of the name must be within the range of 1 to 256 bytes. If the length of the name exceeds the range, the 401 exception is thrown. |
| mimeType | string | Yes | MIME type. The supported MIME types depend on the DRM solution. For example, video/avc and video/hevc. |

**Return value:**

| Type | Description |
| --- | --- |
| boolean | Check result for the support of the combination. **true** if supported, **false** otherwise. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | The parameter check failed. Possibly because: 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. 3.Parameter verification failed. |
| [24700101](../errorcode-drm.md#24700101-unknown-error) | All unknown errors. |
| [24700201](../errorcode-drm.md#24700201-service-exception) | Fatal service error, for example, service died. |

**Examples**

```TypeScript
import { drm } from '@kit.DrmKit';

let supported: boolean = drm.isMediaKeySystemSupported('com.clearplay.drm', 'video/avc');
console.info("isMediaKeySystemSupported: ", supported);
```


## isMediaKeySystemSupported

```TypeScript
function isMediaKeySystemSupported(name: string): boolean
```

Checks whether the device supports the specified DRM solution.

**Since:** 11

**Atomic service API:** This API can be used in atomic services since API version 14.

<!--Device-drm-function isMediaKeySystemSupported(name: string): boolean--><!--Device-drm-function isMediaKeySystemSupported(name: string): boolean-End-->

**System capability:** SystemCapability.Multimedia.Drm.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| name | string | Yes | DRM solution name. You can invoke the [getMediaKeySystems](arkts-drm-drm-getmediakeysystems-f.md) interface to obtain the DRM solution name supported by the device, for example, com.clearplay.drm. The length of the name must be in the range of 1 to 256 bytes. If the length of the name exceeds the range, the 401 exception is thrown. |

**Return value:**

| Type | Description |
| --- | --- |
| boolean | Check result for the support of the DRM solution. **true** if supported, **false** otherwise. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | The parameter check failed. Possibly because: 1.Mandatory parameters are left unspecified. 2.Parameter verification failed, the param name's length is zero or too big(exceeds 256 Bytes). |
| [24700101](../errorcode-drm.md#24700101-unknown-error) | All unknown errors. |
| [24700201](../errorcode-drm.md#24700201-service-exception) | Fatal service error, for example, service died. |

**Examples**

```TypeScript
import { drm } from '@kit.DrmKit';

let supported: boolean = drm.isMediaKeySystemSupported('com.clearplay.drm');
console.info("isMediaKeySystemSupported: ", supported);
```
