# ContinuousAuthStatusCallback (System API)

```TypeScript
type ContinuousAuthStatusCallback = (isAuthPassed: boolean, authTrustLevel?: UserAuth.AuthTrustLevel) => void
```

Defines the callback triggered for receiving notifications of continuous authentication status changes. When the authentication status of a companion device changes, the system applies the current authentication result and authentication trust level through this callback notification.

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-companionDeviceAuth-type ContinuousAuthStatusCallback = (isAuthPassed: boolean, authTrustLevel?: UserAuth.AuthTrustLevel) => void--><!--Device-companionDeviceAuth-type ContinuousAuthStatusCallback = (isAuthPassed: boolean, authTrustLevel?: UserAuth.AuthTrustLevel) => void-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.CompanionDeviceAuth

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| isAuthPassed | boolean | Yes | Whether the authentication is successful. The value **true** indicates that the companion device is successfully authenticated and the user identity is confirmed. The value **false** indicates that the authentication fails, the user identity is not confirmed, or the authentication has expired. |
| authTrustLevel | [UserAuth.AuthTrustLevel](arkts-userauthentication-userauth-authtrustlevel-e.md) | No | Indicates the highest authentication trust level that can be achieved by the associated device. Values are ATL1(10000), ATL2(20000), ATL3(30000), or ATL4 (40000). The higher the level, the stronger the authentication security. <br>**Description**: <br>This parameter is provided only when isAuthPassed is true. If this parameter is not provided, the default value is undefined. <br>Identity authentication trust level required for typical operations. For details, see. [Certificate Trust Level Classification Principles](../../../security/UserAuthenticationKit/user-authentication-overview.md# Biometric Certification Trust Level Classification Principles) |
