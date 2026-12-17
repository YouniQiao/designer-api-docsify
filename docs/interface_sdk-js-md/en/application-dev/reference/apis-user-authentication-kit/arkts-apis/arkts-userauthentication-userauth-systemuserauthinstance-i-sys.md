# SystemUserAuthInstance (System API)

```TypeScript
interface SystemUserAuthInstance
```

Indicates a system user identity authentication instance, which is used by system services to authenticate users when no control is configured. The authentication pop-up window is managed by the system and uses the default style.

**Since:** 26.1.0

<!--Device-userAuth-interface SystemUserAuthInstance--><!--Device-userAuth-interface SystemUserAuthInstance-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { userAuth } from '@kit.UserAuthenticationKit';
```

## cancel

```TypeScript
cancel(): void
```

Cancel this certification.

> **Note: * *
> 
> You need to use the [SystemUserAuthInstance](arkts-userauthentication-userauth-systemuserauthinstance-i-sys.md) instance that is being
> authenticated to invoke this API.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ACCESS_USER_AUTH_INTERNAL](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionaccess_user_auth_internal)

<!--Device-SystemUserAuthInstance-cancel(): void--><!--Device-SystemUserAuthInstance-cancel(): void-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [12500002](../errorcode-useriam.md#12500002-common-error-code-of-the-identity-authentication-system) | General operation error. |

## offAcquireInfo

```TypeScript
offAcquireInfo(callback?: AuthTipCallback): void
```

Unsubscribe from standardized certification intermediate information.

> **Note: * *
> 
> You need to use the [SystemUserAuthInstance](arkts-userauthentication-userauth-systemuserauthinstance-i-sys.md) instance for subscribing to
> an event to invoke this API to cancel the subscription.

**Since:** 26.1.0

<!--Device-SystemUserAuthInstance-offAcquireInfo(callback?: AuthTipCallback): void--><!--Device-SystemUserAuthInstance-offAcquireInfo(callback?: AuthTipCallback): void-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [AuthTipCallback](arkts-userauthentication-userauth-authtipcallback-t.md) | No | Callback function whose subscription needs to be canceled. If this parameter is not transferred, all callbacks registered through [onAcquireInfo()](#onacquireinfo) are canceled. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [12500002](../errorcode-useriam.md#12500002-common-error-code-of-the-identity-authentication-system) | General operation error. |

## offResult

```TypeScript
offResult(callback?: AuthCallbackOnResultFunc): void
```

Unsubscribe from the user identity authentication result.

> **Note: * *
> 
> You need to use the [SystemUserAuthInstance](arkts-userauthentication-userauth-systemuserauthinstance-i-sys.md) instance for subscribing to
> an event to invoke this API to cancel the subscription.

**Since:** 26.1.0

<!--Device-SystemUserAuthInstance-offResult(callback?: AuthCallbackOnResultFunc): void--><!--Device-SystemUserAuthInstance-offResult(callback?: AuthCallbackOnResultFunc): void-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [AuthCallbackOnResultFunc](arkts-userauthentication-userauth-authcallbackonresultfunc-t.md) | No | Callback function whose subscription needs to be canceled. If this parameter is not transferred, all callbacks registered through [onResult()](#onresult) are canceled. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [12500002](../errorcode-useriam.md#12500002-common-error-code-of-the-identity-authentication-system) | General operation error. |

## onAcquireInfo

```TypeScript
onAcquireInfo(callback: AuthTipCallback): void
```

Subscribe to standardized certification intermediate information. Only information that can be represented by [UserAuthType](arkts-userauthentication-userauth-userauthtype-e.md) and [UserAuthTipCode](arkts-userauthentication-userauth-userauthtipcode-e.md) is returned. Actuator-specific values that cannot be mapped to these two enumerations are not returned through this interface.

**Since:** 26.1.0

<!--Device-SystemUserAuthInstance-onAcquireInfo(callback: AuthTipCallback): void--><!--Device-SystemUserAuthInstance-onAcquireInfo(callback: AuthTipCallback): void-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [AuthTipCallback](arkts-userauthentication-userauth-authtipcallback-t.md) | Yes | This function is used to return the intermediate information about standard authentication. AuthTipInfo carries the authentication type, prompt code, and extension information. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [12500002](../errorcode-useriam.md#12500002-common-error-code-of-the-identity-authentication-system) | General operation error. |

## onResult

```TypeScript
onResult(callback: AuthCallbackOnResultFunc): void
```

Subscribe to the user identity authentication result. Only the final authentication result(success or failure) is returned through this callback. To sense authentication intermediate information, use [onAcquireInfo()](#onacquireinfo).

**Since:** 26.1.0

<!--Device-SystemUserAuthInstance-onResult(callback: AuthCallbackOnResultFunc): void--><!--Device-SystemUserAuthInstance-onResult(callback: AuthCallbackOnResultFunc): void-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [AuthCallbackOnResultFunc](arkts-userauthentication-userauth-authcallbackonresultfunc-t.md) | Yes | Callback function that returns the user authentication result. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [12500002](../errorcode-useriam.md#12500002-common-error-code-of-the-identity-authentication-system) | General operation error. |

## start

```TypeScript
start(): void
```

Initiate system user identity authentication. The authentication pop-up window is managed by the system and uses the default style.

> **Note: * *
> 
> Each SystemUserAuthInstance instance can be used for only one authentication. If re-authentication is required,
> the SystemUserAuthInstance instance must be obtained again.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ACCESS_USER_AUTH_INTERNAL](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionaccess_user_auth_internal)

<!--Device-SystemUserAuthInstance-start(): void--><!--Device-SystemUserAuthInstance-start(): void-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. |
| [12500002](../errorcode-useriam.md#12500002-common-error-code-of-the-identity-authentication-system) | General operation error. |
| [12500003](../errorcode-useriam.md#12500003-authentication-canceled) | Authentication canceled. |
| [12500005](../errorcode-useriam.md#12500005-unsupported-authentication-type) | The authentication type is not supported. |
| [12500006](../errorcode-useriam.md#12500006-unsupported-authentication-trust-level) | The authentication trust level is not supported. |
| [12500009](../errorcode-useriam.md#12500009-authentication-locked) | Authentication is locked out. |
| [12500010](../errorcode-useriam.md#12500010-credential-not-enrolled) | The type of credential has not been enrolled. |
| [12500013](../errorcode-useriam.md#12500013-password-expired) | Operation failed because of PIN expired. |
