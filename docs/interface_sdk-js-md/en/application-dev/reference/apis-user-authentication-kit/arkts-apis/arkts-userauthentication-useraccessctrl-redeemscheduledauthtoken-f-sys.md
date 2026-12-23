# redeemScheduledAuthToken (System API)

## Modules to Import

```TypeScript
import { userAccessCtrl } from '@kit.UserAuthenticationKit';
```

## redeemScheduledAuthToken

```TypeScript
function redeemScheduledAuthToken(challenge: Uint8Array, scheduledAuthToken: Uint8Array): Promise<Uint8Array>
```

Redeem a real-time authentication token with a timed authentication token. Use Promise asynchronous callbacks. Redemption succeeds only when the timing authentication token passes the integrity check, the current time is within any redemption window, and the credentials bound to the token are still valid. Multiple redemptions can be performed in the same window. A new real-time authentication token is issued each time the redemption is successful. When the token is verified by the [verifyAuthToken()](arkts-userauthentication-useraccessctrl-verifyauthtoken-f-sys.md), the issuing time is calculated based on the redemption time. The validity period is compared with the value of allowableDuration transferred during the verification. The closing of the redemption window or the end of the redemption schedule does not affect the verification of issued real-time authentication tokens.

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
| scheduledAuthToken | Uint8Array | Yes | Timed authentication token to be redeemed. The maximum length is 1024 bytes and is returned after the user passes the authentication. The token contains credential information for user identity authentication, which is used for subsequent security operation verification. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;Uint8Array&gt; | Promise object, which returns the authentication token obtained after redemption. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [12500002](../errorcode-useriam.md#12500002-common-error-code-of-the-identity-authentication-system) | General operation error. |
| [12500008](../errorcode-useriam.md#12500008-parameter-verification-failed) | The parameter is out of range. |
| [12500015](../errorcode-useriam.md#12500015-authtoken-integrity-check-failed) | AuthToken integrity check failed. |
| [12500016](../errorcode-useriam.md#12500016-authtoken-has-expired) | AuthToken has expired. |
| [12500018](../errorcode-useriam.md#12500018-current-time-is-not-within-the-exchange-window-of-the-timed-authentication-token) | The current time is outside all redemption windows. |
| [12500019](../errorcode-useriam.md#12500019-the-credential-bound-to-the-token-is-deleted) | The credential bound to the token is deleted. |
| [12500020](../errorcode-useriam.md#12500020-redemption-caller-different-from-authentication-caller) | The caller of the redemption is different from the caller that performed the token authentication. |
