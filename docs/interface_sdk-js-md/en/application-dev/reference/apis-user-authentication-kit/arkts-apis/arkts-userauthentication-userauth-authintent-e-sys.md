# AuthIntent (System API)

```TypeScript
enum AuthIntent
```

Indicates the authentication intention enumeration. The authentication intention identifies the service scenario where the authentication is performed, facilitating the system to apply the corresponding authentication policy.

**Since:** 26.1.0

<!--Device-userAuth-enum AuthIntent--><!--Device-userAuth-enum AuthIntent-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## ABANDONED_PIN_AUTH

```TypeScript
ABANDONED_PIN_AUTH = 4
```

After the old password is used for authentication and the screen lock password is changed, the old password is discarded. If the user forgets the current password, the user can use the old password to complete the authentication. After the authentication succeeds, the lock screen password is reset.

**Since:** 26.1.0

<!--Device-AuthIntent-ABANDONED_PIN_AUTH = 4--><!--Device-AuthIntent-ABANDONED_PIN_AUTH = 4-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## QUESTION_AUTH

```TypeScript
QUESTION_AUTH = 3
```

Complete authentication by answering preset security questions. If a user answers a preset security question correctly, the authentication succeeds. The authentication is usually performed when the user forgets the lock screen password.

**Since:** 26.1.0

<!--Device-AuthIntent-QUESTION_AUTH = 3--><!--Device-AuthIntent-QUESTION_AUTH = 3-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## SILENT_AUTH

```TypeScript
SILENT_AUTH = 2
```

Silent authentication: No user interaction is required during authentication.

**Since:** 26.1.0

<!--Device-AuthIntent-SILENT_AUTH = 2--><!--Device-AuthIntent-SILENT_AUTH = 2-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## SUDO_PIN_AUTH

```TypeScript
SUDO_PIN_AUTH = 5
```

Used to authenticate privilege escalation requests.

**Since:** 26.1.0

<!--Device-AuthIntent-SUDO_PIN_AUTH = 5--><!--Device-AuthIntent-SUDO_PIN_AUTH = 5-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## UNLOCK

```TypeScript
UNLOCK = 1
```

Authentication for unlocking a device or app.

**Since:** 26.1.0

<!--Device-AuthIntent-UNLOCK = 1--><!--Device-AuthIntent-UNLOCK = 1-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.
