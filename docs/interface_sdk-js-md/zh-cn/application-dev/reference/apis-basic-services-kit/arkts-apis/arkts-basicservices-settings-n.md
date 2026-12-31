# settings

```TypeScript
declare namespace settings
```

This module provides settings data access abilities.

**起始版本：** 18

<!--Device-unnamed-declare namespace settings--><!--Device-unnamed-declare namespace settings-End-->

**系统能力：** SystemCapability.Applications.Settings.Core

## 导入模块

```TypeScript
import { settings } from '@kit.BasicServicesKit';
```

## 汇总

### 命名空间

| 名称 | 说明 |
| --- | --- |
| [date](arkts-basicservices-settings-date-n.md) | Provides methods for setting time and date formats. |
| [display](arkts-basicservices-settings-display-n.md) | Provides methods for setting the display effect, including the font size, screen brightness, screen rotation, animation factor, and display color. |
| [domainName](arkts-basicservices-settings-domainname-n.md) | Provide domain name for query. |
| [general](arkts-basicservices-settings-general-n.md) | Provides methods for setting general information about devices, including the device name, startup wizard, airplane mode, debugging information, accessibility feature switch, and touch exploration status. |
| [input](arkts-basicservices-settings-input-n.md) | Provides methods for setting information about input methods, including automatic capitalization, automatic punctuation, autocorrect, password presentation, input method engine, and input method subtypes. |
| [network](arkts-basicservices-settings-network-n.md) | Provides methods for setting network information, including the data roaming status, HTTP proxy configurations, and preferred networks. |
| [phone](arkts-basicservices-settings-phone-n.md) | Provides methods for setting the answering mode of incoming and outgoing calls. |
| [sound](arkts-basicservices-settings-sound-n.md) | Provides methods for setting the sound effect, including the ringtone, dial tone, alarm sound, notification tone, and haptic feedback. |
| [TTS](arkts-basicservices-settings-tts-n.md) | Provides methods for setting information about text-to-speech (TTS) conversion, including the pitch, speech rate, engine, and plug-ins. |
| [wireless](arkts-basicservices-settings-wireless-n.md) | Provides methods for setting radio network information, including information about Bluetooth, Wi-Fi, Near Field Communication (NFC), and the airplane mode. |

### 函数

| 名称 | 说明 |
| --- | --- |
| [getValue](arkts-basicservices-settings-getvalue-f.md#getvalue-3) | Get value from settingsdata |
| [getValue](arkts-basicservices-settings-getvalue-f.md#getvalue-4) | Get value from settingsdata |
| [getValue](arkts-basicservices-settings-getvalue-f.md#getvalue-5) | Get value from settingsdata [USER_SECURE] domain need ohos.permission.MANAGE_SECURE_SETTINGS permission. |
| [getValueSync](arkts-basicservices-settings-getvaluesync-f.md#getvaluesync-2) | Get value from settingsdata(synchronous method) |
| [getValueSync](arkts-basicservices-settings-getvaluesync-f.md#getvaluesync-3) | Get value from settingsdata(synchronous method). [USER_SECURE] domain need ohos.permission.MANAGE_SECURE_SETTINGS permission. |
| [isDoubleClickAppForSelf](arkts-basicservices-settings-isdoubleclickappforself-f.md#isdoubleclickappforself-1) | 1.判断双击下键设置的拉起的应用是否为自身2.查询是否双击下键设置的拉起的应用是否为自身时调用 |
| [openAboutDeviceSettingsPage](arkts-basicservices-settings-openaboutdevicesettingspage-f.md#openaboutdevicesettingspage-1) | 打开关于本机页面 |
| [openAppDetailSettingsPage](arkts-basicservices-settings-openappdetailsettingspage-f.md#openappdetailsettingspage-1) | 打开应用和元服务下的指定应用详情页面。 |
| [openBiometricsSettingsPage](arkts-basicservices-settings-openbiometricssettingspage-f.md#openbiometricssettingspage-1) | 打开生物识别和密码页面 |
| [openDisplaySettingsPage](arkts-basicservices-settings-opendisplaysettingspage-f.md#opendisplaysettingspage-1) | 打开显示和亮度设置页面 |
| [openDoubleClickSettingsPage](arkts-basicservices-settings-opendoubleclicksettingspage-f.md#opendoubleclicksettingspage-1) | 1.打开双击下键设置页面2.配置双击下键默认拉起应用时填写 |
| [openInputMethodDetail](arkts-basicservices-settings-openinputmethoddetail-f.md#openinputmethoddetail-1) | 跳转打开输入法详情页面 |
| [openInputMethodSettings](arkts-basicservices-settings-openinputmethodsettings-f.md#openinputmethodsettings-1) | 打开输入法设置页面 |
| [openMobileNetworkSettingsPage](arkts-basicservices-settings-openmobilenetworksettingspage-f.md#openmobilenetworksettingspage-1) | 打开移动网络设置页面。 |
| [openNetworkManagerSettings](arkts-basicservices-settings-opennetworkmanagersettings-f.md#opennetworkmanagersettings-1) | Open the network manager settings page. |
| [openNfcSettingsPage](arkts-basicservices-settings-opennfcsettingspage-f.md#opennfcsettingspage-1) | 打开NFC设置页面 |
| [openScreenRefreshRateSettingsPage](arkts-basicservices-settings-openscreenrefreshratesettingspage-f.md#openscreenrefreshratesettingspage-1) | 打开屏幕刷新率设置页面 |
| [openSoundSettingsPage](arkts-basicservices-settings-opensoundsettingspage-f.md#opensoundsettingspage-1) | 打开声音和振动设置页面 |
| [registerKeyObserver](arkts-basicservices-settings-registerkeyobserver-f.md#registerkeyobserver-1) | Monitor registration key(synchronous method) [USER_SECURE] domain need ohos.permission.MANAGE_SECURE_SETTINGS permission. |
| [setValue](arkts-basicservices-settings-setvalue-f.md#setvalue-1) | Set settingsdata value. |
| [setValue](arkts-basicservices-settings-setvalue-f.md#setvalue-2) | Set settingsdata value. |
| [setValue](arkts-basicservices-settings-setvalue-f.md#setvalue-3) | Set settingsdata value. [DEVICE_SHARED, USER_PROPERTY] domain need ohos.permission.MANAGE_SETTINGS permission. [USER_SECURE] domain need ohos.permission.MANAGE_SECURE_SETTINGS permission. |
| [setValueSync](arkts-basicservices-settings-setvaluesync-f.md#setvaluesync-2) | Set settingsdata value(synchronous method) |
| [setValueSync](arkts-basicservices-settings-setvaluesync-f.md#setvaluesync-3) | Set settingsdata value(synchronous method). [DEVICE_SHARED, USER_PROPERTY] domain need ohos.permission.MANAGE_SETTINGS permission. [USER_SECURE] domain need ohos.permission.MANAGE_SECURE_SETTINGS permission. |
| [unregisterKeyObserver](arkts-basicservices-settings-unregisterkeyobserver-f.md#unregisterkeyobserver-1) | Monitor unregister key(synchronous method) [USER_SECURE] domain need ohos.permission.MANAGE_SECURE_SETTINGS permission. |
| [canShowFloating](arkts-basicservices-settings-canshowfloating-f.md#canshowfloating-1) |  |
| [canShowFloating](arkts-basicservices-settings-canshowfloating-f.md#canshowfloating-2) |  |
| [enableAirplaneMode](arkts-basicservices-settings-enableairplanemode-f.md#enableairplanemode-1) |  |
| [enableAirplaneMode](arkts-basicservices-settings-enableairplanemode-f.md#enableairplanemode-2) |  |
| [getURI](arkts-basicservices-settings-geturi-f.md#geturi-1) |  |
| [getURI](arkts-basicservices-settings-geturi-f.md#geturi-2) |  |
| [getUriSync](arkts-basicservices-settings-geturisync-f.md#geturisync-1) |  |
| [getValue](arkts-basicservices-settings-getvalue-f.md#getvalue-1) | Obtains the value of a specified character string in the database. |
| [getValue](arkts-basicservices-settings-getvalue-f.md#getvalue-2) | Obtains the value of a specified character string in the database. |
| [getValueSync](arkts-basicservices-settings-getvaluesync-f.md#getvaluesync-1) | Get value from settingsdata(synchronous method) |
| [setValueSync](arkts-basicservices-settings-setvaluesync-f.md#setvaluesync-1) | Set settingsdata value(synchronous method) |

<!--Del-->
### 函数（系统接口）

| 名称 | 说明 |
| --- | --- |
| [setValue](arkts-basicservices-settings-setvalue-f-sys.md#setvalue-1) | Saves a character string name and its value to the database. |
| [setValue](arkts-basicservices-settings-setvalue-f-sys.md#setvalue-2) | Saves a character string name and its value to the database. |
<!--DelEnd-->
