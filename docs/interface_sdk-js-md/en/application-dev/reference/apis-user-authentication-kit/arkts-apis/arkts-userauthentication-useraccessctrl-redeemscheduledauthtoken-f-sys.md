# redeemScheduledAuthToken (System API)

## Modules to Import

```TypeScript
import { userAccessCtrl } from '@kit.UserAuthenticationKit';
```

## redeemScheduledAuthToken

```TypeScript
function redeemScheduledAuthToken(challenge: Uint8Array, scheduledAuthToken: Uint8Array): Promise<Uint8Array>
```

Redeem the timed authentication token to obtain the real-time authentication token. Use Promise asynchronous callbacks. Redemption succeeds only when the integrity of the timing authentication token is verified, the current time is within the redemption window, and the credentials bound to the token are still valid. The validity period of the redeemed authentication token is determined by the system policy and cannot exceed schedule.validEndTime. This interface can be invoked multiple times in a redemption window. The token returned for each redemption has different issuing time and takes effect independently. The redeemed token can be verified by [verifyAuthToken](arkts-userauthentication-useraccessctrl-verifyauthtoken-f-sys.md).

**Since:** 26.1.0

**Required permissions:** [ohos.permission.USE_USER_ACCESS_MANAGER](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionuse_user_access_manager)

**Model restriction:** This API can be used only in the stage model.

<!--Device-userAccessCtrl-function redeemScheduledAuthToken(challenge: Uint8Array, scheduledAuthToken: Uint8Array): Promise<Uint8Array>--><!--Device-userAccessCtrl-function redeemScheduledAuthToken(challenge: Uint8Array, scheduledAuthToken: Uint8Array): Promise<Uint8Array>-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| challenge | Uint8Array | Yes | The challenge value bound to the token redeemed. The value cannot be empty and cannot exceed 32 bytes. |
| scheduledAuthToken | Uint8Array | Yes | Timed authentication token to be redeemed. The maximum length is 1024 bytes, which is returned after the user is authenticated. The token contains credential information for user identity authentication, which is used for subsequent security operation verification. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;Uint8Array&gt; | Promise object, which returns the authentication token obtained after redemption. [verifyAuthToken](arkts-userauthentication-useraccessctrl-verifyauthtoken-f-sys.md) can be transferred for verification. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [12500002](../errorcode-useriam.md#12500002-common-error-code-of-the-identity-authentication-system) | General operation error. |
| [12500008](../errorcode-useriam.md#12500008-parameter-verification-failed) | The parameter is out of range. |
| [12500015](../errorcode-useriam.md#12500015-authtoken-integrity-check-failed) | AuthToken integrity check failed. |
| [12500016](../errorcode-useriam.md#12500016-authtoken-has-expired) | AuthToken has expired. |
| 12500018 | Current time is not within any schedule window. |
| 12500019 | The credential bound to the token is deleted. |
| 12500020 | The caller of the redemption is different from the caller that performed the token authentication. |
