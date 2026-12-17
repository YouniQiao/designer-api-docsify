# regCustomEapHandler

## Modules to Import

```TypeScript
import { eap } from '@kit.NetworkKit';
```

## regCustomEapHandler

```TypeScript
function regCustomEapHandler(netType: number, eapCode: number, eapType: number, callback: Callback<EapData>): void
```

Registers a custom handler of Extensible Authentication Protocol (EAP) packets for extensible authentication. This API returns the result asynchronously through a callback.

The system will encapsulate the eligible EAP packets into the callback function for enterprise applications to retrieve.

When eapCode is 99, this API subscribes to non-standard EAP code packets. Such packets do not enter the system EAP state machine, and the application can process them in the callback.

Only one network interface (WLAN or Ethernet) can subscribe to code 99 at a time. A later registration overwrites the previous one.

**Since:** 20

**Required permissions:** [ohos.permission.MANAGE_ENTERPRISE_WIFI_CONNECTION](../../../security/AccessToken/permissions-for-enterprise-apps.md#ohospermissionmanage_enterprise_wifi_connection)

<!--Device-eap-function regCustomEapHandler(netType: int, eapCode: int, eapType: int, callback: Callback<EapData>): void--><!--Device-eap-function regCustomEapHandler(netType: int, eapCode: int, eapType: int, callback: Callback<EapData>): void-End-->

**System capability:** SystemCapability.Communication.NetManager.Eap

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| netType | number | Yes | Network type. The value is **1** or **2**. <br>netType=**1** indicates WLAN (WLAN is supported only on PC/2-in-1 devices), and netType=**2** indicates Ethernet. |
| eapCode | number | Yes | EAP code. The value can be any of the following: <br>code=1 Request, code=2 Response, code=3 Success, code=4 Failure. Starting from API version 26.1.0, code=99 can be used to customize non-standard EAP code packets. |
| eapType | number | Yes | EAP method. The value range is [0, 255]. <br>Common values include the following: eapType=1 Identity, eapType=2 Notification, eapType=3 NAK, eapType=4 MD5-Challenge, eapType=5 OTP (One-Time Password), eapType=6 GTC (Generic Token Card), eapType=13 EAP-TLS, eapType=21 EAP-TTLS, eapType=25 EAP-PEAP, eapType=254 Expanded Types, and eapType=255 Experimental use. |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[EapData](arkts-network-eap-eapdata-i.md)&gt; | Yes | Callback function, which returns the packet of the specified eapCode+ eapType. When eapCode is 99, the callback returns non-standard EAP packets, and the actual eapCode can be parsed from the EAP header of EapData.eapBuffer. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission denied. |
| [33200006](../errorcode-net-eap.md#33200006-invalid-network-type) | Invalid net type. |
| [33200007](../errorcode-net-eap.md#33200007-invalid-eapcode-value) | Invalid eap code. |
| [33200008](../errorcode-net-eap.md#33200008-invalid-eaptype-value) | Invalid eap type. |
| [33200009](../errorcode-net-eap.md#33200009-netmanager-not-exist) | netmanager stop. |
| [33200099](../errorcode-net-eap.md#33200099-internal-program-error) | internal error. |

**Examples**

```TypeScript
import {eap} from '@kit.NetworkKit';
let netType = 1;
let eapCode = 1;
let eapType = 25;
let eapData = (eapData:eap.EapData):void => {
  console.info("rsp result", JSON.stringify(eapData));
};
    
eap.regCustomEapHandler(netType, eapCode, eapType, eapData);
console.info('regCustomEapHandler success');
```
