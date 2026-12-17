# getSystemUserAuthInstance (System API)

## Modules to Import

```TypeScript
import { userAuth } from '@kit.UserAuthenticationKit';
```

## getSystemUserAuthInstance

```TypeScript
function getSystemUserAuthInstance(authParam: AuthParam): SystemUserAuthInstance
```

Obtain the [SystemUserAuthInstance](arkts-userauthentication-userauth-systemuserauthinstance-i-sys.md) object and perform system user identity authentication. This interface is intended for system services that do not control the authentication page. Control configuration is not involved. The authentication pop-up window is managed by the system and uses the default style.

> **Note: * *
> 
> Each SystemUserAuthInstance can be authenticated only once. If the authentication needs to be performed again,
> you must obtain the SystemUserAuthInstance again. After the authentication is complete(regardless of success or
> failure), the instance cannot be used again.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ACCESS_USER_AUTH_INTERNAL](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionaccess_user_auth_internal)

<!--Device-userAuth-function getSystemUserAuthInstance(authParam: AuthParam): SystemUserAuthInstance--><!--Device-userAuth-function getSystemUserAuthInstance(authParam: AuthParam): SystemUserAuthInstance-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| authParam | [AuthParam](arkts-userauthentication-userauth-authparam-i.md) | Yes | User authentication parameters. including the challenge value, authentication type list, authentication trust level, and options of the authentication token to be issued. authType must contain only one authentication type. An empty list or multiple authentication types are not supported. |

**Return value:**

| Type | Description |
| --- | --- |
| [SystemUserAuthInstance](arkts-userauthentication-userauth-systemuserauthinstance-i-sys.md) | SystemUserAuthInstance object. After obtaining the instance, call [onResult()](arkts-userauthentication-userauth-systemuserauthinstance-i-sys.md#onresult) to subscribe to the authentication result, and then call [start()](arkts-userauthentication-userauth-systemuserauthinstance-i-sys.md#start) to start authentication. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [12500002](../errorcode-useriam.md#12500002-common-error-code-of-the-identity-authentication-system) | General operation error. |
| [12500005](../errorcode-useriam.md#12500005-unsupported-authentication-type) | The authentication type is not supported. |
| [12500006](../errorcode-useriam.md#12500006-unsupported-authentication-trust-level) | The authentication trust level is not supported. |
| [12500008](../errorcode-useriam.md#12500008-parameter-verification-failed) | The parameter is out of range. |
