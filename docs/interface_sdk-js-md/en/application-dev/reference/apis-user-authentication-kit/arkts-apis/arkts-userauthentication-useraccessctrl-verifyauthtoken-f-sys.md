# verifyAuthToken (System API)

## Modules to Import

```TypeScript
import { userAccessCtrl } from '@kit.UserAuthenticationKit';
```

## verifyAuthToken

```TypeScript
function verifyAuthToken(authToken: Uint8Array, allowableDuration: number): Promise<AuthToken>
```

Verify the integrity and validity of the authentication token. Use Promise asynchronous callbacks. The system checks whether the token is tampered with by verifying the digital signature and determines whether the duration since the token was issued exceeds the limit based on allowableDuration. For timing authentication tokens, the system subtracts the wall clock time from the wall clock time during verification to obtain the duration since the issuance. Changing only the device time zone does not affect the duration, but changing the system time changes the calculated duration. For real-time authentication tokens, the system uses a monotonous clock from the time when the tokens are issued. Adjusting the system time does not affect the duration.

**Since:** 18

**Required permissions:** [ohos.permission.USE_USER_ACCESS_MANAGER](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionuse_user_access_manager)

<!--Device-userAccessCtrl-function verifyAuthToken(authToken: Uint8Array, allowableDuration: int): Promise<AuthToken>--><!--Device-userAccessCtrl-function verifyAuthToken(authToken: Uint8Array, allowableDuration: int): Promise<AuthToken>-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| authToken | Uint8Array | Yes | Authentication token to be verified. The maximum length is 1024 bytes, which is returned after the user is authenticated. The token contains credential information for user identity authentication, which is used for subsequent security operation verification. |
| allowableDuration | number | Yes | Maximum interval between token issuance and verification, in milliseconds. Valid values are - 1 or an integer between 1 and 86400000(24 hours), inclusive. If this parameter is set to -1, the current verification is not restricted by the maximum duration. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;[AuthToken](arkts-userauthentication-useraccessctrl-authtoken-i-sys.md)&gt; | Promise used to return the result. If the verification is successful, the parsed **AuthToken** data is returned, including the challenge value, authentication trust level, authentication type, and user ID. If the verification fails, the corresponding error code is returned. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | [Sync] Parameter error. Possible causes: <br>1. Mandatory parameters are left unspecified. <br>2. Incorrect parameter types. <br>3. Parameter verification failed. |
| [12500002](../errorcode-useriam.md#12500002-common-error-code-of-the-identity-authentication-system) | General operation error. |
| [12500008](../errorcode-useriam.md#12500008-parameter-verification-failed) | The parameter is out of range. |
| [12500015](../errorcode-useriam.md#12500015-authtoken-integrity-check-failed) | AuthToken integrity check failed. |
| [12500016](../errorcode-useriam.md#12500016-authtoken-has-expired) | AuthToken has expired. |
| [12500019](../errorcode-useriam.md#12500019-the-credential-bound-to-the-token-is-deleted) | The credential bound to the token is deleted. |

<!--Del-->
**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';
import { cryptoFramework } from '@kit.CryptoArchitectureKit';
import { userAccessCtrl, userAuth } from '@kit.UserAuthenticationKit';

try {
  const rand = cryptoFramework.createRandom();
  const allowableDuration: number = 5000;
  const len: number = 16;
  let randData: Uint8Array | null = null;
  let retryCount = 0;
  while (retryCount < 3) {
    randData = rand?.generateRandomSync(len)?.data;
    if (randData) {
      break;
    }
    retryCount++;
  }
  if (!randData) {
    return;
  }
  const authParam: userAuth.AuthParam = {
    challenge: randData,
    authType: [userAuth.UserAuthType.PIN],
    authTrustLevel: userAuth.AuthTrustLevel.ATL3,
  };
  const widgetParam: userAuth.WidgetParam = {
    title: 'Input the password',
  };

  const userAuthInstance = userAuth.getUserAuthInstance(authParam, widgetParam);
  console.info('get userAuth instance successfully.');
  // You need to call the start() API of UserAuthInstance to start authentication before you can obtain the authentication result through onResult.
  userAuthInstance.on('result', {
    onResult: (result) => {
      if (!result.token) {
        console.error('Failed to get auth token.');
        return;
      }
      try {
        // Initiate an AuthToken verification request.
        userAccessCtrl.verifyAuthToken(result.token, allowableDuration)
          .then((retAuthToken: userAccessCtrl.AuthToken) => {
            Object.keys(retAuthToken).forEach((key) => {
              // Process the service logic.
              console.info(`retAuthToken key: ${key}`);
            });
          })
          .catch((error: BusinessError) => {
            console.error(`Failed to verify authToken. Code: ${error?.code}, message: ${error?.message}`);
          });
      } catch (error) {
        const err: BusinessError = error as BusinessError;
        console.error(`Failed to verify authToken. Code: ${err?.code}, message: ${err?.message}`);
      }
    }
  });
  console.info('auth on successfully.');
  // Start authentication.
  userAuthInstance.start();
  console.info('auth start successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to auth. Code: ${err?.code}, message: ${err?.message}`);
}
```

<!--DelEnd-->
