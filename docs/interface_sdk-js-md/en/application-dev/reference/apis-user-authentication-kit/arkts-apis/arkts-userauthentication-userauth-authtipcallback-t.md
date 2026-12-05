# AuthTipCallback

```TypeScript
type AuthTipCallback = (authTipInfo: AuthTipInfo) => void
```

Defines the callback to return the intermediate authentication status. This callback is used to obtain various intermediate status information during authentication, including authentication failure, lockout, and loading and release of the authentication screen. By subscribing to these intermediate statuses, the application can provide more refined user interaction and status management during the authentication process.

**Since:** 20

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-userAuth-type AuthTipCallback = (authTipInfo: AuthTipInfo) => void--><!--Device-userAuth-type AuthTipCallback = (authTipInfo: AuthTipInfo) => void-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| authTipInfo | [AuthTipInfo](arkts-userauthentication-userauth-authtipinfo-i.md) | Yes | Intermediate status of authentication. Contains the authentication type(tipType), status code(tipCode), and optional extended information(extraInfo). The application should perform the following operations based on tipCode: <br>- COMPARE_FAILURE(1): prompts the user to try again. <br>- TIMEOUT(2): indicates that the operation times out. <br>- TEMPORARILY_LOCKED(3): prompts the user to wait for the freeze to be released. <br>-PERMANENTLY_LOCKED(4): The system prompts the user to unlock the PIN. <br>- WIDGET_LOADED(5): The authentication interface has been loaded and can be initialized. <br>- WIDGET_RELEASED(6): The authentication page has been released and subsequent operations can be performed. <br>- COMPARE_FAILURE_with_FROzen(7): A message is displayed, indicating that the user fails to be authenticated and has been frozen. |
