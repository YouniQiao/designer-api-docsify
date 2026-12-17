# @ohos.userIAM.userAccessCtrl(User Access Control)

The **userAccessCtrl** module is a core component of the OpenHarmony user identity and access management (UserIAM) system. It is dedicated to the verification and management of authentication tokens. This module provides APIs for verifying authentication tokens (**AuthToken**). It can parse and verify user authentication results and return detailed authentication information.

This module applies to the following scenarios:

- System-level applications need to verify the validity of user authentication tokens to ensure access security. 
- Detailed information about the authentication token needs to be obtained, such as the authentication type, trust 
level, and user ID, for precise user identity identification. 
- Access control decisions need to be made based on the authentication result to implement fine-grained permission 
management.

**Since:** 18

<!--Device-unnamed-declare namespace userAccessCtrl--><!--Device-unnamed-declare namespace userAccessCtrl-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

## Modules to Import

```TypeScript
import { userAccessCtrl } from '@kit.UserAuthenticationKit';
```

## Summary

<!--Del-->
### Functions(System API)

| Name | Description |
| --- | --- |
| [redeemScheduledAuthToken](arkts-userauthentication-useraccessctrl-redeemscheduledauthtoken-f-sys.md#redeemscheduledauthtoken-1) | Redeem a real-time authentication token with a timed authentication token. Use Promise asynchronous callbacks. Redemption succeeds only when the timing authentication token passes the integrity check, the current time is within any redemption window, and the credentials bound to the token are still valid. Multiple redemptions can be performed in the same window. A new real-time authentication token is issued each time the redemption is successful. When the token is verified by the [verifyAuthToken()](arkts-userauthentication-useraccessctrl-verifyauthtoken-f-sys.md), the issuing time is calculated based on the redemption time. The validity period is compared with the value of allowableDuration transferred during the verification. The closing of the redemption window or the end of the redemption schedule does not affect the verification of issued real-time authentication tokens. |
| [verifyAuthToken](arkts-userauthentication-useraccessctrl-verifyauthtoken-f-sys.md#verifyauthtoken-1) | Verify the integrity and validity of the authentication token. Use Promise asynchronous callbacks. The system checks whether the token is tampered with by verifying the digital signature and determines whether the duration since the token was issued exceeds the limit based on allowableDuration. For timing authentication tokens, the system subtracts the wall clock time from the wall clock time during verification to obtain the duration since the issuance. Changing only the device time zone does not affect the duration, but changing the system time changes the calculated duration. For real-time authentication tokens, the system uses a monotonous clock from the time when the tokens are issued. Adjusting the system time does not affect the duration. |
<!--DelEnd-->

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [AuthToken](arkts-userauthentication-useraccessctrl-authtoken-i-sys.md) | Defines the authentication token data. It indicates the parsed **AuthToken** data returned after the verification is successful, including detailed authentication information such as the challenge value, authentication trust level, authentication type, and user ID. |
<!--DelEnd-->

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [AuthTokenType](arkts-userauthentication-useraccessctrl-authtokentype-e-sys.md) | Enumerates the authentication token types. They are used to identify the source of the token. |
<!--DelEnd-->
