# @ohos.bluetooth.hfp(Bluetooth HFP Module)

This module provides the Bluetooth call audio capability based on the [Hands-Free Profile (HFP)](../../../connectivity/bluetooth/terminology.md#hfp), such as creating [HFP AG](../../../connectivity/bluetooth/terminology.md#hfp-ag) and [HF](../../../connectivity/bluetooth/terminology.md#hf) instances and obtaining the call audio connection status. This module is applicable to scenarios where Bluetooth call audio connection management and call audio connection status monitoring need to be implemented.

**Since:** 10

<!--Device-unnamed-declare namespace hfp--><!--Device-unnamed-declare namespace hfp-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { hfp } from '@kit.ConnectivityKit';
```

## Summary

### Functions

| Name | Description |
| --- | --- |
| [createHfpAgProfile](arkts-connectivity-hfp-createhfpagprofile-f.md#createhfpagprofile-1) | Creates an [HFP AG](../../../connectivity/bluetooth/terminology.md#hfp-ag) instance. Through this instance, you can use the local device as the HFP AG and implement functions such as obtaining the Bluetooth call audio connection status. Typical use scenarios include the Bluetooth call function of the in-vehicle infotainment (IVI) system. The local device functions as the audio gateway (AG) to manage the call audio route. |
| [createHfpHfProfile](arkts-connectivity-hfp-createhfphfprofile-f.md#createhfphfprofile-1) | Creates an [HF](../../../connectivity/bluetooth/terminology.md#hf) instance. Through this instance, you can use the local device as the HF and implement functions such as obtaining the Bluetooth call audio connection status. Typical use scenarios include the hands-free call function of Bluetooth earphones and the in-vehicle hands-free call system. The local device functions as the hands-free (HF) role to receive and process call audio. |

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [HandsFreeAudioGatewayProfile](arkts-connectivity-hfp-handsfreeaudiogatewayprofile-i-sys.md) | Represents the [HFP AG](../../../connectivity/bluetooth/terminology.md#hfp-ag) role in Bluetooth call audio. |
| [HandsFreeHfProfile](arkts-connectivity-hfp-handsfreehfprofile-i-sys.md) | Represents the [HF](../../../connectivity/bluetooth/terminology.md#hf) role in Bluetooth call audio. |
<!--DelEnd-->

### Types

| Name | Description |
| --- | --- |
| [BaseProfile](arkts-connectivity-hfp-baseprofile-t.md) | **BaseProfile** class, which provides public capabilities such as obtaining the connection status and listening for connection status changes. |
