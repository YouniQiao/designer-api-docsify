# FaceAuthManager (System API)

```TypeScript
class FaceAuthManager
```

Provides APIs for facial authentication management. It provides management features during face enrollment, including setting the **SurfaceId** of the face preview page.

**Since:** 9

<!--Device-faceAuth-class FaceAuthManager--><!--Device-faceAuth-class FaceAuthManager-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.FaceAuth

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { faceAuth } from '@kit.UserAuthenticationKit';
```

## constructor

```TypeScript
constructor()
```

Creates a face authentication manager object.

**Since:** 9

<!--Device-FaceAuthManager-constructor()--><!--Device-FaceAuthManager-constructor()-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.FaceAuth

**System API:** This is a system API.

<!--Del-->
**Examples**

```TypeScript
import { faceAuth } from '@kit.UserAuthenticationKit';

let faceAuthManager = new faceAuth.FaceAuthManager();
```

<!--DelEnd-->

## setSurfaceId

```TypeScript
setSurfaceId(surfaceId: string): void
```

This parameter is used to set the surface ID on the face preview page during face recording. This API must be used together with [addCredential()](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-osaccount-useridentitymanager-c-sys.md#addcredential). The [getXComponentSurfaceId()](../../apis-arkui/arkts-components/arkts-arkui-xcomponent-comp-xcomponentcontroller-c.md#getxcomponentsurfaceid) method is used to obtain the surface ID of the XComponent component to display the face preview image.

**Since:** 9

**Required permissions:** [ohos.permission.MANAGE_USER_IDM](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_user_idm)

<!--Device-FaceAuthManager-setSurfaceId(surfaceId: string): void--><!--Device-FaceAuthManager-setSurfaceId(surfaceId: string): void-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.FaceAuth

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| surfaceId | string | Yes | [XComponent](../../apis-arkui/arkts-components/arkts-arkui-xcomponent-comp.md)The ID of the held surface. Used to display face images during face recording. Face preview image. <br>**Note:** After the XComponent is initialized, The [getXComponentSurfaceId()](../../apis-arkui/arkts-components/arkts-arkui-xcomponent-comp-xcomponentcontroller-c.md#getxcomponentsurfaceid) method obtains a valid surface ID. If an invalid surface ID is transferred, SurfaceId may cause preview image display failure or interface invoking failure. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission denied. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission denied. Called by non-system application. |
| [12700001](../errorcode-useriam.md#12700001-facial-authentication-service-unavailable) | The service is unavailable. |

<!--Del-->
**Examples**

```TypeScript
import { faceAuth } from '@kit.UserAuthenticationKit';
import { BusinessError } from '@kit.BasicServicesKit';

// Obtain this surfaceId through the XComponentController.getXComponentSurfaceId() method from the XComponent component. This is only an example.
let surfaceId = '123456';
let faceManager = new faceAuth.FaceAuthManager();
try {
  faceManager.setSurfaceId(surfaceId);
  console.info('set surface id successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`set surface id failed, Code is ${err?.code}, message is ${err?.message}`);
}
```

<!--DelEnd-->
