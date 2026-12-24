# AuthIntent（系统接口）

```TypeScript
enum AuthIntent
```

表示认证意图枚举。认证意图标识认证执行的业务场景，便于系统应用对应的认证策略。

**起始版本：** 26.1.0

<!--Device-userAuth-enum AuthIntent--><!--Device-userAuth-enum AuthIntent-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## ABANDONED_PIN_AUTH

```TypeScript
ABANDONED_PIN_AUTH = 4
```

忘记当前锁屏密码时，可使用上一次使用过的锁屏密码完成认证，认证通过后即可重新设置锁屏密码。重置成功后，被重置的密码立即失效并被删除；系统仅保留最近一次使用过的密码作为重置凭据，更早的密码无法再用于认证或重置。

**起始版本：** 26.1.0

<!--Device-AuthIntent-ABANDONED_PIN_AUTH = 4--><!--Device-AuthIntent-ABANDONED_PIN_AUTH = 4-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## QUESTION_AUTH

```TypeScript
QUESTION_AUTH = 3
```

通过回答预设的安全问题完成认证。用户答对预先设置的安全问题即视为认证成功，常用于用户忘记锁屏密码时的身份认证。

**起始版本：** 26.1.0

<!--Device-AuthIntent-QUESTION_AUTH = 3--><!--Device-AuthIntent-QUESTION_AUTH = 3-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## SILENT_AUTH

```TypeScript
SILENT_AUTH = 2
```

静默认证，认证过程中无需用户交互。

**起始版本：** 26.1.0

<!--Device-AuthIntent-SILENT_AUTH = 2--><!--Device-AuthIntent-SILENT_AUTH = 2-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## SUDO_PIN_AUTH

```TypeScript
SUDO_PIN_AUTH = 5
```

用于提权请求的认证。

**起始版本：** 26.1.0

<!--Device-AuthIntent-SUDO_PIN_AUTH = 5--><!--Device-AuthIntent-SUDO_PIN_AUTH = 5-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## UNLOCK

```TypeScript
UNLOCK = 1
```

用于解锁设备或应用的认证。

**起始版本：** 26.1.0

<!--Device-AuthIntent-UNLOCK = 1--><!--Device-AuthIntent-UNLOCK = 1-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。
