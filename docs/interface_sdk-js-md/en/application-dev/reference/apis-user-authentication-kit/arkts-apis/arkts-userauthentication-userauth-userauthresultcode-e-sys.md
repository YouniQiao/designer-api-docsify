# UserAuthResultCode (System API)

```TypeScript
enum UserAuthResultCode
```

Enumerates the authentication result codes. They include all success codes and error codes for user authentication operations. The application can determine the authentication result based on the return code and take corresponding measures.

**Since:** 9

<!--Device-userAuth-enum UserAuthResultCode--><!--Device-userAuth-enum UserAuthResultCode-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

## AUTH_TOKEN_CALLER_MISMATCH

```TypeScript
AUTH_TOKEN_CALLER_MISMATCH = 12500020
```

The redemption caller is different from the caller for authentication. redeemScheduledAuthToken system interface error code, indicating that the redemption operation is not triggered by the application that initiates authentication to obtain the customized authentication token.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-UserAuthResultCode-AUTH_TOKEN_CALLER_MISMATCH = 12500020--><!--Device-UserAuthResultCode-AUTH_TOKEN_CALLER_MISMATCH = 12500020-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## AUTH_TOKEN_CHECK_FAILED

```TypeScript
AUTH_TOKEN_CHECK_FAILED = 12500015
```

Failed to verify the AuthToken. VerifyAuthToken and redeemScheduledAuthToken system interface error codes, indicating that the token integrity verification fails and the token may be tampered with or damaged.

**Since:** 18

<!--Device-UserAuthResultCode-AUTH_TOKEN_CHECK_FAILED = 12500015--><!--Device-UserAuthResultCode-AUTH_TOKEN_CHECK_FAILED = 12500015-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## AUTH_TOKEN_CREDENTIAL_INVALID

```TypeScript
AUTH_TOKEN_CREDENTIAL_INVALID = 12500019
```

The credentials bound to the timing authentication token have been deleted or changed. VerifyAuthToken and redeemScheduledAuthToken system interface error codes, indicating that the credential bound to the token does not match the entered credential.

**Since:** 26.1.0

<!--Device-UserAuthResultCode-AUTH_TOKEN_CREDENTIAL_INVALID = 12500019--><!--Device-UserAuthResultCode-AUTH_TOKEN_CREDENTIAL_INVALID = 12500019-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## AUTH_TOKEN_EXPIRED

```TypeScript
AUTH_TOKEN_EXPIRED = 12500016
```

The AuthToken has expired. VerifyAuthToken and redeemScheduledAuthToken system interface error codes. For verifyAuthToken, the interval between the time when the AuthToken is issued and the time when the authentication is initiated exceeds the maximum validity period(allowableDuration), or the current time is not within the overall validity period of the timed authentication token. For redeemScheduledAuthToken, the current time is not within the overall validity period of the token declaration.

**Since:** 18

<!--Device-UserAuthResultCode-AUTH_TOKEN_EXPIRED = 12500016--><!--Device-UserAuthResultCode-AUTH_TOKEN_EXPIRED = 12500016-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## AUTH_TOKEN_NOT_IN_WINDOW

```TypeScript
AUTH_TOKEN_NOT_IN_WINDOW = 12500018
```

The current time is not within the redemption window of the timed authentication token. redeemScheduledAuthToken system interface error code, indicating that the redemption operation occurs outside the redemption window declared by the token.

**Since:** 26.1.0

<!--Device-UserAuthResultCode-AUTH_TOKEN_NOT_IN_WINDOW = 12500018--><!--Device-UserAuthResultCode-AUTH_TOKEN_NOT_IN_WINDOW = 12500018-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## REUSE_AUTH_RESULT_FAILED

```TypeScript
REUSE_AUTH_RESULT_FAILED = 12500017
```

Failed to reuse the authentication result. It is an error code of the system API **queryReusableAuthResult**, indicating that the reusable authentication result fails to be queried. The possible causes are as follows: No authentication result that meets the reuse conditions exists, the authentication result has expired, or the credential has been changed.

**Since:** 20

<!--Device-UserAuthResultCode-REUSE_AUTH_RESULT_FAILED = 12500017--><!--Device-UserAuthResultCode-REUSE_AUTH_RESULT_FAILED = 12500017-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.
