# UserAuthType (System API)

```TypeScript
enum UserAuthType
```

Enumerates the identity authentication types. This enum defines the authentication types supported by the system, including PIN authentication and biometric authentication (face and fingerprint). When initiating authentication, an application needs to specify the authentication type list, and the user can select any of the authentication types to complete the authentication. The security strength and user experience vary depending on authentication types. The application needs to select a proper authentication type based on service scenarios.

**Since:** 8

<!--Device-userAuth-enum UserAuthType--><!--Device-userAuth-enum UserAuthType-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

## CUSTOM

```TypeScript
CUSTOM = 128
```

User-defined authentication: Users are authenticated using pre-configured third-party user-defined authentication credentials. This mode is used to log in to a device through UKey, SMS, or QR code scanning.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-UserAuthType-CUSTOM = 128--><!--Device-UserAuthType-CUSTOM = 128-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## PRIVATE_PIN

```TypeScript
PRIVATE_PIN = 16
```

Privacy PIN. It is a special PIN authentication type, which is generally used for secondary access control after the screen is unlocked. (That is, after the device is unlocked, the user needs to be authenticated again before accessing specific apps or content.) For example, a user can use the privacy PIN to protect the application lock (the application lock is a secondary verification function for application startup, which can prevent others from opening the user's application), so as to prevent family members who know the lock screen password from accessing some applications of the user.

**Since:** 14

<!--Device-UserAuthType-PRIVATE_PIN = 16--><!--Device-UserAuthType-PRIVATE_PIN = 16-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## RECOVERY_KEY

```TypeScript
RECOVERY_KEY = 8
```

Recovery key. A special type of PIN authentication. If the user forgets the PIN, the PIN can be reset using the recovery key that was previously entered.

**Since:** 26.1.0

<!--Device-UserAuthType-RECOVERY_KEY = 8--><!--Device-UserAuthType-RECOVERY_KEY = 8-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.
