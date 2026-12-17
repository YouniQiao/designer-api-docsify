# verifyAuthToken（系统接口）

## 导入模块

```TypeScript
import { userAccessCtrl } from '@kit.UserAuthenticationKit';
```

## verifyAuthToken

```TypeScript
function verifyAuthToken(authToken: Uint8Array, allowableDuration: number): Promise<AuthToken>
```

校验认证令牌的完整性和时效性。使用Promise异步回调。

系统通过验证数字签名检查令牌是否被篡改，并根据allowableDuration判断自令牌签发以来经过的时长是否超出限制。对于定时认证令牌，系统用校验时的墙钟时间减去签发时的墙钟时间，得到自签发以来经过的时长。 仅更改设备时区不会影响该时长，但调整系统时间会改变计算出的时长。对于实时认证令牌，系统从签发时刻起使用单调时钟计时。调整系统时间不会影响该时长。

**起始版本：** 18

**需要权限：** [ohos.permission.USE_USER_ACCESS_MANAGER](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionuse_user_access_manager)

<!--Device-userAccessCtrl-function verifyAuthToken(authToken: Uint8Array, allowableDuration: int): Promise<AuthToken>--><!--Device-userAccessCtrl-function verifyAuthToken(authToken: Uint8Array, allowableDuration: int): Promise<AuthToken>-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| authToken | Uint8Array | 是 | 待验证的认证令牌。最大长度为1024字节，由用户认证通过后返回。令牌中包含用户身份认证的凭证信息，用于后续的安全操作验证。 |
| allowableDuration | number | 是 | 令牌签发至校验之间允许的最大时长，单位为毫秒。有效值为 -1 或 1 至 86400000（24 小时）之间的整数（含两端）。设为 -1 时，本次校验不受最大时长限制。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;[AuthToken](arkts-userauthentication-useraccessctrl-authtoken-i-sys.md)&gt; | Promise对象，验证成功时返回解析后的AuthToken数据，包含挑战值、认证信任等级、认证类型、用户ID等详细信息；验证失败时抛出相应错误码。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [401](../../errorcode-universal.md#401-函数参数数量或参数类型不匹配) | [Sync] Parameter error. Possible causes: <br>1. Mandatory parameters are left unspecified. <br>2. Incorrect parameter types. <br>3. Parameter verification failed. |
| [12500002](../errorcode-useriam.md#12500002-身份认证系统通用错误码) | General operation error. |
| [12500008](../errorcode-useriam.md#12500008-参数校验失败) | The parameter is out of range. |
| [12500015](../errorcode-useriam.md#12500015-authtoken完整性校验失败) | AuthToken integrity check failed. |
| [12500016](../errorcode-useriam.md#12500016-authtoken过期) | AuthToken has expired. |
| [12500019](../errorcode-useriam.md#12500019-令牌绑定的凭据已删除) | The credential bound to the token is deleted. |

<!--Del-->
**示例**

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
    title: '请输入密码',
  };

  const userAuthInstance = userAuth.getUserAuthInstance(authParam, widgetParam);
  console.info('get userAuth instance successfully.');
  // 需要调用UserAuthInstance的start()接口，启动认证后，才能通过onResult获取到认证结果。
  userAuthInstance.on('result', {
    onResult: (result) => {
      if (!result.token) {
        console.error('Failed to get auth token.');
        return;
      }
      try {
        // 发起AuthToken验证请求。
        userAccessCtrl.verifyAuthToken(result.token, allowableDuration)
          .then((retAuthToken: userAccessCtrl.AuthToken) => {
            Object.keys(retAuthToken).forEach((key) => {
              // 处理业务逻辑。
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
  // 启动认证。
  userAuthInstance.start();
  console.info('auth start successfully.');
} catch (error) {
  const err: BusinessError = error as BusinessError;
  console.error(`Failed to auth. Code: ${err?.code}, message: ${err?.message}`);
}
```

<!--DelEnd-->
